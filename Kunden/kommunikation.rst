Kundenkommunikation und Textbausteine
#######################################

Wiederkehrende Nachrichten können Sie als Textbausteine
hinterlegen, damit nicht jeder Mitarbeiter dieselben
Texte neu erfassen muss.

Textbaustein erstellen
~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Einstellungen --> Vorlagen --> Textbausteine`.
Legen Sie einen Baustein mit eindeutiger Bezeichnung,
Betreff und Nachrichtentext an.

Für dynamische Inhalte können Sie Twig verwenden.
Welche Variablen vorliegen, hängt vom Aufruf ab.
In einem Auftragsworkflow steht beispielsweise
die Auftragsentität zur Verfügung; für Textbausteine
im Ticketsystem kann zusätzlich die Variable
``order`` bereitgestellt werden.

Mit :guilabel:`BCC` und :guilabel:`Reply-To E-Mail-Adresse`
lassen sich zusätzliche Empfänger und eine abweichende
Antwortadresse hinterlegen. Prüfen Sie, dass die Zieladressen
zum jeweiligen Zweck passen.

Nachricht und Antwort
~~~~~~~~~~~~~~~~~~~~~

Textbausteine können unter anderem in Workflows für die
Auftrags- und Versandkommunikation eingesetzt werden.
Siehe :doc:`/Automatisierung/workflows`.

Wenn ein Kunde eine Rückfrage stellt, verwenden Sie bei
einem Ticket den zugehörigen Kontaktverlauf, statt eine
unverbundene neue Nachricht anzulegen. Trennen Sie
interne Notizen von Kundennachrichten.
Siehe :doc:`kontakt`.

Bei einem fehlenden Versand prüfen Sie die
E-Mail-Hintergrundjobs und das Maillog unter
:doc:`/System/hintergrundjobs`. So lässt sich nachvollziehen,
ob die Nachricht erzeugt oder bereits versendet wurde.
