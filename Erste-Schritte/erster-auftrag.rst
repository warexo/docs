Vom Angebot zum ersten Versand
##############################

Für dieses Beispiel haben Sie einen lagergeführten Artikel mit zehn Stück
Bestand, eine Zahlungsart, eine Versandart und die benötigten Lagerplätze
eingerichtet. Ein Kunde bestellt zwei Stück. Die Schritte zeigen, welche
Warexo-Datensätze bei der Bearbeitung entstehen.

Angebot und Auftrag anlegen
~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. Erstellen Sie unter :menuselection:`Kunden --> Kundenliste` mit
   :guilabel:`Neuer Kunde` einen Kunden oder verwenden Sie einen vorhandenen
   Kunden.
#. Öffnen Sie :menuselection:`Auftragsverwaltung --> Angebote --> Neues Angebot`.
#. Wählen Sie den Kunden, prüfen Sie Rechnungs- und Lieferadresse, Versandart
   und Zahlungsart.
#. Fügen Sie den Artikel mit der Menge 2 hinzu. Kontrollieren Sie den Preis,
   Versandkosten, Steuer und den Gesamtbetrag.
#. Speichern Sie das Angebot. Über :guilabel:`Dokumente` können Sie es
   bei Bedarf ausgeben.
#. Wenn der Kunde das Angebot angenommen hat, klicken Sie auf
   :guilabel:`Auftrag anlegen`.

Warexo öffnet den zugehörigen Auftrag. Bei einem lagergeführten Artikel
entsteht nun normalerweise eine Bestellreservierung für die bestellte Menge.
Der physische Bestand ist zunächst weiterhin zehn Stück, zwei davon sind
für den Auftrag vorgesehen.

Zahlung prüfen und Ware zusammenstellen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Prüfen Sie im Auftrag den Zahlungsstatus und die mit dem Kunden vereinbarten
Zahlungsbedingungen. Bei Vorkasse sollten Sie den tatsächlichen
Zahlungseingang abgleichen, bevor Sie die Ware versenden.

Für die zwei Notizbücher benötigen Sie eine Pickliste. Öffnen Sie im Auftrag
:menuselection:`Dokumente --> Pickliste --> Drucken` oder verwenden Sie
die Picklistenfunktion unter
:menuselection:`Auftragsverwaltung --> Picklisten`.

Entnehmen Sie die beiden Stücke am angegebenen Lagerplatz. Schließen Sie
die Kommissionierung im Auftrag oder über die Pickliste ab. Wenn Sie im
WMS arbeiten, folgen Sie :doc:`/WMS/kommissionierung`.

Versand und Rechnung
~~~~~~~~~~~~~~~~~~~~

#. Prüfen Sie die Lieferadresse und den Inhalt des Pakets.
#. Erstellen Sie die benötigten Dokumente im Auftrag unter
   :guilabel:`Dokumente`. Bei einer eingerichteten Versandschnittstelle
   erzeugen Sie außerdem das passende Paketlabel.
#. Erstellen Sie die Rechnung, falls sie nicht bereits durch einen Workflow
   erzeugt wurde. Prüfen Sie diese vor dem Versand.
#. Markieren Sie den Auftrag als versendet, sobald die Ware tatsächlich
   versandt wurde.

Kontrollieren Sie danach den Auftrag, die Rechnung und die Warenbewegungen.
Bei einem normalen lagergeführten Verkauf sollten nach Abschluss nur noch
acht der ursprünglichen zehn Stück im Lager liegen. Die für diesen
abgeschlossenen Auftrag gebundene Bestellreservierung entfällt.

.. note::

   Automatisch erzeugte Dokumente, E-Mails und die Meldung des Versands an
   einen Vertriebskanal hängen von den eingerichteten Workflows und Plugins ab.
   Prüfen Sie deren Ergebnis im Auftrag, bevor Sie eine Aktion wiederholen.

Weiterführende Anleitungen finden Sie unter
:doc:`/Auftragsbearbeitung/angebote-anlegen`,
:doc:`/Auftragsbearbeitung/auftraege-bearbeiten` und
:doc:`/Auftragsbearbeitung/rechnungen`.
