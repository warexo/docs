Picklisten erstellen und bearbeiten
###################################

Eine Pickliste legt fest, welche Artikel in welcher Menge aus welchen
Lagerplätzen entnommen werden sollen. Sie ist die Arbeitsgrundlage für
die Kommissionierung und unterscheidet sich von der Packliste, auf der
die Inhalte eines Auftrags für den Versand zusammengestellt sind.

Vorbereitung
~~~~~~~~~~~~

Mindestens eine Position des Auftrags muss einen lagergeführten Artikel
enthalten. Der benötigte Bestand sollte auf verfügbaren Lagerplätzen
liegen und noch nicht durch eine andere Pickliste gebunden sein.
Prüfen Sie auch, ob der Auftrag bereits eine Pickliste besitzt.

Pickliste für einen Auftrag
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie den Auftrag unter :menuselection:`Auftragsverwaltung --> Aufträge`.
Über :menuselection:`Dokumente --> Pickliste --> Drucken` oder
:guilabel:`Herunterladen` können Sie eine Pickliste erzeugen und ausgeben.
Sie enthält unter anderem Picklistennummer, Bestellnummern, Artikel,
Mengen und Lagerorte.

Wenn Sie keine Ware aus dem Bestand entnehmen müssen, wählen Sie
stattdessen die Packliste des Auftrags.

Mehrere Aufträge zusammenfassen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Markieren Sie die gewünschten Aufträge in der Auftragsliste. Über
:guilabel:`Ausgewählte Zeilen` können Sie die Aktion
:guilabel:`Picklisten erstellen` aufrufen. Für die direkte Ausgabe
verwenden Sie :guilabel:`Picklisten drucken`, sofern diese Aktion für
Ihre Ansicht verfügbar ist.

Warexo kann die Aufträge entsprechend der Konfiguration auf mehrere
Picklisten verteilen. Öffnen Sie anschließend
:menuselection:`Auftragsverwaltung --> Picklisten`, um die entstandenen
Listen und die enthaltenen Aufträge zu kontrollieren.

Die Wahl des Verfahrens hängt von Ihrem Lager ab:

* Bei der Einzelkommissionierung bearbeiten Sie einen Auftrag nach
  dem anderen.
* Bei der Sammelkommissionierung holen Sie die Ware für mehrere
  Aufträge gemeinsam und ordnen sie danach am Packtisch zu.
* Bei der Boxenkommissionierung erhalten Aufträge zugeordnete Packboxen.
  Die Ware wird direkt in die jeweilige Box gelegt.

Weitere Erläuterungen: :doc:`kommissionierungsarten`.

Virtuelle Picklisten
~~~~~~~~~~~~~~~~~~~~

Bei einer virtuellen Pickliste können Positionen virtuell reserviert
sein, obwohl die dafür benötigte Ware noch nicht vollständig auf den
Lagerplätzen verfügbar ist. Eine solche Liste lässt sich nicht wie eine
vollständig physische Pickliste kommissionieren.

Prüfen Sie die noch offenen Lieferantenbestellungen und buchen Sie den
Wareneingang, sobald die Ware tatsächlich eintrifft. Über die
Workflow-Aktion :guilabel:`Virtuelle Pickliste aktualisieren` kann Warexo
die Positionen bei ausreichendem Bestand auf physische Lagerplätze
umstellen. Prüfen Sie danach, ob die Pickliste kommissionierbar ist.

Virtuelle Positionen sind keine Aufforderung, einen Bestand zu buchen,
der tatsächlich nicht vorhanden ist.

Kommissionierung abschließen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie die Pickliste und wählen Sie :guilabel:`Kommissionierung`.
Erfassen Sie die entnommenen Artikel per Scanner oder über die
Hinzufügen-Funktion. Ordnen Sie die Produkte den angezeigten
Bestellungen und gegebenenfalls Packboxen zu.

Sobald alle benötigten Positionen erfasst sind, schließen Sie die
Kommissionierung ab. Die nachgelagerte Versandabwicklung erfolgt im
Auftrag. Wenn Sie direkt am Scanner arbeiten, verwenden Sie die
entsprechenden Funktionen im :doc:`/WMS/kommissionierung`.

Packboxen einrichten
~~~~~~~~~~~~~~~~~~~~

Legen Sie Boxenplätze in einem dafür vorgesehenen Lager an.
Die Box muss frei und für den jeweiligen Benutzer verfügbar sein.
Bei der üblichen Kommissionierung kann Warexo freie Boxen zuweisen;
für eine Zuordnung bereits vor der Entnahme steht die Workflow-Aktion
:guilabel:`Packbox zuweisen` zur Verfügung. Für eine Auswahl nach
Auftragsgruppen gibt es im WMS die :doc:`/WMS/pickprofile`.

Prüfen Sie die Zuordnung, bevor Sie den Inhalt einer Box verpacken.
Mehrere Aufträge auf einer Pickliste sind nicht automatisch ein
gemeinsames Paket.

Probleme mit Picklisten
~~~~~~~~~~~~~~~~~~~~~~~

Wenn keine Pickliste erstellt werden kann, prüfen Sie:

* Hat der Artikel tatsächlich aktive Lagerverwaltung?
* Genügt der verfügbare Bestand nach Berücksichtigung der Reservierungen?
* Sind Lager und Lagerplätze für den Mandanten und den Benutzer verfügbar?
* Ist die Ware auf einem gesperrten oder von der Kommissionierung
  ausgeschlossenen Lagerplatz?
* Liegt für den Auftrag bereits eine Pickliste vor?

Eine nicht mehr benötigte Pickliste lässt sich über ihre Löschfunktion
entfernen. Warexo löst dabei die Picklistenzuordnung und die
entsprechenden Reservierungen auf. Bereits versendete Aufträge
verhindern das Löschen. Stimmen Sie sich mit dem Lager ab, wenn Ware
bereits physisch entnommen wurde.

Siehe auch :doc:`/Wareneingang/Reservierungen/auf-picklisten`.
