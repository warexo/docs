Eigene Liste für Artikel erstellen
##################################

Mit einem benutzerdefinierten Grid können Sie eine zusätzliche
Liste für einen bestimmten Arbeitsablauf bereitstellen, ohne
die Standard-Produktliste ändern zu müssen. Das Beispiel
zeigt eine Liste der aktiven Artikel mit Artikelnummer und Titel.

Formular für die Tabellenspalten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Einstellungen --> Formular Assistent --> Formulare`
   und wählen Sie :guilabel:`Neues Formular`.
#. Geben Sie dem Formular einen eigenen Titel und eine eindeutige
   :guilabel:`Ident.`, zum Beispiel ``doku-aktive-artikel-spalten``.
   Wählen Sie als :guilabel:`Entity` den Artikel (Product).
#. Aktivieren Sie das Formular und :guilabel:`Im Grid anzeigen`.
#. Legen Sie unter :guilabel:`Felder` zwei Felder an:
   :guilabel:`Feldtitel` Artikelnummer mit dem Feld für die SKU,
   danach Titel mit dem Feld für den Artikeltitel.
   Vergeben Sie die gewünschte Sortierung und setzen Sie die
   Felder auf schreibgeschützt.
#. Speichern Sie das Formular.

Grid anlegen
~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Einstellungen --> Formular Assistent --> Grids`.
   Wählen Sie :guilabel:`Neues Grid`.
#. Vergeben Sie einen Titel, etwa „Aktive Artikel“,
   und eine eigene Kennung unter :guilabel:`Ident`.
   Wählen Sie die gleiche Entity wie im Formular.
#. Wählen Sie bei :guilabel:`Formular` die zuvor angelegte
   Definition der Tabellenspalten.
#. Aktivieren Sie das Grid und :guilabel:`Wawi Backend`.
   Wählen Sie bei :guilabel:`Menü` den bestehenden Eintrag Produkte.
   Ohne eigene Menüzuordnung werden Artikel-Grids ebenfalls
   diesem Menü zugeordnet.
#. Fügen Sie in den Bedingungen das Feld für den aktiven
   Artikelstatus mit dem Operator für Gleichheit und
   dem Wert aktiv hinzu. Alternativ kann ein Administrator
   unter :guilabel:`DQL-Bedingung` ``e.active = 1`` verwenden.
#. Speichern Sie das Grid und öffnen Sie den neuen Menüeintrag.

Vergleichen Sie die Liste mit dem Ergebnis der entsprechenden
Filterung in der normalen Produktliste. Fügen Sie für eine reine Kontrollliste keine schreibenden
Aktionen hinzu. Vergeben Sie die allgemeinen Rechte zum
Anlegen, Bearbeiten und Löschen von Artikeln getrennt von
der Anzeige dieser Liste.

Benutzer und Anzeigeort
~~~~~~~~~~~~~~~~~~~~~~~

Legen Sie in den Grid-Einstellungen fest, für welche
Benutzer und Benutzergruppen die zusätzliche Liste
vorgesehen ist. Mit :guilabel:`In WMS anzeigen`
kann die Liste auch auf der WMS-Startseite bereitgestellt werden.

Die Liste greift auf bestehende Warexo-Artikel zu. Sie ist
keine Kopie der Artikelstammdaten und legt keine neue
Datenbanktabelle an.

Wenn die Liste nicht erscheint, prüfen Sie neben der
Kennung insbesondere :guilabel:`Aktiv`, den Anzeigeort,
den Mandanten und die Benutzerzuordnung.

Weitere Möglichkeiten stehen unter :doc:`formulare`
und :doc:`grids`.
