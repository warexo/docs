DHL Express
###########

DHL Express besitzt eine eigene Schnittstelle und ist von
der gewöhnlichen DHL-Paketanbindung zu unterscheiden.

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`DHL Express`. Für die MyDHL-API
gibt es die Option :guilabel:`MyDHL-API benutzen`.
Hinterlegen Sie :guilabel:`Benutzer`, :guilabel:`Passwort`
und :guilabel:`Kundennummer` gemäß Ihrem Vertrag.
Verwenden Sie den Live-Modus erst für die produktive Beauftragung.

Legen Sie eine Versandart mit dem Handler ``dhlexpress`` an
und prüfen Sie die zum Vertrag passenden Versandoptionen.

Label und internationale Sendung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie einen Auftrag mit dieser Versandart. Im Menü des
Dienstleisters wählen Sie :guilabel:`Beauftragen`.
Anschließend können Sie das Label herunterladen oder drucken.
Für ein bereits erzeugtes Label wird :guilabel:`Stornieren`
angeboten.

Die neueren Versionen unterstützen zusätzliche Angaben für
den Auslandsversand, darunter Incoterm und alternativer
Zolltitel am Artikel sowie den Upload von Rechnung und
Zollinhaltserklärung. Welche Dokumente benötigt werden,
hängt von der Sendung ab.

Prüfen Sie vor dem Erstellen die erforderlichen Zolldaten
und den vereinbarten Service. Siehe :doc:`/Versand/label`.
