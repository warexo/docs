Warexo für den Betrieb einrichten
#################################

Diese Anleitung setzt eine funktionsfähige Warexo-Installation und einen
Benutzer mit Administrationsrechten voraus. Wenn Sie Warexo selbst installieren,
folgen Sie zuerst dem Kapitel :doc:`/Installation/index`.

Mandant und Benutzer
~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Einstellungen --> Mandant --> Stamm`. Prüfen Sie
   unter anderem Firmenname, Anschrift, E-Mail, Bankverbindung und Logo.
   Diese Daten erscheinen je nach Vorlage auf Rechnungen und anderen Dokumenten.
#. Kontrollieren Sie die :doc:`Nummernkreise </System/nummernkreise>`
   für Angebote, Aufträge, Rechnungen und weitere Belege. Wenn bereits Belege
   in einem anderen System existieren, stimmen Sie die Nummerierung darauf ab.
#. Legen Sie unter :menuselection:`Systemverwaltung --> Rechte --> Benutzer`
   persönliche Benutzerkonten an. Weisen Sie den Mitarbeitern nur die benötigten
   Mandanten und Rechte zu. Verwenden Sie das Administratorkonto nicht für die
   tägliche Auftragsbearbeitung.

Weitere Informationen zu Firmenstammdaten und Zugriffsrechten finden Sie
unter :doc:`/System/mandanten` und :doc:`/System/benutzerverwaltung`.

Steuern, Zahlung und Versand
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Prüfen Sie unter :menuselection:`Einstellungen --> Mandant --> Steuersätze`
die Steuersätze, die Sie für Ihre Artikel und Geschäftsfälle benötigen.
Stimmen Sie diese Einstellungen bei Bedarf mit Ihrer Buchhaltung ab.
Prüfen Sie auch die benötigten :doc:`Währungen und Sprachen </System/stammdaten>`.

Legen Sie unter :menuselection:`Einstellungen --> Mandant --> Zahlungsarten`
die benutzten Zahlungsarten an, beispielsweise Vorkasse. Bei einer
angebundenen Zahlungsschnittstelle müssen Handler und Plugin-Einstellungen
zusammenpassen.

Richten Sie unter :menuselection:`Einstellungen --> Mandant --> Versandarten`
mindestens eine Versandart ein. Die Versandart bestimmt unter anderem die
Versandkosten und gegebenenfalls den angesprochenen Versanddienstleister.
Für Ihren ersten manuellen Auftrag benötigen Sie nicht zwingend ein
Versandplugin.

Siehe :doc:`/System/zahlungsarten`, :doc:`/System/versandarten` und
:doc:`/Plugins/index`.

Lager vorbereiten
~~~~~~~~~~~~~~~~~

#. Legen Sie unter :menuselection:`Wareneingang --> Einstellungen --> Warenlager`
   Ihr Warenlager an. Konfigurieren Sie dessen Dimensionen, bevor Sie
   Lagerplätze anlegen.
#. Unter :menuselection:`Wareneingang --> Einstellungen --> Lagerplätze`
   legen Sie die physischen Lagerplätze an. Beginnen Sie beispielsweise mit
   einem Regalplatz, auf dem Sie Ware zählen und einlagern können.
#. Prüfen Sie, dass Lager und Lagerplätze für den aktiven Mandanten und die
   benötigten Mitarbeiter verfügbar sind.

Wenn Sie mit einem Scanner arbeiten möchten, richten Sie zusätzlich das
:doc:`WMS </WMS/einrichtung>` ein.

Ersten Artikel anlegen
~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Produkte --> Produktliste --> Neues Produkt`.
Legen Sie einen einfachen Artikel ohne Varianten an, etwa ein Notizbuch.

* Vergeben Sie einen Titel und eine eindeutige Artikelnummer.
* Hinterlegen Sie die EAN, wenn der Artikel einen Barcode besitzt.
* Tragen Sie den Verkaufspreis ein. Beachten Sie dabei die Mandanteneinstellung
  zur Netto- oder Bruttoeingabe.
* Aktivieren Sie die Lagerverwaltung für den Artikel.
* Hinterlegen Sie das Gewicht, wenn es für die Versandabwicklung benötigt wird.

Speichern Sie den Artikel. Stellen Sie anschließend den tatsächlich vorhandenen
Bestand durch eine Lagerbuchung oder Inventur her. Wenn zum Beispiel zehn
Notizbücher auf dem Regalplatz liegen, buchen bzw. zählen Sie dort zehn Stück.
Ändern Sie nicht einfach das Bestandsfeld im Artikelstamm.

Details: :doc:`/Artikelpflege/produkte/stamm`,
:doc:`/Artikelpflege/produkte/lager`,
:doc:`/Wareneingang/Bestand/lagerbuchungen` und
:doc:`/Wareneingang/Bestand/inventuren`.

Vertriebskanal anbinden
~~~~~~~~~~~~~~~~~~~~~~~

Wenn Sie Warexo mit einem Shop oder Marktplatz verbinden, richten Sie unter
:menuselection:`Systemverwaltung --> Schnittstellen --> Plugins` das
zugehörige Plugin ein. Prüfen Sie außerdem unter
:menuselection:`Systemverwaltung --> Schnittstellen --> Vertriebskanäle`,
welcher Kanal für Ihren Mandanten vorgesehen ist.

Welche Daten in welche Richtung übertragen werden, hängt von der Anbindung
ab. Informationen zur Einrichtung finden Sie in den jeweiligen
:doc:`Plugin-Anleitungen </Plugins/index>` und für den allgemeinen
Webshop-Connector unter :doc:`/Daten-Im-Export/webshop`.

.. attention::

   Beginnen Sie nicht ungeprüft mit einem vollständigen Export oder einem
   regelmäßigen Bestellimport. Stimmen Sie zuerst Artikelzuordnung, Preise,
   Bestände sowie Zahlungs- und Versandarten ab. Vermeiden Sie, dass bereits
   produktiv verarbeitete Aufträge erneut bearbeitet werden.

Ihr erster manueller Auftrag lässt sich auch ohne einen angebundenen Shop
anlegen. Fahren Sie mit :doc:`erster-auftrag` fort.
