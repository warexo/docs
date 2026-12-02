Offene Rechnungen und Mahnwesen
###############################

Das integrierte Mahnwesen hilft Ihnen, offene Rechnungen mit
vereinbarten Zahlungsfristen zu bearbeiten. Das Plugin
:guilabel:`Rechnung` enthält die Einstellungen für die Mahnstufen.

Vorbereitung
~~~~~~~~~~~~

#. Kontrollieren Sie Ihre :doc:`/System/zahlungsarten` und
   hinterlegte Zahlungsziele.
#. Richten Sie die Fristen und gegebenenfalls Mahngebühren im
   Plugin :guilabel:`Rechnung` ein.
#. Überprüfen Sie die Vorlagen für Mahnungen und die
   zugehörigen Textbausteine.
#. Richten Sie die gewünschten Workflow-Ereignisse für die
   Mahnstufen ein. Der vorgesehene Cronjob führt die regelmäßige
   Prüfung aus.

Details zu den Plugins und Einstellungen finden Sie unter
:doc:`/Plugins/rechnungen-mahnwesen`.

Offenen Betrag prüfen
~~~~~~~~~~~~~~~~~~~~~

Gehen Sie vor einer Mahnung in den betreffenden Auftrag und
kontrollieren Sie das Rechnungsdatum, Zahlungsziel und die
erfassten Zahlungen. Berücksichtigen Sie Rechnungskorrekturen
und Teilzahlungen. Wenn der Kunde beispielsweise von 100 Euro
bereits 40 Euro bezahlt hat, prüfen Sie die verbleibenden 60 Euro
anstatt den ursprünglichen Betrag zu mahnen.

Die Liste unter :menuselection:`Buchhaltung --> Mahnungen`
dient der Übersicht über die entstandenen Mahnvorgänge.
Stimmen Sie bei wiederholter Mahnung die bisherige Historie,
den aktuellen Zahlungseingang und mögliche Rückfragen mit dem
zuständigen Mitarbeiter ab.

.. attention::

   Automatische Mahnungen können E-Mails an Kunden auslösen.
   Bei übernommenen Altaufträgen sollten Sie den Startzeitpunkt
   des Mahnwesens und die Richtigkeit der Zahlungsdaten besonders
   sorgfältig prüfen.
