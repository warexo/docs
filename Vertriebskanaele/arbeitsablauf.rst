Vertriebskanal einrichten und betreiben
#########################################

Legen Sie zuerst fest, welche Daten Warexo verwaltet und welche
Informationen das Fremdsystem liefert. Ein in Warexo gepflegter
Bestand kann beispielsweise an mehrere Shops exportiert werden,
während deren Bestellungen übernommen werden.

Verbindung und Zuordnung
~~~~~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
   und konfigurieren Sie die Schnittstelle.
#. Prüfen Sie die Vertriebskanäle unter
   :menuselection:`Systemverwaltung --> Schnittstellen --> Vertriebskanäle`.
   Die Zuordnung zum Mandanten muss stimmen.
#. Ordnen Sie dem Kanal die gewünschten Artikel zu.
   Siehe :doc:`/Artikelpflege/produkte/vertriebskanaele/vertriebskanaele`.
#. Hinterlegen Sie die zum Fremdsystem passenden Zahlungs- und Versandarten.
#. Kontrollieren Sie Bestellnummernkreise, Preise, Währungen und Lagerverfügbarkeit.

Die einzelnen Anbindungen unterscheiden sich im Funktionsumfang.
Ein Import der Stammdaten ist nicht dasselbe wie der Export
von Artikeln und Angeboten.

Ersten Artikel übertragen
~~~~~~~~~~~~~~~~~~~~~~~~~

Wählen Sie einen Artikel, dessen Daten und Zuordnung Sie gut
kennen. Prüfen Sie Titel, Artikelnummer, EAN, Varianten, Medien,
Kategorie, Preis und Bestand.

Bei Marktplätzen kommen je nach Kategorie weitere Angaben
hinzu: Hersteller, Sicherheitshinweise, GPSR-relevante
Informationen oder Versandprofile. Verwenden Sie die
vom jeweiligen Kanal vorgesehenen Felder.

Kontrollieren Sie nach der Übertragung den zugeordneten Artikel,
den Status bzw. die Fehlermeldung im Produktdatenabgleich
und das Ergebnis im Zielsystem. Ein gestarteter Export muss
nicht sofort angenommen werden.

Bestellungen übernehmen
~~~~~~~~~~~~~~~~~~~~~~~~

Klären Sie, ab welchem Zeitpunkt Warexo die Bestellbearbeitung
übernimmt. Verwenden Sie den für die Anbindung vorgesehenen
Importzeitpunkt und Bestellnummernkreis, soweit konfigurierbar.

Prüfen Sie nach dem Import:

* Die Artikel einschließlich Varianten und Mengen.
* Rechnungs- und Lieferadresse.
* Zahlungsart, Zahlungsstatus, Versandart und Versandkosten.
* Externe Bestellnummer und Vertriebskanal.

Bearbeiten Sie den Auftrag wie unter
:doc:`/Auftragsbearbeitung/auftraege-bearbeiten` beschrieben.
Nach dem Versand kontrollieren Sie, ob Trackingnummer und
Versandbestätigung in das Fremdsystem übernommen wurden.

Regelmäßiger Abgleich
~~~~~~~~~~~~~~~~~~~~~

Richten Sie die in der Plugin-Oberfläche angebotenen
Hintergrundjobs oder Crons ein. Bei ausbleibenden Importen
prüfen Sie zuerst, ob diese laufen und welche Meldungen entstehen.

Wenn Artikel auf einem Marktplatz nicht verfügbar sind, prüfen Sie
Kanalzuordnung, Aktivstatus, verfügbaren Bestand und letzten
Exportstatus. Wiederholen Sie nicht die vollständige Übertragung,
wenn nur ein einzelner Datensatz betroffen ist.
