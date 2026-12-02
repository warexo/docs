KI-Textvorschläge (AI Prompts)
##############################

Warexo bietet eine Anbindung an OpenAI für konfigurierbare
Textvorschläge. Die Einrichtung erfolgt über das entsprechende
Plugin und die Prompt-Verwaltung.

Plugin konfigurieren
~~~~~~~~~~~~~~~~~~~~

Hinterlegen Sie im Plugin den autorisierten API-Schlüssel.
Die Einstellungen enthalten unter anderem

* :guilabel:`Open AI Model` und :guilabel:`Verfügbare AI-Modelle`,
* :guilabel:`System Prompt Vorlage` und :guilabel:`User Prompt Vorlage`,
* :guilabel:`Timeout` und :guilabel:`Max Tokens`,
* :guilabel:`Reasoning Effort` und :guilabel:`Abw. Base URL`.

Die unterstützten Optionen hängen vom verwendeten Modell
und dem API-Anbieter ab. Verwenden Sie nur freigegebene
Modelle und Endpunkte.

Prompts pflegen
~~~~~~~~~~~~~~~

Unter :menuselection:`Einstellungen --> Taxonomie --> AI Prompts`
finden Sie die Prompt-Konfiguration. Die Vorlagen können
Twig-Variablen für den jeweiligen Datensatz verwenden.

Ein möglicher Anwendungsfall ist ein Textentwurf zu einem
Artikel. Geben Sie die benötigten Artikelinformationen
und die gewünschten Anforderungen an den Text vor.

Prüfen Sie den Vorschlag vor einer Übernahme auf richtige
Produktdaten, Sprache und vollständige Angaben.
Senden Sie keine unnötigen personenbezogenen oder vertraulichen
Daten an die Schnittstelle. Ein generierter Text ist keine
fachliche Prüfung der eingegebenen Informationen.
