Reservierungen in Bestellungen
###############################

Zeigt eine Übersicht aller reservierten Artikel innerhalb der vorhandenen Aufträge. Diese Reservierung wird vorgenommen
sobald ein Artikel bestellt wurde und bleibt solang bestehen bis der Auftrag storniert oder der Artikel versendet wurde.

.. Hint:: Sorgen Sie immer dafür dass die Aufträge versendet werden, ansonsten wird die Reservierung niemals aufgelöst
    und der Lagerbestand nicht korrekt angezeigt.

Sollten Sie aus irgendeinem Grund (Datenbankanpassung, Systemfehler etc.) unpassende Reservierungen angezeigt bekommen
können Sie über die Funktion :guilabel:`Reservierungen korrigieren` alle Reservierungen neu berechnen lassen.

Bestellung und Bestand abgleichen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Eine offene Bestellung über zwei Stück reserviert in der Regel zwei
Stück, ohne die Ware bereits aus dem Lager zu entfernen. Bestellungen
und Angebote können allerdings Einstellungen besitzen, durch die sie
anders bei der Reservierung berücksichtigt werden.

Filtern Sie die Übersicht nach dem Artikel und prüfen Sie Bestellnummer,
Menge, Status und Bestelldatum. Ist ein Auftrag bereits verschickt,
kontrollieren Sie, ob der Versand in Warexo abgeschlossen wurde.
Bei einer stornierten Bestellung prüfen Sie ebenfalls, ob die
Stornierung vollständig ausgeführt wurde.

Die Funktion zur Korrektur der Reservierungen ist für die Neuberechnung
bestimmt. Sie ersetzt weder die Kommissionierung noch das korrekte
Abschließen der Bestellung.
