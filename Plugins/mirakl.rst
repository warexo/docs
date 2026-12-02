Mirakl
######

Mirakl ist eine Plattform für unterschiedliche Marktplätze.
Das Warexo-Plugin kann mehrere Shops verwalten.

Shops verbinden
~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Mirakl Plugin`. Tragen Sie im Feld
:guilabel:`Shops` pro Shop eine Zeile nach diesem Schema ein:

.. code-block:: text

   <Shop-Id>|<Shop-Name>|<Instance>|<API-Key>

Verwenden Sie die Angaben des jeweiligen Marktplatzes.
Der API-Schlüssel ist vertraulich.

Unter Artikel sowie Bestand und Verfügbarkeit können Sie
Bilder-URL, Lieferzeiten, maximale Lagermenge und zusätzliche
Exportbedingungen festlegen.

Artikeldaten und Angebote
~~~~~~~~~~~~~~~~~~~~~~~~~

Die Mirakl-Felder im Artikel ermöglichen die Zuordnung zu
Shops und Kategorie sowie eigene Titel, Beschreibungen und Preise.
Falls die angebotene SKU von der internen Artikelnummer abweicht,
verwenden Sie :guilabel:`Mirakl abw. Angebot-SKU`.

Mit :guilabel:`Mirakl Deaktiviert` kann ein Angebot deaktiviert
werden. Überprüfen Sie den Status nach der Übertragung beim
Marktplatz. Eine lokale Änderung allein bestätigt den entfernten
Status nicht.

Bestellungen
~~~~~~~~~~~~

Unter :guilabel:`Bestellungen ab dem Zeitpunkt importieren`
geben Sie den Startzeitpunkt an. Prüfen Sie den Bestellnummernkreis
und die konfigurierte Versandart. Bei importierten Aufträgen
bleiben Shop- und Bestellkennungen für die Zuordnung relevant.

Die Anbindung unterstützt Bestellimport, Bestands- und
Versandexport, Rechnungsupload und Erstattungen.
Prüfen Sie bei einer Erstattung die bereits erfassten Zahlungen
und die Rückmeldung der Schnittstelle.

Wenn ein Angebot nicht aktualisiert wird, kontrollieren Sie
Shop-Zuordnung, SKU, Preis, Exportbedingung und Fehlermeldung.

Siehe :doc:`/Vertriebskanaele/arbeitsablauf`.
