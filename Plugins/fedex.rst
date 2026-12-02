FedEx
#####

Warexo enthält neben der älteren XML-Anbindung eine
REST-API-Anbindung für FedEx, die in den Release Notes
von November 2026 als Beta bezeichnet wird.

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Fedex`.

Für die REST-Anbindung stehen die Felder
:guilabel:`REST-API verwenden`, :guilabel:`REST API Key`
und :guilabel:`REST API Secret` zur Verfügung.
Die gesonderten Schlüsselfelder für das Tracking sind
nicht mit den Zugangsdaten zur Beauftragung zu verwechseln.

Kontrollieren Sie :guilabel:`Account Number` sowie die
benötigten Absender- und Gewichtseinstellungen. Die
Versandart verwendet den Handler ``fedex``.

Sendung bearbeiten
~~~~~~~~~~~~~~~~~~

Im Auftrag mit dieser Versandart öffnen Sie das Menü
:guilabel:`Fedex` und wählen :guilabel:`Beauftragen`.
Das Label kann anschließend heruntergeladen oder gedruckt
werden. Für eine vorhandene Sendung steht
:guilabel:`Stornieren` zur Verfügung.

Je nach Konfiguration der REST-Anbindung sind auch
Frachtkostenberechnung und Dokumentenupload verfügbar.
Prüfen Sie die Rückmeldung der Schnittstelle, insbesondere
nach einer Stornierung.

Siehe :doc:`/Versand/label`.
