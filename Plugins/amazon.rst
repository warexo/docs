Amazon
######

Mit dem Amazon-Plugin können Sie Produkte abgleichen, Bestellungen
übernehmen und Bestands- sowie Versanddaten übertragen. Die neuere
Anbindung verwendet die Selling Partner API (SP-API). Frühere
Anleitungen zur MWS-Autorisierung sind dafür nicht geeignet.

Verbindung einrichten
~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie das Amazon-Plugin.

Für die SP-API stehen unter Zugangsdaten folgende Felder bereit:

* :guilabel:`SP-API verwenden`
* :guilabel:`Händler-ID`
* :guilabel:`Client-ID`
* :guilabel:`Client-Sicherheitsschlüssel`
* :guilabel:`Refresh-Token (Aktualisierungstoken)`
* :guilabel:`Marktplatz-ID` und die IDs der verwendeten Länder.

Verwenden Sie die für Ihr Händlerkonto autorisierten Zugangsdaten.
Die App benötigt die Berechtigungen für die gewünschten Funktionen.
Der Zugriff auf bestimmte Bestelldaten und Rechnungsfunktionen
hängt von diesen Berechtigungen ab.

Prüfen Sie aktive Länder, Währung und Marktplatzzuordnung.
Seit den Änderungen vom November 2026 ist auch Irland
als Verkaufskanal berücksichtigt.

Artikel abgleichen
~~~~~~~~~~~~~~~~~~

Weisen Sie den Artikel dem richtigen Kanal zu und ergänzen Sie die
:doc:`Amazon-Artikelfelder </Artikelpflege/produkte/vertriebskanaele/amazon>`.
Prüfen Sie Artikelnummer, EAN bzw. ASIN, Varianten, Preise
und Pflichtdaten.

Unter :menuselection:`Produkte --> Verkaufskanäle --> Amazon`
finden Sie den Produktdatenabgleich. Prüfen Sie dort die Zuordnung
und Exportfehler. Bei einer fehlerhaften Zuordnung steht die Aktion
:guilabel:`Artikel erneut anhängen` zur Verfügung. Kontrollieren Sie
danach, ob die richtige SKU und das gewünschte Angebot verknüpft sind.

Bestellungen und Versand
~~~~~~~~~~~~~~~~~~~~~~~~

Richten Sie Bestellnummernkreis und regelmäßige Import-
und Exportjobs ein. Klären Sie, welche bereits existierenden
Bestellungen übernommen werden sollen.

Öffnen Sie einen importierten Auftrag und prüfen Sie
Marktplatz, Adresse, Artikelzuordnung, Zahlung und Versandart.
Fehlende Adressdaten dürfen nicht durch Vermutungen ergänzt werden.

Nach dem tatsächlichen Versand werden die Daten über die
eingerichtete Schnittstelle weitergegeben. Auch Teillieferungen
können seit den Änderungen 2026 an Seller Central gemeldet werden.

FBA-Aufträge dürfen nicht als gewöhnliche eigene Lagerentnahme
bearbeitet werden, wenn Amazon die Ware bereits verschickt hat.
Für FBA gibt es gesonderte Importeinstellungen.

Rechnungen und Bewertung
~~~~~~~~~~~~~~~~~~~~~~~~

Mit :guilabel:`Amazon-Rechnungen importieren` können entsprechende
Rechnungsdaten übernommen werden. Die Option
:guilabel:`Rechnungen an Amazon exportieren (eingeschränkte Rollen sind benötigt!)`
betrifft den Upload aus Warexo. Prüfen Sie, welches System
die Rechnung erstellt.

Für Bewertungsaufforderungen stehen ein Startdatum und die
Anzahl der Tage nach dem Versand zur Verfügung.

Fehler beheben
~~~~~~~~~~~~~~

Prüfen Sie den aktiven Mandanten, Marktplatz und die
gültigen Zugangsdaten. Bei Artikelproblemen prüfen Sie die
Kanalzuordnung und Meldung im Produktdatenabgleich.
Da manche Vorgänge im Hintergrund laufen, ist zunächst der
Status des letzten Exports zu kontrollieren.

Siehe :doc:`/Vertriebskanaele/arbeitsablauf`.
