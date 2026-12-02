# Warexo-Handbuch: Bestandsaufnahme und Arbeitsplan

Stand: 2. Dezember 2026 · Interner Plan, kein Teil des veröffentlichten Handbuchs.

## Ausgangslage

Vor der WMS-Ergänzung bestand das Handbuch aus 134 RST-Dateien, davon 111 Inhaltsseiten ohne Index. Die API, Datenimporte, ausgewählte Plugins und Teile der Auftragsbearbeitung wurden zuletzt erweitert. Für andere Bereiche gibt es nur kurze Feldbeschreibungen oder einzelne Hinweise in den Release Notes.

Der Abgleich in dieser Bestandsaufnahme beruht auf den beiden Repositories `warexo-docs` und `aggrowawi`. Maßgeblich sind das Hauptmenü in `src/Aggrosoft/WAWIBundle/Menu/Builder.php`, die Formular- und Serviceklassen, die WMS-Oberfläche und die Release Notes von März und November 2026. Eine vollständige Prüfung aller Mandantenoptionen, Plugins und kundenspezifischen Formulare steht noch aus.

### Konkrete Schwachstellen

- Vor dieser Ergänzung gab es keine zusammenhängende WMS-Anleitung. Die Release Notes erwähnten die Funktionen, erklärten aber nicht ihre Bedienung.
- Das Handbuch beginnt mit einer alphabetisch durch das Sphinx-Glob sortierten Kapitelliste. Es fehlt ein Einstieg für jemanden, der gerade einen Mandanten eingerichtet hat und erstmals einen Auftrag abwickeln möchte.
- Die Kapitel orientieren sich teils an Menübereichen, teils an Funktionen, teils an Plugins. Rechnungen liegen beispielsweise unter „Auftragsbearbeitung“, in der Oberfläche jedoch unter „Buchhaltung“.
- Picklisten haben keinen eigenen Artikel. Die vorhandene Seite zu Kommissionierungsarten erklärt die Logistikverfahren, nicht das Anlegen und Bearbeiten von Picklisten in Warexo.
- Die Seite `How-To/amazon-import.rst` besteht nur aus „weggefallen“. `Wareneingang/Bestand/warenbewegung.rst` umfasst nur 59 Wörter. Die Benutzerverwaltung kündigt eine Anleitung zu Widget-IDs an, die dort noch fehlt.
- Neuere Funktionen wie der Formular Assistent, Produktionsaufträge, XRechnung (CII) und Mirakl sind ganz oder überwiegend in Release Notes oder technischen API-Texten beschrieben. Das reicht für die Einrichtung und tägliche Arbeit nicht aus.

### Technische Doku-Schulden

Vor der Überarbeitung erzeugte der strenge Sphinx-Build Warnungen wegen fehlender Downloads, eines leeren Artikels, RST-Formatierung und veralteter Theme-Optionen. Die ursprünglichen Ursachen wurden im Rahmen der technischen Bereinigung bearbeitet.

- Zwei Download-Dateien fehlen: `_static/imports/Bestellpositionen.json` und `_static/reports/Newsletterabonnenten-nach-Anmeldung.json`.
- Die Seite `How-To/amazon-import.rst` hat keinen Titel und erzeugt Navigationswarnungen.
- In Connector-, Shopware-, POS-, Release-Notes- und Lieferantenvariablen-Seiten gibt es RST-Formatierungsfehler. Ein API-Beispiel ist kein gültiges JSON.
- Sphinx meldet veraltete beziehungsweise nicht unterstützte Theme-Optionen.

Die ursprünglichen Dateien wurden nicht wiedergefunden. Für das Angebotswidget steht inzwischen ein neues, aus dem Importcode abgeleitetes Schema mit CSV-Beispiel bereit. Der alte Newsletter-Report wird nicht als Einwilligungsnachweis nachgebaut; stattdessen ist die Auswertung der synchronisierten Newsletter-Gruppe beschrieben.

## Priorisierter Arbeitsvorrat

P0: blockiert häufige Abläufe oder kann zu sachlich falschen Buchungen und Fehlkonfigurationen führen.
P1: wichtig für Einrichtung, Administration und regelmäßige Arbeit.
P2: ergänzende Referenz oder seltener genutzter Funktionsbereich.

Welche Lücken im Alltag besonders häufig Probleme verursachen, sollten wir zusätzlich anhand der Supportfälle prüfen. Die Prioritäten beruhen vorerst auf dem Code- und Dokuabgleich.

| Priorität | Bereich | Was fehlt oder geprüft werden muss | Ergebnis / Abnahme |
| --- | --- | --- | --- |
| P0 | WMS | Zugang, Scanner, Wareneingang, Ein-/Aus-/Umbuchung, Inventur, Artikelentnahme, Kommissionierung, Pickprofile | Grundanleitungen in `WMS/` erstellt; Abläufe mit der Implementierung abgleichen |
| P0 | Einstieg & Ersteinrichtung | Ersten Mandanten, Benutzer, Steuern, Zahlungs- und Versandarten, Lager, Artikel und Vertriebskanal einrichten | Durchgehende Beispielanleitung bis zu einem vollständig abgewickelten Auftrag |
| P0 | Picklisten und Versand | Pickliste erstellen, virtuell/physisch, Bestandsreservierung, Packboxen, Teilentnahme, Teillieferung, Versandlabel, Fehler bei Versand | Szenarien für Einzel-, Sammel- und Boxenkommissionierung; klare Trennung von WMS und Hauptoberfläche |
| P0 | Lager und Einkauf | Lagerplatztypen, Reservierungen, Klärplätze, Standard-Lagerplätze, Meldebestand, Bestellvorschläge, offene Lieferantenbestellung, Überbuchung, Inventurkorrektur | Beispiele für 10 Stück mit Teilwareneingang, Umbuchung, Reservierung und Korrektur; Abgleich mit den 2026er Änderungen |
| P0 | Angebote, Aufträge, Retouren | Bestehende Anleitungen überarbeiten; Auftragsstatus, Bezahlung, Aufteilung, Materialretouren, Storno, Erstattung, Rückbuchung, Aufgaben | Fallbeispiele vom Angebot bis zur Rechnung sowie Teilretoure und Storno; Auswirkungen auf Bestand und Zahlung erklären |
| P0 | Rechnungen und E-Rechnung | Rechnungserstellung, Sperren, Korrekturen, Mahnungen, XRechnung (CII) und Kundenfelder; Zusammenhang mit DATEV | Anwendungsbeispiele für Rechnung, Rechnungskorrektur und E-Rechnung; keine unbelegte Aussage über rechtliche Konformität |
| P1 | Automatisierung | Ereignisse und Aktionen sind nur auszugsweise beschrieben; Bedingungen, Twig-Kontext, Reihenfolge, Test und Fehlersuche fehlen | Katalog je Entität aus `Workflow*Service.php` und Ereignissen erstellen; mindestens drei nachvollziehbare Beispiele (Versand, Bestandsänderung, Benachrichtigung) |
| P1 | Formular Assistent | Formulare, Widgets, Felder, Grids, Filter, Aktionen, WMS-Einbindung, Suchindex und benutzerdefinierte Tabellen | Anleitung zur Anpassung einer Liste und eines Formulars; Unterschiede zwischen Standard und mandantenspezifischer Konfiguration kenntlich machen |
| P1 | Benutzer und Mandanten | Gruppen, Objektgruppen, Rechte, 2FA, Mandantenwechsel, Mandantenoptionen, Rollenbeispiele | Rechte für Lager, Verkauf und Buchhaltung am Berechtigungsmodell erklären; veraltete Feldbeschreibungen ersetzen |
| P1 | Vertriebskanäle | Shopware/Amazon/eBay/OTTO/Kaufland aktualisieren; Mirakl, Shopify und eigene API-Vertriebskanäle prüfen; GPSR, Datenabgleich, Fehler, Auftragsimport, Bestandsexport | Für jede unterstützte Anbindung Voraussetzungen, Konfiguration, Datenfluss, erster Import/Export und typische Fehlermeldungen |
| P1 | Zahlungsabgleich | Bank (HBCI, CAMT, CSV), PayPal, Klarna, Amazon Pay, Mollie, Stripe, PayOne; Zuordnung, Doppelzahlung, Erstattung | Beispiel zum Zuordnen einer Zahlung, Import einer Bankdatei und Korrigieren einer falschen Zuordnung |
| P1 | Buchhaltung und Kreditorenverwaltung | Kontenrahmen, Kontenbuchungen, Kostenstellen, Verbindlichkeiten, Eingangsrechnungen, Gutschriften, Provisionen, Kommissionsverträge | Eigene Kapitel entsprechend den Menüs; Abgleich mit DATEV- und Rechnungsanleitungen |
| P1 | Versanddienstleister | Bestehende DHL-/DPD-/GLS-/Hermes-Anleitungen aktualisieren; DHL Express, FedEx und UPS prüfen; Labelstorno, Retourenlabel, Zoll, Gefahrgut | Pro unterstütztem Dienstleister Einrichtung, erforderliche Daten, Labelerzeugung, Storno und bekannte Einschränkungen |
| P1 | Systembetrieb | Versions- und Installationshinweise, Updates, Backups und Wiederherstellung, Hintergrundjobs, Crons, Druck und Mail, Listener, Protokolle | Installationsanleitung am vorhandenen Stand abgleichen, Support- und Wiederherstellungsablauf beschreiben; keine Zugangsdaten oder Kundendaten in Beispielen |
| P1 | Artikelstamm | Varianten, Sets, Materialien, Medien, Preise, Lieferantenkonditionen, Seriennummern und MHD, EAN, Lizenzen | Artikeltypen mit konkreten Beispielen; Auswirkungen auf Verkauf, Lager und Exporte erläutern |
| P1 | Datenimport und Reporting | CSV-Importe und Reports sind vorhanden, aber neue Schemas, Filter und konkrete Importfehler müssen geprüft werden | Beispieldateien für Artikel, Bestand und Bestellung; Abgleich der API-Aktionen mit dem aktuellen Stand, ohne vorhandene API-Referenz zu duplizieren |
| P2 | Produktion | Menü „Produktionsaufträge“ und „Material-Picklisten“, Materialbedarf, Erfassung und Lagerfolgen | Beispielproduktion vom Materialbedarf bis zur Einbuchung des Endartikels |
| P2 | POS | Einrichtung und tägliche Verwendung aktualisieren, Gutscheine/Guthaben, Kassenberichte, Kassenbuch, aktuelle Zahlungsoptionen | Ein zusammenhängender Tagesablauf einschließlich Abschluss und Korrektur |
| P2 | Kunden und Kommunikation | Kundengruppen, Adressen, Textbausteine, Mailprotokoll, Aufgaben/Ticketsystem, zusätzliche Kundenfelder | Anleitung für Kundendaten, E-Mail-Vorlagen und Verarbeitung von Rückfragen |
| P2 | Spezialfunktionen | Abonnements aktualisieren, Guthabenkarten, Extranet, OpenAI-Prompts, DocuSign, Lizenzen und weitere optionale Plugins | Erst Verfügbarkeit und Lizenzumfang prüfen, dann je Funktion eine kurze praktische Anleitung |

## Vorgeschlagene Navigation

Die bisherigen URLs bleiben bestehen. Neue Einstiegsseiten und Querverweise ergänzen zunächst die bestehende Sphinx-Struktur. Bei einer späteren Umbenennung oder Verschiebung von Seiten müssen Weiterleitungen und externe Links geprüft werden.

1. Erste Schritte: Ersteinrichtung, erster Artikel, erster Auftrag.
2. Artikel und Vertrieb: Stammdaten, Preise, Shops und Marktplätze.
3. Einkauf und Lager: Lieferanten, Wareneingang, Bestände, Inventur, WMS.
4. Verkauf und Versand: Angebote, Aufträge, Picklisten, Versand, Retouren.
5. Finanzen: Rechnungen, Zahlungsabgleich, Buchhaltung, DATEV.
6. Weitere Arbeitsbereiche: POS, Produktion, Objekte und Kundenkommunikation.
7. Administration und Automatisierung: Mandanten, Rechte, Formulare, Workflows, Dokumente, Systembetrieb.
8. Entwickler-Referenz: API, Import-/Export-Schemas, Twig-Variablen und Integrationen.
9. Hilfe und Änderungen: häufige Fehler, Release Notes, Kontakt.

Die häufigen Arbeitsabläufe haben Vorrang vor dem Umbau der Navigation. Technische Referenzen bleiben von den Schritt-für-Schritt-Anleitungen getrennt.

## Bearbeitungsstand

- [x] WMS-Grundanleitungen und Querverweise
- [x] Ersteinrichtung und erster Auftrag
- [x] Lager und Einkauf
- [x] Auftragsbearbeitung, Picklisten und Versand
- [x] Rechnungen und Buchhaltung
- [x] Automatisierung und Administration
- [x] Schnittstellen und Plugins
- [x] Artikelstammdaten, Import und Reporting
- [x] P2-Funktionsbereiche
- [x] Navigation und bestehende Build-Warnungen

Die Überarbeitung erfolgt anhand des aktuellen Quellcodes und der bestehenden Dokumente. Nach Abstimmung gehören Anwendungstests, Testinstanzen und neue Screenshots nicht zum Auftrag. Offene fachliche Details werden hier vorgemerkt statt vermutet.

## Ablauf der Überarbeitung

- **Erste Etappe:** WMS veröffentlichungsreif machen, P0-Lücken bei Picklisten, Lager, Auftragsabwicklung und E-Rechnung angehen. Die vorhandenen Texte jeweils am aktuellen Menü und am Quellcode prüfen.
- **Zweite Etappe:** Ersteinrichtung und Navigation verbessern. Automatisierung, Formular Assistent und Administration so dokumentieren, dass ein Administrator sie selbst konfigurieren kann.
- **Dritte Etappe:** Integrationsanleitungen und Buchhaltung ausbauen. Bei Plugins zuerst klären, welche aktuell unterstützt werden. Danach die P2-Themen abarbeiten.
- **Dauerhaft:** Bei jeder neuen sichtbaren Funktion und jeder geänderten Bedienung die passende Handbuchseite ergänzen. Release Notes verlinken auf die Anleitung, statt deren einzige Fundstelle zu bleiben.

## Prüfkriterien für jede neue oder überarbeitete Seite

- Einstieg aus Sicht der Aufgabe: Was möchte der Leser erledigen und welche Voraussetzungen gelten?
- Tatsächliche Bezeichnungen von Menüs, Feldern und Schaltflächen; Menüpfade in Sphinx mit `:menuselection:`.
- Eine Anleitung, die bis zum Ergebnis führt, einschließlich der Auswirkungen einer Buchung, eines Versands oder einer Stornierung.
- Sonderfälle und bekannte Einschränkungen dort erklären, wo sie im Ablauf auftreten. Bei unklarer Funktion keine Vermutungen als Bedienungsanleitung veröffentlichen.
- Sachliche Sie-Anrede, kurze Absätze und Begriffe aus Warexo; Humanizer-DE als redaktioneller Schlussdurchgang, nicht als Quelle für fachliche Aussagen.
- Screenshots dort ergänzen, wo die Orientierung im Formular schwierig ist. Nur Testdaten verwenden und Bilder bei Oberflächenänderungen aktualisieren.
- Querverweise auf passende Voraussetzungen, Funktionen und Fehlerbehebung; keine doppelten Beschreibungen in mehreren Kapiteln.
- Sphinx-Build und interne Querverweise prüfen. Neue Warnungen beheben; bestehende separat erfassen.
- Bedienabläufe an der aktuellen Implementierung prüfen. Versionsabhängige oder Beta-Funktionen ausdrücklich kennzeichnen.

## Ergebnis nach Prioritäten

Alle drei Prioritätsstufen sind inhaltlich abgearbeitet. Die folgenden Seiten sind die zentralen Fundstellen der Umsetzung. Bestehende
URLs sind erhalten geblieben.

| Priorität | Arbeitsbereich | Ergebnis |
| --- | --- | --- |
| P0 | Einstieg | `Erste-Schritte/`: Einrichtung und erster vollständiger Auftrag |
| P0 | WMS, Lager, Einkauf | `WMS/`: acht Seiten; überarbeitete Lagerhaltung, Warenbewegungen, Klärplätze, Bestellvorschläge, Teillieferungen von Lieferanten, Reservierungen |
| P0 | Picklisten, Verkauf, Versand | `Auftragsbearbeitung/picklisten.rst`, überarbeitete Auftrags-, Retouren-, Teillieferungs- und Rechnungskorrekturanleitungen |
| P0 | Rechnungen | `Auftragsbearbeitung/rechnungen.rst`, `Buchhaltung/xrechnung.rst`, `Buchhaltung/mahnwesen.rst` |
| P1 | Automatisierung | `Automatisierung/`: Einrichtung, Bedingungen, Reihenfolge, drei Beispiele und Katalog der statisch definierten Ereignisse und Aktionen |
| P1 | Formulare, Rechte, Mandanten | `Formular-Assistent/`, `System/benutzerverwaltung.rst`, Mandantenoptionen und WMS-Zugriff |
| P1 | Kanäle und Versand | `Vertriebskanaele/`, `Versand/` sowie aktualisierte und neue Plugin-Anleitungen |
| P1 | Zahlungsabgleich, Buchhaltung | `Zahlungsabgleich/`, `Buchhaltung/`: Bank, Anbieter, Kontierung, Verbindlichkeiten, Provisionen und Verträge |
| P1 | Betrieb | `System/backups.rst`, `System/hintergrundjobs.rst`, Installation und Aktualisierung |
| P1 | Artikel und Daten | Artikeltypen, Lizenzen, Materialien, Medien, Konditionen; CSV-Beispiele, Reporting und API-Aktionen |
| P2 | Produktion und POS | `Produktion/` und überarbeitete POS-Abläufe einschließlich Guthaben |
| P2 | Kunden und Spezialfunktionen | `Kunden/`, `Spezialfunktionen/`, Abonnements, Extranet, AI Prompts und DocuSign |

## Grenzen der fachlichen Prüfung

Der Auftrag war ausdrücklich auf die Dokumentation beschränkt. Es wurden
keine Anwendungstests, Testinstallationen, neuen Bildschirmaufnahmen oder
Änderungen am Anwendungscode vorgenommen. Die folgenden Punkte sind
abhängig von der konkreten Installation oder externen Systemen:

- Scanner- und TSE-Modellkompatibilität: Die WMS-Tastatureingabe und die
  fest implementierten GS1-Erkennungsvarianten sind beschrieben,
  aber physische Geräte und kundenspezifische Etiketten wurden nicht getestet.
- Individuelle Formulare, DQL-/Twig-Ausdrücke, Suchindex-Initialisierung
  und API-Mappings: Die vorhandenen Konfigurationsfelder und belegbaren
  Beispiele sind dokumentiert. Mandantenspezifische Mappings und
  Suchindexbestände lassen sich ohne deren Konfiguration nicht abnehmen.
- Anbieterabhängige Freischaltung, Lizenzumfang und aktuelle Portalabläufe
  setzen die jeweilige Schnittstelle und die autorisierten Anbieterkonten voraus.
- Die ursprünglichen JSON-Dateien für Bestellpositionen und
  Newsletter-Abonnenten waren weder im Repository noch in dessen
  Git-Historie auffindbar. Das neu abgeleitete
  Schema für Angebotspositionen wurde auf JSON- und CSV-Konsistenz geprüft,
  nicht in einer Warexo-Installation importiert. Der alternative
  Newsletter-Gruppenreport enthält keinen Anmeldezeitpunkt und ersetzt
  keinen Einwilligungsnachweis.

## Nachprüfung weiterer Plugins

Für Adcell, Avocado, Swiss QR Bill, Arriva, GO! Express und Telecash
sind sowohl Einstellungen als auch eine zugehörige Verarbeitung im
Quellcode vorhanden. Die sechs Anleitungen unter `Plugins/` erläutern
die Einrichtung, den jeweiligen Arbeitsablauf und die Einschränkungen.
Sie sind auch aus den zugehörigen Fachkapiteln verlinkt.

Die Schnittstellen wurden anhand des Warexo-Codes geprüft, nicht mit
einem Anbieter-Konto. Die aktuelle anbieterseitige Freischaltung und
Vertragsvoraussetzungen bleiben daher offen.

Auch das Plugin Tastatur-Shortcuts hat konfigurierbare Buchstaben und
zugehörige Zugriffstasten in den Formularvorlagen. Die Anleitung
beschränkt sich auf diesen belegten Funktionsumfang; einzelne Aktionen
hängen von der verwendeten Formularansicht ab.


## Abschluss der Nachprüfung

Die ergänzende Prüfung hat auch die bislang knappen oder fehlenden
Anleitungen zu den folgenden Funktionen berücksichtigt. Die Fundstellen
sind in die normale Navigation und die jeweiligen Fachkapitel eingebunden.

| Bereich | Ergänzung |
| --- | --- |
| WMS | GS1-Feldreihenfolgen und Scannergrenzen in `WMS/einrichtung.rst`; DQL-Beispiel und Sortierung in `WMS/pickprofile.rst`; zusätzliches Angebotsformular (Beta) |
| Ersteinrichtung und System | `Erste-Schritte/dashboard.rst`, `System/stammdaten.rst`, `System/taxonomie.rst`, `System/wartung.rst` |
| Artikel und Einkauf | `Artikelpflege/ean-verwaltung.rst`, Herstellerinformationen (GPSR), Gefahrgut-Feldpflege, Mehrfachaktionen, `Auftragsbearbeitung/einkaufslisten.rst` |
| Formulare und Rechte | Eigene Artikelliste mit schreibgeschützten Spalten als Beispiel, Grid-Suchindex mit JSON-Aufbau, Widget-Kennungen und 2FA-Verwaltung |
| Schnittstellen | Sieben weitere Plugin-Seiten; konkrete CHECK24-Einrichtung, Shopify-Datenfluss, Beispiel für API-Response-Mapping und Seitennavigation |
| Finanzen und Kunden | Zahlungsanbieter und Cron-Abgleich, CSV-HBCI-Mapping, Provisionen, SEPA-Download und USt-IdNr.-Prüfung |
| Datenimport und Reports | Schema und Beispiel-CSV für das Angebotswidget, zugehörige Anleitung; Newsletter-Gruppenreport mit Abgrenzung zur Einwilligung |
| Spezialfunktionen | Extranet-Einrichtung, Menütypen, AI-Prompt-Konfiguration, DocuSign-Einstellungen und Grenzen der Standardoberfläche |

Die bei der Nachprüfung erkannten Unterschiede zwischen vorhandener
Einstellung und aktiver Verarbeitung sind in den Anleitungen vermerkt
(z. B. Mollie-Tracking im Cron und Authorization-Auswahl der
benutzerdefinierten API-Integration). Externe Angaben wurden nicht
als geprüfte Funktionen ausgegeben.

Alle P0-, P1- und P2-Themen sowie die nachträglich gefundenen
Dokumentationslücken sind damit bearbeitet, soweit sie anhand
der lokalen Implementierung sinnvoll beschrieben werden können.
Die oben abgegrenzten Prüfungen an Geräten, Installationen,
Anbieterkonten und Kundendaten bleiben davon getrennt.

### Technische Abnahme

- 201 RST-Seiten gegenüber 134 vor der WMS-Ergänzung.
- Alle 201 Seiten sind vom Handbuchindex aus über die Sphinx-Toctrees
  erreichbar; keine ursprüngliche RST-Seite wurde entfernt oder umbenannt.
- Vollständiger HTML-Neubuild mit `sphinx-build -E -a -b html -n -W --keep-going`
  erfolgreich, ohne Warnungen.
- JSON und Beispiel-CSV für das neue Angebotswidget sind syntaktisch
  und hinsichtlich der Feldzuordnung konsistent. Es wurden keine
  produktiven Daten importiert.
