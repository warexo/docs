Lager
^^^^^^

Lagerverwaltung aktiv
    Schaltet die Lagerverwaltungsfunktionen für diesen Artikel an

Lagerbestand
    Der aktuelle echte Lagerbestand dieses Artikels in allen Lagern, bitte achten Sie darauf hier keine manuellen
    Änderungen vorzunehmen wenn Sie mit dem Warehouse Funktionen arbeiten möchten.
    Nehmen Sie stattdessen eine Korrekturbuchung oder Inventur vor.

Mindestlagerbestand
    Der Lagerbestand ab dem der Artikel automatisch für eine Nachbestellung in der Einkaufsliste angezeigt wird.

Pufferbestand
    Pufferbestand der von der zu exportierenden Lagermenge abgezogen wird.

.. Hint:: Der zu exportierende Lagerbestand in die Fremdsysteme errechnet sich nach folgendem Schema:

    :guilabel:`EX = LAGERBESTAND – PUFFER – RESERVIERTE`

Buchungsmenge
    Wenn eine Buchungsmenge definiert ist wird automatisch diese Menge bei einer Lagerbuchung eingebucht wenn keine
    Menge definiert wurde.

Lieferstatus
    Je nach gesetztem Lieferstatus bekommt der Kunde andere Möglichkeiten im Shop wenn der Artikel nicht mehr auf Lager ist.

Lieferzeit
    Hier können Sie dem Kunden vermitteln wie lang es in etwa in Anspruch nimmt den Artikel an ihn zu liefern.

Zulaufzeit
    Hier können Sie die durchschnittliche Zulaufzeit hinterlegen die der Artikel bei Lieferantenbestellung benötigt.

Lagerkonditionen
    Sie können die Lagerkonditionen zusätzlich noch pro Mandant überschreiben, klicken Sie hierzu einfach :guilabel:`hinzufügen`.
    Die Einstellungen ersetzen die Felder dann auf Mandantenebene.

Verfügbare Lagerplätze
    Die erlaubten Lagerplätze für diesen Artikel wenn er statisch gelagert werden soll. Nur Lagerplätze mit der Kennzeichnung
    "Festplatz" können gewählt werden. Wenn keine Lagerplätze gewählt werden wird der Artikel chaotisch gelagert.

Standard-Lagerplätze
    Bei chaotischer Lagerhaltung können Sie bevorzugte Plätze für
    den Wareneingang hinterlegen. Die Plätze werden bei offenen
    Lieferantenbestellpositionen im WMS angezeigt. Sie sind nicht
    mit den ausschließlich erlaubten Festplätzen zu verwechseln.

Meldebestand
    Ergänzender Schwellenwert für die Bestellvorschläge. Der Import
    der Meldebestände ist unter :doc:`/Wareneingang/Einkauf/bestellvorschlaege`
    beschrieben.
