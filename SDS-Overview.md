> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# SDS — Overview & Modul-Design

Software Design Specification. Übersetzt [SRS](SRS) + [Architecture](Architecture)
in umsetzbares Design. Stand 2026-06-05. Plan-Mode, kein Code.

SDS-Seiten: [SDS-Overview](SDS-Overview) (dies), [SDS-API](SDS-API), [SDS-Data-Model](SDS-Data-Model), [SDS-Flows](SDS-Flows),
[SDS-Security](SDS-Security), [SDS-Testing](SDS-Testing), [SDS-Deployment](SDS-Deployment).

## 1. Tech-Stack (fixiert)

- **Backend**: Python 3.13, FastAPI, Pydantic v2, SQLAlchemy 2.0 (async) + Alembic,
  arq (Worker), uvicorn (`--proxy-headers`).
- **Frontend**: Angular (TS strict), @ngx-formly (dyn. Formulare), rete.js bzw.
  @foblex/flow (Flow-Editor), RxJS (WS-Streams). Web-Ersatzfont (freie Grotesk).
- **DB**: PostgreSQL 16 (JSONB + GIN). **Cache/Broker/PubSub**: Redis 7.
- **Storage**: MinIO (S3). **Virenscan**: ClamAV (Pflicht).
- **Auth**: externe Keycloak (OIDC, Authorization Code + PKCE) + eigener
  Magic-Link. **Captcha**: Altcha.
- **PDF**: pytex-Container = FastAPI-Wrapper um `pytex_api.render_blob`
  (md→pdf, trusted, Variante via Frontmatter). pytex v1.0.0.
- **Edge**: externer Nginx Proxy Manager (TLS); App = plain HTTP intern, interner
  `web`-nginx serviert SPA + routet `/api`.
- **Nextcloud**: WebDAV-Export (PDFs/Anhänge).

## 2. Repo-Layout (Monorepo)

```
Antragsplattform/
  backend/
    app/
      main.py                 # FastAPI app factory, router-mount, middleware
      settings.py             # Pydantic-Settings (.env)
      db.py                   # async engine/session
      deps.py                 # DI: current_principal, current_applicant, db
      modules/
        auth/                 # OIDC + Magic-Link + Sessions + RBAC
        forms/                # Form-/Config-Engine (Definition + Validierung)
        applications/         # Antrag-CRUD, Versionierung, Status-Timeline
        flow/                 # Flow-Engine (states/transitions/guards/actions)
        voting/               # Vote + Ballot + Auszählung
        livevote/             # WebSocket + Redis PubSub + Meeting-Steuerung
        budget/               # Budget-Baum/Kostenstellen, HHJ, Extra-Felder, Top-Down-Allokation + Verbrauch-Rollup
        notifications/        # NotificationRule + MailTemplate + Versand
        webhooks/             # Webhook-Config + Dispatch (HMAC, SSRF-Guard)
        pdf/                  # Markdown-Gen + pytex-Client + Nextcloud-Export
        protocol/             # Sitzungsprotokoll (Editor-Backing + Versand)
        audit/                # Append-only Audit-Log (Hash-Kette)
        admin/                # Config-Verwaltung (Gremium/Type/Flow/Rollen)
        files/                # Upload, MinIO, ClamAV, signierte URLs
      shared/                 # config-schemas (pydantic), errors, i18n, paging
    worker/                   # arq tasks + cron (deadlines, retries, rollups)
    migrations/               # alembic
    tests/                    # pytest (unit/integration/contract)
  frontend/
    src/app/
      core/                   # auth-interceptor, api-client, ws-service, i18n
      shared/                 # design-system (CD-tokens), formly-types, ui-kit
      features/
        apply/                # Antragsteller-Wizard + Status-Timeline (public)
        dashboard/            # rollenbasiertes Member/Admin-Dashboard
        applications/         # Antragsliste/-detail, Kommentare, Historie
        voting/               # Vote-UI + Live-Vote (member) + Beamer-Ansicht
        meetings/             # Sitzungssteuerung + Protokoll-Editor
        admin/                # Form-Builder, Flow-Editor, Status, Rollen, Budget,
                              # Notification/Webhook/Mail-Templates
        budget/               # Statistik-Dashboard
    e2e/                      # Playwright
  pytex/                      # Dockerfile + FastAPI-Wrapper (render_blob)
  deploy/                     # docker-compose.yml, web/nginx.conf, .env.example
  sds/  requirements.md  architecture.md  data-model.md  tasks/
```

## 3. Backend-Module — Verantwortlichkeiten + Schnittstellen

Jedes Modul: `router.py` (HTTP), `service.py` (Domänenlogik, framework-arm),
`models.py` (SQLAlchemy), `schemas.py` (Pydantic I/O), `repo.py` (DB-Zugriff).
Domänenkern (Guards, Auszählung, Validierung) **pure** → maximal unit-testbar.

| Modul | Verantwortung | Wichtigste Schnittstellen (intern) |
|---|---|---|
| **auth** | OIDC-Login (Keycloak), Session-Cookies, Magic-Link issue/verify, RBAC-Checks, app-seitige Rollen/Gremium-Zuordnung | `require_principal(perm)`, `require_applicant(application_id)`, `issue_magic_link()`, `verify_magic_link()` |
| **forms** | Form-Definition speichern/versionieren, Definition validieren, **Antwort gegen Definition validieren**, effektive Form (= Typ-Form + Budget-Extra-Felder) | `validate_definition()`, `effective_form(type, budget)`, `validate_answers(form, data)` |
| **applications** | Antrag-CRUD, JSONB-`data`, SubmissionVersion + Diff, Status-Timeline, Edit-Lock-Prüfung | `create()`, `update(version)`, `timeline()`, `assert_editable(state)` |
| **flow** | States/Transitions/Guards/Actions, `transition_engine`, zeitgesteuerte Übergänge | `available_transitions(app, principal)`, `fire(app, transition, ctx)`, `eval_guard()` |
| **voting** | Vote-Config, Ballot (unique), Auszählung/Mehrheit/Quorum, Ergebnis→Flow | `open()`, `cast()`, `close()`, `tally()`, `result(rule)` |
| **livevote** | WS-Verbindungen, Redis-PubSub, Meeting + aktiver Antrag, Live-Tally-Push | `ws_endpoint`, `publish(channel, ev)`, `meeting_state()` |
| **budget** | Budget-Baum (parent/key/path_key), Haushaltsjahre je Top-Budget, Top-Down-`allocation`, Extra-Feld-Defs, Zuordnung (auto/manuell), HHJ-Verschiebung, **Verbrauch-Rollup** [CR Memory] | `assign(app)`, `move_fiscal_year(app,fy)`, `set_allocation(node,fy,amt)`, `reserve()/book()`, `rollup_usage()`, `stats(filter)` |
| **notifications** | NotificationRule-Auswertung, MailTemplate-Render (i18n), Enqueue | `notify(event, ctx)`, `render(template, lang, ctx)` |
| **webhooks** | Webhook-Config, Event-Dispatch, HMAC, SSRF-Allowlist, Retry/Dead-Letter | `dispatch(event, payload)`, `sign(body)` |
| **pdf** | Antrag/Protokoll→Markdown(+Frontmatter), pytex-Client-Call, Ablage MinIO + Nextcloud | `render_application(app)`, `render_protocol(p)`, `to_nextcloud()` |
| **protocol** | Protokoll-Entity, Snippet-Einbettung (Anträge/Votes), Versand an MAIL_LIST | `build_markdown()`, `finalize_and_send()` |
| **audit** | Append-only Log, Hash-Kette, Query | `record(actor, action, target, data)`, `verify_chain()` |
| **files** | Upload-Handling, MIME-Sniff, ClamAV-Scan, MinIO put/get, signierte URLs | `store()`, `scan()`, `signed_url()` |
| **admin** | CRUD für Gremium/AntragsTyp/Form/Flow/Status/Rollen/Mappings/Templates; **Rollen-/Rechte-Admin `/admin/users`** [CR #72], Branding/Footer/Texte-Config [CR #82/#92] | nutzt forms/flow/budget/notifications/auth-Services |
| **auth** (Ergänzung) | OIDC-Rollen-Bootstrap (`BOOTSTRAP_ADMIN_SUBJECTS/EMAILS`, email nur verified) [CR #70] + **Break-Glass** API `POST /api/admin/break-glass` (Secret; SPA `/admin` = UI) [CR Memory] | `bootstrap_admins()`, `break_glass_login()` |

### Modul-Abhängigkeiten (Compile-/Import-Richtung)

```mermaid
flowchart TB
  shared --> auth
  shared --> forms
  auth --> applications
  forms --> applications
  applications --> flow
  flow --> voting
  voting --> livevote
  applications --> budget
  flow --> notifications
  flow --> webhooks
  applications --> pdf
  voting --> protocol
  pdf --> protocol
  files --> applications
  audit -. quer .-> flow
  audit -. quer .-> voting
  audit -. quer .-> auth
```
`audit` ist Querschnitt (von vielen aufgerufen, hängt selbst nur an `shared`).
`shared/config-schemas` ist die Entkopplungsschicht (Contracts), an der parallele
Teams unabhängig arbeiten (siehe `tasks/`).

## 4. Frontend-Feature-Struktur

| Feature | Inhalt | Auth |
|---|---|---|
| **apply** (public) | Wizard (Formly aus Form-Definition), Altcha, Bestätigung; **Status-Timeline** via Magic-Link | Magic-Link / anonym |
| **dashboard** | rollenbasierte Startseite mit **distinkten** Kacheln [CR #93/#94]: **Antrag-stellen-CTA**, Meine Anträge (mit Status), Offene Aufgaben (was wartet), Sitzungen/Abstimmungen — keine redundanten Links | OIDC |
| **applications** | Liste (Filter/Suche), Detail (Felder, Historie/Diff, Anhänge, Kommentare), Statuswechsel-Aktionen | OIDC + RBAC |
| **voting** | **IA: Gremien→Sitzungen** (Kachel/Sitzung mit Gremiums-Tag) + Bereich **Umlaufbeschlüsse**; Abstimmungen unter Sitzung/Umlauf statt flach [CR R5b]; Stimmabgabe (zeigt Pflicht-**Frage** [CR #96]); **Live-Vote** (member, mobil); **Beamer-Ansicht** (read-only, groß, Frage+Balken+Quorum, keine Namen) | OIDC + Gruppe |
| **meetings** | Sitzung anlegen/steuern (aktiver Antrag, Vote öffnen/schließen), **Protokoll-Editor** (Markdown + Snippets) | OIDC + Rolle |
| **admin** | **Form-Builder**, **Flow-Editor** (Simple+Expert), Status-Config (Dropdowns [CR #77/#88], Datepicker [CR #79]), **Rollen-/Rechte-Admin `/admin/users`** [CR #72/#73], **Budget-Baum + Haushaltsjahre + Zuteilung** [CR #76], aktive-Formulare-Überblick [CR #75], Branding/Footer/Texte-Config + Vorschau [CR #82/#90/#92], Hilfetexte [CR #91], Notification-/Webhook-/Mail-Template-Config | OIDC + Admin |
| **budget** | Statistik-Dashboard (Kostenstelle/Gremium/**Haushaltsjahr**, zugeteilt vs. gebunden-Rollup vs. frei, Statusverteilung) | OIDC + Rolle |

**Design-System** (`shared`): CD-Tokens (CSS-Custom-Properties) aus HSRT-Palette
(`britishracinggreen` primär), Light+Dark, Grotesk-Web-Font, STUPA-Logo-Set
(SVG, theme-abhängig). Komponenten-Kit (Button/Input/Card/Table/Stepper/Dialog/
Toast/Badge) konsistent, clean/minimal.

## 5. Querschnittsthemen

- **i18n**: DE+EN. FE Angular-i18n (UI-Strings) + DB-`*_i18n`-JSONB (konfig. Texte).
  Locale aus Browser + manueller Switcher; konfigurierbare Texte fallback DE.
- **Fehler-Contract**: einheitliches Problem-JSON (siehe [SDS-API](SDS-API) §Errors).
- **Paging/Filter**: Cursor- oder Offset-Paging, einheitliche Query-Params.
- **Audit**: Service-Hooks an allen state-ändernden Aktionen.
- **Config-Schemas** (`shared/config-schemas`): Pydantic-Modelle = Single Source
  of Truth für Form-Definition, Flow-Graph, Voting-Regeln, Notification-Regeln,
  Webhook-Config, Budget-Extra-Felder; nach JSON-Schema exportierbar (FE-Validierung
  + Editor). Details in [SDS-Data-Model](SDS-Data-Model) §Config-Schemas.

## 6. Offene Annahmen im SDS (dokumentiert, nicht blockierend)

- **[SDS-A1]** Budget-Lebenszyklus-Stufen: `requested→reserved→approved→paid`
  (Q11 offen) — als Default modelliert, per Config kürzbar.
- **[SDS-A2]** Genau **ein** Gremium + **eine** Budget-Kostenstelle + **ein**
  Haushaltsjahr pro Antrag (Q12) — Schema erlaubt spätere n:m, v1 nutzt 1:1 (FK
  nullable). Antrag zwischen HHJ verschiebbar [CR R7.1e].
- **[SDS-A3]** Stimmänderung bis Vote-Schluss **erlaubt** (Q8), Enthaltung zählt
  nicht zur Mehrheit, aber zum Quorum. Konfigurierbar.
- **[SDS-A4]** Antrags-PDF generisch (Felder-Tabelle + Historie + ggf. Ergebnis),
  Template je Typ später (Q14).
- **[SDS-A5]** CI-Plattform GitHub Actions (Q23), Coverage-Gates wie SRS
  vorgeschlagen (Q22). Mutation-Testing optional/aus.
