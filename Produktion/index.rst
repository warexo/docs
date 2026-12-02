Produktionsaufträge
###################

Ein Produktionsauftrag unterscheidet sich von einem Set, dessen
Komponenten erst beim Verkauf zusammengestellt werden: Die
Materialien werden für die Produktion entnommen und die fertigen
Artikel anschließend in den Bestand aufgenommen.

Voraussetzungen
~~~~~~~~~~~~~~~

Richten Sie die Komponenten als Materialien ein und hinterlegen
Sie im zu fertigenden Artikel die benötigten Mengen.
Für die vollständige Produktionsabwicklung gibt es im Artikel
das Feld :guilabel:`Fertigungsauftrag` mit der Auswahl
:guilabel:`volle Funktionalität`. Die Einstellung
:guilabel:`nur auf Packliste` ist davon zu unterscheiden.
Die tatsächlich lagergeführten Artikel benötigen
passende Lagerplätze und aktive Lagerverwaltung.

Die Produktionsfunktionen sind für entsprechend konfigurierte
Artikel und Prozesse vorgesehen. Klären Sie bei einer Umstellung
von einem bisherigen Set-Artikel zuerst die Auswirkungen auf
Bestände und Bestellvorschläge.

Materialbedarf und Entnahme
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Produktionsübersicht zeigt Lieferantenbestellpositionen
für entsprechend gekennzeichnete Artikel. Legen Sie für den
Produktionsbedarf eine Bestellung für den dafür konfigurierten
Lieferanten an, wie unter :doc:`/Wareneingang/Einkauf/bestellungen`
beschrieben. Fügen Sie den zu fertigenden Artikel mit der
gewünschten Menge hinzu. Unter
:menuselection:`Wareneingang --> Produktionsaufträge --> Aufträge`
finden Sie die zu bearbeitenden Positionen. Prüfen Sie den
Artikel, die Menge, den zugeordneten Produktionsauftrag
und den Lagerplatz.

#. Wählen Sie die betreffende Position bzw. mehrere Positionen aus.
#. Rufen Sie :guilabel:`Material-Picklisten drucken` auf.
   Warexo erzeugt die Material-Pickliste, falls noch keine existiert.
#. Entnehmen Sie die benötigten Komponenten gemäß der Pickliste.
   Die Liste der Material-Picklisten finden Sie unter
   :menuselection:`Wareneingang --> Produktionsaufträge --> Material-Picklisten`.
#. Verwenden Sie :guilabel:`Materialien ausbuchen` für die
   tatsächlich der Produktion zugeführten Materialien.

Die Aktion erzeugt eine Lagerausbuchung für die Materialien.
Bei einigen Komponenten kann die Option
:guilabel:`Produktionsaufträge: Material nicht ausbuchen`
hinterlegt sein. Prüfen Sie daher die Materialzuordnung vorab.

Fertigen Artikel einbuchen
~~~~~~~~~~~~~~~~~~~~~~~~~~

Wenn die gesamte offene Menge tatsächlich fertiggestellt wurde,
wählen Sie bei der Produktionsposition :guilabel:`Fertig`.
Warexo bucht die offene Menge des fertigen Artikels ein.
Der Lagerplatz ergibt sich aus den zugeordneten oder
ermittelten Plätzen des Produktionsauftrags.

.. attention::

   Die Aktion :guilabel:`Fertig` ist eine Bestandsbuchung
   und nicht bloß ein Arbeitsstatus. Verwenden Sie sie erst
   nach der Herstellung der noch offenen Menge.

Beispiel
~~~~~~~~

Aus zwei Materialeinheiten A und einer Materialeinheit B
entsteht ein Produkt. Für drei fertige Produkte benötigt
die Produktion somit sechs A und drei B.

Nach der Entnahme und Ausbuchung vermindert sich der Bestand
von A und B um diese Mengen. Sobald die drei Produkte
hergestellt sind, werden drei fertige Artikel eingebucht.
Kontrollieren Sie die Warenbewegungen der Materialien und
des Endartikels unter
:doc:`/Wareneingang/Bestand/warenbewegung`.

Die Einstellungen zum Lagerbestandsexport bestimmen,
ob bei der Verfügbarkeit des fertigen Artikels auch
Materialbestände berücksichtigt werden. Das ändert
nicht die tatsächlich vorhandene Menge fertiger Produkte.
