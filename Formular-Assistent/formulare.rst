Formulare und Widgets anpassen
##############################

Formulare legen fest, welche Informationen in einer Detailansicht
oder in einem Widget angezeigt und bearbeitet werden können.
Öffnen Sie :menuselection:`Einstellungen --> Formular Assistent --> Formulare`.

Eine Änderung an einem bestehenden Formular wirkt sich auf die
zugeordneten Ansichten aus. Vergewissern Sie sich deshalb zuerst,
welches Formular und welcher Datensatz tatsächlich betroffen sind.

Grunddaten
~~~~~~~~~~

:guilabel:`Titel` und :guilabel:`Angez. Titel`
    Interne Bezeichnung und angezeigter Titel.
:guilabel:`Ident.`
    Eindeutige Kennung des Formulars. Bei bestehenden Standardformularen
    sollten Sie diese nicht ohne Grund ändern.
:guilabel:`Entity`
    Art des Datensatzes, beispielsweise Artikel, Kunde oder Auftrag.
:guilabel:`Im Backend anzeigen` und :guilabel:`Im Dashboard anzeigen`
    Legen fest, wo das Formular angezeigt werden kann.
:guilabel:`In WMS anzeigen`
    Für Formularansichten, die im WMS verwendet werden sollen.
:guilabel:`Formulargruppe` und :guilabel:`Sortierung`
    Ordnen Formulare innerhalb der Oberfläche ein.

Felder konfigurieren
~~~~~~~~~~~~~~~~~~~~

Im Bereich :guilabel:`Felder` sehen Sie die definierten Formularfelder
mit Feldtitel, Feld und Position.

Beispiel: Sie möchten in der Artikelansicht eine zusätzliche
Information aus dem Artikelstamm anzeigen.

#. Suchen Sie ein bestehendes Formular für Artikel und öffnen Sie es.
#. Fügen Sie im Bereich der Felder ein Feld hinzu. Wählen Sie das
   passende Datenfeld und vergeben Sie einen verständlichen
   :guilabel:`Feldtitel`.
#. Wählen Sie den :guilabel:`Feldtyp`, etwa Text, Zahl oder
   eine verknüpfte Entität, passend zum hinterlegten Datentyp.
#. Legen Sie die :guilabel:`Sortierung` fest. Soll die Information
   nur angezeigt werden, setzen Sie :guilabel:`Schreibgeschützt`.
#. Speichern Sie das Formular.

Wenn die benötigte Information nicht als Standardfeld existiert,
können Sie zunächst ein
:doc:`Extrafeld </Daten-Im-Export/extrafelder>` anlegen.

Pflichtfelder und Rechte
~~~~~~~~~~~~~~~~~~~~~~~~~~

Felder können als :guilabel:`Pflichtfeld` gekennzeichnet werden.
Über Validierungs-Ausdrücke und eigene Fehlermeldungen lässt sich
die Eingabe zusätzlich prüfen. Die Bedingungsfelder mit Twig erlauben
beispielsweise, ein Feld in bestimmten Fällen schreibgeschützt
anzuzeigen oder gar nicht einzublenden.

Über die Benutzer und Benutzergruppen eines Formulars können Sie
dessen Zugriff einschränken. Die Einstellung
:guilabel:`Benutzergruppen, die speichern dürfen` betrifft die
Speicherberechtigung. Beachten Sie zusätzlich die allgemeinen
:doc:`Benutzerrechte </System/benutzerverwaltung>`.

Aktionen
~~~~~~~~

Formulare können eigene Aktionen enthalten. Im Bereich
:guilabel:`Aktionen` geben Sie Titel, Sortierung und Workflow-Aktion
an. Verwenden Sie für den Anwender eindeutige Titel.
Ein Button, der eine Lagerbuchung tatsächlich ausführt, sollte
anders benannt sein als ein Button, der nur den Bestand anzeigt.

Die erweiterte Konfiguration mit Twig, DQL und HTML ist für
Administratoren mit entsprechenden Kenntnissen vorgesehen.
Die Feldbindung bestimmt, welche Daten der Anwender beim Speichern
verändert. Änderungen am Standardformular sollten deshalb
nachvollziehbar dokumentiert werden.
