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

Bankumsätze aus CSV
~~~~~~~~~~~~~~~~~~~

Verwenden Sie für eine CSV-Datei den
:doc:`CSV-Import </Daten-Im-Export/csv-import>` unter
:menuselection:`Systemverwaltung --> Im-/Export --> CSV-Import`
und wählen Sie die Tabelle :guilabel:`HBCI`.

Eine Ausgangsdatei für einen Zahlungseingang kann etwa
so aufgebaut sein (fiktive Daten):

.. code-block:: text

   Buchungs-ID;Datum;Valuta;Betrag;Auszahlung;Name;Konto;Saldo;Art;Referenz;Zweck
   DOKU-BUCH-1;2026-12-01;2026-12-01;40.00;0;Beispielkunde;DOKU-KONTO;140.00;X;REF-1;Auftrag 12345

Die Feldzuordnung richtet sich nach den tatsächlichen
Spalten Ihrer Bankdatei. In Warexo stehen unter anderem
folgende Datenfelder zur Verfügung:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - CSV-Feld im Beispiel
     - WAWI-Feld
   * - Buchungs-ID
     - ``ForeignId``
   * - Datum
     - ``BookDate``
   * - Valuta
     - ``Valuta``
   * - Betrag
     - ``Amount``
   * - Auszahlung
     - ``Outpayment``
   * - Name
     - ``CustomerName``
   * - Konto
     - ``Account``
   * - Saldo
     - ``Balance``
   * - Art
     - ``BookType``
   * - Referenz
     - ``Reference``
   * - Zweck
     - ``Purpose``

Verwenden Sie eine je Buchung und Mandant eindeutige,
stabile Buchungs-ID als Primärschlüssel. Bei
Zahlungseingängen muss ``Outpayment`` den Wert 0 haben.
Stimmen Sie bei Auszahlungen die Vorzeichen und die
Kennzeichnung mit dem Bankformat ab. Verwenden Sie
keinen Import, der bestehende Buchungen vorher löscht.

Kontrollieren Sie die neuen Umsätze in der Bankliste,
bevor Sie sie Aufträgen oder Verbindlichkeiten zuordnen.
Das Beispiel ist ein Feldmapping, kein fertig getestetes
Bankschema.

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
