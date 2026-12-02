CHECK24
#######

Die CHECK24-Anbindung erstellt einen CSV-Angebotsfeed
mit Artikeldaten, Preisen und verfügbaren Mengen und
übernimmt Bestellungen des Marktplatzes.

Plugin einrichten
~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Check24 Plugin`.

* Hinterlegen Sie :guilabel:`FTP Host`, :guilabel:`FTP Port`,
  :guilabel:`FTP Benutzer` und :guilabel:`FTP Passwort`
  entsprechend den Angaben für Ihr Händlerkonto.
  Für eine Verbindung über SSH steht die Option
  :guilabel:`FTP über SSH nutzen` zur Verfügung. Bei
  schlüsselbasierter Einrichtung können die Dateipfade
  für den privaten und öffentlichen SSH-Schlüssel
  hinterlegt werden.
* Unter :guilabel:`Bilder-URL (URL muss mit web/uploads verknüpft sein)`
  tragen Sie die erreichbare Basis-URL für Artikelbilder
  ein. Prüfen Sie auch die Optionen für Shop-URLs,
  Spaltenbezeichnungen und Artikelattribute.
* Mit :guilabel:`Max. Lagerbestand pro Artikel` begrenzen
  Sie die exportierte Menge. Unter
  :guilabel:`Lieferzeit Anzeigetext wenn Artikel auf Lager`
  können Sie einen Anzeigetext hinterlegen.
* Legen Sie :guilabel:`Bestellnummernkreis` und
  :guilabel:`Versandart` für importierte Aufträge fest.
  Der :guilabel:`Preisaufschlag (%)` beeinflusst die
  exportierten Angebotspreise.

Pflegen Sie die
:doc:`CHECK24-Artikeleinstellungen </Artikelpflege/produkte/vertriebskanaele/check24>`.
Zugangsdaten und private Schlüssel sollten nur den
zuständigen Administratoren zugänglich sein.

Angebotsfeed erzeugen
~~~~~~~~~~~~~~~~~~~~~

In der Plugin-Ansicht stehen die Aktionen
:guilabel:`Alle Artikel an Check24 senden` und
:guilabel:`Artikel in Check24 aktualisieren` zur Verfügung.
Bei einem vollständigen Export wird die Datei im
Hintergrund erzeugt. Die Plugin-Ansicht zeigt den
Fortschritt bzw. einen Fehler sowie den
:guilabel:`Link zum Angebotsfeed` an.

Kontrollieren Sie einen Artikel im Feed, bevor Sie
die Datei für den Marktplatz freigeben. Prüfen Sie
Artikelnummer, Bestand, Preis, Bilder und Versanddaten.
Die Erstellung einer CSV-Datei bestätigt noch nicht,
dass der Marktplatz sie übernommen hat.

Bestellungen importieren
~~~~~~~~~~~~~~~~~~~~~~~~

Über :guilabel:`Bestellungen importieren` in den
Plugin-Einstellungen können Sie den Import starten.
Prüfen Sie im ersten übernommenen Auftrag, ob
Artikel, Mengen, Preise und Versandart stimmen.

Für den regelmäßigen Import und Export stehen im
Plugin die Befehle unter :guilabel:`Bestellimport Cron Url`
und :guilabel:`Artikelexport/Bestandsabgleich Cron Url`
bereit. Siehe :doc:`/System/hintergrundjobs`.

Wenn ein Vorgang fehlschlägt, verwenden Sie
:guilabel:`Log ansehen`. Prüfen Sie die Verbindung,
die Artikelzuordnung und ob für den aktiven Mandanten
ein aktueller Feed erzeugt wurde.

Siehe :doc:`/Vertriebskanaele/arbeitsablauf`.
