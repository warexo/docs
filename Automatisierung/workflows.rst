Workflows
#########

Ein Workflow führt eine oder mehrere Aktionen aus, sobald ein
bestimmtes Ereignis eintritt. Damit lässt sich beispielsweise nach
dem Eingang eines Auftrags ein Bestellstatus setzen oder nach
einem Wareneingang ein Bestandsexport anstoßen.

Workflow anlegen
~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Einstellungen --> Automatisierung --> Workflows`
   und wählen Sie :guilabel:`Neuer Workflow`.
#. Vergeben Sie einen aussagekräftigen Titel und wählen Sie ein Ereignis.
   Das Ereignis bestimmt, welche Art von Datensatz vorliegt und welche
   Bedingungen und Aktionen zur Auswahl stehen.
#. Fügen Sie die benötigten Bedingungen hinzu. Sind mehrere vorhanden,
   müssen sie gemeinsam erfüllt sein.
#. Geben Sie die Aktionen in der gewünschten Reihenfolge an und füllen
   Sie deren Parameter aus.
#. Kontrollieren Sie den Mandanten, speichern Sie den Workflow und
   aktivieren Sie ihn erst, wenn alle Einstellungen vollständig sind.

Eine Übersicht der Ereignisse und Aktionsnamen finden Sie im
:doc:`katalog`.

Ausführungsreihenfolge
~~~~~~~~~~~~~~~~~~~~~~~~

Ein aktiver Workflow wird beim gewählten Ereignis ausgeführt, wenn
seine Bedingungen zutreffen. Sind mehrere Workflows für dasselbe
Ereignis eingerichtet, richtet sich ihre Reihenfolge im aktiven
Mandanten nach dem Feld :guilabel:`Sortierung`. Negative Werte
werden vor nicht gesetzten oder nullwertigen Sortierungen und
positive Werte danach ausgeführt. Vergeben Sie unterschiedliche
Sortierwerte, wenn die Reihenfolge wichtig ist.

Innerhalb eines Workflows werden die Aktionen nacheinander ausgeführt.
Auch eine einzelne Aktion kann zusätzliche Bedingungen besitzen.
Dadurch können Sie beispielsweise ein Versandlabel nur für eine
bestimmte Versandart erzeugen.

Achten Sie darauf, dass eine Aktion nicht unbeabsichtigt wieder
das gleiche Ereignis auslöst. Verlassen Sie sich nicht darauf, dass
ein fehlerhafter späterer Schritt bereits ausgeführte Aktionen
rückgängig macht.

Bedingungen und Twig
~~~~~~~~~~~~~~~~~~~~

Verwenden Sie die vordefinierten Bedingungen, wenn diese Ihren
Fall abdecken. Sie können zum Beispiel einen Workflow auf einen
bestimmten Bestellstatus, Benutzer oder eine Benutzergruppe
beschränken.

Für benutzerdefinierte Bedingungen und viele Aktionsparameter
können Sie Twig verwenden. Die Variable ``entity`` enthält den
Datensatz des jeweiligen Ereignisses. Bei einem Auftragsereignis
kann beispielsweise ``{{ entity.offer.billingEmail }}`` die
Rechnungs-E-Mail-Adresse liefern.

Welche Variablen vorliegen, hängt vom Ereignis ab. Siehe
:doc:`/Dokumente/twig` und :doc:`/Variablen/auftraege`.
Eine Bedingung muss den gewünschten Fall eindeutig vom übrigen
Geschäftsbetrieb abgrenzen.

Beispiele für den Arbeitsalltag
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Versand am Packtisch vorbereiten
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Wenn die Kommissionierung abgeschlossen ist, sollen ein Versandlabel
und die Rechnung bereitstehen.

* Ereignis: :guilabel:`Kommissionierung abgeschlossen`.
* Bedingungen: Die Bestellung hat die gewünschte Versandart und ist
  für den Versand vorgesehen.
* Aktionen: Die Aktion des eingerichteten Versanddienstleisters
  zur Labelerstellung, danach :guilabel:`Dokument drucken` für die
  Rechnung und optional :guilabel:`Dokument per E-Mail senden`.

Die abschließende Aktion :guilabel:`Bestellung versenden` sollten
Sie nur dann ergänzen, wenn das Ereignis in Ihrem Betrieb tatsächlich
den abgeschlossenen Versand bezeichnet.

Bestandsänderung an den Shop melden
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Wenn Artikelbestände in Warexo gepflegt werden und ein Shop den
aktualisierten Bestand benötigt, können Sie den Bestandsabgleich
an ein Artikelereignis knüpfen.

* Ereignis: :guilabel:`Lagerbestand aktualisiert`.
* Aktion: :guilabel:`Lagerbestand in Vertriebskanäle exportieren`
  oder bei einem klassischen Webshop-Connector
  :guilabel:`Lagerbestand in Shop exportieren`.

Achten Sie darauf, dass die Artikel dem gewünschten Vertriebskanal
zugeordnet sind und kein anderer Workflow den gleichen Export
bereits ausführt.

Benachrichtigung nach Zahlungseingang
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* Ereignis: :guilabel:`Bestellung bezahlt`.
* Bedingungen: Gewünschte Zahlungsart und gegebenenfalls Bestellstatus.
* Aktion: :guilabel:`E-Mail senden (aus Textbaustein)` oder
  :guilabel:`E-Mail senden`.

Erstellen Sie einen Textbaustein für den betreffenden Vorgang und
verwenden Sie eine geeignete Empfängeradresse. Die Rechnungsadresse
des Auftrags lässt sich mit ``{{ entity.offer.billingEmail }}``
auslesen. Prüfen Sie, ob dort tatsächlich eine E-Mail-Adresse
hinterlegt ist und nicht schon ein anderer Workflow dieselbe
Benachrichtigung verschickt.

Hintergrundkommissionierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für Prozesse, in denen der physische Lagerablauf bereits an einer
anderen Stelle abgearbeitet wurde, gibt es die Workflow-Aktionen
:guilabel:`Pickliste(n) erstellen` und
:guilabel:`Pickliste im Hintergrund kommissionieren`.

Die Hintergrundkommissionierung ersetzt nicht die physische
Warenentnahme. Verwenden Sie keine automatische Einbuchung fehlender
Ware, um einen realen Fehlbestand zu verdecken. Klären Sie stattdessen
den Bestand und den vorgesehenen Prozess.

Wenn ein Workflow nicht wie erwartet läuft
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Prüfen Sie zuerst, ob das Ereignis tatsächlich eingetreten ist,
der Workflow aktiv ist und für den richtigen Mandanten gilt.
Vergleichen Sie die Bedingungen mit den Daten des konkreten Auftrags
oder Artikels. Die Reihenfolge mehrerer Workflows und die Bedingungen
einzelner Aktionen können ebenfalls eine Rolle spielen.

Für Aktionen mit Dokumenten, E-Mails oder Druckjobs kontrollieren
Sie außerdem die zugehörigen Belege und Hintergrundjobs. Ist eine
Aktion bereits erfolgreich abgeschlossen, führen Sie sie nicht
einfach nochmals aus, um einen späteren Fehler zu beheben.

Wenn Sie eine Schaltfläche benötigen, um einen Workflow bewusst
manuell auszulösen, verwenden Sie :doc:`workflow-events`.
