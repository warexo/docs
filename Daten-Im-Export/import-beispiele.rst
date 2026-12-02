CSV-Import vorbereiten und kontrollieren
########################################

CSV-Dateien sind Tabellen im Textformat. Damit Warexo beim
Import vorhandene Datensätze findet, muss der Primärschlüssel
eindeutig sein. Bei Artikeln eignet sich beispielsweise die
Artikelnummer.

Artikelstammdaten
~~~~~~~~~~~~~~~~~

:download:`Beispieldatei Artikel </_static/imports/beispiel-artikel.csv>`

#. Öffnen Sie :menuselection:`Systemverwaltung --> Im-/Export --> CSV-Import`.
#. Legen Sie einen Import für Artikel an und wählen Sie die
   Datei für den Upload.
#. Konfigurieren Sie das Semikolon als Feldtrennzeichen und
   UTF-8 als Zeichenkodierung.
#. Wählen Sie als WAWI-Primärschlüssel die Artikelnummer.
#. Ordnen Sie die Spalten Artikelnummer, Titel und EAN den
   entsprechenden Datenfeldern zu. Die Datei enthält bewusst
   fiktive Artikelnummern und keine realen EANs.
#. Wenn Sie vorhandene Artikel lediglich abgleichen wollen,
   setzen Sie :guilabel:`Nur aktualisieren (Datenabgleich)`.

Prüfen Sie, welche Werte bereits vorhanden sind und welche
überschrieben werden. Verwenden Sie die Option
:guilabel:`Daten vor dem Import löschen` nicht für einen
gewöhnlichen Stammdatenabgleich.

Bestand buchen
~~~~~~~~~~~~~~

:download:`Beispieldatei Lagerbewegung </_static/imports/beispiel-lagerbewegung.csv>`

Diese Datei enthält Artikelnummern und Mengen für
Lagerbuchungen. Ein positiver Wert entspricht einer
Einbuchung, ein negativer Wert einer Ausbuchung.

Verwenden Sie dazu die CSV-Lagerbuchung unter
:doc:`/Wareneingang/Bestand/lagerbuchungen` und wählen Sie
den tatsächlich betroffenen Lagerplatz.
Ein Bestandswert für eine Inventur ist etwas anderes als
eine Bewegungsmenge: Soll ein Bestand von zwölf auf zehn
korrigiert werden, ist die Differenz minus zwei, der erfasste
Ist-Bestand in der Inventur aber zehn.

Bestellpositionen importieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:download:`Beispieldatei Positionen </_static/imports/beispiel-bestellpositionen.csv>`

Für Bestellungen, Angebote und Bestellpositionen gibt es
eigene Importtabellen. Die Datei enthält eine externe
Bestellkennung, Artikelnummer und Menge als Ausgangsdaten.

Bei der Konfiguration müssen Sie den zugehörigen Auftrag
eindeutig ermitteln und die Artikelnummer der Position dem
richtigen Produkt zuordnen. Die Beispieldatei ist kein
fertiges Warexo-Import-Schema. Für die Bearbeitung bereits
vorhandener Aufträge ist insbesondere zu prüfen, ob
Positionen neu angelegt, ergänzt oder ersetzt werden sollen.

Wenn sich alle Positionen auf ein einzelnes bereits
angelegtes Angebot beziehen, verwenden Sie stattdessen
das Widget :guilabel:`CSV-Datei importieren`. Ein passendes
Schema und die Anleitung finden Sie unter
:doc:`/Auftragsbearbeitung/angebotspositionen-csv`.

Weitere Importmöglichkeiten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Auswahl der Tabellen umfasst unter anderem
Produktmedien, Produktzubehör, Kategorie-Zubehör,
Verkaufskonditionen, Lagerkonditionen und Buchungen.
Verwenden Sie die Tabelle, die den zu ändernden Datensatz
tatsächlich beschreibt.

Siehe :doc:`csv-import` und :doc:`import-schemas`.
