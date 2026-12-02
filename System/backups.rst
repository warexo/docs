Datensicherung und Wiederherstellung
####################################

Sichern Sie Warexo regelmäßig und insbesondere vor einem Update
oder größeren Änderungen an Stammdaten und Konfigurationen.

Die Sicherung muss sowohl die Datenbank als auch die benötigten
Dateien der Installation abdecken. Dazu gehören beispielsweise
Konfiguration, hochgeladene Dateien und erzeugte Belege.
Ein Datenbank-Backup allein enthält nicht zwangsläufig alle
Dateien, die für die Wiederherstellung erforderlich sind.

Backups in Warexo
~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Wartung --> Backups`.
Dort finden Sie vorhandene Sicherungen mit Erstellungszeitpunkt
und Sicherungstyp. Warexo bietet Funktionen für das Erstellen,
Herunterladen, Löschen und Wiederherstellen von Backups.
Bei einer manuellen Sicherung kann auch der Web-Ordner
berücksichtigt werden.

Laden Sie benötigte Sicherungsdateien herunter und legen Sie
eine geschützte Kopie unabhängig vom Warexo-Server ab. Prüfen
Sie, welche Bereiche tatsächlich enthalten sind.

Wiederherstellung
~~~~~~~~~~~~~~~~~

.. warning::

   Die Wiederherstellung einer Sicherung kann neuere Daten
   überschreiben. Offene Aufträge, Lagerbewegungen, Zahlungen
   und andere Änderungen seit dem Sicherungszeitpunkt können
   verloren gehen.

Bevor der Administrator ein Backup wiederherstellt, sollte
er den Sicherungszeitpunkt, den Umfang und die Versionskompatibilität
prüfen, die Benutzer über die Unterbrechung informieren und
den aktuellen Zustand zusätzlich sichern.

Nach der Wiederherstellung prüfen Sie mit dem zuständigen
Mitarbeiter, welche Vorgänge seit dem Sicherungszeitpunkt
bereits in externen Systemen ausgeführt wurden. Aktivieren
Sie automatische Im- und Exporte erst, wenn klar ist, wie
mit den betroffenen Daten umgegangen werden soll.

Siehe :doc:`systemaktualisierung`.
