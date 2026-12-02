Telecash
########

Mit Telecash kann ein Kunde einen offenen Auftrag über
einen Zahlungslink bezahlen. Die Anbindung setzt auf
die Online-Zahlungsabwicklung über das Warexo-Extranet;
sie beschreibt keine Kartenzahlung am Kassenterminal.

Einrichtung
~~~~~~~~~~~

1. Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
   und wählen Sie :guilabel:`Telecash`.
2. Hinterlegen Sie die vom Zahlungsdienstleister
   bereitgestellten Werte für :guilabel:`StoreID` und
   :guilabel:`SharedSecret`. Wählen Sie den passenden
   :guilabel:`Live Modus`.
3. Legen Sie eine :doc:`Zahlungsart </System/zahlungsarten>`
   mit dem Handler ``telecash`` an.
4. Hinterlegen Sie in dieser Zahlungsart die
   :guilabel:`Extranet-URL für Zahlungsabwicklung`.
   Ohne diese Einstellung kann Warexo keinen
   Zahlungslink erzeugen.
5. Prüfen Sie den Textbaustein
   :guilabel:`Telecash Zahlungsanweisungen`
   (Kennung ``telecashinstructions``).
   Die Twig-Variable ``telecashLink`` enthält den
   Zahlungslink für den Kunden.

Zahlung anfordern und prüfen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Weisen Sie einem Auftrag die Telecash-Zahlungsart zu.
Bei neuen offenen Aufträgen ohne Vertriebskanal
kann Warexo die Zahlungsanweisungen automatisch
per E-Mail senden, sofern der Mailversand dafür
aktiviert ist.

Um die Anweisungen manuell zu versenden, verwenden
Sie im Auftrag :guilabel:`Zahlungsanweisungen senden`.
Der Kunde öffnet den Link und führt die Zahlung aus.
Warexo verarbeitet die Rückmeldung des
Zahlungsdienstleisters und erfasst die Zahlung.

Prüfen Sie anschließend im Auftrag den Zahlungsstatus
und den offenen Betrag. Falls eine Zahlung noch
nicht erfasst ist, vergleichen Sie den Vorgang mit
dem Zahlungsdienstleister, bevor Sie einen neuen
Zahlungslink versenden.

Das Plugin führt bei Storno oder Retoure keine
automatische Erstattung aus. Prüfen Sie die
Rückzahlung direkt beim Zahlungsdienstleister
und gleichen Sie den Auftrag entsprechend ab.

Siehe :doc:`/Spezialfunktionen/extranet` und
:doc:`/Zahlungsabgleich/zahlungsanbieter`.
