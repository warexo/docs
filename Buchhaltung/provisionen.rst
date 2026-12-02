Provisionen und Kommissionsverträge
###################################

Bei einem vermittelten Verkauf oder einem Verkauf von Waren in
Kommission ist gegebenenfalls ein Anteil des Erlöses an eine andere
Person oder ein anderes Unternehmen abzuführen. In Warexo stehen
dafür unterschiedliche Bereiche zur Verfügung.

Provisionen abrechnen
~~~~~~~~~~~~~~~~~~~~~

Das Plugin :guilabel:`Verbindlichkeiten und Provisionen`
enthält Einstellungen für die Provisionsberechnung.
Dazu gehören die Dauer der Wartefrist in Tagen,
der früheste zu berücksichtigende Bestellzeitpunkt,
weitere Mandanten für die Abrechnung und die
Aufschlüsselung einzelner Verkäufe in Verbindlichkeiten.
Prüfen Sie auch die Netto-Einstellung und gegebenenfalls
die Standard-Provisionsformel.

Unter :menuselection:`Kreditorenverwaltung --> Provision --> Provisionen`
werden Verkäufe von Artikeln mit zugeordnetem
Marktplatzbenutzer oder Kommissionär aufgeführt.

#. Prüfen Sie bei den abzurechnenden Positionen den
   Auftragsstatus, Zahlungseingang, Versand und bereits
   angelegte Verbindlichkeiten.
#. Markieren Sie die Positionen und verwenden Sie
   :guilabel:`Verbindlichkeiten erstellen`. Warexo
   prüft, ob die Positionen abgerechnet werden können.
#. Prüfen Sie die erzeugten Verbindlichkeiten pro
   Empfänger und die angewendeten Provisionskonditionen.
   Die Verbindlichkeit ist noch keine Auszahlung.

Die weitere Bearbeitung ist unter :doc:`verbindlichkeiten`
beschrieben.

Vermittlerprovisionen
~~~~~~~~~~~~~~~~~~~~~

Im Angebot können Sie den Vermittler und die vereinbarte Provision
hinterlegen. Die aus den Verkäufen entstandenen Provisionen finden
Sie unter :menuselection:`Kreditorenverwaltung --> Provision --> Vermittlerprovisionen`.

Prüfen Sie dort die zugrunde liegenden Aufträge, den
Auszahlungszeitpunkt und die vereinbarten Konditionen.
Siehe :doc:`/Auftragsbearbeitung/vermittler`.

Für Affiliate-Transaktionen aus Adcell gibt es eine eigene
Anbindung. Siehe :doc:`/Plugins/adcell`.

Kommissionsverträge
~~~~~~~~~~~~~~~~~~~

Unter :menuselection:`Kreditorenverwaltung --> Kommission --> Kommissionsverträge`
verwalten Sie Verträge für Kommissionsware. Die Stammdaten umfassen
u. a. den Kunden, Titel, Nummer, Vertragsdatum, Status und
Provisionskonditionen.

Hinterlegen Sie die vereinbarten Artikel und Konditionen im Vertrag.
Für den Kommissionär kann ein prozentualer oder fixer Provisionsanteil
oder eine Provisionsformel eingerichtet werden. Prüfen Sie die
tatsächlich zugeordneten Verkäufe, bevor Sie die Abrechnung erstellen.

Aus dem Kommissionsvertrag lassen sich Verbindlichkeiten erzeugen.
Kontrollieren Sie deren Positionen und Beträge wie unter
:doc:`verbindlichkeiten` beschrieben. Auch die Rückgabe von
Kommissionsware ist eine eigene Aktion. Verwenden Sie für nicht
verkaufte oder zurückgegebene Ware die für den Vertrag passende
Verarbeitung, statt nur den Auszahlungsstatus zu ändern.
