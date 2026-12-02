Rechnungen
##########

Rechnungen entstehen aus Aufträgen. In
:menuselection:`Buchhaltung --> Rechnungen` finden Sie die bereits
erzeugten Rechnungsbelege und können diese für die weitere Verarbeitung
abrufen.

Rechnung erstellen
~~~~~~~~~~~~~~~~~~

#. Öffnen Sie den Auftrag unter :menuselection:`Auftragsverwaltung --> Aufträge`.
#. Überprüfen Sie die vollständige Rechnungsadresse, Artikelpositionen,
   Preise, Steuer, Rabatte und vereinbarte Zahlungsbedingungen.
#. Wählen Sie das Dokument :guilabel:`Rechnung` im Menü
   :guilabel:`Dokumente` und die gewünschte Ausgabe, zum Beispiel
   Herunterladen. Wenn noch keine Rechnung vorliegt, kann Warexo
   dabei die Rechnungsnummer vergeben.
#. Prüfen Sie die fertige Rechnung. Im Widget :guilabel:`Bestelldetails`
   finden Sie anschließend Rechnungsnummer und Rechnungsdatum.

Rechnungen können auch durch einen eingerichteten Workflow erzeugt werden.
Wenn die Rechnungsnummer bereits vorhanden ist, ist in der Regel keine
weitere Rechnungsnummer nötig, sondern nur die Ausgabe des Belegs.

POS-Belege werden an der Kasse erstellt. Sie lassen sich nicht über
die gewöhnliche Auftragserstellung in eine weitere Rechnung umwandeln.

Rechnungssperre
~~~~~~~~~~~~~~~

Wenn die Erstellung einer Rechnung abgelehnt wird, prüfen Sie die
Rechnungsanschrift und die Zahlungsbedingungen. Bei Aufträgen mit
Abschlagsrechnungen müssen die erforderlichen Abschläge berücksichtigt
werden.

Unter :menuselection:`Einstellungen --> Mandant --> Stamm` kann eine
:guilabel:`Rechnungssperre bis` für Aufträge eingerichtet sein, die
vor dem angegebenen Datum angelegt wurden.

Mit :guilabel:`Rechnungssperre bei twig-Bedingung` lässt sich die Sperre
zusätzlich abhängig vom Auftrag konfigurieren. Ist das Ergebnis der
Bedingung für den betreffenden Auftrag wahr, lehnt Warexo die
Rechnungserstellung ab. Die Bedingung hat Zugriff auf die Variablen
``order`` und ``offer``.

Sperren nicht umgehen, sondern die Ursache mit dem zuständigen
Mitarbeiter klären.

Festschreibung und Korrekturen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Mit der Rechnung wird das Angebot festgeschrieben. Nutzen Sie für
nachträgliche Preisänderungen oder Rückgaben die vorgesehenen Aktionen
unter :doc:`rechnungskorrekturen` und :doc:`retouren`.
Eine Zahlungserstattung ist dabei getrennt von der Rechnungskorrektur
zu prüfen.

Eine elektronische XML-Rechnung können Sie mit dem Plugin
:doc:`/Buchhaltung/xrechnung` ausgeben.

Rechnungsausgangsbuch erstellen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Buchhaltung --> Rechnungen` und wählen Sie
unter der Rechnungsliste den Zeitraum und das Format für das
Rechnungsausgangsbuch aus. Über :guilabel:`Herunterladen` erhalten Sie
die gewählte Ausgabe.

Wenn Sie PDF-Rechnungen zusammenstellen, muss die serverseitige
Dokumentenerzeugung korrekt eingerichtet sein. Informationen zu
LibreOffice und weiteren Komponenten finden Sie unter
:doc:`/Installation/systemvoraussetzungen`.

Für den Buchungsexport an die Buchhaltung ist zusätzlich die
:doc:`/Plugins/datev`-Anbindung relevant.
