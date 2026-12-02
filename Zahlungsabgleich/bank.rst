Bankumsätze importieren und zuordnen
######################################

Öffnen Sie :menuselection:`Buchhaltung --> Zahlungsabgleich --> Bank`.
Hier können Sie die Banktransaktionen kontrollieren.
Die HBCI-Funktionen stehen je nach Konfiguration zusätzlich
unter :menuselection:`Auftragsverwaltung --> HBCI` zur Verfügung.

Umsätze übernehmen
~~~~~~~~~~~~~~~~~~

Wenn ein HBCI-Server eingerichtet ist, können Sie die
Umsätze über :guilabel:`Konto abgleichen` übernehmen.
Siehe :doc:`/Plugins/hbci-server`.

Alternativ lässt sich eine Umsatzdatei aus Ihrer Bank
einlesen. In der HBCI-Ansicht steht das Formular
:guilabel:`MT940/STA-Datei importieren` zur Verfügung.
Die Importfunktion erkennt auch die XML-Formate camt.052
und camt.053.

Für CSV-basierte Bankdaten gibt es Importmöglichkeiten;
das benötigte Mapping hängt vom Bankformat ab. Stimmen Sie
die Spalten und Betragsvorzeichen vor einem Import ab.

Zahlungseingänge prüfen
~~~~~~~~~~~~~~~~~~~~~~~~~

Wählen Sie in der HBCI-Ansicht
:menuselection:`Umsätze gegen prüfen --> Zahlungseingänge`.
Kontrollieren Sie die vorgeschlagenen Auftragszuordnungen
anhand von Verwendungszweck, Betrag und Kunde.

Beispiel: Der Kunde hat zu Auftrag 12345 insgesamt 100 Euro
zu zahlen und überweist zunächst 40 Euro. Ordnen Sie den
tatsächlich eingegangenen Betrag dem Auftrag zu. Speichern
Sie über :guilabel:`Aufträge speichern` und kontrollieren Sie
den noch offenen Betrag im Zahlungswidget. Für eine spätere
Überweisung erfassen Sie nur den zusätzlich eingegangenen Betrag.

Nicht jede Bankbuchung gehört zu einem Verkaufsauftrag.
Prüfen Sie im Zweifelsfall, ob die Zahlung eine Verbindlichkeit,
eine andere Buchung oder einen noch nicht zuordenbaren
Vorgang betrifft. Für Auszahlungen steht ein eigener Abgleich bereit.

Falsche oder doppelte Zuordnungen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Prüfen Sie im Bankeintrag und im Auftrag, ob die Zahlung bereits
zugeordnet wurde. Bei einer fehlerhaften Zuordnung verwenden
Sie die dafür vorgesehene Korrekturfunktion des Bankeintrags.
Kontrollieren Sie anschließend die Zahlungsdaten im betroffenen
Auftrag bzw. in der Verbindlichkeit.

Wenn derselbe Umsatz erneut in einer Datei enthalten ist,
prüfen Sie vor einer erneuten Zuordnung die vorhandene
Transaktion. Erzeugen Sie keine zweite Zahlung für einen
einzigen tatsächlichen Geldfluss.
