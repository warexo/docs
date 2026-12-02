Zahlungsanbieter einrichten und abgleichen
##########################################

Warexo kann Zahlungen aus verschiedenen angebundenen
Zahlungsdiensten übernehmen. Die Zahlungsart eines Auftrags
muss zum zugehörigen Handler passen. Die Plugin-Einstellungen
finden Sie unter
:menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`.

Zahlungsschnittstellen
~~~~~~~~~~~~~~~~~~~~~~

PayPal
   Siehe :doc:`/Plugins/paypal`. Neben den bisherigen
   API-Zugangsdaten gibt es :guilabel:`Rest API Client ID`
   und :guilabel:`Rest API Secret`. Prüfen Sie den
   Importzeitpunkt für Transaktionen und die Option
   :guilabel:`Bei Retoure/Storno Zahlung erstatten`.

Amazon Pay
   Das Plugin :guilabel:`Amazon Pay` besitzt die
   Einstellungen :guilabel:`Public-Key-ID` und
   :guilabel:`Private key` sowie Live-Modus.
   Mit :guilabel:`Bei Storno/Retouren nicht automatisch erstatten`
   lässt sich die automatische Erstattung unterbinden.

Klarna
   Hinterlegen Sie :guilabel:`Merchant-ID` und
   :guilabel:`Passwort` des autorisierten Kontos und prüfen Sie
   den Live-Modus. Die Zahlungsart verwendet den Handler ``klarna``.

Mollie
   Hinterlegen Sie den :guilabel:`API-Key` und wählen Sie
   den vorgesehenen Modus. Mit der Option
   :guilabel:`Sendungsnummern an Mollie im Cron übertragen`
   können Trackingdaten automatisch übermittelt werden.
   Die Zahlungsart verwendet den Handler ``mollie``.

PayOne
   Das Plugin enthält die Option
   :guilabel:`PayOne-Transaktionen importieren` sowie
   den Importbeginn. Ordnen Sie die dazugehörige
   Zahlungsart dem Handler ``payone`` zu.

Stripe
   Hinterlegen Sie die für die Integration erforderlichen
   :guilabel:`API Secret Key` und :guilabel:`Webhook Secret Key`.
   Prüfen Sie die Option
   :guilabel:`Bei Retoure/Storno Zahlung erstatten`.
   Die Stripe-Informationen können im Auftrag angezeigt werden.

Telecash
   Siehe :doc:`/Plugins/telecash` für die Online-Zahlung
   über einen Extranet-Zahlungslink.

Verwenden Sie ausschließlich die autorisierten Zugangsdaten
Ihres Kontos. Geben Sie Schlüssel nicht in Supporttickets oder
Screenshots weiter.

Zahlungen im Auftrag prüfen
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für mehrere Anbieter stehen eigene Listen unter
:menuselection:`Buchhaltung --> Zahlungsabgleich` zur Verfügung;
Stripe-Daten können im Auftrag geprüft werden. Suchen Sie eine
Transaktion anhand der zugehörigen Kennung und vergleichen
Sie Betrag, Auftrag und Status.

Wenn ein Auftrag noch als offen erscheint, prüfen Sie zuerst,
ob die Zahlung tatsächlich abgeschlossen und importiert ist.
Je nach Anbieter erfolgt der Abgleich über Hintergrundjobs
oder Schnittstellenereignisse.

Erstattungen
~~~~~~~~~~~~

Eine Rechnungskorrektur kann einen Erstattungsbetrag erzeugen.
Ob dieser automatisch an den Zahlungsanbieter übermittelt
wird, hängt von der Mandanten- und Plugin-Konfiguration ab.

Kontrollieren Sie den zu erstattenden Betrag und bereits
ausgeführte Rückzahlungen im Auftrag. Bei einer notwendigen
manuellen Erstattung verwenden Sie die dort angebotene
Funktion. Prüfen Sie anschließend den Status beim
Zahlungsanbieter, bevor Sie erneut erstatten.

Siehe :doc:`/Auftragsbearbeitung/rechnungskorrekturen`.
