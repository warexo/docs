Lagerplatzinventur im WMS
#########################

Bei einer Lagerplatzinventur zählen Sie alle Artikel, die sich tatsächlich
auf einem bestimmten Lagerplatz befinden. Die Differenz zwischen dem
erfassten Ist-Bestand und dem Soll-Bestand dient der Bestandskorrektur.

Inventur durchführen
~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :guilabel:`Inventur` auf der WMS-Startseite.
#. Scannen Sie den Lagerplatz oder wählen Sie ihn über die Lupe. Warexo
   legt eine Inventur für diesen Platz an oder übernimmt ihn in eine
   bereits laufende Gesamtinventur. Der Lagerplatz wird dafür gesperrt.
#. Zählen Sie die vorhandenen Artikel und erfassen Sie sie per Scan oder
   Artikelsuche unter :guilabel:`Ist-Bestand`.
#. Prüfen Sie die erfassten Mengen. Bei seriennummern- oder MHD-pflichtigen
   Artikeln müssen Sie die entsprechenden Angaben ebenfalls erfassen.
#. Vergleichen Sie den Ist-Bestand mit der Liste unter
   :guilabel:`Soll-Bestand`.
#. Drücken Sie :guilabel:`Inventur buchen` und bestätigen Sie die Abfrage.

Wenn eine Gesamtinventur läuft, heißt die Schaltfläche stattdessen
:guilabel:`Als inventarisiert buchen`. Sie erfassen damit den jeweiligen
Lagerplatz innerhalb der Gesamtinventur. Schließen Sie die Gesamtinventur
anschließend in der Warenwirtschaft ab.

.. warning::

   Artikel, die laut System auf dem Lagerplatz liegen, aber nicht im
   Ist-Bestand erfasst wurden, gelten als Fehlbestand mit Menge null.
   Buchen Sie eine Inventur ohne erfasste Artikel nur, wenn der Lagerplatz
   tatsächlich leer ist.

Inventur abbrechen
~~~~~~~~~~~~~~~~~~

Über :guilabel:`Inventur löschen` können Sie die aktuelle Erfassung
abbrechen. Überprüfen Sie bei einer laufenden Gesamtinventur den Status
des Lagerplatzes auch in der Warenwirtschaft.

Wenn noch eine offene Inventur oder nicht abgeschlossene Picklisten
für den Lagerplatz vorliegen, kann eine neue Inventur nicht gestartet
werden. Klären Sie zunächst den vorherigen Vorgang.

Für eine artikelbezogene Bestandskorrektur verwenden Sie die rollende
Inventur in der :doc:`bestandsuebersicht`. Informationen zur Gesamtinventur
und zum CSV-Verfahren finden Sie unter
:doc:`/Wareneingang/Bestand/inventuren`.
