Reservierungen auf Picklisten
###############################

Zeigt alle Artikel die derzeit für eine Pickliste reserviert wurden inklusive der zugehörigen Picklisten.

Diese Reservierung wird angelegt wenn eine Pickliste generiert wird und wird erst aufgehoben wenn die Pickliste
kommissioniert oder gelöscht wird.

.. Hint:: Der Unterschied zu einer Bestellreservierung ist dass eine Picklisten Reservierung einen konkreten Artikel
    von einem bestimmten Lagerplatz für eine Bestellung reserviert. Eine Bestellreservierung blockiert lediglich den
    allgemeinen Bestand.

.. Attention:: Achten Sie darauf Picklisten immer zu kommissionieren, offene Picklisten führen zu Fehlermeldungen bei
    Inventuren und blockieren den Versand des Auftrags.

Offene Picklisten prüfen
~~~~~~~~~~~~~~~~~~~~~~~~

Wenn ein Artikel für eine andere Pickliste reserviert ist, suchen Sie
die betreffende Pickliste über ihre Nummer in
:menuselection:`Auftragsverwaltung --> Picklisten`.
Vergleichen Sie die dort vorgesehene Menge und den Lagerplatz mit dem
aktuellen Bestand.

Löschen Sie eine überholte, noch nicht kommissionierte Pickliste nur
dann, wenn sie nicht mehr vom Lager bearbeitet wird. Weitere Hinweise
finden Sie unter :doc:`/Auftragsbearbeitung/kommissionierungsarten` und
:doc:`/WMS/kommissionierung`.
