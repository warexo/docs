UPS
###

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`UPS`. Die Einstellungen für die
neuere API enthalten :guilabel:`Client ID (neue API)` und
:guilabel:`Client Secret (neue API)`. Tragen Sie auch Ihre
:guilabel:`UPS-Kundennummer` ein. Die früheren Felder für
Zugriffsschlüssel, Benutzer und Passwort sind als veraltet
gekennzeichnet.

Prüfen Sie Absenderdaten, Standardgewicht und den Live-Modus.
Legen Sie eine Versandart mit dem Handler ``ups`` an.

Sendung bearbeiten
~~~~~~~~~~~~~~~~~~

Öffnen Sie den Auftrag mit der UPS-Versandart.
Das UPS-Menü enthält die Aktion :guilabel:`Beauftragen`.
Nach erfolgreicher Beauftragung stehen
:guilabel:`Label herunterladen` und :guilabel:`Label drucken`
zur Verfügung.

Wenn sich die Sendung geändert hat, verwenden Sie
:guilabel:`Stornieren` und prüfen die Rückmeldung, bevor Sie
ein neues Label beauftragen.

Siehe :doc:`/Versand/label`.
