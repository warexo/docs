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

Artikelbarcodes benötigen keines dieser Präfixe.
Die normale Artikelzuordnung erfolgt über die EAN.

GS1-Barcodes mit Zusatzdaten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der WMS-Parser prüft lange Barcodes, die mit ``01``
beginnen. Auf diese Kennung muss die 14-stellige GTIN
folgen. Bei einer führenden Null versucht Warexo
gegebenenfalls auch die Suche nach der 13-stelligen EAN.

Für die Zusatzdaten wertet der Parser feste Positionen aus:

* Folgt unmittelbar auf die GTIN die Kennung ``15`` oder
  ``17``, liest Warexo danach sechs Stellen für das Datum
  (JJMMTT). Nach zwei weiteren Zeichen übernimmt der
  Parser den Rest als Seriennummer.
* Beginnt der Zusatz mit ``10``, entnimmt Warexo das Datum
  aus den letzten sechs Stellen und übernimmt den
  dazwischenliegenden Chargenwert in das Seriennummernfeld.

Dies ist keine allgemeine Unterstützung aller GS1-Reihenfolgen
oder variablen Feldlängen. Prüfen Sie mit den tatsächlich
verwendeten Etiketten, ob der Artikel sowie MHD und Chargen-
bzw. Seriennummer korrekt angezeigt werden. Korrigieren Sie
die Werte vor der Buchung, falls der Scanner oder das WMS
die Zusatzdaten nicht vollständig übernimmt.

Die derzeitige WMS-Oberfläche arbeitet mit Tastatureingaben.
Eine direkte Einrichtung eines WebHID-Scanners wird nicht
angeboten. Die Modellkompatibilität hängt auch davon ab,
welche Zeichen der Scanner an den Browser übermittelt.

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


Angebote und Kunden im WMS (Beta)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Neben den Lagerfunktionen kann Warexo über die
benutzerdefinierten Grids auch kaufmännische
Formulare im WMS anzeigen. Die Angebotsbearbeitung
im WMS ist in den Release Notes von November 2026
als Beta gekennzeichnet.

Für die Einrichtung benötigen Sie ein passendes Grid
und die zugehörigen Formulare für Angebote bzw. Kunden.
Aktivieren Sie in den vorgesehenen Ansichten die
Option :guilabel:`In WMS anzeigen` und prüfen Sie
die Zuordnung zum Mandanten und die Benutzerrechte.
Siehe :doc:`/Formular-Assistent/eigene-liste`.

Öffnen Sie die zusätzliche Liste auf der WMS-Startseite,
wählen Sie den Datensatz und bearbeiten Sie die
angebotenen Felder. Wenn eine für den Auftragsablauf
benötigte Funktion nicht angeboten wird, verwenden Sie
das jeweilige Formular in der Hauptoberfläche.
Die Grundfunktionen für Angebote sind unter
:doc:`/Auftragsbearbeitung/angebote-anlegen` beschrieben.
