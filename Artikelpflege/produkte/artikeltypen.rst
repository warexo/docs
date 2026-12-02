Artikeltypen und Stammdaten im Alltag
#######################################

Nicht jeder Artikel wird gleich verwaltet. Entscheiden Sie
beim Anlegen, ob Sie einen einzelnen lagergeführten Artikel,
Varianten, ein Set aus Materialien oder ein digitales Produkt
verkaufen.

Einfacher Artikel
~~~~~~~~~~~~~~~~~

Für einen Artikel, der als einzelne Einheit verkauft und
eingelagert wird, legen Sie unter
:menuselection:`Produkte --> Produktliste --> Neues Produkt`
einen Stammdatensatz an. Vergeben Sie eine eindeutige SKU,
Titel und EAN sowie Preis, Steuer und bei Bedarf Gewicht.
Aktivieren Sie die Lagerverwaltung, wenn Warexo den Bestand
führen soll.

Hinterlegen Sie Lieferanten und deren Konditionen, wenn Sie
die Ware regelmäßig nachbestellen. Die Einkaufspreise und
Lieferzeiten fließen in die Beschaffung ein.

Variantenartikel
~~~~~~~~~~~~~~~~

Wenn ein T-Shirt in verschiedenen Größen und Farben verkauft
wird, legen Sie Varianten unter dem Stammartikel an.
Der Stammartikel dient zur Zusammenfassung; die tatsächlich
verkaufte Variante benötigt eine eigene eindeutige Artikelnummer
und die passenden Preis- und Lagerdaten.

Nutzen Sie den :doc:`Varianten-Generator <varianten>` für
ein Produkt ohne vorhandene Varianten. Kontrollieren Sie vor
dem Export die Zuordnungen der einzelnen Ausprägungen.

Materialartikel und Sets
~~~~~~~~~~~~~~~~~~~~~~~~

Ein Set kann aus mehreren Artikeln bestehen. Wenn Sie zum
Beispiel ein Schreibset mit zwei Stiften und einem Notizbuch
verkaufen, können Sie diese Komponenten als Materialien hinterlegen.
Bei zwölf verfügbaren Stiften und vier verfügbaren Notizbüchern
lassen sich, ohne weitere Bestandsregeln, vier vollständige Sets
zusammenstellen.

Bei einem Set mit Materialbestand werden für die Entnahme die
Komponenten berücksichtigt. Ein physisch vorgefertigtes Produkt
mit eigenem Bestand ist davon zu unterscheiden. Siehe
:doc:`materialien` und :doc:`/Produktion/index`.

Digitale Produkte
~~~~~~~~~~~~~~~~~

Bei einem digitalen Produkt ist normalerweise keine Entnahme
aus einem Warenlager erforderlich. Prüfen Sie die Kennzeichnung
als immaterieller Artikel sowie den benötigten Prozess für
Downloadlinks oder Lizenzen. Wählen Sie für digitale Produkte
die dazu passende Versand- und Zahlungsabwicklung.

Weitere Informationen: :doc:`lizenzen`.

Seriennummer und MHD
~~~~~~~~~~~~~~~~~~~~

Bei einzelnen Geräten mit eindeutigen Seriennummern oder Waren
mit Chargen und Mindesthaltbarkeitsdatum ist die Nummer bzw. das
Datum Teil der Lagerbuchung. Kennzeichnen Sie diese Artikel vor
der ersten Einbuchung entsprechend.

Bei der Kommissionierung und Retoure muss die tatsächlich
betroffene Charge bzw. Seriennummer erfasst werden.
Siehe :doc:`/Artikelpflege/seriennummern` und
:doc:`/Artikelpflege/mhd`.

Artikel in mehreren Kanälen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ein Artikel kann in mehreren Mandanten oder Vertriebskanälen
verfügbar sein. Kontrollieren Sie die jeweiligen Preis- und
Lagerkonditionen, die Kanalzuordnung sowie Medien. Ein
abgeänderter Stammpreis muss nicht automatisch in jedem
Kanal genau so erscheinen, wenn weitere Konditionen gelten.
