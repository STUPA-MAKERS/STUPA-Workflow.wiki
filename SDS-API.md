> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# SDS — API-Spezifikation

FastAPI, Basis-Pfad `/api`. JSON. OpenAPI 3.1 auto-generiert (Schemathesis-
Contract-Tests dagegen, [SDS-Testing](SDS-Testing)). WS unter `/api/ws`. Alle Zeiten ISO-8601 UTC.

> **Change Requests 2026-06** (s. [SRS](SRS) §0) eingearbeitet: Budget-
> Baum + Haushaltsjahre (ersetzt `/budget-pots`), HHJ-Verschiebung, Pflicht-
> `question` beim Vote-Open, `/admin/users` (Rollen-/Rechte-Admin), Abstimmungs-IA
> (Gremien→Sitzungen + Umlaufbeschlüsse), CSRF=Angular-Default, `lang`-Enum
> `de|en`. Break-Glass/Bootstrap s. [SDS-Security](SDS-Security) §12.

## 1. Auth & Scopes

Zwei Identitäten:
- **principal** (OIDC/Keycloak): Session-Cookie (HttpOnly, Secure, SameSite=Lax).
  Permissions aus app-seitigen Rollen (RBAC), Scope optional je Gremium.
- **applicant** (Magic-Link): Bearer-artiger Token (`?t=` / `Authorization`),
  Scope = **genau eine** `application_id` + `edit|view`.

Decorator/DI:
- `require_principal(*perms)` — 401 wenn keine Session, 403 wenn Permission fehlt.
- `require_group(application_or_vote)` — Stimmrecht via app-Gruppe.
- `require_applicant(application_id, scope)` — prüft Magic-Link-Token-Scope.

Permission-Keys (Beispiele): `application.read`, `application.manage`,
`flow.configure`, `form.configure`, `vote.manage`, `vote.cast`, `meeting.manage`,
`protocol.write`, `budget.manage`, `budget.view`, `admin.config`, `audit.read`,
`webhook.manage`, `notification.manage`.

**CSRF [CR #83]**: Cookie-authentifizierte schreibende Requests brauchen
Angular-Default-Double-Submit — Cookie `XSRF-TOKEN` (lesbar, nicht HttpOnly) +
Header `X-XSRF-TOKEN`; Backend-Settings `csrf_cookie`/`csrf_header`. Bearer-/
Magic-Link-Requests ohne Cookie sind exempt.

## 2. Fehler-Contract

Einheitliches Problem-Objekt (RFC-9457-nah):
```json
{ "type":"about:blank|app://error/<code>", "title":"…",
  "status":422, "code":"validation_error",
  "detail":"…", "errors":[{"field":"data.title","msg":"required"}],
  "traceId":"…" }
```
Statuscodes: 400 (malformed), 401 (unauth), 403 (forbidden), 404, 409 (conflict
z.B. Doppelstimme/State-Konflikt), 410 (Magic-Link abgelaufen/verbraucht), 413
(Upload zu groß), 422 (Validierung gegen Form/Config), 429 (Rate-Limit), 500.
Keine Stacktraces/Pfade nach außen (pytex-Scrubbing analog).

## 3. REST-Endpunkte (nach Modul)

Legende Auth: `P`=principal+perm, `A`=applicant-scope, `pub`=öffentlich.

### auth
| Method | Path | Auth | Zweck |
|---|---|---|---|
| GET | `/api/auth/login` | pub | Redirect zu Keycloak (PKCE) |
| GET | `/api/auth/callback` | pub | Code→Token, Session anlegen |
| POST | `/api/auth/logout` | P | Session beenden |
| GET | `/api/auth/me` | P | Principal + Rollen/Permissions/Gruppen |
| POST | `/api/auth/magic-link` | pub | Magic-Link anfordern (Mail) — **Altcha + Rate-Limit** |
| POST | `/api/auth/magic-link/verify` | pub | Token→Applicant-Session (Scope app) |

### applications
| Method | Path | Auth | Zweck |
|---|---|---|---|
| GET | `/api/application-types` | pub | aktive Typen (für Antragstellung) |
| GET | `/api/application-types/{id}/form` | pub | **effektive Form-Definition** (+Budget-Extra-Felder wenn Budget gewählt) |
| POST | `/api/applications` | pub+Altcha | Antrag anlegen (Entwurf/Einreichen) → Magic-Link-Mail |
| GET | `/api/applications/{id}` | A/P | Antrag (Felder, Status, ohne interne Kommentare für applicant) |
| PATCH | `/api/applications/{id}` | A(edit)/P | `data` aktualisieren → neue submission_version (nur wenn state.editAllowed) |
| GET | `/api/applications/{id}/timeline` | A/P | Status-Timeline (für Status-Seite) |
| GET | `/api/applications/{id}/versions` | P | Versionshistorie + Diff |
| GET | `/api/applications` | P | Liste (Filter: state,gremium,type,topf,q; Paging) |
| POST | `/api/applications/{id}/comments` | A(public)/P | Kommentar |
| GET | `/api/applications/{id}/comments` | A/P | Kommentare (applicant: nur public) |

### files
| POST | `/api/applications/{id}/attachments` | A(edit)/P | Upload (multipart, ≤10MB) → ClamAV-Scan async, `scanned=false` bis ok |
| GET | `/api/attachments/{id}` | A/P | signierte MinIO-URL (kurzlebig) |

### flow
| GET | `/api/applications/{id}/transitions` | P | verfügbare Übergänge (Guards geprüft) für aktuellen Principal |
| POST | `/api/applications/{id}/transition` | P(application.manage) | Übergang feuern `{transitionId}` → 409 bei Guard-Fail/State-Konflikt |
| Admin-Flow-Config siehe **admin** |

### voting
| POST | `/api/applications/{id}/votes` | P(vote.manage) | Vote anlegen (`config`, `question`, `meetingId` NULL=Umlaufbeschluss) |
| POST | `/api/votes/{id}/open` | P(vote.manage) | öffnen (auch live) — **422 wenn `question` leer** [CR #96] |
| POST | `/api/votes/{id}/close` | P(vote.manage) | schließen → Ergebnis → Flow-Branch |
| POST | `/api/votes/{id}/ballot` | P(vote.cast)+group | Stimme `{choice}` — **403 `not_eligible` bei Delegation-Lockout** (Delegant gesperrt) [CR Delegation]; 409 Doppel/closed, idempotent |
| GET | `/api/votes/{id}` | P | Vote-State + Tally (aggregiert; secret: nur counts) |

### livevote / meetings
| GET | `/api/meetings` | P | Sitzungen (Filter `gremiumId`,`status`); FE gruppiert **Gremium→Sitzung** [CR R5b] |
| GET | `/api/votes?circular=true` | P | **Umlaufbeschlüsse** (`meeting_id` NULL) für IA-Bereich [CR R5b] |
| POST | `/api/meetings` | P(meeting.manage) | Sitzung anlegen |
| PATCH | `/api/meetings/{id}` | P(meeting.manage) | Status/active_application setzen |
| GET | `/api/meetings/{id}` | P | Sitzungs-State + Votes |
| WS | `/api/ws/meetings/{id}` | P+group | Live-Vote-Kanal (s. §4) |
| WS | `/api/ws/meetings/{id}/beamer` | P(meeting.manage) | read-only Beamer-Stream |

### budget [CR #76/#78 — Baum + Haushaltsjahre]
| Method | Path | Auth | Zweck |
|---|---|---|---|
| GET | `/api/budgets` | P(budget.view) | Budget-**Baum** (mit `pathKey`, allocated/bound je HHJ) |
| POST/PATCH | `/api/budgets` , `/api/budgets/{id}` | P(budget.manage) | Knoten anlegen/ändern (Name, Key, parentId) + Extra-Felder |
| DELETE | `/api/budgets/{id}` | P(budget.manage) | nur ohne Kinder/Zuteilungen (409 sonst) |
| GET/POST/PATCH | `/api/budgets/{topId}/fiscal-years` | P(budget.manage) | Haushaltsjahre je Top-Level-Budget (Start/Ende frei) |
| PUT | `/api/budgets/{id}/allocations/{fiscalYearId}` | P(budget.manage) | Top-Down-Zuteilung setzen (`allocated`); 422 wenn Σ Kinder > Parent |
| POST | `/api/applications/{id}/assign` | P(application.manage) | Gremium/Budget zuordnen (auto/manuell); **setzt zugleich HHJ** aus Top-Budget der Kostenstelle [CR Frederik] |
| POST | `/api/applications/{id}/move-fiscal-year` | P(application.manage) | Antrag in anderes HHJ verschieben `{fiscalYearId}` → Audit |
| GET | `/api/budget/stats` | P(budget.view) | Statistik (Filter: budgetId,gremium,fiscalYearId; allocated/bound-Rollup/frei) |

### protocol
| POST | `/api/meetings/{id}/protocol` | P(protocol.write) | Protokoll anlegen/laden |
| PATCH | `/api/protocols/{id}` | P(protocol.write) | Markdown aktualisieren |
| POST | `/api/protocols/{id}/votes` | P(protocol.write) | Abstimmung(en) einbetten |
| POST | `/api/protocols/{id}/finalize` | P(protocol.write) | →PDF (pytex) → MAIL_LIST + Nextcloud |

### pdf
| POST | `/api/applications/{id}/pdf` | P/A | Antrags-PDF erzeugen (Worker) → 202 + job; Ablage MinIO+Nextcloud |
| GET | `/api/jobs/{id}` | P/A | Job-Status (pending/done/failed) + Ergebnis-Link |

### admin (config)
| GET/POST/PATCH | `/api/admin/gremien` | P(admin.config) | |
| GET/POST/PATCH | `/api/admin/application-types` | P | inkl. comparison_offers |
| POST | `/api/admin/application-types/{id}/form-versions` | P | neue Form-Version (Definition validiert) |
| POST | `/api/admin/application-types/{id}/flow-versions` | P | neue Flow-Version (Graph validiert) |
| GET | `/api/admin/users` | P(admin.config) | **Rollen-/Rechte-Admin** [CR #72]: Principals + Rollen/Permissions/Scope/Delegation auflisten |
| POST/PATCH/DELETE | `/api/admin/users/{id}/roles` | P(admin.config) | Rolle (+gremium-Scope, valid_from/until, Delegation) zuweisen/entziehen |
| GET/POST/PATCH | `/api/admin/roles`,`/role-assignments`,`/group-mappings` | P | RBAC + Vertretung/Delegation (R1.5: kein Re-Delegate, Gremium-Scope, Audit) |
| GET/POST/PATCH | `/api/admin/notification-rules`,`/mail-templates` | P(notification.manage) | + Vorschau |
| GET/POST/PATCH | `/api/admin/webhooks` | P(webhook.manage) | |
| GET | `/api/admin/audit` | P(audit.read) | Audit-Log (Filter/Paging) |
| GET | `/api/admin/config-schemas` | P | JSON-Schemas (Form/Flow/Voting/…) für Editoren |
| POST | `/api/admin/break-glass` | pub | **Break-Glass-Bootstrap** [CR Memory]: `{secret}` → begrenzte Admin-Session; deaktiviert wenn `ADMIN_BREAK_GLASS_SECRET` leer/<64; timing-safe, Rate-Limit, Audit ([SDS-Security](SDS-Security) §12). **SPA-Route `/admin` ≠ dieser Endpunkt** |

## 4. WebSocket-Protokoll (Live-Vote)

Verbindung `/api/ws/meetings/{id}` (auth via Session-Cookie beim Handshake;
Gruppe geprüft — echter Handshake-Auth-Test [CR #83/#66]). Nachrichten = JSON
`{type, ...}`. Redis-PubSub-Kanal `meeting:{id}` fan-out über alle App-Instanzen.
> **[CR #87]** Mit Mock-API aus muss das FE den **echten** WS-Pfad
> (`wss://<public>/api/ws/meetings/{id}` via NPM, intern `web`-nginx
> WS-Upgrade → `api`) erreichen — kein „Connection refused". WS-Upgrade-Header
> im `web`-nginx durchreichen ([SDS-Deployment](SDS-Deployment) §2).

**Server→Client**:
```jsonc
{"type":"meeting_state","activeApplicationId":"…","status":"live"}
{"type":"vote_opened","voteId":"…","applicationId":"…","options":["yes","no","abstain"],"closesAt":null,"secret":false}
{"type":"vote_tally","voteId":"…","counts":{"yes":5,"no":2,"abstain":1},
 "cast":8,"eligible":12,"quorumMet":true,"leading":"yes","secret":false}   // keine Namen
// secret + offen: KEIN Zwischenstand — counts leer, leading null, nur Teilnahme (cast/eligible):
{"type":"vote_tally","voteId":"…","counts":{},"cast":8,"eligible":12,"quorumMet":true,"leading":null,"secret":true}
{"type":"vote_closed","voteId":"…","result":"passed","counts":{…}}   // auch secret: volle Aggregate nach Close
{"type":"error","code":"not_eligible"}
```
**Client→Server**:
```jsonc
{"type":"cast","voteId":"…","choice":"yes"}    // serverseitig: group+unique+open
{"type":"subscribe"}                            // initial state anfordern
```
Beamer-Stream `…/beamer` erhält nur `vote_opened|vote_tally|vote_closed|meeting_state`
(read-only). Tally aggregiert; nie voter. **Geheime Abstimmung (`secret=true`):**
solange offen trägt `vote_tally` **keinen** Zwischenstand — `counts` ist leer und
`leading` null, nur die Teilnahme (`cast` von `eligible`) ist sichtbar; erst
`vote_closed` liefert die vollen `counts`. Backend-seitig erzwungen (gilt für Beamer
**und** Voter), spiegelt die REST-Regel `showBars = !secret || isClosed`. `secret`
reist in `vote_opened`/`vote_tally` mit, damit das FE die Balken sofort ausblendet.

Resilienz: Reconnect mit `subscribe` holt aktuellen State; Stimmabgabe idempotent
(unique ballot), Redis-Lock `vote:{id}:cast:{sub}` gegen Races.

## 5. Pydantic-Schemata (skizziert)

```python
# applications
class ApplicationCreate(BaseModel):
    type_id: UUID
    budget_id: UUID | None = None         # Kostenstelle (Leaf) [CR Budget]
    fiscal_year_id: UUID | None = None    # Haushaltsjahr [CR R7.1e]
    data: dict[str, Any]                 # validiert gegen effective_form
    applicant_email: EmailStr
    applicant_name: str | None = None
    lang: Literal["de","en"] = "de"
    altcha: str                          # Altcha-Solution

class ApplicationOut(BaseModel):
    id: UUID; type_id: UUID; state: StateOut; gremium_id: UUID | None
    budget_id: UUID | None; fiscal_year_id: UUID | None; amount: Decimal | None
    data: dict[str, Any]; version: int; created_at: datetime
    # applicant-PII nur an berechtigte principals / den applicant selbst

class TransitionRequest(BaseModel):
    transition_id: UUID
    note: str | None = None

# voting
class VoteConfig(BaseModel):            # = data-model §5.3
    options: list[str]
    majority_rule: Literal["simple","absolute","two_thirds"]
    quorum: Quorum | None = None
    abstain_counts_quorum: bool = True
    secret: bool = False
    allow_change: bool = True
    tie_break: Literal["passed","rejected","tie"] = "rejected"

class VoteCreate(BaseModel):
    config: VoteConfig
    question: str | None = None          # required spätestens beim Open [CR #96]
    meeting_id: UUID | None = None        # None = Umlaufbeschluss [CR R5b]

class VoteOpen(BaseModel):
    question: constr(strip_whitespace=True, min_length=1)  # Pflicht beim Öffnen [CR #96]
    closes_at: datetime | None = None

class BallotIn(BaseModel):
    choice: str                          # muss in vote.options sein

class TallyOut(BaseModel):
    counts: dict[str,int]; eligible: int
    quorum_met: bool; leading: str | None; result: str | None

# files
class AttachmentOut(BaseModel):
    id: UUID; filename: str; mime: str; size: int
    scanned: bool; is_comparison_offer: bool
```

## 6. Events (für Notifications + Webhooks)

`application_created`, `application_updated`, `status_changed`,
`vote_opened`, `vote_closed`, `application_approved`, `application_rejected`,
`comment_added`, `budget_reserved`, `budget_booked`, `protocol_finalized`,
`deadline_approaching`, `deadline_passed`, `application_fiscal_year_moved` [CR
R7.1e]. Payload = stabiles JSON (id-Refs + Kerndaten), webhook-signiert
([SDS-Security](SDS-Security)).

## 7. Rate-Limits (Redis)

- `POST /auth/magic-link`: 5/Std/IP + 3/Std/Mail (+Altcha Pflicht).
- `POST /applications`: 10/Std/IP (+Altcha).
- `POST /attachments`: 30/Std/applicant.
- WS `cast`: 1 effektive Stimme/Vote (unique), Burst-Limit pro Verbindung.
- Default-Limit auf allen schreibenden Endpunkten; Header `Retry-After` bei 429.
