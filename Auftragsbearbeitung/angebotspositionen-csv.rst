Angebotspositionen aus einer CSV-Datei übernehmen
#################################################

Wenn ein Kunde Ihnen eine Liste mit Artikelnummern und
Mengen geschickt hat, können Sie die Positionen in ein
vorhandenes Angebot importieren. Sie benötigen dazu
ein CSV-Import-Schema für Bestellpositionen.

Schema einrichten
~~~~~~~~~~~~~~~~~

:download:`CSV-Import-Schema </_static/imports/angebotspositionen.json>`

Öffnen Sie :menuselection:`Systemverwaltung --> Im-/Export --> CSV-Import`
und wählen Sie :guilabel:`CSV Import Schema importieren`.
Importieren Sie die Vorlage und kontrollieren Sie die
Konfiguration.

Alternativ legen Sie einen neuen Import mit folgenden
Einstellungen an:

* Tabelle: :guilabel:`Bestellpositionen`
* Upload benutzen: ja
* Nur aktualisieren: nein
* Daten vor dem Import löschen: nein
* CSV-Feldtrennzeichen: Semikolon
* CSV-Zeichenkodierung: UTF-8
* WAWI-Feld als CSV-Primärschlüssel: ``Sku``

Die Felder sind folgendermaßen zugeordnet:

.. list-table::
   :header-rows: 1
   :widths: 35 35 30

   * - CSV-Feld
     - WAWI-Feld
     - WAWI-Zuordnungsfeld
   * - Artikelnummer
     - ``Sku``
     -
   * - Artikelnummer
     - ``Product``
     - ``sku``
   * - Menge
     - ``Quantity``
     -

Die Zuordnung zum Angebot ergänzt das Angebotswidget
beim Import automatisch. Aktivieren Sie das Schema erst
nach der Kontrolle. Verwenden Sie es nur über das Widget,
nicht als regelmäßig laufenden Hintergrundimport.

Positionen importieren
~~~~~~~~~~~~~~~~~~~~~~

:download:`Beispiel-CSV </_static/imports/beispiel-angebotspositionen.csv>`

#. Öffnen Sie ein neu angelegtes und gespeichertes Angebot,
   das noch keine Positionen enthält.
#. Ersetzen Sie die Beispielartikelnummern in der Datei durch
   vorhandene, eindeutige Artikelnummern. Verwenden Sie pro
   Artikel eine Zeile mit der gesamten gewünschten Menge.
#. Öffnen Sie im Angebot das Widget
   :guilabel:`CSV-Datei importieren`.
#. Wählen Sie unter :guilabel:`CSV-Import` die zuvor
   eingerichtete Vorlage und unter :guilabel:`Datei`
   die CSV-Datei.
#. Starten Sie den Import. Kontrollieren Sie anschließend
   Artikel, Mengen, Einzelpreise, Steuerbeträge und Gesamtsumme.

Wenn das Schema nicht zur Auswahl steht, prüfen Sie,
ob es aktiv ist, zum Mandanten gehört und die Tabelle
Bestellpositionen verwendet. Wird das Widget nicht
angezeigt, prüfen Sie die Formularansicht und die
Widget-Berechtigungen.

.. attention::

   Der Import ergänzt die Zuordnung zum aktuellen Angebot.
   Ohne Preisfeld im Schema ermittelt Warexo die Preise
   anhand der hinterlegten Artikel- und Kundenkonditionen,
   auch für bereits vorhandene Positionen. Verwenden Sie
   die Vorlage daher nicht ungeprüft für bestehende
   Kundenbestellungen oder bereits kalkulierte Angebote.
   Positionen mit fehlender Menge in der Datei werden
   übersprungen.

Die Vorlage ist aus dem aktuellen Importcode abgeleitet.
Ein Importlauf in einer Warexo-Installation wurde nicht
durchgeführt.

Weitere Informationen: :doc:`angebote-anlegen` und
:doc:`/Daten-Im-Export/csv-import`.
