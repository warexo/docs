Warenbewegungen nachvollziehen
##############################

Öffnen Sie :menuselection:`Wareneingang --> Bestand --> Warenbewegung`,
wenn Sie wissen möchten, warum sich der Bestand eines Artikels verändert
hat. Anders als die Sammelbuchungen zeigt diese Liste einzelne
Lagerbewegungen.

Eine Ware kann beispielsweise in einer Lieferantenbestellung eingebucht,
anschließend umgebucht und schließlich für einen Auftrag ausgebucht
werden. Jede Bewegung gehört zu einem konkreten Artikel und Lagerplatz.

Buchungsdetails lesen
~~~~~~~~~~~~~~~~~~~~~

Neben den Artikelinformationen und dem Buchungstyp helfen Ihnen diese
Mengen bei der Kontrolle:

:guilabel:`Menge`
    Die Menge der jeweiligen Bewegung.
:guilabel:`Restmenge`
    Die Restmenge der betreffenden Buchung.
:guilabel:`vorherige Restmenge`
    Die vorherige Restmenge.

Achten Sie auf den Lagerplatz, die Seriennummer oder Charge und den
Buchungsgrund, wenn mehrere Bewegungen zum selben Artikel existieren.

Eine Differenz untersuchen
~~~~~~~~~~~~~~~~~~~~~~~~~~

#. Suchen Sie in der Liste nach dem betreffenden Artikel.
#. Prüfen Sie die jüngsten Ein-, Aus- und Umbuchungen und berücksichtigen
   Sie dabei alle betroffenen Lagerplätze.
#. Vergleichen Sie die Bewegungen mit Lieferschein, Auftragsnummer oder
   Inventur. Prüfen Sie auch die zugehörigen
   :doc:`Lagerbuchungen <lagerbuchungen>`.
#. Sehen Sie nach, ob noch Bestell- oder Picklistenreservierungen offen
   sind. Diese sind nicht mit einer physischen Ausbuchung gleichzusetzen.
#. Zählen Sie den tatsächlichen Bestand, falls der Lagerstand nicht
   mehr nachvollziehbar ist. Verwenden Sie zur Korrektur eine
   :doc:`Inventur <inventuren>`.

Beispiel: Von zehn eingebuchten Einheiten werden drei auf einen zweiten
Lagerplatz verschoben. Im ersten Platz liegen anschließend sieben, im
zweiten drei. Der Gesamtbestand des Artikels bleibt zehn. Eine
zusätzliche Reservierung für einen Auftrag ändert daran zunächst nichts.

Ändern Sie Reservierungen nicht von Hand, nur um eine sichtbare
Bestandsdifferenz zu beseitigen. Prüfen Sie zuerst den zugehörigen Auftrag
oder die Pickliste. Andernfalls kann die gleiche Ware erneut zur
Kommissionierung freigegeben werden.
