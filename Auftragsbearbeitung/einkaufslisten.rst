Auftragsbezogene Einkaufslisten
###############################

Eine auftragsbezogene Einkaufsliste fasst die für bestimmte
Kundenaufträge benötigten Artikel zusammen. Anders als ein
allgemeiner Bestellvorschlag geht sie von den ausgewählten
Aufträgen aus. Sie ist noch keine Lieferantenbestellung.

Einkaufsliste erstellen
~~~~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Auftragsverwaltung --> Aufträge`.
#. Markieren Sie die Aufträge, für die Ware beschafft werden soll.
#. Wählen Sie unter den Aktionen für die ausgewählten Zeilen
   :menuselection:`Einkauf --> Einkaufsliste erstellen`.
#. Öffnen Sie die erzeugte Liste unter
   :menuselection:`Auftragsverwaltung --> Einkaufslisten`.

Warexo summiert die nicht stornierten Artikelpositionen der
Aufträge. Enthält eine Position Materialien, werden deren Mengen
berücksichtigt. Über die Bestellnummern in den Details gelangen
Sie zu den zugrunde liegenden Aufträgen.

Bedarf prüfen
~~~~~~~~~~~~~

Das Widget :guilabel:`Artikel` zeigt die benötigte Menge,
den Lagerbestand, die Bestellmenge und die bereits bestellte
bzw. gelieferte Menge. Der verfügbare Bestand kann durch
Reservierungen anderer Kundenaufträge eingeschränkt sein.

Beispiel: Zwei ausgewählte Aufträge benötigen zusammen zehn
Stück eines Artikels. Stehen davon vier Stück für diese
Aufträge zur Verfügung, ergibt sich ein Bedarf von sechs
weiteren Stück. Prüfen Sie auch bereits angelegte
Lieferantenbestellungen, bevor Sie erneut bestellen.

Die Funktion :guilabel:`Einkaufslisten zusammenführen`
fasst ausgewählte Einkaufslisten zusammen und übernimmt
deren Aufträge und Lieferantenbestellungen in die
verbleibende Liste. Die übrigen Listen werden entfernt.
Kontrollieren Sie daher die Auswahl vor der Aktion.

Lieferantenbestellungen anlegen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Wählen Sie in der Einkaufsliste
:guilabel:`Lieferantenbestellungen anlegen`. Je nach
gewünschter Auswahl stehen zur Verfügung:

* :guilabel:`Standardlieferant`
* :guilabel:`Schnellster Lieferant`
* :guilabel:`Günstigster Lieferant`

Die Auswahl stützt sich auf die gepflegten
Lieferantenkonditionen. Artikel ohne hinterlegte
Lieferantenkonditionen werden dabei übersprungen. Bereits
über die Einkaufsliste bestellte Mengen werden beim
Ermitteln der neuen Bestellmenge abgezogen. Prüfen Sie die erzeugten
Bestellungen einschließlich Menge, Preis und Lieferant
vor dem Versenden.

Nach dem Wareneingang können Sie in der Einkaufsliste
die gelieferten Mengen und offenen Lieferantenbestellungen
nachvollziehen. Die Ware wird über den Wareneingang
eingebucht, nicht durch das Erstellen der Liste.

Siehe :doc:`/Wareneingang/Einkauf/bestellungen`,
:doc:`/Wareneingang/Einkauf/bestellvorschlaege` und
:doc:`/Wareneingang/Einstellungen/lieferanten`.
