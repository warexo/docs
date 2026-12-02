Aufträge bearbeiten
###################

Unter :menuselection:`Auftragsverwaltung --> Aufträge` arbeiten Sie
Bestellungen aus Shops und Marktplätzen sowie manuell angelegte
Aufträge ab. Jeder Auftrag hat ein zugrunde liegendes Angebot.

Bevor Sie einen Auftrag kommissionieren, sollten Artikel, Lagerplätze
und Bestände korrekt eingerichtet sein. Andernfalls wissen Sie bei
der Entnahme nicht zuverlässig, wo die Ware liegt. Für die Einrichtung
siehe :doc:`/Erste-Schritte/ersteinrichtung`.

Auftragsdaten und Zahlung prüfen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Öffnen Sie den Auftrag und prüfen Sie Rechnungs- und Lieferadresse,
Bestellpositionen, Versandart, Zahlungsart und Gesamtbetrag.
Beachten Sie vorhandene Aufgaben, interne Hinweise und Kundennotizen.

Der Bestellstatus kann für Ihre eigenen Arbeitsabläufe verwendet werden.
Die Zahlungs- und Versandinformationen zeigen dagegen, ob die
entsprechenden Vorgänge bereits abgeschlossen sind. Ein gesetzter
Bestellstatus ersetzt weder eine tatsächliche Zahlung noch den Versand.

Im Bereich :guilabel:`Zahlungen` erfassen oder kontrollieren Sie
Zahlungseingänge. Bei einer angebundenen Zahlungsart können Daten
automatisch aus der Schnittstelle übernommen werden. Prüfen Sie den
noch offenen Betrag; bei einer bereits eingegangenen Teilzahlung darf
der Auftrag nicht nochmals mit dem Gesamtbetrag als bezahlt erfasst
werden.

Unter :guilabel:`Bestellung verwalten` kann ein Auftrag ohne separate
Zahlungsbuchungen als bezahlt markiert werden. Wenn bereits Zahlungen
vorhanden sind, erfassen Sie stattdessen den entsprechenden Zahlungseingang.
Hierfür können gesonderte Rechte für die Zahlungsart erforderlich sein.

Artikel kommissionieren
~~~~~~~~~~~~~~~~~~~~~~~

Mit :doc:`picklisten` planen Sie die Entnahme lagergeführter Artikel.
Wählen Sie je nach Menge und Arbeitsweise eine Einzel-,
Sammel- oder Boxenkommissionierung.

#. Erzeugen Sie die Pickliste für den Auftrag bzw. für mehrere Aufträge.
#. Entnehmen Sie die Artikel an den angegebenen Lagerplätzen.
#. Öffnen Sie im Auftrag oder der Pickliste die
   :guilabel:`Kommissionierung` und erfassen Sie die Artikel.
#. Kontrollieren Sie die Menge pro Bestellung. Wenn erforderlich,
   geben Sie die Seriennummer, Charge und das MHD an.
#. Schließen Sie die Kommissionierung ab.

Wenn ein Auftrag keine Artikel mit aktiver Lagerverwaltung besitzt,
benötigen Sie für ihn keine lagerbezogene Pickliste. Sie können die
Packliste als Arbeitsgrundlage verwenden.

Für die Entnahme am mobilen Scanner und am Packtisch siehe
:doc:`/WMS/kommissionierung`.

Versand vorbereiten
~~~~~~~~~~~~~~~~~~~

Prüfen Sie beim Packen, ob alle für diesen Versand vorgesehenen Artikel
im Paket liegen. Ermitteln Sie das tatsächliche Gewicht und kontrollieren
Sie die Lieferadresse.

Die benötigten Dokumente wie Rechnung und Lieferschein können Sie über
:guilabel:`Dokumente` im Auftrag aufrufen. Ob ein Paketlabel über
Warexo erzeugt werden kann, hängt von der gewählten Versandart und der
eingerichteten :doc:`Versandschnittstelle </System/versandarten>` ab.

Wenn nicht alle Artikel geliefert werden können, prüfen Sie die
Möglichkeiten unter :doc:`teillieferungen`, bevor Sie den gesamten
Auftrag als versendet markieren.

Versand abschließen
~~~~~~~~~~~~~~~~~~~

Wenn die Ware versandt wurde, wählen Sie :guilabel:`Versenden` im
Auftrag. Die Aktion steht auch für ausgewählte Zeilen der Auftragsliste
zur Verfügung.

Dabei prüft Warexo, ob der Versand möglich ist. Unter anderem werden
die erforderlichen Lagerbuchungen verarbeitet und der Versandstatus
gesetzt. Abhängig von Ihrer Einrichtung können Versand-E-Mails,
Meldungen an Marktplätze und weitere Workflow-Aktionen folgen.

.. attention::

   Ein erstelltes Versandlabel bedeutet noch nicht, dass der Auftrag
   versendet ist. Umgekehrt kann bei einem Abschluss im System eine
   nachgelagerte Aktion fehlschlagen. Kontrollieren Sie das Versanddatum,
   die Trackinginformationen und die Fehlermeldungen, bevor Sie
   Dokumente oder Versandaktionen erneut auslösen.

Weitere Bearbeitung
~~~~~~~~~~~~~~~~~~~

Teilen Sie Aufträge bei Bedarf auf, bevor eine Pickliste angelegt wird.
Eine Geldkorrektur führen Sie über
:doc:`rechnungskorrekturen` durch. Wenn der Kunde Ware zurücksendet,
verwenden Sie die :doc:`retouren` und wählen die zutreffende
Lagermaßnahme.

Für Aufgaben oder Rückfragen zu einem Auftrag steht der Bereich
:guilabel:`Aufgaben` zur Verfügung. Halten Sie dort fest, was vor der
weiteren Bearbeitung noch erledigt werden muss. Den Verlauf von
Bearbeitungen können Sie über die Auftragshistorie nachvollziehen.

Regelmäßig wiederkehrende Aktionen lassen sich durch
:doc:`/Automatisierung/workflows` automatisieren. Konfigurieren Sie
die Ereignisse so, dass Dokumentenerzeugung, Kommissionierung und
Versand zu Ihrem tatsächlichen Ablauf passen.
