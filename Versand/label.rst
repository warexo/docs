Versandlabel erstellen und korrigieren
######################################

Vorbereitung
~~~~~~~~~~~~

#. Richten Sie das Plugin mit den Zugangsdaten Ihres
   Geschäftskundenkontos ein.
#. Legen Sie eine :doc:`Versandart </System/versandarten>` mit dem
   passenden Handler an. Prüfen Sie die versandspezifischen
   Einstellungen der Versandart.
#. Kontrollieren Sie Absender, Empfänger, tatsächliches Paketgewicht
   und gegebenenfalls Abmessungen.
#. Wählen Sie die gewünschte Versandart im Auftrag aus.

Label erstellen
~~~~~~~~~~~~~~~

In der Auftragsansicht steht bei einer passenden Versandschnittstelle
das Menü des Dienstleisters zur Verfügung. Dort können Sie die
Sendung beauftragen und das erzeugte Label herunterladen oder drucken.
Bei einigen Dienstleistern stehen mehrere Versandprodukte und
Retourenfunktionen zur Auswahl.

Kontrollieren Sie vor dem Anbringen des Labels, ob die Empfängeradresse
und die Sendungsnummer zum Paket gehören. Beschriften Sie Pakete
nicht mit Labels eines anderen Auftrags.

Ein Label kann auch durch den vorgesehenen
:doc:`Workflow </Automatisierung/workflows>` erzeugt werden.

Label stornieren
~~~~~~~~~~~~~~~~~

Wenn ein Label versehentlich erzeugt wurde oder sich die
Versanddaten ändern, prüfen Sie die Storno-Funktion des
Dienstleisters. Erst nachdem die Stornierung verarbeitet wurde,
sollte das alte Label nicht mehr verwendet werden.

Ein Labelstorno ist nicht dasselbe wie eine Stornierung des
Auftrags in Warexo. Prüfen Sie getrennt die Sendung, den
Auftragsstatus und die tatsächliche Lagerbewegung.

Zoll und Gefahrgut
~~~~~~~~~~~~~~~~~~

Bei Auslandssendungen können weitere Angaben erforderlich sein.
Dazu gehören je nach Versandprodukt die Artikelbeschreibung,
Ursprungsland, Zolltarifnummer, Werte und gegebenenfalls
Zolldokumente. Hinterlegen Sie die tatsächlichen Daten im
Artikelstamm und Auftrag.

Für als Gefahrgut eingestufte Produkte stehen in Warexo
zusätzliche Artikelangaben wie Gefahrgutklasse und
ADR-Verpackungsart zur Verfügung. Ob der betreffende
Dienstleister und Versandservice diese Waren befördert,
muss vor der Beauftragung geklärt sein.

Fehlgeschlagene Beauftragung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Prüfen Sie bei einer Meldung der Schnittstelle zunächst die
Versandart, deren Service, Absenderdaten, Empfängeradresse,
Gewicht und Zugangsdaten. Wenn unklar ist, ob ein Label
bereits erstellt wurde, kontrollieren Sie die vorhandenen
Sendungsdaten, bevor Sie die Beauftragung wiederholen.

Den Auftrag schließen Sie erst nach dem tatsächlichen Versand
wie unter :doc:`/Auftragsbearbeitung/auftraege-bearbeiten` ab.
