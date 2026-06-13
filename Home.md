# STUPA-Workflow

Webplattform für die Antrags-, Sitzungs- und Budgetarbeit eines studentischen Gremiums
(StuPa/AStA). Antragstellende reichen über ein öffentliches Formular ein;
Gremienmitglieder bearbeiten, führen Sitzungen mit Live-Abstimmung und Protokoll,
verwalten Kostenstellen-Budgets und Rechnungen. Konfiguration und Antragsdaten sind
versioniert, jede relevante Aktion landet in einem fälschungssicheren Audit-Log.

> Repo: `STUPA-MAKERS/STUPA-Workflow` (intern heißen die Pakete weiterhin
> `antragsplattform-*`). Frühere Heimat: `frederikbeimgraben/antragsplattform`.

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
- **[Branching & Releases](Branching-and-Releases)** — Branch-Modell, SemVer-Tags, Hotfixes.
- **[Testing & CI](Testing-CI)** — TDD-Workflow, die CI-Gates, lokal testen.
- **[Deployment](Deployment)** — hinter dem Proxy Manager, Migrationen, Secrets.

## Stand

Das Backend ist funktional über alle Kernmodule. Implementiert und getestet:

- **Auth** — OIDC/Keycloak (Authorization Code + PKCE, Server-Session) + Magic-Link für
  Antragstellende (HMAC-gehashte Single-Use-Token). RBAC über Rollen, Permissions und
  zeitlich begrenzte Zuweisungen.
- **Forms** — versioniertes JSON mit Schema-Validierung (inkl. `visibleIf`/Compute via JsonLogic).
- **Applications** — Antrag anlegen (öffentlich, Captcha + Rate-Limit), bearbeiten mit Versions-Diff,
  Timeline, Kommentare, Anonymisierung.
- **Flow** — deklarative Zustandsmaschine mit Guard-Evaluator (Whitelist-Operatoren, **kein `eval`**)
  und Transition-Actions (notify/webhook/exportPdf/budget/openVote/…).
- **Voting** — Quorum (Anzahl/Prozent), Mehrheiten (einfach/absolut/Zweidrittel), Tie-Break,
  Geheimwahl (Stimme von Identität getrennt), Live-Abstimmung über WebSocket.
- **Meetings & Protocol** — Sitzungen, Agenda, Abstimmungen, Protokoll-Rendering (Markdown→PDF)
  und Finalisierung.
- **Delegations** — Sitzungsgebundene Vertretungen mit optionalem Stimmrecht + Stellvertreter-Pool.
- **Budget** — Kostenstellen-Baum (hierarchisch) mit Haushaltsjahren (FiscalYear), Top-Down-Zuteilung
  (BudgetAllocation), Bindungs-Stages (requested→reserved→approved→paid), Ausgaben-Buchungen
  (mit Rechnungs-Link), ZUGFeRD/Factur-X-Import.
- **Invoices** — eigenständige Rechnungen (optional importiert), können Buchungen referenzieren.
- **Notifications** — Mail-Templates (Jinja2, sandboxed, DE/EN), Event-gesteuert, Versand über
  arq-Worker, granulare Notification Preferences pro Account.
- **Audit** — append-only Hash-Kette (`sha256(prev || canonical)`), DB-Trigger gegen UPDATE/DELETE,
  Ketten-Verifikation.
- **Admin** — Site-Config (JSON-versioniert), Rollen-Verwaltung, Gremium-Verwaltung, Deadlines,
  Notification-Settings, Webhooks.
- **Webhooks** — Event-Dispatch mit SSRF-Schutz, Signing (HMAC).
- **Files** — Anhänge in MinIO mit ClamAV-Integration (optional).

Das Frontend liefert den öffentlichen Apply-Wizard, Status-Timeline und Dashboard; die Detail-Screens
sind implementiert. Alle funktionalen Change Requests für Q2 2026 sind umgesetzt.

Noch nicht gebaut (Roadmap): E2E-Test-Suite (Playwright).
