Kundenliste
########################

Unter :menuselection:`Kunden --> Kundenliste` finden Sie die Kundenstammdaten. Über :guilabel:`Neuer Kunde` legen Sie einen Kunden an. Prüfen Sie die Rechnungsanschrift, E-Mail-Adresse und gegebenenfalls weitere Lieferadressen, bevor Sie ein Angebot erstellen.

Stammdaten
~~~~~~~~~~~~~

Gruppen
    Kundengruppen des Kunden

Gesperrt
    Kennzeichnet einen gesperrten Kunden. Bei der Übernahme von Kontakten berücksichtigt Warexo diese Sperre.

Kundennummer
    Eindeutige Nummer des Kunden

Abw. Kundennummer Webshop
    Eventuell abweichende Kundennummer des Kunden im Webshop

Rechnungsdaten
    Firma, Mail, Anrede, Vorname, Nachname etc.

Ust.-ID Status
    Bei Firmenkunden wird hier vermerkt ob die Umsatzsteuer Ident Nr. geprüft wurde

Zus. Info zum Ust-ID Status
    Wenn Sie den Ust-ID Status über die Funktion :guilabel:`Ust. ID prüfen` geprüft haben wird
    die Antwort der Schnittstelle hier notiert. Die Funktion steht nur für EU Kunden mit eingetragener
    Ust. Ident. zur Verfügung.

Id für Kundenkarte
    ID-Nummer die auf der POS Kundenkarte verwendet wird

E-Mail Auftragsbestätigung / Rechnungsversand
    Abweichende E-Mail Adresse für AB oder Rechnungsversand

CC
    Schickt alle E-Mails zusätzlich an diese Adresse

Email for contact
    Abweichende E-Mail-Adresse für die Kontaktkommunikation.

Not send mails for employee contacts
    Unterdrückt Benachrichtigungen über Kontakte der zugeordneten Mitarbeiter an diesen Kunden.

Letzter Kontakt
    Wann wurde die letzte Kontaktnachricht mit dem Kunden ausgetauscht

Notiz
    Interne Notiz zum Kunden

Cross-Mandanten
    Weitere Mandanten, in denen der Kundenstamm verwendet werden kann.

Rechnungsempfänger
    Abweichender Kunde der Rechnungen erhalten soll

Arbeitgeber
    Erlaubt die Gruppierung von Kunden unter einem Arbeitgeber Kundenkonto,
    im Arbeitgeber Kundenkonto werden alle Kundenkontakte mit den Angestellten angezeigt.
    Außerdem erfolgt die Zeitabrechnung zentral auf dem Arbeitgeber Kundenkonto.

Technische Betreuer
    Weitere Benutzer der die Tickets des Kundenkontos sehen und beantworten kann

Adressen
    Weitere Lieferadressen

Ansprechpartner
    Liste der Ansprechpartner im Unternehmen

Konditionen
~~~~~~~~~~~~~

Netto-Modus
    Angebote an den Kunden werden automatisch im Netto Modus angelegt

Steuerfrei
    Für Rechnungen an den Kunden wird keine Mehrwertsteuer berechnet

Debitorenkonto
    DATEV Debitorenkonto

Kreditorenkonto
    DATEV Kreditorenkonto

Kostenstelle
    Kostenstelle für Rechnungslegung

Zahlungsart
    Standard Zahlungsart für neue Angebote

Kreditoren-Zahlungsart
    Standard Zahlungsart für Kreditorenrechnungen

Versandart
    Standard Versandart für neue Angebote

Sprache
    Standard Sprache für Dokumente und Kommunikation

Kontodaten / SEPA Mandat
    Kontodaten für SEPA Rechnungseinzug

Zahlungsziel Lastschrift
    Länge des Zahlungsziels für Lastschriften in Tagen

PayPal E-Mail-Adresse
    Abweichende PayPal E-Mail Adresse

Zahlungsziel
    Länge des Zahlungsziels in Tagen

Rechnungslimit
    Legt das Limit für offene Rechnungen fest

Skonto %
    Standard Skonto

Skonto Tage
    Standard Skonto Karenzzeit in Tagen

Zus. Info für Angebote
    Standard Zus. Info für Angebote

Vermittlerdaten
    Siehe :doc:`Vermittler </Auftragsbearbeitung/vermittler>`

Bonität
    Bonitätslevel des Kunden - ganzzahliger Wert

Uploads
~~~~~~~~~~~~~

Hier können Sie beliebige Dateianhänge zu einem Kunden hinterlegen z.B. unterschriebene Verträge

Umsatzsteuer-Identifikationsnummer prüfen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für eine Prüfung benötigt Warexo die USt-IdNr. des Mandanten,
die USt-IdNr. des Kunden und dessen Firmen- und Adressdaten.
Bei der Prüfung werden diese Angaben an den Abfragedienst
übermittelt.

#. Prüfen Sie unter :menuselection:`Einstellungen --> Mandant --> Stamm`
   die eigene USt-IdNr.
#. Öffnen Sie den betroffenen Firmenkunden. Kontrollieren
   Sie die USt-IdNr., den Firmennamen, Straße, Postleitzahl
   und Ort.
#. Wählen Sie :guilabel:`Ust. ID prüfen`.
#. Prüfen Sie die angezeigte Rückmeldung sowie die Felder
   :guilabel:`Ust.-ID Status` und
   :guilabel:`Zus. Info zum Ust-ID Status`.
   Warexo speichert bei der manuellen Prüfung auch den
   Zeitpunkt und den Statuscode.

Bei einer Abweichung der Adressdaten sollten Sie die
tatsächlichen Kundendaten klären, statt den Prüfstatus
manuell als erfolgreich zu behandeln.

Das Plugin :guilabel:`Umsatzsteuer Identifikationsnummern Check`
enthält die Einstellung :guilabel:`Druck aktivieren`.
Die aktuelle Abfrage speichert den Prüfstatus, stellt
aber keinen eigenständigen gedruckten Nachweis bereit.

Eine erfolgreich geprüfte USt-IdNr. entscheidet nicht
allein über die steuerliche Behandlung eines Auftrags.
Klären Sie diese bei Bedarf mit Ihrer Buchhaltung.
