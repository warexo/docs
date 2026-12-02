Stamm
^^^^^

Stammdaten
~~~~~~~~~~~

Aktiv
    Nur Aktive Artikel werden exportiert und in den angeschlossenen Systemen angezeigt

Titel
    Der Titel des jeweiligen Artikels.

Zus. Titel
    Ein zusätzlicher Titel für den Artikel für z.B. Unterüberschriften, wird je nach Exportsystem verwendet

Sortierung
    Die Artikel in den Fremdsystemen und innerhalb der Warenwirtschaft werden normalerweise wenn möglich nach dieser Zahl aufsteigend sortiert.

Artikelnummer
    Die Artikelnummer innerhalb Ihres Unternehmens, bitte achten Sie darauf für jeden Artikel eine eindeutige nicht doppelt vorkommende Artikelnummer zu verwenden

Preis
    Der Brutto VK-Preis dieses Artikels

EAN
    Jeder Artikel der über einen Zwischenhändler verkauft wird erhält im Normalfall eine EAN oder GTIN Nummer.
    Sie sollten diese Nummer auf jeden Fall eintragen, ohne diese Nummer ist ein sinnvolles Arbeiten mit einem Barcode Scanner nur bedingt möglich.

Interne EAN
    Sollte für einen Artikel keine EAN zur Verfügung stehen haben Sie die Möglichkeit eine interne EAN zu generieren.
    Die interne EAN wird automatisch vergeben sobald Sie das erste mal das Artikeletikett mit interner EAN drucken oder herunter laden.

Beschreibung
    Eine kurze Beschreibung Ihres Artikels in unter 255 Zeichen

Name der Auswahl
    Sollte dieses Produkt Varianten besitzen muss hier der Titel der Auswahl der Variante eingetragen werden.
    Sollten die Varianten dieses Produkts also die z.B. die Größen beinhalten so sollten Sie hier **Größe** eintragen,
    bei Farben **Farbe** usw.

Mandanten
    Für welche Mandanten dieser Artikel angezeigt wird

Optionen
    Weist :doc:`/Artikelpflege/optionen` zu

Kategorien
    Weist :doc:`/Artikelpflege/kategorien` zu

Hauptkategorie
    Hauptkategorie des Artikels, wird in den Exportsystemen verwendet (z.B. für die Canonical URL im Webshop)

Hersteller
    Weist den :doc:`/Artikelpflege/hersteller` zu


Beschreibung
~~~~~~~~~~~~~~~
Vollständige Beschreibung Ihres Artikels die frei formatiert werden kann

Erweiterte Informationen
~~~~~~~~~~~~~~~~~~~~~~~~~

Ist Kaufgutschein
    Setzen Sie diese Option wenn es sich bei diesem Artikel um einen Kaufgutschein handelt, wichtig für die Steuerrechtliche Behandlung in Export Systemen

Guthabenkarte
    Setzen Sie diese Option wenn es sich bei diesem Artikel um eine Guthabenkarte handelt, diese wird im POS System auf das Kundenkonto aufgeladen

Erstellt / Aktualisiert am
    Informationen zu Erstellungsdatum

Hersteller-Artikelnummer (MPN)
    Manche Hersteller führen eine interne MPN (Manufacturer Part Number) für Ihre Artikel, wenn diese vorliegt können Sie diese hier eintragen und für spätere Bestellungen beim Händler übermitteln.

Hersteller EAN
    Analog zur MPN führen manche Händler eine andere EAN des Produktes wie Sie, das kann passieren wenn Sie das Produkt veredeln und mit einer eigenen EAN versehen.

Aktiv ab / bis
    Aktiviert den Artikel nur in diesem Zeitraum, wird aktuell nur im Webshop berücksichtigt

Suchbegriffe
    Geben Sie hier die Suchbegriffe ein mit denen das Produkt später in den Export Systemen gefunden werden soll

Tags
    Sollte eines Ihrer Export Systeme über eine sog. Tag Funktion (Schlagwörter) verfügen so können Sie hier beliebige Schlagworte angeben.

(Text für) Externe URL
    Soll der Artikel im Export System mit einer Informationsseite o.Ä. verknüpft werden können Sie die nötigen Informationen hier hinterlegen.

Ursprungsland
    Land aus dem der Artikel ursprünglich stammt

Zolltarifnummer
    Zolltarifnummer für die Ausfuhr der Artikels (siehe `Zollportal <https://www.zolltarifnummern.de/>`__)

Zus. Info
    Zusätzliche Informationen zu diesem Artikel

FSK-18
    Marker für FSK-18 Artikel die nur erwachsenen Kunden angeboten werden dürfen

Mindestalter
    Mindestartikel für FSK-18 Artikel

Seriennummern / MHD Pflicht
    Wenn aktiviert muss eine Seriennummer / MHD beim :doc:`Einbuchen </Wareneingang/Bestand/lagerbuchungen>` des Artikels eingeben werden

MHD Karenzzeit
    Geben Sie hier eine Karenzzeit für das MHD in Tagen an. Artikel die innerhalb der Karenzzeit ablaufen werden können
    in der :doc:`MHD Verwaltung </Artikelpflege/mhd>` über den erweiterten Filter `MHD läuft in 'MHD Karenzzeit' Tagen ab`
    angezeigt werden

Kundengruppen
    Zeigt diesen Artikel nur bestimmten Kundengruppen im Webshop an

Lieferant
    Hauptlieferant dieses Artikels

Maß-Informationen
~~~~~~~~~~~~~~~~~

Sperrgut
    Artikel wird als Sperrgut markiert, aktiviert den Sperrgut Versand für bestimmte Versandplugins

Immaterieller Artikel
    Sollten Sie mit digitalen Gütern Handeln so können Sie einzelne Artikel mit dieser Option kennzeichnen.
    Für immaterielle Artikel werden normalerweise keine Versandkosten veranschlagt und diese unterliegen
    auch keiner Lagerhaltung.

Gewicht
    Das Gewicht des Artikels in KG

Nettogewicht
    Nettogewicht des Artikels in KG

Länge/Breite/Höhe
    Abmessungen des Artikels, wichtig für eine optimale Einordung der Artikel in die Lagerplätze

Menge / Mengeneinheit
    Sollte ein Artikel aus mehreren Stücken bestehen können Sie die Mengeneinheit und Menge als Kundeninformation hinterlegen.
    Ein Beispiel wären 100 Schrauben in einer Packung, sprich Menge 100 und Mengeneinheit Stück.
    Die Mengeneinheit wird unterschieden in Verkauf und Grundpreis.

    .. admonition:: Beispiel

        Sie verkaufen eine Flasche Wein mit 0,75 Liter Inhalt,
        setzen Sie in diesem Fall die Mengeneinheit Verkauf auf Flasche. Die
        Mengeneinheit Grundpreis auf ml und die Menge auf 750

Attribute
~~~~~~~~~~~~~~~~~

Wählen Sie die gewünschten Attribute für den Artikel,
für gewählte Attribute erscheint ein Eingabefeld für den Wert

Mehrere Artikel gemeinsam pflegen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Markieren Sie in :menuselection:`Produkte --> Produktliste`
die betroffenen Artikel. Unter den Aktionen für die
ausgewählten Zeilen stehen unter anderem folgende
Funktionen zur Verfügung:

:guilabel:`Kategorie zuweisen`
    Fügt den Artikeln die ausgewählte Kategorie hinzu,
    ohne deren bisherige Kategorien zu entfernen.
:guilabel:`Kategorie entfernen`
    Entfernt die Zuordnung zur ausgewählten Kategorie.
:guilabel:`Feldwert setzen`
    Setzt ein ausgewähltes Datenfeld oder Extrafeld auf
    den angegebenen Wert. Prüfen Sie auch die Auswahl
    für die Bearbeitung der Varianten. Je nach Auswahl
    bezieht sich die Änderung nur auf den Artikel, auf
    seine Blattvarianten oder auf alle Untervarianten.
    Für einen leeren Feldwert ist die Eingabe ``[~]`` vorgesehen.

Prüfen Sie die Zeilenauswahl, den Feldwert und den
Variantenumfang, bevor Sie die Aktion ausführen.
Die Änderung betrifft die Artikelstammdaten. Kontrollieren
Sie danach die Daten des Artikels und bei Bedarf den
Exportstatus des Vertriebskanals.

Versandbezogene Angaben
~~~~~~~~~~~~~~~~~~~~~~~

Neben Gewicht, Abmessungen, Ursprungsland und Zolltarifnummer
enthält der Artikel ein eigenes Formular :guilabel:`Gefahrgut`.
Verwenden Sie es nur für tatsächlich entsprechend eingestufte
Artikel und übernehmen Sie die fachlich bestätigten Angaben
aus Ihren Produktunterlagen. Unter anderem lassen sich
Gefahrgutklasse, Gefahrgut UN-Nummer und ADR-Verpackungsart
hinterlegen.

Ob eine Sendung vom vorgesehenen Versanddienstleister
angenommen werden kann, ist unabhängig von der Eingabe in
Warexo zu klären. Siehe :doc:`/Versand/label`.
