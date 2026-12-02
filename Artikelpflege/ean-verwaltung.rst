EAN-Verwaltung
##############

Wenn Sie einen Vorrat eigener Artikelbarcodes verwalten,
können Sie die Nummern in Warexo erfassen und einzelnen
Artikeln oder Varianten zuweisen.

EAN erfassen oder importieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Einstellungen --> Sonstiges --> EAN Verwaltung`.
Legen Sie einen Eintrag mit der :guilabel:`EAN` an. Über
:guilabel:`Zugewiesener Artikel` können Sie einen Artikel
direkt auswählen.

Für mehrere Nummern verwenden Sie :guilabel:`EAN-Liste hochladen`.
Die Datei enthält je Zeile eine EAN in der ersten Spalte
(Semikolon als Trennzeichen). Verwenden Sie keine Kopfzeile.
Bewahren Sie führende Nullen auf, wenn Sie die Datei mit
einer Tabellenkalkulation bearbeiten.

Unter :guilabel:`Aktion` wählen Sie:

* :guilabel:`EAN importieren`: Die Nummern werden in die
  EAN-Verwaltung übernommen.
* :guilabel:`EAN importieren und die Artikel zuweisen`:
  Warexo versucht zusätzlich, die Nummern Artikeln zuzuordnen.

Bereits fest zugeordnete Nummern werden beim Import nicht
automatisch neu vergeben.

Automatische Zuweisung
~~~~~~~~~~~~~~~~~~~~~~

Warexo sucht zunächst nach Artikeln mit der vorhandenen
EAN. Gibt es noch keinen passenden Artikel, berücksichtigt
die automatische Zuweisung Artikel bzw. Blattvarianten ohne
EAN. Bei der Zuweisung über den Import können die
Auswahlmöglichkeiten für Kategorie und Hersteller von
der Formularansicht abhängen.

Bei mehreren geeigneten Artikeln wird unter anderem nach
Bestand und Aktivität sortiert. Wenn die Nummern schon
für bestimmte Artikel vorgesehen sind, verwenden Sie daher
die manuelle Zuordnung statt der automatischen Vergabe.

In der EAN-Liste steht auch die Aktion
:guilabel:`Artikel zuweisen` zur Verfügung. Prüfen Sie die
fertigen Zuordnungen im Artikelstamm.

.. attention::

   Die Zuordnung schreibt die EAN in das Artikelfeld.
   Beim Entfernen der Zuordnung kann die EAN am Artikel
   geleert werden. Prüfen Sie vor einer Änderung bereits
   gedruckte Etiketten und veröffentlichte Artikelangebote.

Weitere Informationen zu den Artikeldaten finden Sie
unter :doc:`produkte/stamm`, zur Verwendung von Barcodes
unter :doc:`/WMS/einrichtung`.
