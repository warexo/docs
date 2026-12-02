Lizenz und Wartungsfunktionen
#############################

Lizenzverwaltung
~~~~~~~~~~~~~~~~

Unter :menuselection:`Systemverwaltung --> Wartung --> Lizenzverwaltung`
finden Sie den :guilabel:`Lizenzschlüssel` sowie die
angezeigte Produktversion, gültige Domains und
gegebenenfalls das Ablaufdatum.

Wenn sich Ihre Lizenz geändert hat, tragen Sie den
neuen Schlüssel ein und speichern Sie. Warexo aktualisiert
dabei auch die Lizenzprüfung. Prüfen Sie anschließend
die angezeigten Lizenzinformationen.

Bei einer abgelaufenen, ungültigen oder gesperrten
Lizenz wenden Sie sich an den Warexo-Support.
Geben Sie den Lizenzschlüssel nicht in öffentlichen
Screenshots oder in frei zugänglichen Dokumenten weiter.

Die Lizenz der Installation ist nicht mit den an
Kunden verkauften :doc:`Produktlizenzen </Artikelpflege/produkte/lizenzen>`
zu verwechseln.

PHP-Skripte
~~~~~~~~~~~

Unter :menuselection:`Systemverwaltung --> Wartung --> PHP-Scripts`
können Administratoren eigene Skripte verwalten.
Ein gespeichertes Skript kann über die angebotene
Ausführungsfunktion ausgeführt werden.

Dieser Bereich dient technischen Erweiterungen. Ein
Skript kann Daten und die Verarbeitung in der Installation
verändern. Beschränken Sie den Zugriff auf die zuständigen
Administratoren. Führen Sie nur geprüfte, für Ihre
Installation bestimmte Skripte aus. Erstellen Sie vor
Änderungen an produktiven Daten ein
:doc:`Backup </System/backups>`.

Für gewöhnliche Aufgaben wie die Pflege von Stammdaten,
regelmäßige Exporte und automatische Auftragsaktionen
verwenden Sie stattdessen die dafür vorgesehenen
:doc:`Importe und Reports </Daten-Im-Export/index>`
und :doc:`Workflows </Automatisierung/index>`.

Listener Server
~~~~~~~~~~~~~~~

Die Listener-Verbindungen werden unter
:menuselection:`Systemverwaltung --> Wartung --> Listener Server`
verwaltet. Wie Sie einen Listener für Druck und lokale
Verarbeitung einrichten, steht in der
:doc:`/Installation/wawilistener`. Bei fehlenden
Druckaufträgen siehe :doc:`hintergrundjobs`.
