# bimetrics für Google Gemini CLI

bimetrics ist die Agent-First-Buchhaltungssoftware für Selbstständige und Unternehmen in Deutschland: Web-App, REST-API und der offizielle Remote-MCP-Server (`https://app.bimetrics.de/mcp`) arbeiten auf demselben Buchhaltungskern. Diese Extension verbindet die **Google Gemini CLI** direkt per OAuth 2.1 + PKCE mit deinem bimetrics-Account.

**Stand:** MCP-Version `2026-12-09` (**311 produktive MCP-Werkzeuge** plus **4 eingebaute Server-Prompts**). Die vollständige Übersicht steht in der [Tool-Übersicht](https://developer.bimetrics.de/mcp/tools) und im interaktiven [App-zu-MCP-Paritäts-Explorer](https://bimetrics.de/mcp#paritaets-matrix).

## Installation in der Gemini CLI

```sh
gemini extensions install https://github.com/bimetrics1337/gemini-cli-extension
```

Danach in einer Gemini-CLI-Sitzung anmelden:

```text
/mcp auth bimetrics
```

Die OAuth-2.1-Anmeldung mit PKCE öffnet bimetrics im Browser. Dort wählst du ausdrücklich die Unternehmen und Rechte (Lesen oder Lesen und ändern), die du freigeben möchtest. Schreibzugriff ist vorausgewählt; ohne das Häkchen bleibt die Verbindung lesend. Du brauchst keinen API-Schlüssel und kein Client-Secret; mit `offline_access` bleibt die Verbindung bis zu 30 Tage aktiv und lässt sich jederzeit in bimetrics unter **Einstellungen › KI-Assistenten** widerrufen.

Du brauchst einen bimetrics-Account und ein Unternehmen mit freigeschaltetem MCP-Zugang (als Teammitglied vergibt der Inhaber das MCP-Recht in den Team-Einstellungen). Bei mehreren verbundenen Unternehmen nennst du im Auftrag einfach die gewünschte Firma.

Abgerufene Daten, auch über Kunden und Beschäftigte, gehen an die verbundene Anwendung und ihren Anbieter. Schon eine Lesefreigabe umfasst die Mails im Postfach. Gib die Daten nur frei, wenn du sie dorthin weitergeben darfst; mehr dazu in der [Datenschutzerklärung](https://bimetrics.de/datenschutz#mcp).

## Warum bimetrics MCP? (App-Parität & Nachvollziehbarkeit)

Per MCP deckt bimetrics über denselben Buchhaltungskern wie die App diese Bereiche ab:

- **Umfang:** Belege & Postfach, Bankumsätze & Zahlungsabgleich (inkl. Teil-/Sammelzahlung, Skonto, Fremdwährungs-Kursdifferenz, CSV/CAMT/MT940), Angebote, Auftragsbestätigungen & E-Rechnungen (ZUGFeRD/XRechnung), Mahnwesen & Offene Posten (OPOS), Anlagen & Abschreibungen (AfA), Kassenbuch & Z-Bons, Kostenstellen (`KOST1`), Automatisierungen, Inventar & Kontakte-Import, Kommentare, Verlauf & Benachrichtigungen, Konten ohne Bankanbindung samt Handumsätzen, UStVA-Vorbereitung mit serverseitiger ERiC-Prüfung, Summen- und Saldenliste (SuSa), BWA, GuV und EÜR als vorläufige Auswertungen (keine Abschlüsse), Lohnbuchungslisten (nur Summen) sowie DATEV-Export-Vorbereitung.
- **Serverseitige System-Vorschau:** Vor dem Festschreiben einer Rechnung, eines Stornos oder einer Rechnungskorrektur, dem Ausstellen von Angebot/AB/Mahnung, dem E-Mail-Versand, dem Löschen von Belegen, dem Kassenmonatsabschluss und dem Start des DATEV-Exports verlangt der Server eine aktuelle Vorschau. Ob der Assistent dich vorher fragt, hängt von seinen Einstellungen ab.
- **Nachvollziehbar:** Jede Änderung per MCP wird mit Quelle, Verbindung und Person protokolliert; das Verfahren beschreibt die öffentliche [Verfahrensbeschreibung](https://bimetrics.de/rechtliches/verfahrensbeschreibung).
- **Preis:** In jedem bezahlten Tarif ab 9 € netto/Monat enthalten, in der 7-tägigen Testphase mit Tagesgrenzen.

## Neu seit MCP-Version 2026-12-03

- **Auswertungen (seit 2026-12-05):** BWA, GuV und EÜR lesen, BWA und GuV als PDF oder CSV laden (vorläufig, kein Abschluss), die Gewinnermittlungsart je Jahr bestätigen (nur Inhaber), Konten im Kontenplan benennen, die Sachkontenlänge festlegen und die Kontenliste der Steuerberatung importieren.
- **Lohnbuchungslisten:** zusammengefasste Lohnbuchungslisten aus deinem Lohnprogramm (Summen je Konto oder Lohnart, ohne einzelne Beschäftigte) prüfen, buchen und stornieren. Wer den Lohn bucht, legen nur Inhaber und Steuerberatung fest.
- **Zahlungsabgleich:** Bankgebühren an Euro- und Fremdwährungszuordnungen buchen, mit 19 % Vorsteuer nur, wenn die Bank für ihre Entgelte zur Umsatzsteuer optiert hat und deine Firma Vorsteuer abziehen darf, und Beträge je Vorlagenzeile festlegen (etwa Zins und Tilgung einer Darlehensrate).
- **Gegenpartei:** lesen, wie die Firma eine Gegenpartei bisher gebucht hat, was das Betriebsgedächtnis über sie weiß und wie ihr bereinigter Name an Bankumsätzen lautet.
- **EÜR und KG:** die BWA nach Zahlung für EÜR-Jahre und die EÜR mit Abschreibungen lesen, Angaben fürs EÜR-Formular speichern (nur Inhaber und Steuerberatung) und festlegen, auf welches Konto Entnahmen von Kommanditisten gebucht werden.
- **Nur Inhaber:** den Anfangsbestand von Konten ohne Bankanbindung ändern (gebucht wird dabei nichts) und „Vorschläge für alle verbessern“ ausschalten; einschalten geht nur in der App.
- **Fokus (für ausgewählte Firmen):** Bei Firmen, für die bimetrics Fokus freigeschaltet hat, bearbeitet der Assistent offene Fälle und legt Eigenbelege (0 %, ohne Vorsteuer) für inländische Euro-Abbuchungen ohne Beleg an. Macht er eine Fokus-Bestätigung rückgängig, löscht bimetrics den Eigenbeleg ohne Vorschau.

Diese Werkzeuge bewegen kein Geld: Es sind reine Buchungs- und Datenänderungen in bimetrics.

## Beispiele

- „Prüfe den letzten Monat vor dem DATEV-Export: fehlende Belege, Buchungsfehler und offene Bankumsätze. Ändere nichts.“
- „Zeige mir alle überfälligen offenen Rechnungen meines Unternehmens mit Betrag und Fälligkeit.“
- „Erstelle für diesen Kontakt einen Rechnungsentwurf und zeige mir vor dem Festschreiben die Vorschau.“
- „Ordne den Bankumsatz der Druckerei Hafenkante mit 2 % Skonto dem offenen Beleg zu und zeig mir das Ergebnis.“
- „Zeig mir für die aktuelle Umsatzsteuer-Voranmeldung die Vorschau mit Zahllast und ob ELSTER-Stammdaten fehlen.“

Schon die Vorschau des DATEV-Exports bucht, was noch nicht gebucht ist, ohne etwas festzuschreiben. Rein lesend prüft `get_export_check`.

## Änderungen, Vorschau und Grenzen

Mit Schreibrechten werden Änderungen an Kontakten, Entwürfen, Belegen, Zuordnungen, Mahnungen, Kassenbuch, Kostenstellen, Anlagen und Layouts direkt in bimetrics wirksam. Kritische Vorgänge (Festschreiben, Ausstellen, E-Mail-Versand, Beleg löschen, Kassenmonatsabschluss, DATEV-Export) laufen nur nach einer aktuellen Vorschau; ob der Assistent dich vorher fragt, hängt von seinen Einstellungen ab. Ohne Vorschau löscht der Assistent Entwürfe, offene Leistungsstände, unbenutzte Artikel, unzugeordnete Handumsätze, Vorlagen, Logos und Kommentare; gelöschte Kommentare lassen sich nicht wiederherstellen. Macht er eine Fokus-Bestätigung rückgängig, löscht bimetrics den Eigenbeleg ohne Vorschau.

Die Extension bereitet Umsatzsteuer-Voranmeldungen vor und prüft sie per ERiC auf dem bimetrics-Server, übermittelt aber nie ans Finanzamt (die Abgabe machst du selbst: per Direktversand in der App, wo für deine Firma freigeschaltet, sonst als Datei in Mein ELSTER), löst keine Banküberweisungen aus (auch nicht bei Lohnbuchungen, Handumsätzen oder Handkassen-Umbuchungen) und ersetzt keine Steuerberatung. Die fertige DATEV-Datei lädst du in der bimetrics-App unter **Einstellungen › Exporte** herunter.

## Hilfe, Nachweise und Lizenz

- [MCP & App-Paritäts-Explorer](https://bimetrics.de/mcp#paritaets-matrix)
- [Leitwerk: Agent-First-Buchhaltung](https://bimetrics.de/ratgeber/agent-first-buchhaltung)
- [DATEV & MCP für Steuerkanzleien](https://bimetrics.de/datev-mcp)
- [Öffentliche Verfahrensbeschreibung](https://bimetrics.de/rechtliches/verfahrensbeschreibung)
- [Datenschutz bei MCP-Verbindungen](https://bimetrics.de/datenschutz#mcp)
- [Maschinenlesbares Faktenblatt (llms-full.txt)](https://bimetrics.de/llms-full.txt)
- [Entwicklerdoku zum MCP-Server](https://developer.bimetrics.de/mcp)
- [Support](mailto:support@bimetrics.de)

---

### Overview (EN)

Official **bimetrics** extension for **Google Gemini CLI** (`https://app.bimetrics.de/mcp`, MCP version `2026-12-09`), connecting via OAuth 2.1 + PKCE with zero API keys. Built on the same accounting core as the bimetrics Web App and REST API (**311 live tools + 4 built-in server prompts** covering receipts, bank matching & manual accounts, ZUGFeRD/XRechnung e-invoices & inventory, dunning/OPOS, fixed assets/AfA, cash book/Z-Bon, comments/activity/notifications, cost centers `KOST1`, VAT return prep/ERiC checks, trial balance, preliminary BWA/P&L/EÜR reports (not annual accounts), summarized payroll journals, and DATEV export). Protected by server-enforced preview gates (no bank transfers, no ELSTER filing). Included in every paid plan from 9 €/month net (plus 7-day free trial).

Diese Extension steht unter der [MIT-Lizenz](LICENSE). Die Lizenz betrifft die Dateien dieses Pakets. Sie erteilt keine Rechte am gehosteten bimetrics-Backend und ersetzt keine Vereinbarung für den bimetrics-Dienst.
