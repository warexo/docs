Elektronische Rechnungen (XRechnung)
####################################

Mit dem Plugin :guilabel:`XRechnung` können Sie Rechnungen und
Rechnungskorrekturen als XML-Dokument ausgeben. Neben dem bisherigen
Format unterstützt Warexo auch CII. Die PDF-Ausgabe einer Rechnung
ist davon zu unterscheiden.

Plugin einrichten
~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und aktivieren Sie :guilabel:`XRechnung` für den gewünschten Mandanten.

Die Option :guilabel:`ZugFERD-XML in PDF einbetten` fügt XML-Daten
in das PDF-Dokument ein. Dafür wird das Programm ``pdfattach`` auf
dem Server benötigt. Die veralteten SMTP-Felder des Plugins sollen
nicht ausgefüllt werden.

Kundendaten für die E-Rechnung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie den Empfänger in :menuselection:`Kunden --> Kundenliste`.
Das aktive Plugin stellt folgende zusätzliche Kundenfelder bereit:

:guilabel:`Leitweg-ID`
    Kennung des Rechnungsempfängers, sofern für den jeweiligen
    Empfänger vorgegeben.
:guilabel:`X-Rechnung E-Mail Adresse`
    E-Mail-Adresse, an die elektronische Rechnungen für diesen
    Kunden gesendet werden sollen.
:guilabel:`X-Rechnung Format`
    Gewünschtes Format; darunter ist CII auswählbar.
:guilabel:`X-Rechnung Buyer Identifier`
    Zusätzliche Kennung für den Käufer.
:guilabel:`X-Rechnung Supplier/Seller Identifier`
    Zusätzliche Kennung für den Verkäufer.
:guilabel:`X-Rechnung Vermerk`
    Text, der als Vermerk übermittelt werden kann.

Verwenden Sie die vom Rechnungsempfänger tatsächlich benötigten
Kennungen. Prüfen Sie auch die Rechnungsadresse, die Kundenbestellnummer
im Angebot und gegebenenfalls die GLN der Lieferadresse.

Rechnung ausgeben
~~~~~~~~~~~~~~~~~

#. Erstellen Sie zunächst die reguläre
   :doc:`Rechnung </Auftragsbearbeitung/rechnungen>` im Auftrag.
#. Öffnen Sie das Menü :guilabel:`XRechnung` im Auftrag.
#. Wählen Sie :guilabel:`XRechnung herunterladen` oder, wenn angeboten,
   :guilabel:`XRechnung (ZugFERD/CII) herunterladen`.
#. Prüfen Sie die heruntergeladene XML-Datei vor dem Versenden.
   Die Empfängeranforderungen bestimmen, welches Format zulässig ist.

Die Anzeige der Ausgabeoptionen hängt von der Kundeneinstellung
und der Leitweg-ID ab. Wenn der Kunde eine bestimmte Syntax verlangt,
stellen Sie diese im Kundenstamm passend ein.

Bei einer Rechnungskorrektur enthält das Menü auch die Ausgabe
der jeweiligen XRechnungskorrektur mit Belegnummer.

Versand und Import
~~~~~~~~~~~~~~~~~~

Für den Versand aus dem Auftrag stehen die E-Mail-Aktionen des
XRechnung-Menüs zur Verfügung. Administratoren können auch die
Workflow-Aktionen :guilabel:`XRechnung per E-Mail senden` und
:guilabel:`XRechnungskorrektur per E-Mail senden` verwenden.

Das Plugin kann Eingangsrechnungen über ein dafür eingerichtetes
IMAP-Postfach importieren. Die gleichnamigen Plugin-Einstellungen
legen das Postfach und den regelmäßigen Import fest. Kontrollieren
Sie importierte Belege vor der weiteren Verarbeitung in der
:doc:`verbindlichkeiten`.

.. note::

   Aus der erfolgreichen Erzeugung einer Datei folgt allein noch
   nicht, dass diese alle Anforderungen des Empfängers erfüllt.
   Stimmen Sie das Format und die notwendigen Felder mit dem
   Empfänger ab.
