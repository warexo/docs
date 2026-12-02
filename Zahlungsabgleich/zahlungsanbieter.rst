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
   Die Handler der unterstützten Shop-Zahlungsarten lauten
   ``psamazonpayment`` bzw. ``jagamazon``.
   Der stündliche Cron ruft bei hinterlegten Schlüsseln
   Abrechnungstransaktionen ab. Verwenden Sie die Liste
   :menuselection:`Buchhaltung --> Zahlungsabgleich --> Amazon Pay`
   zur Kontrolle. Amazon Pay ist nicht mit dem
   Zahlungsabgleich für den Marktplatz Amazon gleichzusetzen.

Klarna
   Hinterlegen Sie :guilabel:`Merchant-ID` und
   :guilabel:`Passwort` des autorisierten Kontos und prüfen Sie
   den Live-Modus. Die Zahlungsart verwendet den Handler ``klarna``.

   Im Plugin steht :guilabel:`Transaktionen importieren`
   zur Verfügung; der stündliche Cron ruft ebenfalls
   Transaktionen ab. Prüfen Sie unter
   :menuselection:`Buchhaltung --> Zahlungsabgleich --> Klarna`
   den importierten Vorgang. Beim Versand können Zahlungen
   aktiviert werden. Kontrollieren Sie insbesondere bei Teillieferungen
   die tatsächlich aktivierten Beträge, bevor Sie den
   Vorgang wiederholen.

Mollie
   Hinterlegen Sie den :guilabel:`API-Key` und wählen Sie
   den vorgesehenen Modus. Die Zahlungsart verwendet den Handler ``mollie``.

   Mit :guilabel:`Transaktionen importieren` können Sie
   den Import manuell anstoßen. Der stündliche Cron
   verarbeitet Zahlungen und Erstattungen und prüft
   ausstehende Erstattungen. In
   :menuselection:`Buchhaltung --> Zahlungsabgleich --> Mollie`
   können Sie die Transaktionen kontrollieren.

   Die Option :guilabel:`Sendungsnummern an Mollie im Cron übertragen`
   ist vorhanden, der Aufruf im stündlichen Cron ist derzeit
   jedoch nicht aktiv.

PayOne
   Das Plugin enthält die Option
   :guilabel:`PayOne-Transaktionen importieren` sowie
   :guilabel:`PayOne-Transaktionen ab dem Datum importieren`.
   Ordnen Sie die dazugehörige Zahlungsart dem Handler ``payone`` zu.

   Der Import ruft die Transaktionsdaten
   über den Oxid-Webshop-Connector ab. Dazu muss die
   Shop-Verbindung des Mandanten eingerichtet sein.
   Der stündliche Cron importiert bei aktivierter Option
   neue Einträge. Prüfen Sie in
   :menuselection:`Buchhaltung --> Zahlungsabgleich --> PayOne`
   die Referenz und Zuordnung des jeweiligen Auftrags.

Stripe
   Hinterlegen Sie die für die Integration erforderlichen
   :guilabel:`API Secret Key` und :guilabel:`Webhook Secret Key`.
   Prüfen Sie die Option
   :guilabel:`Bei Retoure/Storno Zahlung erstatten`.
   Verwenden Sie die Zahlungsart mit dem Handler ``stripe``.
   Für Zahlungslinks tragen Sie in dieser Zahlungsart die
   :guilabel:`Extranet-URL für Zahlungsabwicklung` ein.
   Der Textbaustein mit der Kennung ``stripeinstructions``
   und der Twig-Variable ``stripeLink`` wird für die
   Zahlungsanweisungen verwendet. Richten Sie die
   Rückmeldung des Zahlungsdienstleisters mit dem
   zuständigen Administrator ein.
   Bei einem Auftrag mit Stripe-Transaktionskennung
   werden im Widget :guilabel:`Stripe` die Zahlungsdaten
   sowie der Betrag in Warexo und bei Stripe angezeigt.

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

Beispiel: Im Auftrag über 80 Euro ist noch ein offener
Betrag zu sehen. Suchen Sie zuerst die zugehörige Transaktion
beim Zahlungsdienstleister bzw. in der Liste des Anbieters.
Vergleichen Sie Betrag, Kennung und Auftrag. Ist der
Anbieterimport noch nicht gelaufen, prüfen Sie den Cron
oder verwenden Sie den angebotenen manuellen Import.
Erfassen Sie nicht zusätzlich eine manuelle Zahlung,
solange unklar ist, ob der Abgleich noch aussteht.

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
