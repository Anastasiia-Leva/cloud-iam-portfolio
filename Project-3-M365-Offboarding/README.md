# Projekt 3: Microsoft 365 Basis-Absicherung & User Offboarding

## 🎯 Ziel des Projekts
Das Ziel dieses Projekts war die praxisnahe Umsetzung von zwei typischen Aufgaben aus dem M365-Alltag: der **Basis-Absicherung eines Tenants** (App-Kontrolle & Conditional Access) sowie einem **standardisierten Offboarding-Prozess** als kurze Anleitung für den IT-Support.  
Der Fokus lag auf den Prinzipien *Zero Trust*, *Least Privilege*, Lizenzkosten-Optimierung und Datenschutz (DSGVO).

## ⚙️ Umgebung
- **Cloud-Plattform:** Microsoft 365 (Business Premium Trial)
- **Admin Center:** Microsoft 365 Admin Center, Microsoft Entra ID, Exchange Online, Microsoft Teams
- **Testszenario:** Grundabsicherung des Test-Tenants sowie Offboarding eines Mitarbeiters (Lukas Meyer) mit Postfachübergabe an die Teamleitung (Anna Weber)
- **Voraussetzung für Offboarding im Alltag:** Genehmigtes Ticket von HR oder der Teamleitung

## 🛠️ Schritte der Umsetzung

### Teil 1: Basis-Absicherung im Tenant

#### 1. Ungeprüfte Drittanbieter-Apps blockieren (M365 Admin Center)
1. Im **Microsoft 365 Admin Center** (`admin.microsoft.com`) unter *Settings → Integrated apps → Available Apps* die Standard-Einstellungen (*Customize default settings*) öffnen.
2. Die Option **Third-party apps** auf **No** setzen und speichern.
   - *Warum (DSGVO-Kontext):* So wird verhindert, dass Mitarbeitende unkontrolliert externe Apps oder KI-Tools (z. B. Meeting-Bots) mit Zugriff auf Unternehmensdaten verbinden. Geprüfte Apps werden anschließend gezielt durch die IT freigegeben.

**Vorher (Ausgangszustand):**

![Vorher: Drittanbieter-Apps im M365 Admin Center](./images/01_m365_block_third_party_apps.png)

**Nachher (Drittanbieter-Apps blockiert):**

![Nachher: Blockierung von Drittanbieter-Apps im M365 Admin Center](./images/02_m365_block_third_party_apps.png)

#### 2. Legacy Authentication blockieren (Conditional Access)
1. Im **Microsoft Entra Admin Center** (`entra.microsoft.com`) unter *Identity → Overview → Properties* die **Security Defaults** deaktivieren (*Disabled*, Grund: *My organization is using Conditional Access*), um eigene Richtlinien nutzen zu können.
2. Unter *Protection → Conditional Access → Policies* eine neue Richtlinie **`Block Legacy Authentication`** erstellen:
   - **Users:** *All users* einschließen; das eigene Admin-Konto explizit **ausschließen** (Prinzip *Break-Glass* zum Schutz vor Aussperrung).
   - **Target resources:** *All resources* (Cloud Apps).
   - **Conditions → Client apps:** *Configure: Yes* aktivieren und nur *Exchange ActiveSync clients* sowie *Other clients* auswählen.
   - **Grant:** *Block access* wählen und Richtlinie auf **On** setzen.
   - *Warum:* Alte Protokolle (z. B. IMAP, POP3, SMTP AUTH) unterstützen kein MFA und sind ein häufiges Einfallstor für Angriffe.
   - *Labor-Hinweis:* Im Produktivbetrieb wird parallel dazu typischerweise eine zweite Richtlinie (*Require MFA for all users*, ebenfalls mit Break-Glass-Ausnahme) aktiviert. Im Test-Lab wurde darauf bewusst verzichtet, um Test-Konten nicht an ein privates Smartphone zu binden.

![Conditional Access Policy in Entra ID](./images/02_ca_block_legacy_auth.png)

---

### Teil 2: Standardisiertes User Offboarding

#### 1. Konto sperren & Sitzungen beenden (Entra ID)
1. Im **Microsoft Entra Admin Center** unter *Benutzer → Alle Benutzer* das Konto öffnen.
2. Unter *Eigenschaften bearbeiten* die Option **Konto aktiviert (Account enabled)** auf **Nein** setzen und speichern.
3. Auf der Übersichtsseite auf **Sitzungen widerrufen (Revoke sessions)** klicken.
   - *Warum:* Aktive Refresh-Tokens werden ungültig, sodass laufende Sitzungen (z. B. in Outlook oder Teams) zeitnah beendet werden und eine erneute Anmeldung blockiert ist.

![Kontosperrung in Entra ID](./images/03_entra_block_revoke.png)

#### 2. Postfach sichern & Zugriff geben (Exchange Online)
1. Im **Exchange Admin Center** (`admin.exchange.microsoft.com`) unter *Empfänger → Postfächer* das Postfach öffnen.
2. Unter *Sonstiges* auf **In freigegebenes Postfach konvertieren (Convert to shared mailbox)** klicken.
   - *Wichtig:* Diesen Schritt vor dem Entfernen der Lizenz ausführen, da das Postfach sonst in den Status „Soft-Deleted“ wechselt. Bis 50 GB (ohne Archiv/Litigation Hold) benötigt ein freigegebenes Postfach keine eigene Lizenz.
3. Unter *Delegierung* der Teamleitung die Berechtigung **Lesen und verwalten (Full Access)** geben. **Senden als (Send As)** wird bewusst **nicht** vergeben, damit niemand E-Mails im Namen der ehemaligen Person versendet.
4. Unter *Allgemein* die Option **Aus globaler Adressliste (GAL) ausblenden** aktivieren, damit intern keine neuen E-Mails mehr an diese Adresse gesendet werden.

**Vorher (User Mailbox):**

![Vorher: Recipient type User mailbox](./images/04a_mailbox_before.png)

**Nachher (Shared Mailbox):**

![Nachher: Recipient type Shared mailbox](./images/04b_mailbox_after.png)

#### 3. Gruppen bereinigen & Lizenz entfernen (M365 / Teams)
1. Im **Microsoft 365 Admin Center** den Benutzer aus allen **Teams**, **M365-Gruppen** und **Sicherheitsgruppen** entfernen.
2. Im **Exchange Admin Center** prüfen, ob noch Zugriff auf andere freigegebene Team-Postfächer besteht, und diese Berechtigungen entfernen.
3. Im **M365 Admin Center** unter *Lizenzen und Apps* die bezahlte Lizenz entfernen, damit sie wieder im Pool verfügbar ist.
   - *Hinweis:* Das gesperrte Konto in Entra ID wird **nicht gelöscht**, solange das freigegebene Postfach noch benötigt wird.

**Vorher (Lizenz zugewiesen):**

![Vorher: Lizenz zugewiesen](./images/05a_license_before.png)

**Nachher (Lizenz freigegeben):**

![Nachher: Lizenz freigegeben](./images/05b_license_after.png)

## 🔒 Hinweis zum Datenschutz (DSGVO)
- Der Zugriff auf das Postfach einer ausgeschiedenen Person erfolgt nur nach schriftlicher Freigabe (z. B. durch HR oder Geschäftsführung).
- Die Teamleitung erhält kein Senderecht (*Send As*). Nach einer definierten Aufbewahrungsfrist (z. B. 30–90 Tage) wird das Postfach nach Rücksprache archiviert oder gelöscht.

## ✅ Abschluss-Checkliste (Offboarding)
- [x] Konto in Entra ID gesperrt und Sitzungen widerrufen
- [x] Postfach vor Lizenzentzug in ein Shared Mailbox umgewandelt und aus der GAL ausgeblendet
- [x] Zugriff (*Full Access*, ohne *Send As*) für die Teamleitung eingerichtet
- [x] Benutzer aus Teams, Gruppen und weiteren Postfächern entfernt
- [x] M365-Lizenz freigegeben