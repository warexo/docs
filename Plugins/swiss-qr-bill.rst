Swiss QR Bill
#############

Das Plugin ergänzt Rechnungsinformationen um einen QR-Code
oder einen vollständigen Zahlschein. Es ersetzt weder die
Rechnung noch den Zahlungsabgleich.

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Swiss QR Bill`.

* Hinterlegen Sie sowohl die :guilabel:`BESR-ID` als auch
  die :guilabel:`QR-Invoice IBAN` für Ihr Konto. Beide
  Felder sind für die Erzeugung erforderlich.
* Unter :guilabel:`Verwendungszweck` und
  :guilabel:`Zus. Info` können Sie Twig-Ausdrücke verwenden.
  Es stehen ``order``, ``offer`` und ``appservice`` zur
  Verfügung. Ist der Verwendungszweck leer, verwendet
  Warexo die Rechnungsnummer bzw. die Bestellnummer,
  falls noch keine Rechnungsnummer vorhanden ist.
* Wählen Sie unter :guilabel:`Typ` zwischen
  :guilabel:`QR-Code` und :guilabel:`Zahlschein`.
  Ohne Auswahl wird der vollständige Zahlschein erzeugt.
* Mit :guilabel:`Bildbreite (px)` und :guilabel:`Bildhöhe (px)`
  können Sie die Bildgröße vorgeben. Tragen Sie bei
  einer abweichenden Größe beide Werte ein.
* Die Option :guilabel:`Zahlschein/QR-Code nur für CH Kunden`
  begrenzt die Ausgabe auf Aufträge mit Rechnungsland
  Schweiz.

Ausgabe auf der Rechnung
~~~~~~~~~~~~~~~~~~~~~~~~

Der QR-Zahlschein steht für die Zahlungsart mit dem Handler
``invoice`` sowie bei noch unbezahlter Vorkasse
(Handler ``prepayment``) zur Verfügung.

Die Darstellung wird aus den zusätzlichen Rechnungsinformationen
in die Dokumentvorlage eingebunden. Für ODF-Vorlagen steht dazu
der Twig-Ausdruck
``{{ get_invoice_additional_info(order,'odf')|raw }}``
zur Verfügung.

Warexo verwendet die Anschrift des Mandanten, die Rechnungsadresse
des Kunden, die Währung und den offenen Zahlungsbetrag.
Die zur Erstellung des Bildes erforderlichen Daten werden
an einen Warexo-Dienst übertragen.

Erzeugen Sie eine Rechnung mit der vorgesehenen Vorlage
und kontrollieren Sie die Kontodaten, den Betrag, die Währung,
die Referenz und die Darstellung des Zahlscheins. Fehlt er,
prüfen Sie den Zahlungsart-Handler, die Kontoeinstellungen,
die Länderbeschränkung und die Dokumentvorlage.

Siehe :doc:`/Auftragsbearbeitung/rechnungen`,
:doc:`/System/zahlungsarten` und :doc:`/Zahlungsabgleich/index`.
