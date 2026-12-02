Lagerbuchungen im WMS
#####################

Öffnen Sie :guilabel:`Lagerbuchung` auf der WMS-Startseite. Welche der
vier Funktionen Sie wählen, hängt davon ab, warum sich der Bestand ändert.

Lieferantenbestellung erfassen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Mit :guilabel:`Lief.-Bestellung erfassen` buchen Sie den Eingang einer
bestehenden Lieferantenbestellung. Die Bestellung muss bereits in Warexo
angelegt sein und noch offene Positionen enthalten.

#. Wählen Sie die Lieferantenbestellung aus oder scannen Sie ihren Barcode.
   Tragen Sie die Lieferscheinnummer ein.
#. Geben Sie an, ob das Paket beschädigt ist. Bei einem Schaden dokumentieren
   Sie diesen über das angebotene Formular (einschließlich Foto).
#. Scannen Sie den Lagerplatz, auf den Sie die Ware legen, oder wählen Sie
   ihn über die Lupe aus.
#. Scannen Sie die gelieferten Artikel. Mit der manuellen Artikelsuche
   können Sie auch Ware ohne lesbaren Barcode erfassen.
#. Prüfen Sie unter :guilabel:`Positionen` Mengen, Lagerplätze, gegebenenfalls
   Seriennummern, Chargennummern und MHD.
#. Drücken Sie :guilabel:`Buchen` und bestätigen Sie den Wareneingang.

Unter :guilabel:`Bestellpositionen` können Sie die noch erwarteten Artikel
mit den erfassten Artikeln abgleichen. Bei einer Menge über der offenen
Bestellmenge fragt das WMS, ob Sie die Überbuchung erlauben möchten.
Prüfen Sie in diesem Fall zuerst den Lieferschein und die tatsächlich
gelieferte Menge.

Ist der Artikelbarcode nicht lesbar, können Sie bei der betreffenden Bestellposition
:guilabel:`EAN nicht scanbar` verwenden. Unter :guilabel:`Probleme` lassen
sich weitere Beanstandungen zur Lieferantenbestellung dokumentieren,
sofern das zugehörige Formular eingerichtet ist.

Einbuchung
~~~~~~~~~~

Wählen Sie :guilabel:`Einbuchung`, wenn Sie Waren auf einen Lagerplatz
einbuchen möchten. Eine Zuordnung zu Lieferant und Lieferantenbestellung
ist ebenfalls möglich.

#. Scannen oder wählen Sie den Ziellagerplatz.
#. Wählen Sie bei Bedarf den Lieferanten und seine Bestellung aus.
   Bei einer Bestellung können Sie die Lieferscheinnummer hinterlegen.
#. Scannen oder suchen Sie die Artikel. Korrigieren Sie bei Bedarf die
   Menge in der Positionsliste.
#. Erfassen Sie die erforderlichen Seriennummern, Chargennummern und MHD.
#. Kontrollieren Sie die Positionen und drücken Sie :guilabel:`Buchen`.

Wenn Sie nach dem Erfassen der ersten Positionen einen anderen Lagerplatz
scannen, kann das WMS nachfragen, ob die Waren auf mehrere Lagerplätze
gebucht werden sollen. Bei :guilabel:`Ja` bleiben die bereits erfassten
Positionen dem bisherigen Platz zugeordnet. Kontrollieren Sie vor der
Buchung die Zuordnung aller Positionen.

Ausbuchung
~~~~~~~~~~

Verwenden Sie :guilabel:`Ausbuchung`, wenn Sie Ware aus dem Bestand
entfernen, nicht um Ware an einen anderen Platz zu bewegen.

#. Scannen oder wählen Sie den Lagerplatz, von dem Sie die Ware entnehmen.
#. Erfassen Sie die Artikel und Mengen.
#. Wählen Sie bei Beständen mit Serien- oder Chargennummer die passende
   Nummer aus dem Bestand des Lagerplatzes aus.
#. Drücken Sie :guilabel:`Ausbuchen`.

Während ein Entwurf bereits Positionen enthält, können Sie den Lagerplatz
nicht wechseln. Buchen Sie den Entwurf oder verwerfen Sie ihn, bevor Sie
einen weiteren Lagerplatz bearbeiten.

Umbuchung
~~~~~~~~~

Eine Umbuchung verschiebt Ware zwischen zwei Lagerplätzen. Der Bestand
des Artikels wird am Quellplatz vermindert und am Zielplatz erhöht.

#. Öffnen Sie :guilabel:`Umbuchung` und scannen Sie **zuerst den
   Ziellagerplatz** (:guilabel:`zum Lagerplatz`).
#. Scannen Sie danach den Quelllagerplatz (:guilabel:`vom Lagerplatz`).
   Die beiden Plätze müssen unterschiedlich sein.
#. Erfassen Sie die zu bewegenden Artikel und Mengen. Wählen Sie
   bei Bedarf die zutreffende Serien- oder Chargennummer.
#. Überprüfen Sie beide Lagerplätze und drücken Sie :guilabel:`Umbuchen`.

Sie können beide Plätze auch über die jeweilige Lupe auswählen.
Wenn Sie einen einzelnen Artikel von mehreren Lagerplätzen aus umbuchen
möchten, ist :doc:`bestandsuebersicht` eine Alternative.

Buchungsentwurf verwerfen
~~~~~~~~~~~~~~~~~~~~~~~~~

Über :guilabel:`Buchungsvorlage löschen` können Sie die noch nicht gebuchten
Positionen verwerfen. Bereits abgeschlossene Lagerbuchungen werden dadurch
nicht rückgängig gemacht. Prüfen Sie diese gegebenenfalls unter
:doc:`/Wareneingang/Bestand/lagerbuchungen`.
