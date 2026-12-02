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
finden Sie die Prompt-Konfiguration.

#. Vergeben Sie einen Titel und legen Sie unter
   :guilabel:`Entity` den Datensatztyp fest.
#. Wählen Sie im Feld :guilabel:`Feld` das Eingabefeld,
   für das der Vorschlag erzeugt werden soll.
#. Hinterlegen Sie :guilabel:`System Prompt` und
   :guilabel:`User Prompt`. Beide können die
   Twig-Variable ``entity`` verwenden.
#. Wählen Sie bei Bedarf ein eigenes :guilabel:`AI-Modell`.
   Ohne eigene Auswahl wird die Plugin-Einstellung verwendet.
   Im Plugin werden die verfügbaren Modelle zeilenweise
   eingetragen.
#. Mit :guilabel:`Bedingung` und Sortierung können Sie
   die Verwendung eines Prompts weiter bestimmen.

Öffnen Sie anschließend den betreffenden Datensatz.
Befindet sich das konfigurierte Feld in der Formularansicht,
erscheint die KI-Funktion am Eingabefeld. Über die
Prompt-Oberfläche können Sie einen Vorschlag abrufen
und weitere Anweisungen eingeben.

Das Ergebnis wird in das Eingabefeld übernommen und kann
den vorhandenen Inhalt ersetzen. Prüfen Sie ihn vor dem
Speichern. Kopieren Sie bei Bedarf den bisherigen Text,
bevor Sie einen Vorschlag abrufen.

Beispiel: Für einen kurzen Entwurf auf Basis des
Artikeltitels können Sie im User Prompt folgende
Vorlage verwenden:

.. code-block:: twig

   Artikel: {{ entity.title }}
   Schreibe einen kurzen sachlichen Entwurf.
   Erfinde keine Eigenschaften, die nicht angegeben sind.

Wählen Sie dazu die Artikel-Entity und das gewünschte
Textfeld. Ergänzen Sie weitere geprüfte Artikeldaten,
wenn der Titel allein nicht ausreicht.

Prüfen Sie den Vorschlag vor einer Übernahme auf richtige
Produktdaten, Sprache und vollständige Angaben.
Senden Sie keine unnötigen personenbezogenen oder vertraulichen
Daten an die Schnittstelle. Ein generierter Text ist keine
fachliche Prüfung der eingegebenen Informationen.
