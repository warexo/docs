Rechnungskorrekturen
####################

Eine Rechnungskorrektur gehört zu einem bestehenden Auftrag. Verwenden
Sie sie, wenn Sie dem Kunden einen Teil des berechneten Betrags
gutschreiben, Positionen stornieren oder eine Retoure mit Gutschrift
abrechnen möchten.

Eine Rechnungskorrektur, eine Erstattung des Geldes und eine
Lagerbuchung sind verschiedene Vorgänge. Prüfen Sie nach einer
Korrektur alle drei, soweit sie den jeweiligen Fall betreffen.

Teilgutschrift für eine Position
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie den Auftrag unter :menuselection:`Auftragsverwaltung --> Aufträge`.
Wählen Sie bei der gewünschten Auftragsposition :guilabel:`Aktion`.
Im Bereich :guilabel:`Teilgutschrift` geben Sie den Bruttobetrag
und gegebenenfalls eine Referenz ein. Wählen Sie :guilabel:`Gutschreiben`.

Beispiel: Ein Artikel kostet 20 Euro. Der Kunde behält ihn, erhält
jedoch einen vereinbarten Preisnachlass von 5 Euro. Die Gutschrift
beträgt 5 Euro, nicht die gesamte Artikelmenge. Eine Lagerbuchung
ist dafür nicht erforderlich.

Abhängig von Zahlungsart und Einstellungen kann die Erstattung
durch die Zahlungsschnittstelle erfolgen. Prüfen Sie vor einem
manuellen Erstattungsversuch die bereits erfassten Zahlungen.

Position oder Auftrag stornieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Wenn eine ganze Position storniert werden soll, verwenden Sie die
Storno-Aktion der Position. Soll der gesamte Auftrag storniert
werden, verwenden Sie den entsprechenden Storno im Auftrag.

Bei bereits versandter Ware müssen die erforderlichen Retouren
abgeschlossen sein. POS-Aufträge können nicht auf diesem Weg
storniert werden; verwenden Sie dafür die Kasse.

.. warning::

   Ein stornierter Auftrag kann nicht einfach als unveränderter
   Auftrag weitergeführt werden. Prüfen Sie vor der Aktion, welche
   Positionen, Teillieferungen und Belege betroffen sind, sowie ob
   eine tatsächliche Rücksendung noch aussteht.

Erstattungsstatus
~~~~~~~~~~~~~~~~~

Nach einer Gutschrift zeigt das Zahlungswidget gegebenenfalls einen
noch zu erstattenden Betrag. Welche Erstattungsfunktion angeboten
wird, hängt von der Zahlungsart ab. Bei bestimmten Bank-Zahlungsarten
steht ein SEPA-Download zur Verfügung, bei anderen Zahlungsarten
kann eine Erstattung über die Schnittstelle ausgelöst werden.

Überweisen Sie den Betrag nicht erneut, wenn die Schnittstelle
die Erstattung bereits erledigt hat. Stimmen Sie den angezeigten
Erstattungsbetrag mit dem tatsächlichen Geldfluss ab.

Rechnungskorrektur stornieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Bei einer fehlerhaften Rechnungskorrektur prüfen Sie im Widget
:guilabel:`Bestelldetails`, ob die zugehörige Storno-Aktion verfügbar
ist. Eine bereits gebuchte Retoure oder ausgeführte Rückzahlung
erfordert eine gesonderte Klärung. Kontrollieren Sie danach den
Auftrag, die Belege und die Zahlungsdaten.

Die Übersicht der Rechnungskorrekturen erreichen Sie über
:menuselection:`Buchhaltung --> Rechnungskorrekturen`. Dort können
Sie Belege nach Zeitraum suchen und ausgeben.

Für physische Rücksendungen siehe :doc:`retouren`.
