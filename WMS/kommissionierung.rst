Kommissionierung im WMS
#######################

Unter :guilabel:`Kommissionierung` finden Sie die Artikelentnahme,
die Zuordnung zu den Bestellungen und die Pickprofile. Eine Pickliste
fasst die Artikel zusammen, die für einen oder mehrere Aufträge benötigt
werden. Sie können Picklisten in der Warenwirtschaft unter
:menuselection:`Auftragsverwaltung --> Picklisten` vorbereiten oder
mithilfe von :doc:`pickprofile` direkt im WMS erzeugen.

Informationen zu den unterschiedlichen Verfahren finden Sie unter
:doc:`/Auftragsbearbeitung/kommissionierungsarten`.

Artikelentnahme
~~~~~~~~~~~~~~~

Mit der Artikelentnahme erfassen Sie, welche Ware Sie aus welchem
Lagerplatz geholt haben.

#. Öffnen Sie :menuselection:`Kommissionierung --> Artikelentnahme`.
#. Wählen Sie eine offene Pickliste aus oder scannen Sie deren Barcode.
#. Prüfen Sie die offenen Picklistenpositionen. Scannen Sie den angegebenen
   Lagerplatz und anschließend die dort entnommenen Artikel.
#. Achten Sie auf die erforderliche Menge und gegebenenfalls auf die
   vorgegebene Charge, Seriennummer oder das MHD. Wenn eine Packbox für
   den Auftrag zugewiesen wurde, kann sie bei der Entnahme angezeigt werden.
#. Buchen Sie die Positionen über :guilabel:`Artikelentnahme buchen`.
   Sind noch Positionen offen, können Sie die angebotene
   :guilabel:`Teilartikelentnahme buchen` verwenden.

Je nach Pickliste sind die Aufträge nach der Entnahme bereits kommissioniert
oder müssen am Packtisch noch den Bestellungen zugeordnet werden. Folgen Sie
der Meldung des WMS. Wenn :guilabel:`Kommissionierung starten` eingeblendet
wird, gelangen Sie direkt zum nächsten Schritt.

Zuordnung zu den Aufträgen
~~~~~~~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Kommissionierung --> Kommissionierung`
   und wählen Sie die Pickliste.
#. Scannen Sie die entnommenen Artikel oder übernehmen Sie eine Position
   aus der Liste der noch offenen Picklistenpositionen.
#. Das WMS zeigt den zugehörigen Auftrag an. Legen Sie den Artikel zu
   diesem Auftrag beziehungsweise in die angegebene Packbox.
#. Prüfen Sie die erfassten Positionen und Seriennummern. Die auftragsbezogene
   Ansicht enthält auch Versand- und Zahlungsart sowie die Lieferadresse.
#. Wenn alle benötigten Positionen bearbeitet sind, drücken Sie
   :guilabel:`Kommissionieren`.

Fehlt ein Artikel, verwenden Sie bei der betreffenden offenen Position
:guilabel:`Lieferung verschieben`, wenn der Auftrag nicht wie vorgesehen
weiterbearbeitet werden kann. Klären Sie den Bestand und die weitere
Bearbeitung anschließend in der Auftragsverwaltung.

Versand abschließen
~~~~~~~~~~~~~~~~~~~

Nach der Kommissionierung erscheint für nicht versendete und nicht
verschobene Aufträge die Schaltfläche :guilabel:`Versenden`.
Klicken Sie beim jeweiligen Auftrag auf diese Schaltfläche oder scannen
Sie einen entsprechenden Warexo-Versandbarcode. Prüfen Sie Inhalt,
Lieferadresse und Gewicht vorher: Der Scan stößt den Versand direkt an.

Welche Versanddokumente erzeugt und welche Nachrichten verschickt werden,
hängt von den eingerichteten Workflows und der Versandart ab.

.. note::

   Das WMS kann eine erfolgreiche Kommissionierung melden und zugleich
   auf Fehler bei anschließenden Workflows hinweisen. Prüfen Sie den
   Auftrag und die gemeldeten Fehler, bevor Sie eine Aktion wiederholen.
