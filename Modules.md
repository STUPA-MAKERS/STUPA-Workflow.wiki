# Modules

Backend-Module liegen unter `backend/app/modules/`. Jedes bringt seinen eigenen Router
(gemountet unter `/api`), Service-Logik, Pydantic-Schemas und SQLAlchemy-Modelle mit.
Endpunkt-Pfade unten sind exakt (ohne `/api`-Präfix-Wiederholung — der Router-Prefix
liefert es).

## Auth

OIDC/Keycloak **und** Magic-Link, plus RBAC. Details in [Security](Security).

- `GET /auth/login`, `GET /auth/callback` — OIDC (Authorization Code + PKCE)
- `POST /auth/logout` — Session beenden, RP-Initiated-Logout-URL zurück
- `GET /auth/me` — aktueller Principal mit aufgelösten Rollen/Permissions
- `POST /auth/magic-link`, `POST /auth/magic-link/verify` — Antragsteller-Login

## Forms

Ein Formular ist versionierte JSON-Konfiguration aus Felddefinitionen (Typ, Label,
Validierung, `visibleIf`, Compute). `validation.py` prüft sowohl die Definition beim
Speichern (Dubletten, Regex-/JsonLogic-Gültigkeit) als auch eingereichte Antworten zur
Laufzeit (Pflicht, Sichtbarkeit, Typ, Range/Länge, Optionen). Beide sammeln alle Fehler,
statt beim ersten abzubrechen.

- `GET /application-types/{type_id}/form` — effektives Formular (öffentlich)
- `POST /admin/application-types/{type_id}/form-versions` — Version anlegen/aktivieren

## Application Types

Antragstypen: Name (i18n), Gremiumsbindung, Zeiger auf die aktive Formular-/Flow-Version.
Ohne aktive Formularversion ist ein Typ nicht einreichbar.

- `GET /application-types` — Liste (öffentlich sieht nur aktive Typen; Principals sehen auch inaktive)

## Applications

Antrags-Lifecycle. Anlegen ist öffentlich und gehärtet (Altcha + Rate-Limit +
Payload-Cap); PII (Name/Mail) wird in eine separate `applicant`-Tabelle gelegt.
Änderungen erzeugen Versionen mit Diff (`diff.py`: added/removed/changed).

- `POST /applications` — anlegen (öffentlich), 201 + Magic-Link enqueued
- `GET /applications` — gefilterte, paginierte Liste (`application.read`)
- `GET /applications/{id}` — lesen (Antragsteller nur eigener; PII nur für Principals)
- `PATCH /applications/{id}` — Daten ändern (neue Version + Diff; 409 wenn State sperrt)
- `GET /applications/{id}/timeline` — Statusereignisse
- `GET /applications/{id}/versions` — alle Versionen + Diffs (nur Principal)
- `POST /applications/{id}/comments`, `GET /applications/{id}/comments` — interne
  Kommentare nur für Principals sichtbar

## Flow

Deklarative Zustandsmaschine: genau **ein** globaler Flow (Migration 0006) mit `State`
(Kategorie open/running/closed) + `Transition` (from→to). Ob ein Übergang erlaubt ist,
entscheidet der Guard-Evaluator (`app/shared/guards.py`, Whitelist, kein `eval`). Nach
dem Commit eines Übergangs feuern Actions über einen `ActionDispatcher`: `notify`,
`webhook`, `exportPdf`, `budgetReserve`, `budgetBook`, `openVote`, `requeue` (idempotent
via `idempotency_key`).

- `GET /applications/{application_id}/transitions` — verfügbare Übergänge (pro Principal)
- `POST /applications/{application_id}/transition` — feuern (409 bei Guard-Fail)

## Voting

Konfiguration per `VoteConfig` (JSONB):

- **Quorum** — `count` (absolut) oder `percent`
- **Mehrheit** — `simple` (yes > no), `absolute` (2·yes > abgegebene), `two_thirds`
- **Tie-Break** — `passed` / `rejected` / `tie`
- **Enthaltungen** — zählen optional zum Quorum, nie zur Mehrheit
- **Geheimwahl** — `secret=true` trennt Stimm-Identität (voted_marker) vom Inhalt
  (anonymer Ballot, ohne Zeitstempel gegen Korrelation)

Tally arbeitet mit Integer-Arithmetik (Prozent-Quorum mit Decimal); nicht erreichtes
Quorum heißt **rejected** (fail-closed). Vote-Close ist atomar: Auszählung + gefeuerte
Folge-Transition in einem Commit.

- `POST /applications/{application_id}/votes` — anlegen (Draft, `vote.manage`)
- `POST /votes/{vote_id}/open` / `…/close` — öffnen / schließen+auszählen
- `POST /votes/{vote_id}/ballot` — Stimme abgeben (`vote.cast` + Gruppenzugehörigkeit)
- `GET /votes/{vote_id}` — Status + Tally (geheim: nur Zahlen, nie Identität); lesender Zugriff scoped

## Notifications

Mail-Templates in Jinja2 (`SandboxedEnvironment`, StrictUndefined, autoescape, DE/EN).
Regeln binden Event → Template → Empfänger. Versand läuft über den arq-Worker
(`ArqMailQueue`, idempotent via `job_id = mail:sha256(event|app|template|rcpt)`);
fehlt Redis, wird geloggt statt zu crashen. Per-Nutzer-Schaltung + Plattform-weite
Aufgaben-Erinnerungen-Config (Schwelle, Wiederholung).

- `GET /notifications/preferences` — eigene Benachrichtigungs-Schalter
- `PUT /notifications/preferences` — Bulk-Update
- `GET/PUT /admin/notification-settings` — Plattform-Config (`admin.notifications`)
- `GET/POST /admin/mail-templates`, `PATCH /admin/mail-templates/{id}` — Templates
- `POST /admin/mail-templates/{id}/preview` — Vorschau rendern

## Audit

Append-only Hash-Kette: jeder Eintrag hasht `sha256(prev_hash || canonical)` über einen
kanonischen JSON-Payload (sortierte Keys, kompakt). Concurrent Appends sind über
`pg_advisory_xact_lock` serialisiert, sodass die Kette zusammenhängend bleibt.
Append-only ist zusätzlich per DB-Trigger erzwungen (UPDATE/DELETE/TRUNCATE → Exception,
siehe Migration 0006). Kein PII im Log, nur ID-Referenzen und Hashes. **Alle
Budget-Geldmutationen audited** (#sec-audit).

- `GET /admin/audit` — gefiltert/paginiert (`audit.read`)
- `GET /admin/audit/verify` — Kette prüfen → `{valid, checked, brokenAt, reason}`

## Budget

Hierarchische Kostenstellen-Struktur mit Haushaltsjahren (HHJ). **Baum-Modell**:

- `Budget` — Knoten im Baum (Self-FK ``parent_id``; ``path_key`` = ``VS-800-04``)
- `FiscalYear` — HHJ je Top-Level-Budget (identifiziert durch Jahr)
- `BudgetAllocation` — Top-Down-Zuteilung ``Budget × FiscalYear`` (verfügbare Summe
  = allocated; **KEIN Roll-up**; Verbrauch ist Roll-up aus genehmigten Anträgen)
- `BudgetExpense` — Ausgaben/Einnahmen; optional an Antrag/Konto/Rechnung gebunden
- `Account` — Bankkonten (frei verwaltet, nicht an Kostenstellen gebunden)
- `Invoice` — Rechnungen (optional aus ZUGFeRD/Factur-X importiert); 1:N zu Expenses

Top-Level erhält Gremium (`gremium_id`), Stichtag des HHJ (`fiscal_start_month/day`),
State-Keys für "angenommen"/"abgelehnt". Optionale Anzeige-Gremium (`view_gremium_id`)
für Gremium-Mitglieder-Sicht ohne globale Permission (#budget-scope). `fully_bound`
bedeutet Zuteilung ist komplett gebunden (committed = allocated, verfügbar 0).
`hidden_in_budget` filtert reine Anzeige (Rollups/Export unverändert).

- `GET /budgets` — Baum (mit pathKey, allocated/committed/available je HHJ); Voll-Sicht (`budget.view`/`structure`/`book`) oder Gremium-Scope
- `POST /budgets` — Knoten anlegen · `PATCH/DELETE /budgets/{id}` — ändern/löschen (`budget.structure`)
- `GET/POST /budgets/{topId}/fiscal-years` · `PATCH /budgets/{topId}/fiscal-years/{fyId}` — HHJ (`budget.structure`)
- `PUT /budgets/{id}/allocations/{fyId}` — Top-Down-Zuteilung (`budget.structure`)
- `GET /budgets/{id}/expenses`, `GET /budgets/{id}/applications` — gescopte Lese-Sichten je Knoten
- `POST /expenses` — Ausgabe/Einnahme buchen · `PATCH/DELETE /budget-expenses/{id}` (`budget.book`)
- `GET /expenses` — Buchungsliste (Filter/Sortierung/Paginierung) · `GET /expenses/export.xlsx` (`budget.export`)
- `POST /budget-transfers` — Umbuchung Quelle → Ziel (`budget.book`)
- `GET/POST /invoices`, `GET/PATCH/DELETE /invoices/{id}` — Rechnungen (Lesen: jede Budget-Rolle; Schreiben `budget.book`)
- `POST /invoices/parse` — ZUGFeRD/Factur-X-PDF parsen · `POST /invoices/file` — Beleg ablegen · `GET /invoices/{id}/file` — Beleg streamen
- `GET /accounts`, `POST /accounts`, `PATCH/DELETE /accounts/{id}` — Bankkonten (`account.manage`); `GET /accounts/options` (auch `budget.book`/`view`)
- `GET /budget/export.xlsx` — Baum-Export (`budget.export`)
- `POST /applications/{id}/assign-budget` · `POST /applications/{id}/move-fiscal-year` — Antrag → Kostenstelle/HHJ (`application.manage`)

## Anti-Abuse

Härtung der öffentlichen Endpunkte. Altcha-Verifikation (echtes HMAC + PoW, kein Stub),
Redis-Rate-Limit pro IP/Mail, Body-Cap (413). Details in [Security](Security).

- `GET /altcha/challenge` — signierte PoW-Challenge (404 wenn nicht konfiguriert)

## Files

Multipart-Datei-Upload mit Virus-Scan (ClamAV, async) und MinIO-Ablage. Uploads landen
in Quarantäne, bis ClamAV grünes Licht gibt; Fehler bei Scan oder Quarantäne → 409/410.
Signed URLs mit kurzem TTL, ohne direkten Bucket-Zugriff.

- `POST /applications/{id}/attachments` — Upload ≤ 10 MB (async Scan)
- `GET /attachments/{id}` — signierte MinIO-URL (409 in Quarantäne, 410 wenn entfernt)

## PDF / Rendering

Asynchrone Antrag-PDF-Generierung (pytex → MinIO). Job-Status polling.

- `POST /applications/{id}/pdf` — Render-Job anlegen → 202 + JobOut (pending)
- `GET /jobs/{id}` — Job-Status + (bei done) signierte Ergebnis-URL

## Protocol

Sitzungs-Protokoll (Markdown-Body, async PDF-Render, MinIO-Ablage). Vier Endpunkte,
alle `meeting.manage` (oder `protocol.finalize` zum Finalisieren). Finalisierung ist
atomar: PDF-Render (Worker) + Mail-Versand an Gremium-Liste.

- `POST /meetings/{id}/protocol` — Protokoll anlegen oder laden (idempotent)
- `PATCH /protocols/{id}` — Markdown-Body aktualisieren (Entwurf)
- `POST /protocols/{id}/votes` — Abstimmungen als Snippets einbetten
- `POST /protocols/{id}/finalize` — → PDF (pytex) → MinIO → MAIL_LIST

## LiveVote / Meetings

REST + WebSocket für Live-Abstimmungen in Sitzungen (Agenda, Anwesenheit, Stimmrecht).

**REST:**
- `POST /meetings` — Sitzung anlegen (`meeting.manage`)
- `GET /meetings/{id}` — Sitzungs-State
- `PATCH /meetings/{id}` — Steuerung → `meeting_state`

**WebSocket:**
- `GET /ws/meetings/{id}` — Voter-Kanal (cast/subscribe; Principal + Gruppe; Stimmrecht geprüft)
- `GET /ws/meetings/{id}/beamer` — read-only Beamer-Stream (`meeting.manage`)

**Agenda / Anwesenheit (REST):**
- `POST /meetings/{id}/agenda` — Item anlegen
- `PATCH /meetings/{id}/agenda/{itemId}` — ändern · `DELETE /meetings/{id}/agenda/{itemId}` — löschen
- `POST /meetings/{id}/agenda/order` — Reihenfolge
- `GET /meetings/{id}/agenda/assignable` — wählbare Items (mit allen Anträgen)
- `GET /meetings/{id}/attendance` — Anwesenheits-Status
- `POST /meetings/{id}/attendance` — Anwesenheit registrieren

Auth ist fail-closed: REST 401/403 via `require_principal`; WS schließt mit `4401`
(keine Session) / `4403` (nicht berechtigt) **nach** Error-Frame `not_eligible`.

## Deadlines

Fristen als **benannte Policies** (nicht hardcoded). Der Flow referenziert eine Policy
über `key`; das Datum (z. B. pro Semester) lässt sich hier pflegen, **ohne** den Flow
neu zu versionieren. Eigene Admin-Seite (#per-page-admin, Migration 0026).

- `GET /admin/deadline-policies` — Liste (lesbar für `admin.deadlines` + `flow.configure`)
- `POST /admin/deadline-policies` — anlegen (`admin.deadlines`)
- `PATCH /admin/deadline-policies/{id}` — ändern
- `DELETE /admin/deadline-policies/{id}` — löschen

## Delegations

Sitzungsgebundene Vertretungen (nicht Blanko-Delegationen). Mitglied-Self-Service:
`GET` eigene Delegationen, `POST` anlegen (Deadline-geprüft, Stellvertreter aus Pool),
`DELETE` widerrufen. Admins (`admin.delegations`) sehen/widerrufen alle. Gremium-Rollen
mit `session.manage` pflegen den Stellvertreter-Pool je Gremium.

- `GET /delegations` — Delegationen (eigene; mit `admin.delegations` alle), optional `?meetingId=`
- `POST /delegations` — anlegen (Deadline, Kette geprüft) · `DELETE /delegations/{id}` — widerrufen
- `GET /delegations/meetings/{id}/context` — Sitzungs-Kontext (Gates, Deadline, Empfänger, eigener Status)
- `GET /delegations/meetings/{id}/recipients` — Empfänger-Typeahead
- `GET /delegations/votes/{id}/status` — Delegations-Sicht auf eine Abstimmung (Vote-Banner)
- `GET /delegations/substitutes?gremiumId=` — Stellvertreter-Pool
- `POST /delegations/substitutes` — Pool-Eintrag (`admin.delegations` oder Gremium-`session.manage`)
- `DELETE /delegations/substitutes/{id}` — entfernen

## Admin

Versionierte Config-CRUD: Gremien, Antragstypen, Flow-Versionen, RBAC (Rollen,
Zuweisungen, Gruppe↔OIDC-Mapping), Webhooks, Site-Config (Branding). Granulare
Permissions (#6, Migration 0017):

- `admin.site` — Branding/Site-Config
- `admin.gremien` — Gremien + Mitgliedschaften
- `admin.types` — Antragstypen/Forms/Flows + Fristen (`admin.deadlines`)
- `admin.roles` — Rollen + Zuweisungen (+ `admin.users`, `admin.group_mappings`,
  `admin.gremium_roles`, `admin.delegations` per Migration 0026)
- `webhook.manage` — Webhooks

Webhooks (POST bei Events; SSRF-Guard für URLs) sind in einem Support-Modul
implementiert (`webhooks/action_dispatcher.py`), nicht als Router.

- `GET /admin/site-config` — aktuelle Site-Config (öffentlich)
- `GET/PUT /admin/site-config/draft` — Draft für Branding (`admin.site`)
- `GET/POST /admin/gremien`, `PATCH /admin/gremien/{id}`, `DELETE /admin/gremien/{id}` — Gremien-CRUD
- `POST /admin/gremien/{id}/memberships` — Gremium-Mitgliedschaften
- `PATCH /admin/gremium-roles/{id}` — Gremium-Rollen
- `GET/POST /admin/application-types`, `PATCH /admin/application-types/{id}`, `DELETE /admin/application-types/{id}` — Typen-CRUD
- `GET /admin/flow-versions/global` — aktiven globalen Flow lesen
- `POST /admin/flow-versions/global` — neue globale Flow-Version anlegen + aktivieren
- `GET/POST /admin/roles`, `PATCH /admin/roles/{id}`, `DELETE /admin/roles/{id}` — Rollen-CRUD
- `GET/POST /admin/role-assignments`, `PATCH /admin/role-assignments/{id}`, `DELETE /admin/role-assignments/{id}` — Zuweisungen
- `GET/POST /admin/group-mappings`, `PATCH /admin/group-mappings/{id}`, `DELETE /admin/group-mappings/{id}` — OIDC-Gruppen-Mapping
- `GET/POST /admin/webhooks`, `PATCH /admin/webhooks/{id}`, `DELETE /admin/webhooks/{id}` — Webhooks
- `GET /admin/config-schemas` — JSON-Schema für Flow/Forms (Read-only, für FE-Validierung)
- `GET /gremien` — Gremien-Dropdown (authentifiziert, keine Admin-Permission)

## Webhooks

Support-Modul (kein Router): Webhook-Signing (HMAC-SHA256), SSRF-Guard beim POST
an externe URLs, Action-Dispatcher für Events. Details in
`app.modules.webhooks.{signing,ssrf,action_dispatcher}`.

## Migrationen

| Revision | Inhalt |
|---|---|
| 0001 | Baseline: Extensions pgcrypto + citext + ganzes Schema via create_all + DDL-Audit-Trigger |
| 0002 | Seed: Rollen, Permissions, Gremien, Mail-Templates, Site-Config, Standard-Budgets |
| 0003 | Budget: HHJ-Stichtag (fiscal_start_month/day) + HHJ nur als Jahr (keine Freitext-Label) |
| 0004 | Budget: ``fully_bound``-Flag je Kostenstelle |
| 0005 | Konten + Umbuchungs-Verknüpfung + ``account.manage``-Permission |
| 0006 | Genau **ein** globaler Flow: alle Anträge auf den einen Flow, Alt-Versionen gelöscht, Invarianten-Check |
| 0007 | OAuth2-AS-Tabellen (Authorization-Codes + Access/Refresh-Token; Token nur als Hash) |
| 0008 | OAuth-Token: wählbare Lebensdauer (``access_ttl_seconds``) + ``access_expires_at`` null-bar |
| 0009 | Transition: optionale Farbe (#flow) |
| 0010 | Application: ``email_confirmed_at`` (Gast-Einreichung 12-h-Bestätigung-Fenster) |
| 0011 | Protocol: Status ``rendering`` (async Render, Worker PDF+Mail, Fallback auf draft) |
| 0012 | Vote: Status ``cancelled`` (Wahl abbrechen via manueller Transition) |
| 0013 | Transition: ``requires_action`` (nur Aufgaben wenn mindestens eine Transition mit flag=true) |
| 0014 | Sitzungsgebundene Delegationen: meeting_delegation + delegation_substitute + Gremium-Deadline/External |
| 0015 | PII-/Anonymisierungs-Feature entfernt (Backlog #3, nie implementiert) |
| 0016 | Per-User-Benachrichtigungs-Schalter (``notification_preference``: Abweichungen vom Default) |
| 0017 | Granularere globale Permissions (#6): admin.config → admin.site/gremien/types; budget.manage → budget.structure/book |
| 0018 | Plattform-Benachrichtigungs-Config (Aufgaben-Erinnerungen: Schwelle/Wiederholung) + task_reminder_log |
| 0019 | Typ-Flow-Reste entfernt (#28-Abschluss): nur noch ein globaler Flow (application_type.active_flow_version_id gelöscht) |
| 0020 | Budget: ``hidden_in_budget`` (Anzeige-Filter; Rollups unverändert) |
| 0021 | Meeting: ``closed_at`` + Permission ``meeting.delete_finalized`` |
| 0022 | Budget: ``view_gremium_id`` (Gremium-Sicht #budget-scope) |
| 0023 | Buchungen: Zusatzfelder (Rechnungs-/Zahldatum, Correspondent, Note, Reference, Payment-Method, Category) |
| 0024 | Buchungen: Zahlungsmethode ``paypal`` erlauben |
| 0025 | Rechnungen: ``invoice``-Tabelle + ``budget_expense.invoice_id`` (1:N, ZUGFeRD-Import) |
| 0026 | Per-Seite-Admin-Permissions (#per-page-admin): admin.deadlines gelöst aus admin.types; admin.roles-Inhaber erhalten zusätzliche Seiten-Perms |
