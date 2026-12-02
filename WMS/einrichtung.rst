WMS einrichten
##############

Zugang zum WMS
~~~~~~~~~~~~~~

Öffnen Sie Ihre Warexo-Installation im Browser und rufen Sie den Pfad
``/wms/`` auf, beispielsweise ``https://warexo.example.com/wms/``.
Melden Sie sich mit Ihrem Warexo-Benutzer an.

Unter :menuselection:`Systemverwaltung --> Rechte --> Benutzer` bearbeiten Sie
die Benutzer, die im Lager arbeiten sollen. Weisen Sie ihnen die Benutzergruppe
:guilabel:`WMS` zu. Die Gruppe allein ersetzt nicht die Zuordnung zu den
benötigten Mandanten und Lagern.

Wenn ein Benutzer ausschließlich die WMS-Oberfläche verwenden soll, weisen Sie
ihm zusätzlich die Gruppe :guilabel:`Nur WMS` zu.

Oben auf der WMS-Seite sehen Sie den aktiven Mandanten und Ihren Benutzernamen.
Prüfen Sie beides vor der ersten Buchung. Mit :guilabel:`Startseite` kehren
Sie zum Hauptmenü zurück.

Lager und Artikel vorbereiten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Legen Sie die benötigten :doc:`Warenlager </Wareneingang/Einstellungen/warenlager>`
  und :doc:`Lagerplätze </Wareneingang/Einstellungen/lagerplaetze>` an.
* Hinterlegen Sie die EAN der Artikel und kennzeichnen Sie Artikel, für die
  Seriennummern oder Mindesthaltbarkeitsdaten (MHD) erfasst werden müssen.
  Siehe :doc:`/Artikelpflege/seriennummern` und :doc:`/Artikelpflege/mhd`.
* Bei chaotischer Lagerhaltung können Sie im Artikel das Feld
  :guilabel:`Standard-Lagerplätze` pflegen. Diese Plätze werden bei
  offenen Lieferantenbestellpositionen im WMS angezeigt.
* Bringen Sie die passenden Lagerplatzetiketten an den physischen Lagerplätzen an.

Für Pickprofile benötigen Sie ein Lager mit freien Boxenplätzen. Wie
Sie einen Kommissionierwagen zuordnen, steht unter :doc:`pickprofile`.

Barcodescanner einstellen
~~~~~~~~~~~~~~~~~~~~~~~~~

Das WMS verarbeitet Scans, die ein Scanner wie Tastatureingaben an den Browser
sendet. Stellen Sie den Scanner so ein, dass er vor und nach dem Barcode
das Zeichen ``~`` übermittelt. Ein Beispiel für einen Artikel mit der
EAN 4006381333931 ist ``~4006381333931~``.
Die Tilde gehört zur Scannerkonfiguration, nicht zum gedruckten Barcode.

Das WMS unterscheidet anhand des Präfixes verschiedene Warexo-Barcodes:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Präfix auf dem Barcode
     - Verwendung
   * - ``WA.SL.``
     - Lagerplatz
   * - ``WA.VE.``
     - Lieferant
   * - ``WA.VO.``
     - Lieferantenbestellung
   * - ``WA.PI.``
     - Pickliste
   * - ``WA.PL.``, ``WA.PA.``, ``WA.LS.``
     - Zuordnung zu einem Auftrag in der Kommissionierung

Artikelbarcodes benötigen keines dieser Präfixe. Bei bestimmten GS1-Barcodes
kann das WMS auch die enthaltene Charge und das MHD übernehmen. Kontrollieren
Sie die erkannten Angaben vor der Buchung.

Ohne Scanner arbeiten
~~~~~~~~~~~~~~~~~~~~~

Tippen Sie in den meisten Masken auf die Lupe neben :guilabel:`Lagerplatz`
oder :guilabel:`Artikel`, um eine Auswahl zu öffnen. Die Artikelsuche
startet ab zwei Zeichen. Wählen Sie den passenden Artikel aus dem Suchergebnis.

Zusätzliche Listen und Formulare
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Administratoren können im :menuselection:`Einstellungen --> Formular Assistent --> Grids`
bei einer Tabelle die Option :guilabel:`In WMS anzeigen` aktivieren.
Die Liste erscheint danach für den entsprechenden Mandanten auf der WMS-Startseite.
Welche Felder und Aktionen verfügbar sind, hängt vom eingerichteten Formular ab.
