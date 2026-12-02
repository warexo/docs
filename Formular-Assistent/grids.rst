Listen, Filter und Aktionen (Grids)
#####################################

Ein Grid zeigt mehrere Datensätze und ermöglicht je nach
Einrichtung deren Suche, Sortierung und Bearbeitung.

Listen konfigurieren
~~~~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Einstellungen --> Formular Assistent --> Grids`.
Wählen Sie die Liste, die Sie ändern möchten. Prüfen Sie deren
:guilabel:`Entity`, :guilabel:`Ident` und das zugeordnete
:guilabel:`Formular`. Die Entity bestimmt die Art der Datensätze.

Ein Grid kann für verschiedene Zwecke eingeschränkt werden:

* Mit :guilabel:`Sortieren nach` und :guilabel:`Richtung` legen Sie
  die voreingestellte Reihenfolge fest.
* Über Bedingungen bestimmen Sie, welche Datensätze angezeigt werden.
* Benutzer- und Benutzergruppen-Einstellungen beschränken den Zugriff.
* Über die verknüpften Aktionen stellen Sie Funktionen für eine
  Zeile oder eine Auswahl von Zeilen bereit.

Beispiel: zusätzliche Spalte in der Auftragsliste
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie die normale Auftragsliste. In den Grid-Ansichten können
je nach Freigabe zusätzliche Spalten ausgewählt werden. Fügen Sie
ein vorhandenes Datenfeld hinzu, etwa Bestellstatus, und stellen Sie
die gewünschte Spaltenreihenfolge ein.

Wenn Sie eine zuvor angepasste Liste wieder in den Ausgangszustand
versetzen möchten, öffnen Sie das Menü der Suchfilter. Dort stehen
je nach Ansicht Funktionen zum Zurücksetzen der Suchfilter
und der Spaltensortierung zur Verfügung.

Administratoren können über die Grid-Einstellungen festlegen,
welche Benutzer zusätzliche Spalten hinzufügen dürfen und welche
Felder dafür zur Verfügung stehen.

WMS-Liste bereitstellen
~~~~~~~~~~~~~~~~~~~~~~~

Aktivieren Sie beim Grid die Option :guilabel:`In WMS anzeigen`.
Ist das Grid dem aktiven Mandanten zugeordnet, erscheint es auf der
WMS-Startseite mit seinem Titel.

In der WMS-Liste stehen die unterstützten Filter, Sortierungen
und Aktionen zur Verfügung. Detailformulare können über die
Liste geöffnet werden. Berücksichtigen Sie bei der Konfiguration,
dass nicht alle im Backend verwendeten individuellen Feldtypen
und Ansichten in gleicher Weise im WMS gerendert werden.

Suchindex
~~~~~~~~~

In den Mandanteneinstellungen gibt es das Feld
:guilabel:`Suchindex für Grids`. Dort lässt sich ein Suchindex für
bestimmte Entitäten und deren Suchfelder konfigurieren.
Das Feld enthält ein JSON-Objekt mit dem vollständigen
Entity-Klassennamen als Schlüssel und einer Liste der zu
indizierenden Felder als Wert. Die Mandanteneinstellungen
enthalten beispielsweise folgenden Aufbau:

.. code-block:: json

   {
     "Aggrosoft\\WAWIBundle\\Entity\\Customer": [
       "customerNumber", "lastName", "company"
     ],
     "Aggrosoft\\WAWIBundle\\Entity\\Product": [
       "sku", "title"
     ]
   }

Die doppelten Backslashes gehören zur JSON-Schreibweise.
Die Liste enthält die technischen Feldnamen, nicht die
angezeigten Spaltentitel.

Warexo aktualisiert Indexeinträge bei Änderungen der
betroffenen Datensätze. Die Indexkonfiguration allein
belegt nicht, dass der gesamte Altbestand bereits indiziert
wurde. Klären Sie vor der Aktivierung die Behandlung
bestehender Datensätze mit dem zuständigen Administrator.
Eine falsche Feldzuordnung oder ein unvollständiger Index
kann zu fehlenden Suchtreffern in den Listen führen.

Für Aktionen, die manuell einen Workflow auslösen sollen, siehe
:doc:`/Automatisierung/workflow-events`.
