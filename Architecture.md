# Architecture

## Komponenten

Ein Compose-Stack auf einer VM. Der einzige nach außen gebundene Port ist `web`
(`127.0.0.1:8080`), davor sitzt ein **externer** Nginx Proxy Manager, der TLS
terminiert. Alle übrigen Container hängen nur am internen Netz.

```
Internet ──TLS──> Nginx Proxy Manager ──HTTP──> web (nginx)
                                                  ├── /        SPA (Angular, statisch)
                                                  └── /api ───> api (FastAPI)
                                                                 ├── postgres
                                                                 ├── redis
                                                                 ├── minio
                                                                 ├── clamav
                                                                 ├── altcha
                                                                 ├── worker (arq)
                                                                 └── pytex (→ pdf)
                                                                     livevote (WebSocket)
```

- **api** — FastAPI (Python 3.13), uvicorn mit `--proxy-headers`. Alle Routen unter
  `/api`. Registriert Module: auth, OAuth2, forms, applications, application_types,
  flow, voting, livevote, protocol, notifications, budget, files, pdf, audit, admin,
  deadlines, delegations, antiabuse.
- **worker** — arq. Versendet Mails; Webhooks; scannen Anhänge (ClamAV); rendert PDFs
  (pytex); refresht Budget-Rollup-Views (`refresh_budget_stats`, Cron 03:00);
  Statuswechsel und Vote-Close stoßen denselben Job an.
- **postgres** — Quelle der Wahrheit. Konfiguration und Antragsdaten als JSONB.
  Migration T-01 via `migrate`-Container (alembic) vor api/worker-Start.
- **redis** — arq-Broker, Rate-Limit-Zähler, Altcha-Replay-Schutz, Live-Vote-Pub/Sub.
- **minio** — S3-kompatible Anhang-Speicherung. Backend-Anbindung aktiv (T-13).
- **clamav** — Antivirus-Scan für Uploads (ClamAV-Daemon). Backend-Anbindung aktiv (T-13).
- **pytex** — interner Markdown→PDF-Renderer (tectonic, FastAPI). Läuft auf egress-loser
  Netzwerk (`pytex_net`, `internal: true`) — Compile-Time-Exec (#sec-audit) kann nicht
  exfiltrieren. Siehe [Deployment](Deployment).
- **altcha** — ALTCHA Sentinel, verifiziert Proof-of-Work-Captchas. Reale Anbindung aktiv.
- **livevote** — WebSocket für Live-Abstimmungen. Server-Endpoint vorhanden (T-16).

## Zwei tragende Ideen

**Config-as-versioned-JSON.** Formulare, Antragstypen und Flows sind keine fest
verdrahtete Logik, sondern versionierte JSON-Konfiguration in Postgres. Eine
Formularversion wird beim Anlegen eines Antrags gepinnt und ändert sich danach nie —
ein alter Antrag bleibt also gegen genau das Schema validierbar, mit dem er eingereicht
wurde. Auch eingereichte Antworten werden versioniert; Änderungen erzeugen eine neue
Version samt Diff.

**Deklarativer Guard-Evaluator und JsonLogic-Subset, kein `eval`.** Übergänge in der
Flow-Engine und Sichtbarkeits-/Compute-Regeln in Formularen werden als JSON-Bäume aus
Whitelist-Operatoren ausgewertet — nie als ausgeführter Code.

- `app/shared/guards.py` — Flow-Guards: **Bedingungen** (auto + manuell):
  `deadlinePassed`, `applicantRoleIs`, `applicantCommitteeIs`, `budgetIs`,
  `budgetFitsApplication`, `hasField`, `compare` (typisierter Vergleich über ein
  Feld); **Akteur-Gates** (nur manuell): `roleIs`, `isInCommittee`, `actorIsApplicant`.
  **Kombinatoren**: `and`, `or`, `not`. Unbekannte Operatoren werfen beim **Speichern**
  der Config einen `GuardError`, nicht erst zur Laufzeit.
- `app/shared/jsonlogic.py` — JsonLogic für Formular-`visibleIf`/`compute`: Vergleiche
  (`==`, `!=`, `<`, `<=`, `>`, `>=`), `and`/`or`/`not`, Arithmetik (`+`, `-`, `*`, `/`),
  `var` (Dot-Path), `in`. Ebenfalls mit Validierung beim Speichern.

## App-Aufbau

`create_app()` (`app/main.py`) lädt Settings, konfiguriert Logging, hängt vier
Middlewares ein (Security-Header, Trace-Id, CSRF, Default-Write-Rate-Limit; CORS
bewusst aus), registriert die problem+json-Fehlerhandler und mountet alle Modul-Router
unter `/api`. Modelle registrieren sich in `Base.metadata`, woraus Alembic die
Migrationen zieht. Lifespan initialisiert arq-Pool, Object-Storage, Live-Vote-Broker
und Magic-Link-Bootstrap-Admin-Verwaltung.

**Angular-Frontend**: SPA-Komponenten nutzen separate `.html`/`.scss`-Dateien (via
`templateUrl`/`styleUrl`), nicht inline-Templates. Alle unter `frontend/src/app/`.

## Roadmap

- E2E-Tests: Dev-Profile-Services für MailHog + Dev-Keycloak-Mock (profiles: [dev], kein
  Consumer bislang).
