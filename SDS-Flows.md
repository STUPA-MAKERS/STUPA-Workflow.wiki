> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# SDS — Abläufe & Flow-Engine

Mermaid-Sequenzen der Kernflüsse + Flow-Engine-Design. Referenziert [SDS-API](SDS-API),
[SDS-Data-Model](SDS-Data-Model), [SDS-Security](SDS-Security).

## 1. Antrag stellen

```mermaid
sequenceDiagram
  participant U as Browser (apply-Wizard)
  participant API
  participant DB
  participant W as Worker
  participant M as SMTP
  U->>API: GET /application-types/{id}/form (+pot?)
  API->>U: effektive Form-Definition (Typ + Budget-Extra-Felder)
  U->>U: Wizard ausfüllen (Formly), Altcha lösen
  U->>API: POST /applications {type,data,email,altcha}
  API->>API: Altcha verifizieren, Rate-Limit
  API->>API: validate_answers(effective_form, data)
  API->>DB: application + applicant(PII) + submission_version v1
  API->>DB: state = initial; status_event
  API->>API: issue_magic_link(app, scope=edit)
  API->>W: enqueue Mail (Link)
  W->>M: Magic-Link-Mail
  API->>U: 201 {applicationId} (+ Hinweis Mail)
  Note over API,W: optional flow-action notify(gremium)
```

## 2. Magic-Link-Bearbeitung + Status-Timeline

```mermaid
sequenceDiagram
  participant U as Browser
  participant API
  participant DB
  U->>API: POST /auth/magic-link/verify {t}
  API->>API: sha256(t) == token_hash? expiry? used?
  alt gültig
    API->>U: Applicant-Session (scope=app:edit)
  else abgelaufen/verbraucht
    API->>U: 410 gone
  end
  U->>API: GET /applications/{id}/timeline
  API->>U: Status + Verlauf + public Kommentare
  U->>API: PATCH /applications/{id} {data}
  API->>API: assert_editable(current_state.editAllowed)
  alt editAllowed
    API->>DB: submission_version v+1 (+diff), update data
    API->>U: 200
  else gesperrt
    API->>U: 409 locked
  end
```

## 3. Status-/Flow-Übergang (inkl. ergebnis-abhängiger Verzweigung)

```mermaid
sequenceDiagram
  participant Adm as Browser
  participant API
  participant FE as flow.transition_engine
  participant DB
  participant W as Worker
  Adm->>API: GET /applications/{id}/transitions
  API->>FE: available_transitions(app, principal)
  FE->>API: erlaubte (Guards true)
  API->>Adm: Liste
  Adm->>API: POST /applications/{id}/transition {transitionId}
  API->>FE: fire(app, transition, ctx)
  FE->>FE: eval_guard(guard, ctx)  // roleIs, fieldsComplete, voteResult, deadlinePassed
  alt guard false
    API->>Adm: 409 guard_failed
  else guard true
    FE->>DB: current_state = to_state; status_event; submission pin
    FE->>W: dispatch actions [notify, webhook, exportPdf, budgetBook, openVote, setEditLock, requeue]
    FE->>API: ok
    API->>Adm: 200 {newState}
  end
  Note over FE: ergebnis-abhängig: guard voteResult==passed→approved,<br/>==rejected→rejected, ==tie→review
```

## 4. Voting (asynchron, mit Zeitfenster)

```mermaid
sequenceDiagram
  participant Mgr as Browser
  participant V as Voter
  participant API
  participant DB
  Mgr->>API: POST /applications/{id}/votes {config, question?, meetingId?}
  Mgr->>API: POST /votes/{id}/open {question}
  API->>API: assert question nicht leer (422 sonst) [CR #96]
  API->>DB: status=open, question, opens_at, closes_at
  V->>API: POST /votes/{id}/ballot {choice}
  API->>API: eligible(vote,voter)? (Delegation-Lockout: Delegant gesperrt) → 403 sonst [CR Delegation]
  API->>API: require_group + open? + unique(vote,voter)
  API->>DB: ballot (UNIQUE) — 409 bei Doppel
  Note over API: allowChange → bestehende Stimme updaten bis Schluss
  API->>API: close_vote (manuell ODER Cron bei closes_at)
  API->>API: tally + result(config) [Quorum→Mehrheit]
  API->>DB: status=closed, result
  API->>API: flow.fire(result_branch) // §3
```

## 5. Live-Vote (WebSocket, Sitzung)

```mermaid
sequenceDiagram
  participant Adm as Sitzungsleitung
  participant Beam as Beamer (WS read-only)
  participant V as Voter (WS, mobil)
  participant API as FastAPI WS
  participant R as Redis PubSub
  participant DB
  Adm->>API: PATCH /meetings/{id} {activeApplicationId}
  API->>R: publish meeting_state
  R-->>Beam: meeting_state
  R-->>V: meeting_state
  Adm->>API: POST /votes/{id}/open
  API->>R: publish vote_opened
  R-->>V: vote_opened (UI schaltet frei)
  R-->>Beam: vote_opened
  V->>API: ws {cast, voteId, choice}
  API->>API: eligible? (Delegation-Lockout) group? open? lock vote:{id}:cast:{sub}
  API->>DB: ballot upsert (unique)
  API->>R: publish vote_tally (counts, quorumMet, leading)
  R-->>Beam: vote_tally (große Balken, keine Namen)
  R-->>V: vote_tally (aggregiert)
  Adm->>API: POST /votes/{id}/close
  API->>R: publish vote_closed (result)
  API->>API: flow.fire(result_branch)
```

## 6. PDF-Export (Antrag) via pytex

```mermaid
sequenceDiagram
  participant C as Browser/Flow-Action
  participant API
  participant W as Worker
  participant PX as pytex-Container (/render)
  participant S as MinIO
  participant NC as Nextcloud (WebDAV)
  C->>API: POST /applications/{id}/pdf
  API->>W: enqueue render job → 202 {jobId}
  W->>W: build Markdown (Felder+Werte+Historie+Ergebnis) + Frontmatter{gremium}
  W->>PX: POST /render (md, output=pdf, trust=trusted)
  PX->>W: PDF bytes (Variante protocol-stupa/asta/report aus Frontmatter)
  W->>S: put pdf, storage_key
  W->>NC: WebDAV put (konfig. Ordner) [optional]
  C->>API: GET /jobs/{jobId} → done + link
```

## 7. Protokoll-Generierung + Versand

```mermaid
sequenceDiagram
  participant P as Protokollant
  participant API
  participant DB
  participant W as Worker
  participant PX as pytex
  participant M as SMTP
  participant NC as Nextcloud
  P->>API: POST /meetings/{id}/protocol (Markdown-Editor)
  P->>API: POST /protocols/{id}/votes (Abstimmungen einbetten)
  API->>DB: protocol.markdown (mit Vote/Decision-Snippets)
  P->>API: POST /protocols/{id}/finalize
  API->>W: enqueue
  W->>PX: /render (md→pdf, Frontmatter typ:protokoll, gremium → protocol-stupa)
  PX->>W: Protokoll-PDF
  W->>DB: pdf_storage_key, status=final, sent_at
  W->>M: an MAIL_LIST(gremium)
  W->>NC: WebDAV put
```

## 8. Webhook-Dispatch

```mermaid
sequenceDiagram
  participant SRC as Event-Quelle (flow/voting/…)
  participant W as Worker
  participant DB
  participant EP as Webhook-Ziel
  SRC->>W: emit(event, payload)
  W->>DB: webhook_delivery(pending) je passendem webhook
  W->>W: SSRF-Allowlist-Check (kein interner Host/IP)
  W->>EP: POST payload + X-Signature(HMAC-SHA256) + X-Timestamp
  alt 2xx
    W->>DB: status=ok
  else Fehler/Timeout
    W->>DB: attempts++, next_at=expo-backoff
    W->>W: retry bis max → status=dead (Dead-Letter)
  end
```

## 9. Flow-Engine-Design (Detail)

### 9.1 Modell
- Flow = `flow_version` mit `state[]` + `transition[]` (data-model §1).
- `guard` (jsonb) + `actions` (jsonb-Liste) je Transition, validiert gegen
  Config-Schema (data-model §5.2). **Genau ein** `is_initial`-State.

### 9.2 Guard-Auswertung (`eval_guard`)
- Pure Funktion `eval_guard(guard, ctx) -> bool`. `ctx` = {application, principal,
  fields_complete, latest_vote_result, now, deadlines}.
- Whitelist-Operatoren (kein eval): `roleIs`, `permissionIs`, `fieldsComplete`,
  `voteResult`, `deadlinePassed`, `manual` + `and/or/not`.
- Unbekannter Operator → Validierungsfehler beim Speichern der Flow-Version
  (nicht erst zur Laufzeit).

### 9.3 Transition-Engine (`fire`)
1. Lade aktuelle State, prüfe `transition.from == current`.
2. `eval_guard` → false ⇒ 409 `guard_failed`.
3. **Transaktion**: `current_state = to`; `status_event`; ggf. `setEditLock`.
4. **Actions** (nach Commit) an Worker dispatchen (idempotent, retrybar):
   `notify`, `webhook`, `exportPdf`, `budgetReserve/Book`, `openVote`, `requeue`.
5. `audit.record(transition)`.
- **Konsistenz**: optimistisches Locking über `application.updated_at`/Version;
  konkurrierende Transition → 409.

### 9.4 Zeitgesteuerte Übergänge
- arq-Cron (z.B. minütlich) scannt `deadline(due_at<=now AND action_on_pass)`
  und offene Votes mit `closes_at<=now`.
- Pro Treffer: `flow.fire` mit Guard `deadlinePassed`/`voteResult` bzw.
  `voting.close`. Idempotent (Marker `reminded_at`/`status`).
- Reminder: `due_at - lead` → `notify(deadline_approaching)`.

### 9.5 Editor↔Backend-Mapping
- **Simple-Modus**: Editor bietet **Presets/Vorlagen** (vordefinierte
  State+Transition-Sets, z.B. „Standard-Förderantrag"), Guards/Actions versteckt
  (sinnvolle Defaults). Nutzer zieht/benennt States, wählt Vorlage-Übergänge.
- **Expert-Modus**: jede Kante editierbar — Guard-Builder (Dropdown der Whitelist-
  Operatoren + Werte) + Action-Builder (Typ + Parameter). Kein Freitext-Code.
- Editor speichert **Graph-JSON** (data-model §5.2) inkl. `layout` (Koordinaten).
- Backend **validiert** beim Speichern: ein Initial-State, erreichbare States,
  keine danglenden Refs, bekannte Operatoren/Action-Typen, Ziel-States existieren.
- Neue Speicherung ⇒ **neue `flow_version`** (kein In-place-Edit aktiver Flows);
  Aktivierung schaltet `active`. Laufende Anträge behalten ihre gepinnte Version.

## 10. Budget: Allokation (top-down) + Verbrauch-Rollup (bottom-up) [CR Memory]

```mermaid
flowchart TB
  subgraph alloc["Verfügbar = Top-Down-Allokation (KEIN Roll-up)"]
    P["VS (allocated 100k @HHJ2026)"] -->|"≤"| C1["800 (allocated 40k)"]
    P -->|"≤"| C2["810 (allocated 30k)"]
    C1 -->|"≤"| L["VS-800-04 (allocated 10k)"]
  end
  subgraph used["Gebunden = Verbrauch-Rollup (bottom-up, genehmigte Anträge)"]
    A["Antrag genehmigt 3k @VS-800-04"] --> L2["VS-800-04 bound 3k"]
    L2 --> C1b["800 bound +3k"]
    C1b --> Pb["VS bound +3k"]
  end
```
- **Allokation**: `PUT /budgets/{id}/allocations/{fyId}` setzt `allocated`;
  Service prüft Σ direkter Kinder ≤ Parent je HHJ (422 sonst).
- **Verbrauch**: bei Antrag-Genehmigung (`budgetBook`-Action, §3) wird der Betrag
  der Leaf-Kostenstelle + HHJ zugeordnet; `mv_budget_usage` aggregiert über
  `path_key`-Prefix zu allen Vorfahren. Frei = `allocated − bound` je Knoten/HHJ.
- **HHJ-Setzung**: `application.fiscal_year_id` wird bei `assign` (Budget-
  Zuordnung) aus dem Top-Budget der Kostenstelle gesetzt, **nicht** bei
  Antragstellung [CR Frederik]. Alle Beträge **EUR** (single-currency).
- **HHJ disjunkt** [CR Frederik, bestätigt 2026-06-07]: beim Anlegen/Ändern eines
  Haushaltsjahres prüft der Service Überlappungsfreiheit gegen alle HHJ desselben
  Top-Budgets (`start<=other.end AND other.start<=end` ⇒ 422). Lücken erlaubt,
  kein Datum in zwei HHJ.

## 11. Antrag zwischen Haushaltsjahren verschieben [CR R7.1e]

```mermaid
sequenceDiagram
  participant Mgr as Browser
  participant API
  participant DB
  Mgr->>API: POST /applications/{id}/move-fiscal-year {fiscalYearId}
  API->>API: assert fiscalYear gehört zum Top-Budget von application.budget_id
  API->>DB: application.fiscal_year_id = neu; status_event(kind='fy_move', note)
  API->>API: audit.record(move) + mv_budget_usage refresh
  API->>Mgr: 200
```

## 12. Admin-Bootstrap + Break-Glass [CR #70 / Memory]

```mermaid
sequenceDiagram
  participant U as Browser
  participant API
  participant DB
  Note over API: A) OIDC-Bootstrap — beim ersten Login
  U->>API: OIDC-Login (callback)
  API->>API: sub ∈ BOOTSTRAP_ADMIN_SUBJECTS? ODER (email ∈ EMAILS UND email_verified)?
  alt match
    API->>DB: role_assignment(admin) + audit(bootstrap_grant)
  end
  Note over API: B) Break-Glass — nur wenn ADMIN_BREAK_GLASS_SECRET gesetzt (≥64)
  Note over U: SPA-Route /admin (UI) ruft API-Endpunkt — kein Routen-Konflikt
  U->>API: POST /api/admin/break-glass {secret}
  API->>API: secret leer/<64 ⇒ Mechanismus AUS (404/disabled)
  API->>API: rate-limit; timing-safe compare(secret)
  alt gültig
    API->>DB: begrenzte Bootstrap-Session → Admin setzen + audit
  else
    API->>U: 401 + audit(fail)
  end
```
