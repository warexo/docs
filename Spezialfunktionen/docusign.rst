DocuSign
########

Die DocuSign-Anbindung ermöglicht es, Dokumente über ein
autorisiertes DocuSign-Konto zur Unterschrift zu verwalten.

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`DocuSign`. Die Konfiguration enthält
unter anderem :guilabel:`Account Id`,
:guilabel:`Integration Key`, :guilabel:`Secret Key` und den
Live-Modus.

Die Plugin-Oberfläche bietet die Aktion
:guilabel:`DocuSign-App authorisieren`. Führen Sie bei
der Einrichtung die Autorisierung mit dem dafür
vorgesehenen Konto durch.

Dokumente bearbeiten
~~~~~~~~~~~~~~~~~~~~

Die konkrete Dokumentenausgabe hängt von den eingerichteten
Vorlagen und der DocuSign-Anbindung ab. Vor der Übertragung
prüfen Sie das Dokument, den Empfänger und den zugehörigen
Warexo-Datensatz.

Wenn ein Dokument geändert werden muss, kontrollieren Sie
zuerst dessen bisherigen Status. In neueren Versionen wurden
die Funktionen zum Zurückziehen von Dokumenten erweitert.
Eine bereits versendete Version sollte nicht unbemerkt durch
eine andere ersetzt werden.

Die Erstellung der Warexo-Vorlagen ist unter
:doc:`/Dokumente/index` beschrieben.
