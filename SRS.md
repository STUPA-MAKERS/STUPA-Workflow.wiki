> **Spezifikation** · Stand 2026-06-07 (inkl. Change Requests 2026-06). Quelle: Planungs-Repo.
> Nav: [SRS](SRS) · [SDS-Overview](SDS-Overview) · [SDS-Data-Model](SDS-Data-Model) · [SDS-API](SDS-API) · [SDS-Flows](SDS-Flows) · [SDS-Security](SDS-Security) · [SDS-Deployment](SDS-Deployment) · [SDS-Testing](SDS-Testing) · [Architecture](Architecture)

# Requirements — Antragsplattform (Verfasste Studierendenschaft)

Stand: 2026-06-07. Status: Planungsentwurf + Change-Requests 2026-06 (s. §0).

Generische, konfigurierbare Plattform für Anträge (Förder-/Projektanträge u. a.)
einer Verfassten Studierendenschaft (VS) — Antragstellung, konfigurierbare
Status-Flows, Abstimmungen (inkl. Live-Vote in Sitzungen), Budget-Verwaltung,
PDF-Doku via pytex, Sitzungsprotokolle.

Legende: **[MUSS]** Pflicht · **[SOLL]** wichtig · **[KANN]** optional/später ·
**[A]** Annahme (zu bestätigen) · **[F]** offene Frage (→ `open-questions.md`).
**[CR]** Change-Request 2026-06 (→ §0, GitHub-Issue-Nr).

---

## 0. Change Requests 2026-06

Aus Frederiks lokalen Admin-UI-Tests (Mock-API aus) + Memory-Auftragssammlung,
GitHub-Issues #65–#96. Diese Requirements sind hier eingearbeitet; Verweise je
Anforderung in eckigen Klammern `[CR #nn]`.

- **CR-Budget (#76, #78):** flaches „Topf"-Modell → **hierarchische Budgets/
  Kostenstellen mit Pfad-Key + Haushaltsjahren**; Begriff **„Topf" → „Budget"**
  durchgängig. → §7.
- **CR-Vote-Frage (#96, #27):** Pflicht-**Abstimmungsfrage** (Freitext) beim
  Öffnen jeder Abstimmung (Umlauf + Sitzung). → R5.6.
- **CR-Abstimmungs-IA (Memory):** Abstimmungen strukturiert nach **Gremien →
  Sitzungen** + Bereich **Umlaufbeschlüsse** statt flacher Live-Liste. → §5b.
- **CR-Delegation (#)→R1.5:** Delegation präzisiert (zeitbegrenzt, kein
  Re-Delegate, Lockout statt Doppelstimme, Gremium-Scope, Usage-Audit).
- **CR-Bootstrap/Break-Glass (#70):** OIDC-Rollen-Bootstrap per
  `BOOTSTRAP_ADMIN_SUBJECTS/EMAILS` + **Break-Glass-Admin-Login** via `.env`-
  Secret über API `POST /api/admin/break-glass` (SPA-Route `/admin` bleibt UI).
  → R2.7/R2.8.
- **CR-Rollen-/Rechte-Admin (#70–#73):** `/admin/users`, Rollen-Tags
  kapitalisiert. → §17.
- **CR-Mock-aus (#67, #87):** `USE_MOCK_API` Default **false**; echter WS-Pfad.
  → §16/R16.x + Deployment.
- **CR-Admin-UX (#74, #75, #77–#94):** mehr konfigurierbar, Dropdowns,
  Datepicker, Hilfetexte, Footer-aus-Config, Sprache/Theme-Toggle, STUPA-
  Schreibweise, Branding-Vorschau, **Dashboard** (Antrag-stellen-CTA + distinkte
  Kacheln). → §17 + N1a.
- **CR-rbac-tz/lang/CSRF (#83, #84):** RBAC-Zeitstempel `timestamptz`, WS-Auth-
  Handshake, `lang`-Param Enum `de|en`, CSRF = Angular-Default
  (`XSRF-TOKEN`/`X-XSRF-TOKEN`). → §2/§15 + SDS.

**Frederik-Entscheidungen 2026-06-07 (Rückfragen geklärt):**
1. Break-Glass = API `POST /api/admin/break-glass`; SPA-Route `/admin` bleibt UI
   (kein Routen-Konflikt). → R2.8.
2. Delegation = **Lockout**: Delegant kann selbst nicht abstimmen, solange
   Delegation aktiv; nur Vertreter stimmt. → R1.5/R5.3.
3. HHJ wird **bei Budget-Zuordnung** gesetzt (nicht bei Antragstellung). → R7.1e/R7.2.
4. HHJ pro Top-Budget **disjunkt** (keine Überlappung, Lücken erlaubt) —
   bestätigt 2026-06-07. → R7.1f/R7.1g.
5. **Nur EUR** (single-currency); gemischte Währungen out-of-scope. → §7.

---

## 1. Rollen & Akteure

- **R1.1 [MUSS]** Rollen: *Antragsteller* (anonym/extern, ohne Account),
  *Mitglied* (OIDC, kann je nach Gruppe abstimmen), *Protokollant*,
  *Gremien-/Budget-Verwalter*, *Admin*.
- **R1.1b [MUSS]** Konkrete Rollen (bestätigt 2026-06-05): *Antragsteller* (ohne
  Account), *Gremiumsmitglied/Voter*, *Protokollant*, *Gremien-/Budget-Verwalter*,
  *Finanzen* (Auszahlung/Statistik), *Admin* (Config/Flows/Rollen).
- **R1.2 [MUSS]** Rollen-/Rechtemodell ist konfigurierbar: Rollen + feingranulare
  Permissions. **Zuordnung Nutzer→Rolle/Gremium primär manuell in der App-Admin-
  UI** (bestätigt: Mitgliederdaten werden in der App gepflegt). OIDC-Gruppen-
  Mapping zusätzlich optional. Keycloak liefert Authentifizierung/Identität.
- **R1.3 [MUSS]** Abstimmungsberechtigung leitet sich aus der **app-verwalteten
  Gremium-Mitgliedschaft** ab (je Abstimmung/Gremium konfigurierbar); optional
  aus einer OIDC-Gruppe ableitbar. Prüfung immer serverseitig.
- **R1.4 [A]** Antragsteller brauchen *keinen* Account; Identifikation per
  E-Mail + Magic-Link. Mitglieder/Admins immer per OIDC (Keycloak).
- **R1.5 [MUSS]** Vertretungsregeln (bestätigt; präzisiert [CR Delegation]): ein
  Mitglied kann für ein anderes **zeitlich begrenzt** (`valid_from`/`valid_until`)
  Rechte delegieren. Regeln:
  - **Gremium-Scope**: Delegation gilt nur im angegebenen Gremium (kein globales
    Allmacht-Delegate).
  - **Kein Re-Delegate**: ein delegiertes Recht kann nicht weiterdelegiert werden.
  - **Lockout statt Doppelstimme**: wer sein Stimmrecht delegiert hat, **kann
    selbst nicht mehr abstimmen** — die Stimme geht an den Vertreter, das Original
    ist gesperrt, solange die Delegation aktiv ist (`valid_from`..`valid_until`).
    Serverseitige **Eligibility-Prüfung** (nicht nur DB-UNIQUE), vgl. R5.3.
  - **Usage-Audit**: jede Nutzung eines delegierten Rechts (insb. Stimmabgabe)
    erzeugt Audit-Eintrag (wer-für-wen-wann).
  **Stimmrecht-Delegation** satzungsrechtlich: **[F]** (open-questions Q5);
  Feature eingeplant + per Config ein-/ausschaltbar.

## 2. Authentifizierung & Autorisierung

- **R2.1 [MUSS]** Antragsteller-Login via **E-Mail-Magic-Link** (kein Passwort).
  Link ist single-use, kurzlebig, an Antrag/Aktion gebunden.
- **R2.2 [MUSS]** Admin-/Mitglieder-Login via **OIDC** gegen die **bestehende
  Keycloak-Instanz** (bestätigt 2026-06-05) mit eigener Realm-Client-Registrierung
  + **neu angelegten Gruppen** für diese App; Authorization Code + PKCE. Keycloak
  wird **nicht** von diesem Stack deployt (externe Instanz; optional lokaler
  Dev-Keycloak für Tests).
- **R2.3 [MUSS]** Magic-Link in der Bestätigungsmail erlaubt nachträgliches
  Bearbeiten des Antrags (siehe R6).
- **R2.4 [MUSS]** Autorisierung serverseitig pro Aktion (nie nur UI-seitig);
  jede API-Route prüft Rolle/Permission/Gruppen-Claim.
- **R2.5 [SOLL]** Magic-Link-Tokens: gehasht gespeichert, Ablauf konfigurierbar
  (Default 7 Tage Bearbeitung, 15 min für sensible Aktionen), Rate-Limit.
- **R2.6 [MUSS]** Session-Token (OIDC) als HttpOnly-Cookie oder kurzlebiges
  Access-Token + Refresh; **CSRF-Schutz** = Angular-Default (Double-Submit:
  Cookie `XSRF-TOKEN`, Header `X-XSRF-TOKEN`), nur für Cookie-Auth-Writes;
  Bearer/kein-Cookie exempt [CR #83].
- **R2.7 [MUSS]** **Rollen-Bootstrap initialer Admins** [CR #70]: ohne Mock muss
  ein erster Admin per OIDC entstehen können. `.env`-Listen
  `BOOTSTRAP_ADMIN_SUBJECTS` (OIDC-`sub`) und `BOOTSTRAP_ADMIN_EMAILS`; beim Login
  eines passenden Principals wird Admin-Rolle gesetzt. **E-Mail-Match nur bei
  `email_verified=true`** (sub-Match immer). Audit-Eintrag bei Bootstrap-Grant.
  Muss VOR „Mock aus" greifen, sonst sperrt echte OIDC-Auth den Admin aus.
- **R2.8 [MUSS]** **Break-Glass-Admin-Login** [CR Memory]: zusätzlicher
  Bootstrap-Weg neben OIDC über **API-Endpunkt `POST /api/admin/break-glass`** mit
  einem Secret aus `.env` (`ADMIN_BREAK_GLASS_SECRET`), um initiale Admins zu
  setzen. **Klar getrennt von der SPA-Route `/admin`** (= UI, bleibt Angular-
  Route; kein Routen-Konflikt). Einstieg in der UI ruft den API-Endpunkt.
  **Sicherheitsauflagen zwingend** (siehe §15): Secret **≥ 64 Zeichen** (App
  verweigert Aktivierung, wenn kürzer); **leeres/fehlendes Secret ⇒ Mechanismus
  AUS** (kein Default-Backdoor); **timing-safe**-Vergleich; **Rate-Limit**;
  **Audit-Log** jeder Nutzung; idealerweise nur **begrenzte Bootstrap-Session**
  zum Admin-Setzen, kein Dauerzugang.

## 3. Antrags-Konfiguration (Form-Builder)

- **R3.1 [MUSS]** Antragstypen voll konfigurierbar über Admin-UI: Felder, Typen,
  Reihenfolge, Pflicht/Optional, Validierung, Hilfetexte, Sichtbarkeitsregeln.
- **R3.2 [MUSS]** Feldtypen mind.: Text, Textarea, Zahl, Währung, Datum,
  Auswahl (Single/Multi), Checkbox, Datei-Upload, Tabelle/Wiederholgruppe,
  Markdown, berechnetes/abgeleitetes Feld.
- **R3.3 [MUSS]** Bedingte Felder (show/require if …) ohne Code, per UI-Regeln.
- **R3.4 [SOLL]** Form-Definition versioniert; laufende Anträge behalten die
  Form-Version, mit der sie erstellt wurden.
- **R3.5 [MUSS]** Antragstyp kann *mit oder ohne* Budget/Wert/Summe sein
  (Geldbetrag ist optional, kein Pflicht-Konzept).
- **R3.6 [MUSS]** Pflicht zu **Vergleichsangeboten** **pro Antragstyp
  konfigurierbar** (bestätigt): Anzahl, Schwellenbetrag, Datei-/Feldanforderung
  je Typ frei einstellbar.

## 4. Status & Flow-Engine

- **R4.1 [MUSS]** Status (States) voll konfigurierbar über Admin-UI: Name,
  Farbe, Kategorie (offen/laufend/abgeschlossen), Sichtbarkeit.
- **R4.2 [MUSS]** Status-Flows **grafisch** im Web-UI konfigurierbar
  (Flow-Editor): Knoten = Status, Kanten = Übergänge.
- **R4.3 [MUSS]** Übergänge mit Bedingungen/Guards: Rolle, Pflichtfelder
  vollständig, Abstimmungsergebnis, Frist erreicht, manuell.
- **R4.4 [MUSS]** **Ergebnisabhängige Verzweigungen**: Abstimmungsausgang
  (angenommen/abgelehnt/Patt) steuert nächsten Status.
- **R4.5 [MUSS]** Übergänge können **Aktionen** auslösen: Benachrichtigung,
  Webhook, PDF-Export, Bearbeitung sperren/freigeben, Budget reservieren/buchen.
- **R4.6 [SOLL]** Pro Status konfigurierbar: ist Bearbeitung durch Antragsteller
  erlaubt? (R6.2).
- **R4.7 [SOLL]** Automatische, zeitgesteuerte Übergänge (z. B. „nach Frist X →
  Status Y") via Worker/Scheduler.
- **R4.8 [A]** Flow-Definition versioniert; ein laufender Antrag folgt der
  Flow-Version, der er zugewiesen wurde, bis Migration.

## 5. Abstimmungen / Voting

- **R5.1 [MUSS]** Abstimmung an einen Antrag (oder Flow-Übergang) gebunden,
  konfigurierbar: stimmberechtigte Gruppe (app-verwaltet/OIDC, R1.3), Zeitfenster,
  Optionen (Ja/Nein/Enthaltung oder n-Optionen), geheim/offen. **Mehrheitsregeln
  (alle bestätigt 2026-06-05, je Abstimmung wählbar): einfache Mehrheit, absolute
  Mehrheit, Zweidrittelmehrheit, plus konfigurierbares Quorum/Beschlussfähigkeit.**
- **R5.2 [MUSS]** Ergebnis triggert Flow-Verzweigung (R4.4).
- **R5.3 [MUSS]** Eine Stimme pro Berechtigtem; Änderung bis Schluss
  konfigurierbar; Doppelabstimmung verhindert. **Delegation-Lockout** [CR
  Delegation]: hat eine Person ihr Stimmrecht (für das Gremium/Zeitfenster)
  delegiert, ist sie für betroffene Abstimmungen **nicht stimmberechtigt**; nur
  der Vertreter stimmt. Eligibility serverseitig vor Annahme der Stimme geprüft.
- **R5.4 [SOLL]** Quorum-/Beschlussfähigkeitsprüfung.
- **R5.5 [KANN]** Geheime Abstimmung: Stimme von Identität entkoppelt
  speicherbar (nur „hat abgestimmt" + aggregiertes Ergebnis). **[F]**
- **R5.6 [MUSS]** **Pflicht-Abstimmungsfrage** [CR #96]: beim Öffnen/Freischalten
  **jeder** Abstimmung (Umlaufbeschluss **und** Sitzungs-Abstimmung) ist eine
  **Frage als Freitext Pflichtfeld**. Ohne Frage kann die Abstimmung nicht
  geöffnet werden (server- + clientseitig). Die Frage erscheint im **Protokoll**,
  auf der **Beamer-Ansicht** und in der Stimmabgabe-UI.

### 5a. Live-Vote (Sitzungsmodus)

- **R5a.1 [MUSS]** Admin schaltet Abstimmung pro Antrag in einer Sitzung **live**
  frei; nur angemeldete User der relevanten OIDC-Gruppe können abstimmen.
- **R5a.2 [MUSS]** Admin-Dashboard zeigt **Live-Stimmenstand in Echtzeit**
  (WebSocket-Push), beamertauglich (großschriftige Präsentationsansicht).
- **R5a.3 [MUSS]** Sitzungs-Kontext: mehrere Anträge nacheinander, aktiver
  Antrag wird gesteuert (öffnen/schließen/anzeigen).
- **R5a.4 [SOLL]** Skalierung: kleine Sitzungen (<50 gleichzeitig) — siehe
  NFR. Spätere VV/Urabstimmung größer → separat planen (**[F]**).

### 5b. Informationsarchitektur Abstimmungen [CR Abstimmungs-IA]

- **R5b.1 [MUSS]** Der Abstimmungen-Bereich zeigt Abstimmungen **nicht flach**,
  sondern strukturiert: oberste Ebene **Gremien → Sitzungen** (eine Kachel pro
  Sitzung mit **Gremiums-Tag**) plus ein eigener Bereich/Kachel **Umlaufbeschlüsse**.
- **R5b.2 [MUSS]** Abstimmungen hängen **unter ihrer Sitzung** bzw. **unter dem
  Umlaufbeschluss**, nicht als flache Liste. (Bisher zeigte der Tab nur
  Live-Abstimmungen.)
- **R5b.3 [SOLL]** Umlaufbeschluss = Abstimmung ohne Sitzungsbindung
  (`meeting_id` NULL), asynchron mit Zeitfenster (R5.1).

## 6. Antrags-Bearbeitung & Versionierung

- **R6.1 [MUSS]** Antragsteller kann Antrag via Magic-Link nachträglich
  bearbeiten.
- **R6.2 [MUSS]** Bearbeitung **pro Status sperrbar** (konfigurierbar): in
  bestimmten Status ist der Antrag read-only.
- **R6.3 [MUSS]** Vollständige **Versionierung/Historie** jedes Antrags (wer,
  wann, was geändert); Diff-Ansicht.
- **R6.4 [SOLL]** Statuswechsel und Aktionen sind Teil der Historie.

## 7. Budget & Statistik

Begriff **„Budget"** ersetzt durchgängig „Topf" [CR #78]. Budgets sind
**hierarchisch** (Kostenstellen-Baum) und Haushaltsjahren zugeordnet [CR Memory].
**Währung: nur EUR** (single-currency); gemischte Währungen sind **out-of-scope**
[CR Frederik].

- **R7.1 [MUSS]** Budgets über Admin-UI konfigurierbar [CR #76]. Jedes Budget
  bzw. jede **Kostenstelle** hat **Name** (z.B. „Fachschaft Informatik") + **Key**
  (z.B. `04`).
- **R7.1a [MUSS]** **Hierarchie / Mehrfach-Schachtelung**: Budgets können
  Sub-Budgets (Kostenstellen) haben, beliebig tief. Der Key wird zum
  **zusammengesetzten Pfad-Key**, z.B. VS-Mittel (`VS`) → Dezentrale
  Einrichtungen (`800`) → Fachschaft Informatik (`04`) ⇒ **`VS-800-04`**.
- **R7.1b [MUSS]** **Verfügbare Summe = Top-Down-Allokation, KEIN Roll-up**: ein
  Parent verteilt sein Budget auf seine Sub-Kostenstellen; Summe der Zuteilungen
  ≤ Parent-Budget (serverseitig geprüft).
- **R7.1c [MUSS]** **Verwendete/gebundene Summe = Roll-up nach oben**: Verbrauch
  aus **genehmigten** Anträgen aggregiert von den Kindern zum Parent. Merksatz:
  *Allokation fließt runter, Verbrauch fließt rauf.*
- **R7.1d [MUSS]** **Haushaltsjahre (HHJ)** je **Top-Level-Budget** definierbar
  mit eigenem Start/Ende; **Start ist NICHT zwingend 01.01.** und kann je
  Top-Budget unterschiedlich sein.
- **R7.1e [MUSS]** **Anträge hängen an genau einem Haushaltsjahr**, sind aber
  **zwischen Haushaltsjahren verschiebbar** (mit Historie/Audit). Das HHJ wird
  **bei der Budget-Zuordnung** des Antrags gesetzt (nicht bei Antragstellung) —
  abgeleitet aus dem Top-Level-Budget der gewählten Kostenstelle [CR Frederik].
- **R7.1f [MUSS]** Haushaltsjahre sind **pro Top-Level-Budget disjunkt**: kein
  Datum darf in zwei HHJ desselben Top-Budgets liegen (**keine Überlappung**;
  **Lücken erlaubt**). Bestätigt 2026-06-07. Serverseitig validiert (R7.1g).
- **R7.1g [MUSS]** Beim Anlegen/Ändern eines HHJ prüft der Service, dass sich das
  Intervall `[start_date, end_date]` mit keinem anderen HHJ desselben Top-Budgets
  überschneidet → sonst Validierungsfehler (422).
- **R7.2 [MUSS]** Anträge ordnen sich **Gremien** und einer **Budget-Kostenstelle**
  zu — automatisch (aus Formularangaben/Regeln) oder manuell. Mit der
  Budget-Zuordnung wird zugleich das **Haushaltsjahr** gesetzt (R7.1e).
- **R7.3 [MUSS]** Pro Budget(-Kostenstelle) konfigurierbare **Extra-Felder**, die
  im Antrag erscheinen, wenn der Antrag dem Budget zugeordnet ist.
- **R7.4 [MUSS]** Statistiken/Dashboard zur Planung: zugeteiltes / gebundenes
  (Roll-up) / freies Budget je Kostenstelle/Gremium/**Haushaltsjahr**,
  Antragszahlen, Statusverteilung.
- **R7.5 [SOLL]** Budget-Lebenszyklus: beantragt → reserviert → bewilligt →
  ausgezahlt; an Status-Übergänge koppelbar. Gebundene Summe (R7.1c) zählt ab
  „bewilligt" (genehmigt).
- **R7.6 [MUSS]** Anträge ohne Geldbezug bleiben voll funktionsfähig (R3.5).
- **R7.7 [A]** Migrationspfad vom flachen „Topf"-Modell (T-17): bestehende Töpfe
  → Top-Level-Budgets; Daten-Migration beachten.

## 8. Benachrichtigungen, E-Mail, Webhooks

- **R8.1 [MUSS]** E-Mail-Backend (SMTP), konfigurierbar in `.env`.
- **R8.2 [MUSS]** Konfigurierbare Benachrichtigungen bei Status-Updates
  (Empfängergruppen, Template, je Übergang an/aus).
- **R8.3 [MUSS]** E-Mail-Templates editierbar (Betreff/Body, Platzhalter,
  Mehrsprachigkeit), Vorschau.
- **R8.4 [MUSS]** **Webhook-Support** konfigurierbar: Ziel-URL, Events
  (Statuswechsel, neue Abstimmung, Ergebnis …), HMAC-Signatur, Retry.
- **R8.5 [SOLL]** Zustellung über Worker-Queue (Retry, kein Blockieren der API).

## 8a. Nextcloud-Integration

- **R8a.1 [MUSS]** **Export/Spiegelung nach Nextcloud (WebDAV)** (bestätigt
  2026-06-05): erzeugte PDFs (Antrags-Doku, Sitzungsprotokolle) und optional
  Antrags-Anhänge in konfigurierbare Nextcloud-Ordner ablegen (z. B. pro
  Gremium/Jahr).
- **R8a.2 [SOLL]** Zielordner-/Pfadschema + Credentials konfigurierbar (`.env`),
  Versand über Worker (Retry).
- **R8a.3 [A]** CD-Assets aus Nextcloud werden nur als Designgrundlage
  referenziert (keine Laufzeit-Kopplung dafür nötig).

## 9. PDF-Export & Protokolle (pytex)

- **R9.1 [MUSS]** PDF-Export eines Antrags zur Doku via **pytex**
  (Markdown → PDF, hsrtreport-Variante mit CD).
- **R9.2 [MUSS]** **Ad-hoc Sitzungsprotokolle** generierbar.
- **R9.3 [MUSS]** Protokoll-Funktion für Rolle *Protokollant*: Abstimmungen ins
  Protokoll aufnehmen, in **Markdown** dokumentieren → am Ende **pytex-PDF**.
- **R9.4 [MUSS]** Fertiges Protokoll-PDF geht **pro Gremium** an eine
  konfigurierbare **E-Mail-Liste**.
- **R9.5 [SOLL]** pytex-Protokoll-Features nutzen (Vote/Decision/ActionItem/
  Deadline, VotingResults), CD-Logo je Gremium (STUPA/ASTA-Variante).
- **R9.6 [SOLL]** Antrags-PDF-Template pro Antragstyp/Gremium konfigurierbar.

## 10. Kommunikation pro Antrag

- **R10.1 [MUSS]** Chat-/Kommentarfunktion pro Antrag.
- **R10.2 [MUSS]** Mail-Benachrichtigung bei neuen Kommentaren (Antragsteller +
  beteiligte Mitglieder).
- **R10.3 [SOLL]** Interne (nur Mitglieder) vs. öffentliche (auch Antragsteller)
  Kommentare unterscheidbar.

## 11. Datei-Uploads / Anhänge

- **R11.1 [MUSS]** Datei-Anhänge an Anträge (Vergleichsangebote, Belege).
  **Limit 10 MB/Datei** (bestätigt), Typen **PDF / Bilder / Office-Dokumente**.
- **R11.2 [MUSS]** Validierung: Typ-Allowlist, Größenlimit, **Virenscan (ClamAV)
  jetzt Pflicht** (bestätigt), MIME-Sniffing, keine Ausführung.
- **R11.3 [SOLL]** Primärspeicher S3-kompatibel (MinIO); Zugriff nur über
  autorisierte, signierte/temporäre Links. **Export/Spiegelung nach Nextcloud
  (WebDAV)** zusätzlich (siehe R8a/Nextcloud).

## 12. Fristen & Deadlines

- **R12.1 [MUSS]** Fristen je Antragstyp/Status/Abstimmung konfigurierbar
  (bestätigt als Pflicht-Feature).
- **R12.2 [MUSS]** Erinnerungen vor Frist (Mail), Eskalation/Auto-Übergang bei
  Ablauf (R4.7) — bestätigt.
- **R12.3 [MUSS]** **Wiedervorlage/Vertagung** (bestätigt): Antrag vertagen →
  später wieder auf die Tagesordnung/aktiver Status, mit Historie. Als Flow-
  Status/Übergang abbildbar.

## 13. Mehrsprachigkeit (i18n)

- **R13.1 [MUSS]** UI mehrsprachig **DE + EN** (bestätigt 2026-06-05; DE primär).
  Alle konfigurierbaren Texte (Felder, Status, Mails) mehrsprachig hinterlegbar.
- **R13.2 [MUSS]** Default-Sprache DE, EN zweite Sprache; i18n-Struktur von
  Beginn an, weitere Sprachen erweiterbar.

## 14. Audit, Datenschutz, Backup

- **R14.1 [MUSS]** **Audit-Log**: alle sicherheits-/datenrelevanten Aktionen
  (Login, Statuswechsel, Stimme, Config-Änderung, Export, Zugriff) — append-only,
  manipulationssicher (Hash-Kette **[SOLL]**).
- **R14.2 [MUSS]** **DSGVO**: Verzeichnis der Verarbeitungstätigkeiten abbildbar,
  Auskunft (Datenexport pro Person), Löschkonzept.
- **R14.3 [MUSS]** **Löschkonzept** (bestätigt 2026-06-05):
  - **Antragsteller-PII**: **keine feste Auto-Löschfrist**; Löschung/
    Anonymisierung **manuell bzw. auf Anfrage** (DSGVO-Auskunft/Löschbegehren).
    Mechanismus muss existieren (Lösch-/Anonymisier-Funktion + Audit), läuft aber
    nicht automatisch nach Zeit. Konfigurierbare Frist optional, **Default aus**.
  - **Beschlussdoku/Protokolle/Abstimmungsergebnisse**: **unbegrenzt aufbewahren
    (Archiv)** — von der PII-Löschung ausgenommen; bei PII-Löschung Beschlussdaten
    pseudonymisiert/aggregiert erhalten.
  - **Implikation**: PII und Beschlussdaten datenmodell-seitig **trennen**, damit
    PII löschbar ist, ohne die Archiv-Doku zu zerstören (siehe [SDS-Data-Model](SDS-Data-Model)).
- **R14.4 [SOLL]** Consent/Datenschutzhinweis bei Antragstellung; Zweckbindung.
- **R14.5 [MUSS]** **Backup** (bestätigt: eine VM, **tägliches** Backup):
  DB + Uploads täglich, getestet wiederherstellbar; Backup-Verschlüsselung.
  Verfügbarkeit best-effort (kein HA gefordert).
- **R14.6 [SOLL]** Daten-Export/Import (Anträge, Config) für Migration/Archiv.

## 15. Sicherheit (siehe Threat-Model in architecture.md)

- **R15.1 [MUSS]** „So sicher wie möglich" — Härtung, Least-Privilege,
  Defense-in-Depth (Details + Threat-Model in `architecture.md` §Security).
- **R15.2 [MUSS]** Secrets ausschließlich in `.env` / Secret-Store, nie im Repo.
- **R15.3 [MUSS]** **Captcha via Altcha** (o. Ä.) bei öffentlicher
  Antragstellung/Magic-Link-Anforderung gegen Spam/Bots.
- **R15.4 [MUSS]** Rate-Limiting auf öffentlichen Endpunkten (Magic-Link, Upload,
  Antragseingang).
- **R15.5 [MUSS]** Input-Validierung serverseitig (Pydantic), Output-Encoding,
  keine SSRF bei Webhooks (Allowlist/Egress-Kontrolle).

## 16a. Test-Driven Development & Qualitätssicherung

- **R16a.1 [MUSS]** **TDD verbindlich**: Test zuerst, dann Implementierung
  (Red-Green-Refactor). Als Team-Konvention dokumentiert (CONTRIBUTING).
- **R16a.2 [MUSS]** Tests für **alles**: Backend-Units, API/Integration,
  Flow-Engine, Voting-Logik, Form-/Config-Engine, PDF-Export, Frontend-
  Komponenten, **E2E** kritischer Pfade (Antrag stellen, Magic-Link-Bearbeitung,
  Status-/Flow-Übergang, Voting, **Live-Vote**, Protokoll→PDF).
- **R16a.3 [MUSS]** **CI erzwingt**: Lint + Typecheck + volle Testsuite +
  **Coverage-Gate**. PR rot → blockiert (keine Merges auf Default-Branch).
- **R16a.4 [MUSS]** **Coverage-Mindestwert** (Gate): Backend ≥ 85 % Lines/
  Branches, Frontend ≥ 80 %; sicherheits-/geldrelevante Module (Auth, Voting,
  Budget, Flow-Guards) **100 % Branch** angestrebt. **[A]** Schwellen final
  bei Phase 0 fixiert.
- **R16a.5 [SOLL]** **Contract/Property-Tests** der API gegen OpenAPI
  (Schemathesis); **Integrationstests** gegen echte DB/Redis (Testcontainers),
  keine Mocks für DB.
- **R16a.6 [SOLL]** Jede Roadmap-Phase wird **test-first** geliefert; „Definition
  of Done" = Tests grün + Coverage-Gate gehalten + Lint/Typecheck grün.
- **R16a.7 [KANN]** Mutation-Testing (mutmut) für Kernlogik (Guards/Voting) zur
  Test-Qualitätsprüfung.

→ Frameworks + Test-Pyramide + CI-Stages: `architecture.md` §12, phasenweise
Umsetzung: `implementation-plan.md`.

## 16. Deployment & Betrieb

- **R16.1 [MUSS]** Deployment via **Docker-Compose**.
- **R16.2 [MUSS]** Konfiguration/Secrets über `.env`.
- **R16.3 [MUSS]** **Kein TLS im App-Stack.** TLS-Terminierung + öffentliche
  Domain übernimmt ein **externer Nginx Proxy Manager** (separat, nicht Teil
  dieses Compose). App exponiert nur **plain HTTP** intern; App-Port nicht
  öffentlich binden. Forwarded-Header (`X-Forwarded-For/-Proto/-Host`) nur vom
  bekannten Proxy vertrauen (siehe `architecture.md` §9a).
- **R16.4 [SOLL]** Healthchecks, strukturierte Logs, Metriken (optional
  Prometheus), zentrales Error-Tracking (optional).
- **R16.5 [SOLL]** Reproduzierbar: gepinnte Images, eigener pytex-Container
  (PyTeX v1.0.0).
- **R16.6 [MUSS]** **Mock-API standardmäßig AUS** [CR #67]: `USE_MOCK_API`
  Default **false**; Mock nur explizit für Dev/Tests. Mit Mock aus muss das FE
  den **echten WebSocket-Endpoint** erreichen (korrekter Host/Port/Pfad, kein
  „Connection refused") [CR #87].

---

## 17. Admin-UI & Dashboard [CR #70–#94]

Konsolidiert die Admin-/UX-Change-Requests aus den lokalen Tests. Ergänzt §3
(Form-Builder), §4 (Flow), §8 (Notifications), N1a (UX), N8 (Konfigurierbarkeit).

- **R17.1 [MUSS]** **Rollen-/Rechte-Admin** unter `/admin/users` [CR #72]:
  Nutzer auflisten, Rollen/Permissions + Gremium-Scope + Delegation (R1.5)
  zuweisen/entziehen. Flow-/Form-Builder dürfen Admins nicht fälschlich „kein
  Zugriff" anzeigen [CR #71].
- **R17.2 [MUSS]** **Mehr konfigurierbar statt hartkodiert** [CR #92, #21]:
  Texte, Branding, Budgets, Footer u.a. über Admin-UI pflegbar.
- **R17.3 [MUSS]** **Footer Impressum/Datenschutz** über Branding/Site-Config
  editierbar [CR #82].
- **R17.4 [MUSS]** Felder mit eingeschränkten Optionen als **Dropdown** statt
  Freitext [CR #77, #88] (u.a. Antrags-**Status** als Dropdown); Dropdown-Höhe =
  Text-Input-Höhe [CR #86].
- **R17.5 [MUSS]** Zeiträume per **Datepicker** statt Freitext [CR #79].
- **R17.6 [MUSS]** **Überblick aktive Formulare** im Admin [CR #75].
- **R17.7 [SOLL]** **Hilfetexte/Tooltips/Erklärungen** je Tab/Feld; Admin-UI
  intuitiver [CR #91, #74].
- **R17.8 [SOLL]** **Rollen-Tags kapitalisiert** [CR #73]; Schreibweise **„STUPA"**
  durchgängig groß [CR #89].
- **R17.9 [SOLL]** **Branding-Vorschau** zeigt tatsächliches Branding (nicht leer)
  [CR #90]; Light/Dark-Icons brauchbar [CR #80]; Sprache- + Theme-Toggle rechts
  neben „Abmelden" [CR #81, #44].
- **R17.10 [MUSS]** **Dashboard** [CR #93, #94]: für angemeldete Nutzer
  **„Antrag stellen"-CTA**; distinkte, inhaltlich sinnvolle Kacheln statt
  redundanter Links — **Meine Anträge** (mit Status), **Offene Aufgaben** (was auf
  den Nutzer wartet), **Antrag stellen** (CTA), Sitzungen/Abstimmungen.

---

## Nicht-funktionale Requirements (NFR)

- **N1 Usability/Design [MUSS]** UI „hübsch", professionell, **nicht KI-/sloppy-
  wirkend**; nutzt **HSRT/STUPA Corporate-Design-Assets** aus Nextcloud (Farben:
  britishracinggreen u. a. Palette, STUPA-Logos SVG). Konsistentes,
  eigenständiges Designsystem statt generischem Bootstrap-Look. **Web-Schrift:
  freier Grotesk-Ersatzfont** (bestätigt — DIN nur fürs PDF, nicht im Web; siehe
  open-questions Q15).
- **N1a UX-Leitentscheidungen [MUSS]** (bestätigt 2026-06-05):
  - Antragsformular als **Multi-Step-Wizard** (Sektionen, Fortschritt,
    Zwischenspeichern) — auch für Budget-Extra-Felder.
  - Antragsteller-**Status-/Timeline-Seite** je Antrag via Magic-Link (Status,
    Verlauf, Kommentare, nächste Schritte).
  - **Voll responsive**, inkl. Live-Vote am Smartphone (Voter stimmen mobil ab).
  - Design **clean/minimal, STUPA-Grün (britishracinggreen) als Akzent**; ruhig,
    professionell, viel Weißraum.
  - **Light + Dark Mode** (System-Präferenz + Toggle), beide aus CD-Tokens.
  - **Beamer-Live-Vote**: große Live-Balken je Option + Stimmenzahl + Quorum-/
    Mehrheits-Indikator; **keine personenbezogenen Namen** projiziert.
  - **Flow-Editor zweistufig**: Simple-Modus (Presets/Vorlagen) + Expert-Modus
    (Guards/Actions offen).
  - Mockup (`projektantrag.reutlingen.university`) ist **nicht bindend** (nur
    Look-Referenz, darf verworfen werden).
- **N2 Performance [SOLL]** API p95 < 300 ms bei Normallast; Live-Vote-Update
  < 1 s sichtbar. Zielgröße: kleine Sitzungen (<50 gleichzeitige Voter),
  <200 Anträge/Jahr, <50 parallele Nutzer (bestätigt).
- **N3 Barrierefreiheit (a11y) [SOLL]** **WCAG 2.1 AA als Ziel** (bestätigt —
  nicht formal BITV-zertifiziert): Tastaturbedienung, Kontraste, ARIA,
  Screenreader; Beamer-Ansicht zusätzlich hochkontrast/groß. axe-Checks in CI.
- **N4 Wartbarkeit [MUSS]** Bewährte Libraries statt Eigenbau; keine
  wartungsintensiven Sonderlösungen; Typsicherheit (Pydantic/TS-Strict);
  Tests (Unit + Integration + E2E für Kern-Flows).
- **N5 Sicherheit [MUSS]** siehe §15 + Threat-Model.
- **N6 Skalierbarkeit [KANN]** horizontal skalierbar (stateless API, Redis als
  Broker), aber kein Over-Engineering für VS-Maßstab.
- **N7 Datenschutz-by-Design [MUSS]** Datenminimierung, Pseudonymisierung wo
  möglich, EU-Hosting.
- **N8 Konfigurierbarkeit [MUSS]** „alles möglichst user-configurable/generisch"
  — Form, Flow, Status, Voting, Notifications, Webhooks, Budget-Felder, Mail-
  Templates, Rollen über Admin-UI ohne Code-Deploy.
- **N9 Beobachtbarkeit [SOLL]** Audit + Logs decken Nachvollziehbarkeit von
  Beschlüssen ab (Gremien-Anforderung).
- **N10 Reproduzierbarkeit [SOLL]** versionierte Configs (Form/Flow), Export/
  Import, gepinnte Container.

---

## Annahmen (Sammlung)

- **[A1]** Antragsteller ohne Account; reine Magic-Link-Identifikation per Mail.
- **[A2]** OIDC gegen **bestehende externe Keycloak-Instanz** (eigener Client +
  neue App-Gruppen); Keycloak **nicht** in diesem Compose. (geänd. 2026-06-05)
- **[A3]** Live-Vote nur kleine Sitzungen (<50 gleichzeitig). Sitzungsformat
  **gemischt** (Präsenz/Hybrid/Online) → Remote-Voting muss funktionieren.
- **[A4]** pytex läuft als eigener Container (PyTeX v1.0.0), App ruft per HTTP.
- **[A5]** UI DE + EN (Pflicht, DE primär).
- **[A6]** Eine VS-Instanz (Single-Tenant); Mandantenfähigkeit kein Ziel.
- **[A7]** Geheime Abstimmung optional; v1 offen/namentlich als Default
  (geheim/offen je Abstimmung wählbar).
- **[A8]** Flow- und Form-Definitionen werden versioniert; laufende Anträge
  pinnen ihre Version.
- **[A9]** Skala klein: 1–5 Gremien, <10 Top-Level-Budgets (bestätigt); je
  Budget aber Kostenstellen-Baum + mehrere Haushaltsjahre [CR Memory].
- **[A10]** Nutzer→Rolle/Gremium-Zuordnung **manuell in der App** gepflegt;
  Keycloak nur Auth/Identität (bestätigt).
- **[A11]** Deployment auf **einer VM**, docker-compose, **tägliches**
  verschlüsseltes Backup, best-effort-Verfügbarkeit (kein HA) (bestätigt).
- **[A12]** **Keine Datenmigration** aus dem Mockup — Neustart (bestätigt).
- **[A13]** PII-Löschung manuell/auf Anfrage (kein Auto-Job); Beschlussdoku
  unbegrenzt archiviert (bestätigt) → PII/Beschluss datenmodell-seitig trennen.

→ Offene Fragen gesammelt in `open-questions.md`.
