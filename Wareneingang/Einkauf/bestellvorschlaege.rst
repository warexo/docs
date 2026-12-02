Bestellvorschläge
########################

Warexo gibt Ihnen auf Wunsch eine Liste von Bestellvorschlägen vor, damit Artikel in den Bestellvorschlägen auftauchen
müssen die :doc:`entsprechende Felder </Artikelpflege/produkte/lager>` :guilabel:`Min. Lagerbestand` und
:guilabel:`Max. Lagerbestand` befüllt sein.

Tabellenspalten
~~~~~~~~~~~~~~~~~~~

Grundinformationen
    Zeigt Artikelnummer, Titel etc. des Artikels

Lagerinformationen
    Zeigt den aktuellen Bestand, wieviel des Artikels im Zulauf ist und wie oft der Artikel in den letzten 30 Tagen verkauft
    wurde.

Fehlbestände
    Fehlbestand bezieht sich auf das Feld :guilabel:`Min. Lagerbestand`, Fehlbestand2 auf :guilabel:`Max. Lagerbestand`

Bestellmenge
    Berechnete Menge die auf die Einkaufsliste übernommen wird, tragen Sie eine benutzerdefinierte Menge ein um eine
    abweichende Menge zu bestellen

Bedarf
    Genutzt um Bedarf nach Tagen zu bestellen (Bestellformel 1, 4 und 7)

Artikel auf Bestellliste setzen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Wählen Sie bei einer einzelnen Position die Aktion :guilabel:`Auf die Einkaufsliste setzen` um den Artikel nach Fehlbestand
auf die Einkaufsliste zu setzen. Die angezeigte Bestellmenge wird übernommen.

Um einen oder mehrere Artikel nach den Formeln zu bestellen wählen Sie die |check-square| Checkbox neben den Artikeln aus
und verwenden Sie :menuselection:`Ausgewählte Zeilen --> Auf die Einkaufsliste`.

Nach Fehlbestand
    Setzt die Artikel nach Fehlbestand oder Fehlbestand2 auf die Einkaufsliste

    :guilabel:`Min./Max. Bestand` + :guilabel:`Lagerpuffer` - :guilabel:`Lagerbestand` + :guilabel:`Reserv. Bestand` - :guilabel:`Bestellte Menge`

Formel 1 / 4
    Durchschnittlicher Tagesbedarf der letzten 30 Tage multipliziert mit dem angegebenen Bedarf

    :guilabel:`Verkäufe letzte 30 Tage / 30` * :guilabel:`Bedarf` - :guilabel:`Lagerbestand`

    Formel 1 gilt für den aktuellen Mandanten, Formel 4 über alle Mandanten hinweg

Formel 2 / 5
    Analog zu 1/4 - jedoch wird generell ein Bedarf von 30 Tagen angenommen

    Formel 2 gilt für den aktuellen Mandanten, Formel 5 über alle Mandanten hinweg

Formel 3
    Analog zu :guilabel:`Nach Fehlbestand`, jedoch über alle Mandanten hinweg

Formel 6
    Bedarf für 30 Tage über alle Mandanten hinweg

    :guilabel:`Verkäufe letzte 30 Tage aller Mandanten` - :guilabel:`Lagerbestand aktueller Mandant` + :guilabel:`Pufferbestand`

Formel 7
    Analog zu Formel 6, jedoch mit dem eingegebenen Bedarf berechnet

Meldebestand
~~~~~~~~~~~~

Der Meldebestand dient als zusätzlicher Schwellenwert für die
Bestellvorschläge. Ein positiver Meldebestand hat bei der Ermittlung
des Fehlbestands Vorrang vor dem Mindestbestand. Berücksichtigt werden
auch der Lagerpuffer, der verfügbare Bestand und bereits bestellte Mengen.

Sie können die Werte über das Formular :guilabel:`Meldebestand hochladen`
in den Bestellvorschlägen aus einer CSV-Datei übernehmen. Die Datei muss
eine Kopfzeile mit Artikelnummer und Meldebestand enthalten:

.. code-block:: text

   Artikelnummer;Meldebestand
   NB-100;10
   NB-200;25

Tragen Sie die exakten Spaltennamen in die Felder
:guilabel:`Spalte für Artikelnummer` und
:guilabel:`Spalte für Meldebestand` ein und laden Sie die Datei hoch.
Warexo sucht die Artikel im aktiven Mandanten anhand ihrer Artikelnummer.

.. warning::

   Beim Hochladen werden zunächst die bisherigen Meldebestände aller
   dem aktiven Mandanten zugeordneten Artikel zurückgesetzt. Die Datei
   muss daher alle Meldebestände enthalten, die Sie beibehalten möchten.
   Kontrollieren Sie die Spaltennamen und Artikelnummern vor dem Import.
   Ein Wert von null wird nicht als positiver Meldebestand übernommen.

Klärplatzbestand
~~~~~~~~~~~~~~~~

Bei getrennt reserviertem Klärplatzbestand kann die Berücksichtigung der
entsprechenden Reservierungen in Bestellvorschlägen konfiguriert werden.
Prüfen Sie bei abweichenden Vorschlägen zuerst diese Mandantenoptionen,
bevor Sie Mindestbestand oder Meldebestand verändern.

Vom Vorschlag bis zum Wareneingang
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Beispiel: Sie benötigen zehn Stück eines Artikels, haben noch vier
verfügbare Stück auf Lager und bereits zwei beim Lieferanten bestellt.
Ohne weitere Puffer oder Reservierungen fehlen vier Stück. Übernehmen
Sie den Vorschlag auf die :doc:`bestellliste` und prüfen Sie dort den
Lieferanten und die Bestellmenge vor dem Erstellen der Bestellung.

Eine Bestellliste oder Lieferantenbestellung ist noch kein Wareneingang.
Die tatsächliche Lieferung buchen Sie erst, wenn die Ware eintrifft.
