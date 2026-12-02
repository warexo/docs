Benutzerdefinierte API-Integrationen (Beta)
#############################################

Mit :guilabel:`Benutzerdef. API-Integrationen` können
Administratoren eigene Vertriebskanäle an eine Fremdsystem-API
anbinden. Die Funktion ist als Beta gekennzeichnet und setzt
Kenntnisse der API und der Warexo-Datenstruktur voraus.

Richten Sie das Plugin unter
:menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
ein. Die Konfiguration erfolgt pro Vertriebskanal.

Unter den zusätzlichen Feldern des Kanals stehen je nach
Vorgang folgende Angaben bereit:

* API-URL und Authentifizierung.
* API-Route, HTTP-Methode und Header.
* Request und Response Mapping.
* Zuordnungen für Kategorie-, Hersteller-, Artikel- und Bestelldaten.
* Einstellungen für Fehlermeldungen und Exporte.

Die Route und das Mapping müssen zur API des Zielsystems passen.
Verwenden Sie für jeden Datensatz eine eindeutige Zuordnung und
speichern Sie keine Zugangsdaten in öffentlichen Beispielen.

Abläufe konfigurieren
~~~~~~~~~~~~~~~~~~~~~

Konfigurieren Sie getrennt den Stammdatenimport, das Anhängen
vorhandener Artikel, den Bestellimport sowie Artikel-, Bestands-
und Versandexporte. Eine erfolgreiche Authentifizierung bestätigt
noch nicht die fachliche Zuordnung.

Kontrollieren Sie die verknüpfte Kennung und die Fachwerte bei
einem bekannten Datensatz. Bei fehlerhaftem Antwort-Mapping
darf ein Vorgang nicht als erfolgreich betrachtet werden.

Die Warexo-API selbst ist unter :doc:`/Daten-Im-Export/api`
dokumentiert.


Verbindung und Datenformate
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie den betreffenden Vertriebskanal unter
:menuselection:`Systemverwaltung --> Schnittstellen --> Vertriebskanäle`
und aktivieren Sie :guilabel:`API-Integration`. Die
zusätzlichen Einstellungen finden Sie im Bereich
API-Integration.

Hinterlegen Sie die :guilabel:`API-Url` sowie
:guilabel:`Client Key / Benutzername` und
:guilabel:`Client Secret / Passwort`. Die API-Route
des jeweiligen Vorgangs wird an die Basis-URL angefügt.
Prüfen Sie daher die Zusammensetzung beider Angaben.

Die Felder für Request, Headers, Response Mapping und
Fehlermeldung können Twig-Ausdrücke enthalten. Der
Header-Ausdruck muss eine JSON-Liste der benötigten
HTTP-Header liefern. Ohne eigene Header wird ein
JSON-Content-Type verwendet.

Für die Auswahl :guilabel:`Bearer` führt Warexo die
konfigurierte Authentifizierung aus. Das Ergebnis des
Authentifizierungs-Mappings muss ein JSON-Objekt mit
dem Schlüssel ``accessToken`` liefern. Der Token wird
für die weiteren Aufrufe verwendet. Die Auswahl Basic
ist in der Oberfläche vorhanden, wird aber in der
derzeitigen gemeinsamen Authorization-Verarbeitung
nicht automatisch als Header umgesetzt.

Response Mapping
~~~~~~~~~~~~~~~~

Bei der Verarbeitung der Antwort stellt Warexo in
der Variable ``response`` folgende Informationen bereit:

* ``response.json``: als JSON interpretierte Antwort
* ``response.raw``: unverarbeitete Antwort
* ``response.responseCode``: HTTP-Statuscode

Beispiel: Hersteller importieren
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Angenommen, eine angebundene Schnittstelle liefert je
Seite eine Liste von Herstellern in der Form:

.. code-block:: json

   {
     "items": [
       {"id": "H-01", "name": "Beispielhersteller"}
     ]
   }

Die Hersteller-Zuordnung in Warexo erwartet je Eintrag
die Schlüssel ``foreignId`` und ``title``. Für genau
diese Beispielantwort kann das Feld
:guilabel:`Hersteller-Import: Response Mapping` so
konfiguriert werden:

.. code-block:: twig

   {% set rows = [] %}
   {% for manufacturer in response.json.items %}
       {% set rows = rows|merge([{
           'foreignId': manufacturer.id,
           'title': manufacturer.name
       }]) %}
   {% endfor %}
   {{ rows|json_encode|raw }}

Das Mapping ergibt eine JSON-Liste mit der externen
Kennung und dem Herstellertitel. Warexo verwendet
den Vertriebskanal und die externe Kennung, um
vorhandene Einträge wiederzufinden.

Für den Herstellerimport steht im Request die Variable
``step`` (ab 0) bereit. Warexo ruft bei einer nicht leeren
Ergebnisliste die nächste Seite auf. Die API-Anbindung
muss daher am Ende eine leere Liste liefern. Andernfalls
kann der Import nicht regulär enden.

Das Beispiel zeigt nur die Umwandlung der Antwortdaten.
API-Route, HTTP-Methode, Authentifizierung und
Seitennavigation müssen zu der tatsächlich eingesetzten
Schnittstelle passen. Prüfen Sie nach
:guilabel:`Hersteller importieren` die importierten
Kennungen und ordnen Sie sie dem Artikel zu.

Artikel- und Bestandsexport
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für den Artikel-Request steht unter anderem die Variable
``product`` zur Verfügung. Beim Bestandsexport ist es
die Liste ``products``. Das jeweilige Response Mapping
bestimmt, welche zurückgelieferten Felder Warexo übernimmt.

Über das Feld für die Fehlermeldung kann ein fachlicher
Fehler aus der Antwort abgeleitet werden, auch wenn die
HTTP-Verbindung erfolgreich war. Liefert der Ausdruck
einen nicht leeren Text, wird ein Fehler ausgelöst. Prüfen
Sie die Bedingungen anhand der vom Anbieter vorgesehenen
Fehlerantworten.

Verwenden Sie für eine neue Anbindung zunächst bekannte
Beispieldatensätze des Zielsystems. Ein Import oder Export
aller Datensätze sollte erst erfolgen, wenn die einzelnen
Mappings und insbesondere die Behandlung fehlender
Felder nachvollzogen wurden.
