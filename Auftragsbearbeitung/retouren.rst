Retouren
########

Retouren zu Bestellungen lassen sich mit wenigen Klicks in Warexo verwalten. 
Sie können die Ware als Defekt markieren und ersetzen oder andere Aktionen ausführen.

Retouren verarbeiten
~~~~~~~~~~~~~~~~~~~~

Öffnen Sie den Auftrag zu dem Sie eine Retoure erhalten haben über :menuselection:`Auftragsverwaltung --> Aufträge` 
und klicken Sie die Schaltfläche :guilabel:`Retoure` in der Aktionsleiste.

Artikel manuell wählen
^^^^^^^^^^^^^^^^^^^^^^

Klicken Sie unter |table| :menuselection:`Versendete Artikel` auf den Button :guilabel:`Hinzufügen`  
der Artikel wird in |table| :menuselection:`Zurückgesandte Artikel` übernommen. 

Wenn Sie mehr als einen Artikel zurück nehmen möchten klicken Sie den Button mehrmals.


Artikel scannen
^^^^^^^^^^^^^^^

Klicken Sie in das Feld :guilabel:`EAN Scan`, Scannen Sie die retournierten Artikel nacheinander ab. 
Die Artikel werden in |table| :menuselection:`Zurückgesandte Artikel` übernommen.

Retourengrund und Maßnahme wählen
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Wählen Sie für jeden Artikel den Retourengrund und eine geeignete Maßnahme. 

.. hint:: Die zur Verfügung stehenden Gründe können Sie unter :menuselection:`Einstellungen --> Taxonomie --> Retourengründe` definieren.  

Wählen Sie je nach Maßnahme das passende Lager für die retournierte Ware und den eventuell neu gewünschten Artikel.

Wenn Sie alle Daten eingegeben haben klicken Sie auf :guilabel:`Retoure buchen` um den Vorgang abzuschließen.

Retourenmaßnahmen
~~~~~~~~~~~~~~~~~~~~

Folgende Retourenmaßnahmen stehen zur Verfügung.

Ins Lager einbuchen, mit Gutschrift
    Der Artikel wird zurück in das Lager gebucht, für den Kunden wird eine Gutschrift erzeugt.

Ins Lager einbuchen, keine Gutschrift
    Der Artikel wird zurück in das Lager gebucht, der Kunde erhält keine Gutschrift.

Gutschrift, keine Lagerbuchung
    Der Artikel wird nicht in das Lager gebucht, der Kunde erhält eine Gutschrift.

Entsorgung, mit Gutschrift
    Der Artikel wird nicht in das Lager gebucht, der Kunde erhält eine Gutschrift.

Entsorgung, keine Gutschrift
    Der Artikel wird nicht in das Lager gebucht, der Kunde erhält keine Gutschrift.

Umtausch
    Der Artikel wird zurück in das Lager gebucht, der Kunde erhält einen anderen Artikel.
    Wenn Sie diese Maßnahme wählen erscheint automatisch eine Wahlmöglichkeit für den Tauschartikel.

Verschobener Umtausch, neue Bestellung
    Der Artikel wird in das Lager gebucht, es wird ein neuer Auftrag erzeugt. In diesem
    Auftrag werden alle Positionen und Kosten auf 0 gesetzt. Der Auftrag kann dann normal bearbeitet
    werden um den Umtausch zu regeln.
    
Entsorgung, verschobener Umtausch
    Der Artikel wird nicht in das Lager gebucht, es wird ein neuer Auftrag erzeugt. In diesem
    Auftrag werden alle Positionen und Kosten auf 0 gesetzt. Der Auftrag kann dann normal bearbeitet
    werden um den Umtausch zu regeln.

Entsorgung, sofortiger Umtausch
    Der Artikel wird nicht in das Lager gebucht,  der Kunde erhält einen anderen Artikel.
    Wenn Sie diese Maßnahme wählen erscheint automatisch eine Wahlmöglichkeit für den Tauschartikel.

Service / Reparatur
    Diese Funktion ist experimentell, bitte verwenden Sie diese Funktion nicht ohne weitere Absprache mit uns.

Maßnahmentabelle
~~~~~~~~~~~~~~~~~~~~

+----------------------------------------+----------+------------+----------+-----------------+
| Maßnahme                               |  Buchung | Gutschrift | Umtausch | Neue Bestellung |
+----------------------------------------+----------+------------+----------+-----------------+
| Ins Lager einbuchen, mit Gutschrift    |  |check| |   |check|  | |remove| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+
| Ins Lager einbuchen, keine Gutschrift  |  |check| |  |remove|  | |remove| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+
| Gutschrift, keine Lagerbuchung         | |remove| |   |check|  | |remove| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+
| Entsorgung, mit Gutschrift             | |remove| |   |check|  | |remove| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+
| Entsorgung, keine Gutschrift           | |remove| |  |remove|  | |remove| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+
| Umtausch                               |  |check| |  |remove|  |  |check| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+
| Verschobener Umtausch, neue Bestellung |  |check| |  |remove|  | |remove| |     |check|     |
+----------------------------------------+----------+------------+----------+-----------------+
| Entsorgung, verschobener Umtausch      | |remove| |  |remove|  | |remove| |     |check|     |
+----------------------------------------+----------+------------+----------+-----------------+
| Entsorgung, sofortiger Umtausch        | |remove| |  |remove|  |  |check| |     |remove|    |
+----------------------------------------+----------+------------+----------+-----------------+


Teilretouren und Artikel ohne Lagerverwaltung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ein Kunde hat drei Stück gekauft und sendet ein Stück zurück. Übernehmen
Sie nur das tatsächlich retournierte Stück in die zurückgesandten Artikel.
Wählen Sie den Retourengrund und die Maßnahme. Wenn die Ware wieder
verkaufsfähig ist, verwenden Sie einen geeigneten Lagerplatz; beschädigte
Ware gehört gegebenenfalls zunächst auf einen Klärplatz.

Seit Version 2.1.40 ist bei Artikeln ohne aktive Lagerverwaltung
standardmäßig eine Maßnahme ohne Lagerbuchung vorausgewählt.
Wenn Sie bewusst eine Lagerbuchung wählen, kann dies die Lagerverwaltung
für den Artikel aktivieren.

Bei Set-Artikeln und Materialien kann die zurückgesandte Ware aus
einzelnen Komponenten bestehen. Prüfen Sie die konkreten
Retourenpositionen und Lagerplätze anstelle der Annahme, dass das
gesamte Set vollständig zurückgegeben wurde. Erfassen Sie erforderliche
Seriennummern, Chargen oder MHD auch bei der Retoure.

Gutschrift und Erstattung kontrollieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Bei einer Maßnahme mit Gutschrift überprüfen Sie die entstandene
Rechnungskorrektur im Auftrag. Falls Retourenkosten abgezogen werden,
prüfen Sie den korrigierten Betrag. Je nach Zahlungsart und
Mandanteneinstellung erfolgt die Erstattung automatisch oder muss
noch separat ausgelöst werden.

Eine Rückzahlung ohne Lagerbuchung verändert den physischen Bestand
nicht. Wenn die Ware tatsächlich zurückkommt, wählen Sie die passende
Retourenmaßnahme.

Retoure stornieren
~~~~~~~~~~~~~~~~~~

Öffnen Sie die betreffende Retoure unter
:menuselection:`Auftragsverwaltung --> Retouren`. Die Aktion
:guilabel:`Retoure stornieren` macht die zugehörigen Lagerbuchungen
rückgängig und entfernt die Retourenpositionen. Eine bestehende
Rechnungskorrektur wird dabei nicht automatisch storniert.

Wenn bereits Erstattungen für einen Auftrag mit Rechnungskorrektur
angelegt sind, kann Warexo die Stornierung der Retoure verweigern.
Prüfen Sie dann zuerst die Erstattungen. Wenn die Retoure storniert
wurde und eine Gutschrift vorliegt, prüfen Sie im Widget
:guilabel:`Bestelldetails` die Möglichkeit, die Rechnungskorrektur
separat zu stornieren.
