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
Validierung, `visibleIf`, Compute, PII-Markierung). `validation.py` prüft sowohl die
Definition beim Speichern (Dubletten, Regex-/JsonLogic-Gültigkeit) als auch eingereichte
Antworten zur Laufzeit (Pflicht, Sichtbarkeit, Typ, Range/Länge, Optionen). Beide
sammeln alle Fehler, statt beim ersten abzubrechen.

- `GET /application-types/{type_id}/form` — effektives Formular (öffentlich)
- `POST /admin/application-types/{type_id}/form-versions` — Version anlegen/aktivieren

## Application Types

Antragstypen: Name (i18n), Gremiumsbindung, Budget-Flag, Zeiger auf die aktive
Formular-/Flow-Version. Ohne aktive Formularversion ist ein Typ nicht einreichbar.

- `GET /application-types` — Liste (öffentlich sieht nur aktive Typen)

## Applications

Antrags-Lifecycle. Anlegen ist öffentlich und gehärtet (Altcha + Rate-Limit +
Payload-Cap); PII (Name/Mail) wird in eine separate `applicant`-Tabelle gelegt.
Änderungen erzeugen Versionen mit Diff (`diff.py`: added/removed/changed).
Anonymisierung (DSGVO Art. 17) leert PII und scrubbt rückwirkend alle Versionen samt
Diffs.

- `POST /applications` — anlegen (öffentlich), 201 + Magic-Link enqueued
- `GET /applications` — gefilterte, paginierte Liste (`application.read`)
- `GET /applications/{id}` — lesen (Antragsteller nur eigener; PII nur für Principals)
- `PATCH /applications/{id}` — Daten ändern (neue Version + Diff; 409 wenn State sperrt)
- `GET /applications/{id}/timeline` — Statusereignisse
- `GET /applications/{id}/versions` — alle Versionen + Diffs (nur Principal)
- `POST /applications/{id}/comments`, `GET /applications/{id}/comments` — interne
  Kommentare nur für Principals sichtbar

## Flow

Deklarative Zustandsmaschine: `State` (Kategorie open/running/closed) + `Transition`
(from→to). Ob ein Übergang erlaubt ist, entscheidet der Guard-Evaluator
(`app/shared/guards.py`, Whitelist, kein `eval`). Nach dem Commit eines Übergangs
feuern Actions über einen `ActionDispatcher`: `notify`, `webhook`, `exportPdf`,
`budgetReserve`, `budgetBook`, `openVote`, `requeue` (idempotent über stabilen
`idempotency_key`). Default ist ein No-op-Dispatcher; `notify` ist über die
Notifications real verdrahtet, weitere Handler sind Roadmap.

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
- `GET /votes/{vote_id}` — Status + Tally (geheim: nur Zahlen, nie Identität)

## Notifications

Mail-Templates in Jinja2 (`SandboxedEnvironment`, StrictUndefined, autoescape, DE/EN).
Regeln binden Event → Template → Empfänger. Versand läuft über den arq-Worker
(`ArqMailQueue`, idempotent via `job_id = mail:sha256(event|app|template|rcpt)`); fehlt
Redis, wird geloggt statt zu crashen. Provider: aiosmtplib (STARTTLS/SSL) bzw. ein
Capturing-Sender für Tests.

- `GET/POST /admin/notification-rules`, `PATCH /admin/notification-rules/{id}`
- `GET/POST /admin/mail-templates`, `PATCH /admin/mail-templates/{id}`
- `POST /admin/mail-templates/{id}/preview` — Vorschau rendern

(alle `notification.manage`)

## Audit

Append-only Hash-Kette: jeder Eintrag hasht `sha256(prev_hash || canonical)` über einen
kanonischen JSON-Payload (sortierte Keys, kompakt). Concurrent Appends sind über
`pg_advisory_xact_lock` serialisiert, sodass die Kette zusammenhängend bleibt.
Append-only ist zusätzlich per DB-Trigger erzwungen (UPDATE/DELETE/TRUNCATE → Exception,
siehe Migration 0006). Kein PII im Log, nur ID-Referenzen und Hashes.

- `GET /admin/audit` — gefiltert/paginiert (`audit.read`)
- `GET /admin/audit/verify` — Kette prüfen → `{valid, checked, brokenAt, reason}`

## Budget

Töpfe mit Stages `requested → reserved → approved → paid` (nur vorwärts). `rules.py`
ist reine Domänenlogik: Überbuchung wird verhindert (`FOR UPDATE` serialisiert
Reservierungen), Topf-Gremium muss zum Antragstyp passen (fail-closed). Rollup-Statistik
kommt aus zwei Materialized Views (`mv_budget_usage`, `mv_status_distribution`), die der
Worker nächtlich und bei Stage-Wechseln refresht.

- `POST /budget-pots`, `GET /budget-pots`, `GET /budget-pots/{id}`,
  `PATCH /budget-pots/{id}` (`budget.manage`)
- `POST /applications/{id}/assign` — Topf zuweisen (`application.manage`)
- `GET /budget/stats` — Rollup (`budget.view`)

## Anti-Abuse

Härtung der öffentlichen Endpunkte. Altcha-Verifikation (echtes HMAC + PoW, kein Stub),
Redis-Rate-Limit pro IP/Mail, Body-Cap (413). Details in [Security](Security).

- `GET /altcha/challenge` — signierte PoW-Challenge (404 wenn nicht konfiguriert)

## Admin

Hält die Config-Modelle (`Gremium`, `MailList`, `ApplicationType`). Eigene
Admin-CRUD-Routen sind Roadmap; Konfiguration läuft derzeit über die fachspezifischen
`/admin/*`-Endpunkte der Module oben.

## Migrationen

| Revision | Inhalt |
|---|---|
| 0001 | Extensions `pgcrypto` (UUID) + `citext` (Mail) |
| 0002 | Kerntabellen via `Base.metadata.create_all()` |
| 0003 | Default-Rollen + Permissions (admin/member/manager/protocol/finance) |
| 0004 | Budget-Materialized-Views + `budget.view`-Permission |
| 0005 | Default-Mail-Templates (`magic_link`, `status_update`) |
| 0006 | Audit append-only Trigger + bedingter `audit_writer`-Grant |
| 0007 | Voting-Tabellen (idempotent, `checkfirst`) |
