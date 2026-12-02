Lagerplätze
###########

Jedes Lager kann beliebig viele Lagerplätze enthalten. Neue Lagerplätze definieren Sie über
:menuselection:`Wareneingang --> Einstellungen --> Lagerplätze --> Neuer Lagerplatz`

.. attention:: Die Sortierung bestimmt die Reihenfolge der Artikel auf der Pickliste,
    stellen Sie sicher dass die am schnellsten erreichbaren Lagerplätze die niedrigste Sortierung erhalten.

Sortierung
    Sollten 2 Lagerplätze mit der gleichen Ware gleich schnell erreichbar sein führt ein
    höherer Wert für Sortierung dazu dass dieser Platz bevorzugt wird

Halle/Regal/Fach/Ebene
    Die Angabe der alphanumerischen/numerischen/gemischten Bezeichnung der jeweiligen Dimension- also z.B. AA oder 111 oder A1

Status
    Der Status dieses Platzes, nur aktive Plätze werden bei der Warenentnahme berücksichtigt

Typ
    Lagerplätze können verschiedene Typen aufweisen, ein normaler Platz in Ihrem Lager ist immer vom Typ Regalplatz. Mögliche Typen:

    Regalplatz
        Ein normaler Platz in Ihrem Lager in den Ware eingelagert und aus dem Ware entnommen wird
    Wareneingang
        Ein, meist unsortierter, Platz um Ware direkt nachdem Sie eingegangen ist zwischen zu lagern
    Pickwagen
        Wenn nötig können Sie die Ware nachdem Sie aus dem Lager entnommen und in den Pickwagen gelegt wurde hier markieren.
        Dadurch wird es möglich genau zu bestimmen wo sich die Ware während des Pickings befindet.
    Klärplatz
        Falls Sie Ware aus irgendeinem Grund heraus gerade nicht zuordnen oder einlagern können
        (Prüfung auf Reparatur, Unbekannte Reklamation etc.) können Sie die Artikel hier zwischen lagern bis geklärt ist was damit passieren soll.
    Boxenplatz
        Falls Sie mit der rollenden Kommissionierung arbeiten bezeichnet dieser Platz eine Box auf Ihrem rollenden Boxenwagen.
    Palettenplatz
        Ein Platz auf dem komplette Paletten von Produkten abgelegt werden um diese später einzeln oder in Masse in die Regalplätze zu verschieben.

Max. Gewicht
    Das maximale Gewicht in Kilogramm dass auf diesem Platz gelagert werden darf

Länge/Breite/Höhe
    Die Abmessungen dieses Platzes in cm

Kommentar
    Ein interner Kommentar wenn benötigt

Nur gleichartige Artikel buchen
    Sobald ein Artikel eingebucht wurde werden im Nachhinein nur noch Artikel aus der selben Warengruppe chaotisch hier
    gelagert

Warengruppe
    Die Warengruppe an die dieser Lagerplatz aktuell gebunden ist

Nur den selben Artikel buchen
    Sobald ein Artikel eingebucht wurde kann nur noch genau dieser Artikel dort eingelagert werden

Eingebuchter Artikel
    Der Artikel an den dieser Artikel aktuell gebunden ist

Klärplatz: Bestand reservieren
    Wenn aktiv werden Bestände auf diesem Lagerplatz nicht für den Verkauf in den Vertriebskanälen freigegeben.
    Nutzen Sie diese Funktion um die Ware zu prüfen und anschließend auf einen anderen Lagerplatz zu verschieben.

Packbox für Benutzer
    Wenn es sich um einen Boxenplatz handelt wird dieser nur für diesen Benutzer verwendet

Klärplatz: Aus Kommissionierung ausschließen
    Verhindert, dass Warexo diesen Platz bei der Ermittlung der
    Lagerplätze für Picklisten berücksichtigt. Verwenden Sie diese
    Option für Ware, die bis zur Klärung nicht entnommen werden soll.

Klärplätze und Reservierungen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die beiden Klärplatzoptionen haben unterschiedliche Aufgaben:
Die Bestandsreservierung betrifft die verfügbare Verkaufsmenge,
der Ausschluss die Auswahl bei der Kommissionierung.

Seit den Änderungen der Versionen 2.1.36 bis 2.1.40 gibt es unter
:menuselection:`Einstellungen --> Mandant --> Stamm` die Option
:guilabel:`Bestand auf Klärplätzen getrennt reservieren`.
Zusätzlich lässt sich die Berücksichtigung dieser Reservierungen
in den Bestellvorschlägen beeinflussen. Siehe
:doc:`/Wareneingang/Einkauf/bestellvorschlaege`.

Prüfen Sie nach dem Einrichten eines Klärplatzes deshalb sowohl die
Bestandsanzeige als auch dessen Berücksichtigung in Picklisten.
Ware auf einem Klärplatz sollte erst wieder für reguläre Aufträge
verwendet werden, wenn sie tatsächlich freigegeben und entsprechend
umgebucht wurde.
