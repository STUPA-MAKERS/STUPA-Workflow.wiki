> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# SDS — Teststrategie (Komponentenebene, TDD)

Konkretisiert [Architecture](Architecture) §12. **TDD verbindlich** (Red-Green-Refactor),
CI-Gate blockiert PRs. Frameworks: pytest(+asyncio/cov), httpx(ASGITransport),
Schemathesis, testcontainers (PG/Redis/MinIO), respx, freezegun, httpx-ws; FE
Jest + Angular Testing Library; E2E Playwright. Lint ruff/eslint, Typen
basedpyright/tsc.

## 1. Coverage-Gates (CI bricht bei Unterschreitung)

- Backend gesamt ≥ **85 %** (Lines+Branches).
- Frontend gesamt ≥ **80 %**.
- **100 % Branch angestrebt** für: `auth` (Magic-Link/RBAC), `voting` (Auszählung),
  `flow` (Guards/Engine), `budget` (Reservierung), `webhooks` (SSRF/HMAC),
  `audit` (Hash-Kette). Diese Module zusätzlich als eigenes Gate.

## 2. Pro-Modul Test-Spezifikation

| Modul | Unit (pure) | Integration (DB/Redis) | Contract |
|---|---|---|---|
| **auth** | Token-Hash/Expiry/Scope, RBAC-Resolver, Constante-Zeit-Vergleich | OIDC-Callback (Keycloak-Test-Realm/Mock), Magic-Link issue/verify gg. DB, Session-Cookie-Flags | `/auth/*` OpenAPI |
| **forms** | `validate_definition` (gültig/ungültig), `validate_answers` (jeder Feldtyp, required, visibleIf, compute), `effective_form` merge | Form-Version-CRUD, Pin-Verhalten | `/application-types/{}/form` |
| **applications** | Diff-Berechnung, Edit-Lock-Logik | CRUD, submission_version, Timeline, PII-Trennung (applicant) | `/applications*` |
| **flow** | `eval_guard` (alle Operatoren, and/or/not, unbekannt→Fehler), `result_branch`-Wahl | `fire` Transaktion + Action-Dispatch (respx), optimistic-lock-Konflikt 409, Cron-Übergang (freezegun) | `/transitions`,`/transition` |
| **voting** | `tally`, `result(config)` × Mehrheitsregeln × Quorum × Enthaltung × tieBreak | `cast` unique/409, allowChange-Update, close→result, secret-Pfad, **open ohne `question`→422** [CR #96], **Delegation-Lockout** (Delegant 403 `not_eligible`, Vertreter ok) | `/votes*` |
| **livevote** | Tally-Aggregation, Idempotenz | WS open/cast/close (httpx-ws), Redis-PubSub fan-out, Lock-Race (parallele casts → 1 Stimme) | WS-Nachrichten-Schema |
| **budget** | Zuordnungs-Regel, **Allokations-Invariante** (Σ Kinder ≤ Parent/HHJ), **Verbrauch-Rollup** über path_key, path_key-Komposition, HHJ-Move-Konsistenz, **HHJ-Überlappung→422** (disjunkt) [CR Budget] | Budget-Extra-Felder in effective_form, Rollup-MV-Refresh, `/budgets` Baum-CRUD, fiscal-years, allocations | `/budget*`,`/budgets*` |
| **notifications** | Template-Render i18n, Empfänger-Resolver | Enqueue + Versand (MailHog/aiosmtpd) | `/mail-templates`,`/notification-rules` |
| **webhooks** | HMAC-Signatur, SSRF-Allowlist (private IPs blocken), Backoff | Dispatch+Retry+Dead-Letter (respx), delivery-State | `/webhooks` |
| **pdf** | Markdown-Gen (Antrag/Protokoll) + Frontmatter-Variante | pytex `/render` (respx-Mock **und** Contract gg. echten pytex-Container), MinIO put, Nextcloud-WebDAV (mock) | `/applications/{}/pdf`,`/jobs` |
| **protocol** | Snippet-Einbettung, Build-Markdown | finalize→pdf→MAIL_LIST+Nextcloud | `/protocols*` |
| **audit** | Hash-Kette berechnen + `verify_chain`, Manipulation erkannt | Append-only (U/D verweigert), Query | `/admin/audit` |
| **files** | MIME-Sniff, Größen-Check | Upload→ClamAV(scan-stub/real)→Quarantäne→Freigabe, signierte URL | `/attachments` |
| **admin** | — | Config-CRUD validiert (Form/Flow/Voting Schemas), Versionierung | `/admin/*` |

**FE-Komponententests** (Jest+ATL): Wizard-Stepper (Validierung/Conditionals),
Formly-Custom-Types, Flow-Editor (Graph→JSON-Mapping, Simple/Expert), Live-Vote-
View (WS-Updates), Beamer-Ansicht (Balken/Quorum, keine Namen), i18n-Switch,
Dark/Light, RBAC-Gating (Sichtbarkeit). HTTP via HttpTestingController/MSW.

## 3. E2E-Szenarien (Playwright, gegen ephemeren Compose-Stack)

1. **Antrag stellen → Magic-Link → bearbeiten**: Wizard ausfüllen (Altcha-Stub),
   absenden, Mail abfangen (MailHog), Link öffnen, Status-Timeline sehen,
   editieren, in gesperrtem Status read-only.
2. **Flow-Durchlauf**: Admin schaltet Status, ergebnis-abhängige Verzweigung.
3. **Voting (async)**: Vote anlegen/öffnen, abstimmen, schließen → Branch.
4. **Live-Vote**: Sitzung, Vote live öffnen, mobil abstimmen (2 Browser-Contexts),
   Beamer zeigt Live-Balken + Quorum, schließen → Ergebnis.
5. **Protokoll → PDF → Versand**: Protokoll mit eingebetteter Abstimmung,
   finalize, PDF erzeugt (pytex), Mail an Verteiler (MailHog), Nextcloud-Put (mock).
6. **Admin-Config**: Form-Builder neues Feld, Flow-Editor neue Transition,
   Antrag nutzt neue Version.
7. **RBAC**: Rolle ohne Permission sieht/kann Aktion nicht.

## 4. CI-Stages (Gate-Reihenfolge)

`1 Lint/Format` → `2 Typecheck` → `3 BE-Unit` → `4 BE-Integration (testcontainers)`
→ `5 Contract (Schemathesis vs OpenAPI)` → `6 FE-Unit/Komponente` →
`7 E2E (Playwright vs Compose, inkl. pytex + Keycloak-Test-Realm)` →
`8 Coverage-Gate` → `9 Image-Build + Smoke`. Schnelle Stages zuerst. PR rot ⇒
blockiert (Branch-Protection). Plattform: GitHub Actions (Annahme Q23).

## 5. Test-Daten / Fixtures

- **polyfactory** für Pydantic/SQLAlchemy-Objekte; Builder pro Domäne.
- Seed-Helper: Gremium + AntragsTyp + Form-Version + Flow-Version + Rollen.
- **freezegun** für Fristen/Token-Ablauf/Vote-Fenster.
- Keine Mocks für DB/Redis/MinIO (testcontainers); Mocks nur für externe HTTP
  (pytex via respx in Unit, real in E2E; SMTP via MailHog; Nextcloud via mock).

## 6. Definition of Done (je Task/Modul)

Tests test-first geschrieben · alle grün · Coverage-Gate gehalten (modul-spezifisch
für kritische Module) · ruff + basedpyright (BE) / eslint + tsc (FE) grün ·
Contract-Tests grün · betroffene E2E grün · keine `skip`/`xfail` ohne begründeten,
verlinkten Grund.
