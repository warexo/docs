Shopify
#######

Das Shopify-Plugin nutzt die Webshop-Anbindung für den
Datenaustausch. Der Funktionsumfang hängt von der Version
und den Berechtigungen des Shopify-Kontos ab.

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Shopify`. Die Anbindung besitzt die
Einstellungen:

* :guilabel:`Api Schlüssel`
* :guilabel:`Passwort`
* :guilabel:`Shop URL`
* :guilabel:`Sales Channel ID`
* :guilabel:`Bestellstatus "Abgeschlossen"`
* :guilabel:`Aktiv`

Das Feld :guilabel:`Bestellstatus "Abgeschlossen"`
legt fest, welcher Warexo-Bestellstatus für den angebundenen
Shop das Abschließen der Bestellung auslöst. Das Plugin
verarbeitet die Webshop-Aufträge über den Vertriebskanal
mit der Kennung ``webshop``. Prüfen Sie daher insbesondere,
dass der Mandant und dieser Kanal zum Shopify-Shop gehören.

Verwenden Sie die für Ihre Warexo-Version vorgesehene
autorisierte Integration. Klären Sie mit dem Support, falls
die aktuellen Zugangsdaten nicht zu den Feldern passen.

Datenaustausch
~~~~~~~~~~~~~~

Legen Sie fest, in welchem System die Stammdaten und Bestände
gepflegt werden. Prüfen Sie zunächst die Zuordnung eines
Artikels, bevor Sie vollständige Produktdaten exportieren.
Bei importierten Bestellungen kontrollieren Sie die
Artikelvarianten, Zahlungs- und Versandart.

Warexo reagiert bei verbundenen Webshop-Aufträgen
auf Statusänderungen, Versand, Storno, Zahlung und
Erstattung. Bei Teillieferungen und Teilzahlungen
unterscheidet das Plugin diese Vorgänge von der
vollständigen Bearbeitung. Kontrollieren Sie den
Status und die Beträge in Shopify, nachdem Sie einen
solchen Vorgang in Warexo ausgeführt haben.

Die allgemeinen Schritte finden Sie unter
:doc:`/Vertriebskanaele/arbeitsablauf` und
:doc:`/Daten-Im-Export/webshop`.
