Hintergrundaufgaben, Druck und E-Mail
#######################################

Warexo führt bestimmte Vorgänge im Hintergrund aus, beispielsweise
das Drucken von Dokumenten, den Versand von E-Mails oder die
regelmäßige Synchronisierung von Vertriebskanälen.

Zeitgesteuerte Aufgaben
~~~~~~~~~~~~~~~~~~~~~~~~

Unter :menuselection:`Systemverwaltung --> Hintergrund Jobs --> Crons`
finden Administratoren die Angaben für zeitgesteuerte Aufgaben.
Die vorgesehenen Cronjobs müssen auf dem Server eingerichtet sein,
damit regelmäßige Importe, Exporte und andere automatische
Vorgänge stattfinden.

Die zeitlichen Abstände hängen von der jeweiligen Aufgabe und
Installation ab. Vermeiden Sie mehrere parallel konfigurierte
Ausführungen desselben Jobs. Bei einem ausbleibenden Import
prüfen Sie zunächst den letzten Lauf, die Serverkonfiguration
und die Fehlermeldungen.

Druckjobs
~~~~~~~~~

Unter :menuselection:`Systemverwaltung --> Hintergrund Jobs --> Drucken`
finden Sie die Druckaufträge.

Wenn ein Dokument nicht am Drucker ankommt, prüfen Sie zunächst,
ob es erzeugt und ein Druckjob angelegt wurde. Kontrollieren Sie
den zugeordneten Benutzer und ob der entsprechende WAWIListener
mit Warexo verbunden ist. Hinweise zur Einrichtung finden Sie
unter :doc:`/Installation/wawilistener` und
:doc:`warexobridge-update`.

Ein vorhandener Druckjob ist kein Beleg dafür, dass der Drucker
das Dokument physisch ausgegeben hat.

E-Mail-Jobs und Maillog
~~~~~~~~~~~~~~~~~~~~~~~~~

In :menuselection:`Systemverwaltung --> Hintergrund Jobs --> E-Mails`
finden Sie die Einträge zur Hintergrundverarbeitung von E-Mails.
Unter :menuselection:`Systemverwaltung --> Hintergrund Jobs --> Maillog`
können Sie bereits protokollierte Nachrichten nachvollziehen.

Bei einer fehlenden Auftragsbestätigung oder Rechnung prüfen Sie
die Empfängeradresse, den Mailjob und das Maillog. Prüfen Sie
danach die Konfiguration und mögliche Fehler der Mailverarbeitung.

Beim erneuten Verarbeiten einer bereits abgeschlossenen Nachricht
kann eine weitere E-Mail entstehen. Vergewissern Sie sich deshalb,
dass die Nachricht wirklich erneut gesendet werden soll.

Informationen für den Support
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Notieren Sie bei Störungen den aktiven Mandanten, Zeitpunkt,
betroffene Auftrags- oder Artikelnummer, Jobtyp und den Wortlaut
der Fehlermeldung. Geben Sie dabei keine Zugangsdaten oder
unnötigen personenbezogenen Informationen weiter.
