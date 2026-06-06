# Antragsplattform

Webplattform für Anträge eines studentischen Gremiums. Antragstellende reichen über ein
öffentliches Formular ein; Gremienmitglieder bearbeiten, stimmen ab und führen Budgets.
Konfiguration und Antragsdaten sind versioniert, jede relevante Aktion landet in einem
fälschungssicheren Audit-Log.

Betrieb: eine VM, `docker compose`, plain HTTP intern hinter einem externen Nginx Proxy
Manager (TLS-Edge). Kein Cert-Handling und kein Keycloak im Stack selbst.

## Einstieg

- **[Architecture](Architecture)** — Komponenten, Datenfluss, die zwei tragenden Ideen
  (Config-as-versioned-JSON, deklarativer Guard-Evaluator).
- **[Local Setup](Local-Setup)** — vom Klon zum laufenden Stack.
- **[Configuration](Configuration)** — alle `.env`-Werte und Feature-Schalter.
- **[Modules](Modules)** — was jedes Backend-Modul kann.
- **[API Contract](API-Contract)** — problem+json, camelCase, OpenAPI.
- **[Security](Security)** — Auth, Sessions, RBAC, öffentliche Endpunkt-Härtung, Audit.
- **[Testing & CI](Testing-CI)** — TDD-Workflow, die CI-Gates, lokal testen.
- **[Deployment](Deployment)** — hinter dem Proxy Manager, Migrationen, Secrets.

## Stand

Das Backend ist funktional über alle Kernmodule (Auth, Forms, Applications, Flow,
Voting, Notifications, Audit, Budget). Das Frontend liefert den öffentlichen
Apply-Wizard, die Status-Timeline und ein Dashboard; die internen Feature-Screens sind
noch Platzhalter. Was geplant, aber nicht gebaut ist, steht auf jeder Seite explizit
unter **Roadmap** — nicht zwischen den Zeilen.
