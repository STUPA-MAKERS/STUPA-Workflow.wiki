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
                                                                 ├── redis  <── worker (arq)
                                                                 ├── minio
                                                                 └── pytex / altcha
```

- **api** — FastAPI (Python 3.13), uvicorn mit `--proxy-headers`. Alle Routen unter
  `/api`.
- **worker** — arq. Versendet Mails und refresht nächtlich die Budget-Rollup-Views
  (`refresh_budget_stats`, Cron 03:00); Statuswechsel und Vote-Close stoßen denselben
  Job an.
- **postgres** — Quelle der Wahrheit. Config und Antragsdaten als JSONB.
- **redis** — arq-Broker, Rate-Limit-Zähler, Altcha-Replay-Schutz.
- **minio / clamav** — S3-Anhänge und Virenscan (Container vorhanden; Code-Anbindung
  Roadmap).
- **pytex** — interner Markdown→PDF-Renderer (tectonic). Siehe [Deployment](Deployment).
- **altcha** — ALTCHA Sentinel, verifiziert Proof-of-Work-Captchas.

## Zwei tragende Ideen

**Config-as-versioned-JSON.** Formulare, Antragstypen und Flows sind keine fest
verdrahtete Logik, sondern versionierte JSON-Konfiguration in Postgres. Eine
Formularversion wird beim Anlegen eines Antrags gepinnt und ändert sich danach nie —
ein alter Antrag bleibt also gegen genau das Schema validierbar, mit dem er eingereicht
wurde. Auch eingereichte Antworten werden versioniert; Änderungen erzeugen eine neue
Version samt Diff.

**Deklarativer Guard-Evaluator, kein `eval`.** Übergänge in der Flow-Engine und
Sichtbarkeits-/Compute-Regeln in Formularen werden als JSON-Bäume aus
Whitelist-Operatoren ausgewertet — nie als ausgeführter Code.

- `app/shared/guards.py` — Flow-Guards: Blätter `roleIs`, `permissionIs`,
  `fieldsComplete`, `voteResult`, `deadlinePassed`, `manual`; Kombinatoren `and`, `or`,
  `not`. Unbekannte Operatoren werfen beim **Speichern** der Config einen `GuardError`,
  nicht erst zur Laufzeit.
- `app/shared/jsonlogic.py` — JsonLogic für Formular-`visibleIf`/`compute`: Vergleiche,
  `and/or/not`, Arithmetik, `var` (Dot-Path), `in`. Ebenfalls mit Validierung beim
  Speichern.

## App-Aufbau

`create_app()` (`app/main.py`) lädt Settings, konfiguriert Logging, hängt zwei
Middlewares ein (Trace-Id + Security-Header; CORS bewusst aus), registriert die
problem+json-Fehlerhandler und mountet alle Modul-Router unter `/api`. Modelle
registrieren sich in `Base.metadata`, woraus Alembic die Migrationen zieht.

## Roadmap

- Sitzungs-/Protokoll-Modul (Frontend-Route `meetings` ist Platzhalter).
- Live-Vote über WebSocket — Frontend-Service vorhanden, Server-Endpoint fehlt.
- Reale MinIO- und ClamAV-Anbindung im Backend-Code.
