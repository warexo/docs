Probleme bei der Arbeit im WMS
##############################

Keine Rechte um WMS zu nutzen
    Überprüfen Sie, ob Ihrem Benutzer die Gruppe :guilabel:`WMS`
    zugeordnet ist. Die Gruppe :guilabel:`Nur WMS` ersetzt diese nicht.
    Siehe :doc:`einrichtung`.

Der Barcode wird überhaupt nicht erkannt
    Prüfen Sie, ob der Browser aktiv ist und ob der Scanner in einem
    Texteditor vor und nach dem Barcode eine Tilde (``~``) ausgibt.
    Bei einem Warexo-Lagerplatzetikett kontrollieren Sie zudem das
    Präfix ``WA.SL.``.

EAN wurde nicht gefunden
    Prüfen Sie, ob die EAN im Artikelstamm hinterlegt ist. Suchen Sie
    den Artikel gegebenenfalls manuell über die Lupe. Bei einer
    Lieferantenbestellung können Sie eine nicht scannbare EAN auch
    als Problem dokumentieren.

Der Artikel liegt nicht auf diesem Lagerplatz
    Vergleichen Sie den gescannten Platz mit den tatsächlichen
    Warenbeständen. Die Übersicht unter :guilabel:`Bestandsübersicht`
    zeigt, auf welchen Lagerplätzen Warexo den Artikel führt.
    Buchen Sie nicht einfach einen anderen Artikel, um die Meldung zu
    umgehen.

Eine Inventur lässt sich nicht starten
    Prüfen Sie, ob für den Lagerplatz bereits eine offene Inventur oder
    noch nicht abgeschlossene Picklisten vorhanden sind.
    Siehe :doc:`inventur`.

Ein Pickprofil ist leer oder es sind nicht genug Packboxen frei
    Prüfen Sie die Profilbedingungen, die Kommissionierbarkeit der
    Aufträge und die freien Boxen des ausgewählten Kommissionierwagens.
    Siehe :doc:`pickprofile`.

Eine Lagerbuchung oder Kommissionierung wurde unterbrochen
    Prüfen Sie nach dem erneuten Öffnen der Funktion den angezeigten
    Entwurf. Einige Erfassungen bleiben lokal im Browser erhalten.
    Kontrollieren Sie vor einem erneuten Buchungsversuch anhand der
    Lagerbuchungen oder der Pickliste, ob der vorige Versuch bereits
    gespeichert wurde. Notieren Sie bei anhaltenden Problemen den
    Mandanten, betroffenen Vorgang und den genauen Wortlaut der
    Fehlermeldung für den Support.
