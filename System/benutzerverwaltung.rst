Benutzer und Zugriffsrechte
###########################

Für jeden Mitarbeiter sollte ein eigener Benutzer angelegt sein.
So lassen sich Änderungen nachvollziehen und Berechtigungen
gezielt vergeben.

Benutzer anlegen
~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Rechte --> Benutzer`
und wählen Sie :guilabel:`Neuer Benutzer`.

Aktiv
    Nur aktive Benutzer können sich anmelden.
Benutzername und E-Mail
    Anmeldename und E-Mail-Adresse des Mitarbeiters.
Passwort
    Verwenden Sie ein starkes, individuelles Passwort.
Vorname und Nachname
    Name des Mitarbeiters für die Zuordnung im System.
Mandanten
    Weisen Sie die Mandanten zu, in denen der Benutzer arbeiten soll.
WAWIListener-Benutzer und WAWIListener Server
    Zuordnung für die Druck- und Listener-Funktionen.
Bedienernummer (POS) und POS PIN
    Anmeldedaten für den Kassenbetrieb, falls der Benutzer eine Kasse
    bedienen soll.

Benutzergruppen
~~~~~~~~~~~~~~~~

Unter :menuselection:`Systemverwaltung --> Rechte --> Benutzergruppen`
können Sie gemeinsame Einstellungen für mehrere Mitarbeiter verwalten.
Vergeben Sie einen Titel und eine eindeutige Kennung und ordnen Sie den
Benutzern die entsprechenden Gruppen zu.

Die Gruppen können freigeschaltete Seiten, ausgeschlossene Routen
und Widgets sowie erlaubte Retourenmaßnahmen enthalten. Individuelle
Benutzereinstellungen und Gruppeneinstellungen wirken zusammen.

Berechtigungen
~~~~~~~~~~~~~~~

Warexo unterscheidet zwischen Seiten, einzelnen Aktionen und Widgets.

Seiten
    Ein Navigationsbereich, etwa die Auftragsliste oder Produktliste.
Routen
    Funktionen innerhalb der Anwendung, beispielsweise das Stornieren
    einer Bestellung.
Widgets
    Einzelne Bereiche einer Seite, etwa Lagerdaten im Artikel oder
    Kundenzahlungen im Auftrag.

Wenn Sie einzelne Seiten oder Routen ausdrücklich freischalten,
beschränken Sie damit den betreffenden Zugriff auf die freigegebenen
Einträge. Ausschlüsse können den Zugriff weiter einschränken.
Beachten Sie bei der Konfiguration auch bereits zugeordnete Gruppen.

Ein ausgeblendetes Widget ist keine allgemeine Berechtigungssperre
für alle Aktionen, die den gleichen Datensatz betreffen. Beschränken
Sie die relevanten Funktionen über die dafür vorgesehenen Rechte.

Die Kennung eines individuellen Formularwidgets wird im
:doc:`/Formular-Assistent/formulare` unter :guilabel:`Ident.`
angezeigt. Verwenden Sie die richtige Kennung statt einer frei
gewählten Bezeichnung.

Beispiele aus den Standardformularen:

* ``wid-id-product-stock``: Artikelwidget Lager
* ``wid-id-order-details``: Bestelldetails
* ``wid-id-orderbuyinglist-details``: Details einer Einkaufsliste

Suchen Sie die Kennung im Formular-Assistenten. Bei
abweichenden eigenen Formularen gilt die dort konfigurierte
Kennung. Prüfen Sie anschließend, welche Widgets in der
Benutzer- oder Benutzergruppenkonfiguration zur Auswahl
stehen. Ein Ausschluss gilt auch dann, wenn er über eine
der Gruppen des Benutzers vererbt wird.

Objektgruppen
~~~~~~~~~~~~~

Objektgruppen beziehen sich auf Datensätze statt auf einzelne
Navigationsseiten. Sie können damit beispielsweise Aufträge
bestimmten Mitarbeitern zuordnen oder auf eine Gruppe von Produkten
beschränken.

Unter :menuselection:`Systemverwaltung --> Rechte --> Objektgruppen`
legen Sie den Titel und die betroffene Entity fest. Bedingungen und
Ausschlussbedingungen erlauben die Abgrenzung der Datensätze.
Die erweiterte DQL-Konfiguration ist für Administratoren vorgesehen.

Beispiele für Rollen
~~~~~~~~~~~~~~~~~~~~

Lager
    Zugriff auf die benötigten Lager, Produkte, Lagerbuchungen und
    Picklisten. Für WMS-Benutzer siehe :doc:`/WMS/einrichtung`.
Verkauf
    Zugriff auf Kunden, Angebote, Aufträge und die für die
    Auftragsbearbeitung vorgesehenen Aktionen.
Buchhaltung
    Zugriff auf Rechnungen, Rechnungskorrekturen, Zahlungsabgleich
    und die benötigten Kreditorenbereiche.

Die Beispiele sind keine fertigen Rechtevorlagen. Legen Sie fest,
wer sensible Aktionen wie Rückzahlungen, Änderungen an Workflows
oder Benutzerverwaltung tatsächlich ausführen darf.

Zwei-Faktor-Authentifizierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Klicken Sie auf Ihren Benutzernamen in der oberen Leiste.
Dort können Sie die Authentifizierung mit Google Authenticator
einrichten. Scannen Sie den angezeigten QR-Code in der
Authenticator-App und klicken Sie auf :guilabel:`Aktivieren`.

Bei der folgenden Anmeldung verwenden Sie zusätzlich zum Passwort
den von der App erzeugten Code. Geben Sie den QR-Code, den
Einrichtungsschlüssel und die Anmeldecodes nicht weiter.

Wenn ein Mitarbeiter sein Gerät verloren hat, wenden Sie sich
an den zuständigen Administrator. Dieser muss die Identität und
Berechtigung des Mitarbeiters prüfen, bevor der Zugang neu
eingerichtet wird.
Bei einem Benutzer mit aktiver 2FA steht Administratoren in
der Benutzerbearbeitung die Aktion :guilabel:`2FA deaktivieren`
zur Verfügung. Lassen Sie den Mitarbeiter danach die
Zwei-Faktor-Authentifizierung erneut einrichten.

WMS-Zugang
~~~~~~~~~~

Die Benutzergruppe :guilabel:`WMS` erlaubt die Nutzung der
WMS-Oberfläche. Wenn ein Benutzer ausschließlich dort arbeiten
soll, können Sie ihm zusätzlich die Gruppe :guilabel:`Nur WMS`
zuordnen. Siehe :doc:`/WMS/einrichtung`.
