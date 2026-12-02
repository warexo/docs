Lagerhaltung
############

Warexo verwaltet Bestand pro Artikel und Lagerplatz. Damit das System
weiß, von welchem Platz die Ware entnommen werden kann, müssen Sie
physische Lagerbewegungen auch in Warexo erfassen.

Beim Anlegen eines Artikels unter :menuselection:`Produkte --> Produktliste`
entscheiden Sie im Bereich :guilabel:`Lager`, ob
:guilabel:`Lagerverwaltung aktiv` sein soll. Für Artikel mit Lagerverwaltung
können Sie die Bestände über Buchungen und Inventuren erfassen. Ohne diese
Option werden keine normalen lagerbezogenen Picklistenpositionen für
den betreffenden Artikel erzeugt.

Chaotische Lagerhaltung
~~~~~~~~~~~~~~~~~~~~~~~

Bei der chaotischen (dynamischen) Lagerhaltung hat ein Artikel keinen
ausschließlich ihm zugewiesenen Lagerplatz. Er kann beim Wareneingang
an unterschiedlichen geeigneten Plätzen eingelagert werden. Warexo führt
die Mengen getrennt je Lagerplatz und gibt den Ort beim Picking an.

Die tatsächliche Position muss beim Einbuchen oder Umbuchen bekannt sein.
Wenn Sie Ware ins nächste Regal legen, ohne die Bewegung zu buchen,
stimmt der Ort in der Pickliste nicht mehr.

Sie können für offene Lieferantenbestellungen zusätzlich Standard-Lagerplätze
im Artikel hinterlegen. Diese werden im WMS bei der Bestellposition
angezeigt. Das ist etwas anderes als die Beschränkung auf Festplätze.

Statische Lagerhaltung
~~~~~~~~~~~~~~~~~~~~~~

In der statischen Lagerhaltung ordnen Sie dem Artikel feste Lagerplätze zu.
Legen Sie diese zuerst unter
:menuselection:`Wareneingang --> Einstellungen --> Lagerplätze` an und
weisen Sie sie dem Artikel unter :guilabel:`Verfügbare Lagerplätze` zu.
Die Einlagerung erfolgt dann an den dafür vorgesehenen Plätzen.

Wenn die Ware nicht auf einen verfügbaren Platz passt, prüfen Sie
die Abmessungen, Kapazität und Zuordnung, statt die Fehlermeldung durch
eine unpassende Buchung zu umgehen.

Sonderplätze
~~~~~~~~~~~~

Neben normalen Regalplätzen können Sie Plätze für Wareneingang,
Kommissionierwagen, Packboxen, Paletten und zu klärende Ware nutzen.
Die Typen und Einstellungen finden Sie unter
:doc:`../Einstellungen/lagerplaetze`.

Ein Händler nimmt beispielsweise beschädigte Ware zunächst auf einem
Klärplatz entgegen. Ein Mitarbeiter prüft sie dort. Erst nach der
Freigabe wird sie auf einen regulären Regalplatz umgebucht; andernfalls
bleibt sie separiert oder wird ausgebucht.

Bestand, verfügbarer Bestand und Reservierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der physische Bestand ist die eingebuchte Ware. Eine
:doc:`Bestellreservierung <../Reservierungen/in-bestellungen>` bindet
eine Menge für einen Auftrag. Sobald Warexo eine Pickliste erzeugt, kann
zusätzlich eine konkrete Menge am jeweiligen Lagerplatz
:doc:`reserviert <../Reservierungen/auf-picklisten>` werden.

Ziehen Sie diese beiden Reservierungen nicht einfach doppelt vom
physischen Bestand ab. Die Bestandsberechnung für den Vertrieb
berücksichtigt unter anderem die Mandanteneinstellungen, den Pufferbestand,
Reservierungen und die Zuordnung der Warenlager.

Wenn Bestand oder Lagerort unklar sind, kontrollieren Sie den Artikel,
die Warenbewegungen und die offenen Aufträge. Zählen Sie bei einer
tatsächlichen Differenz den Bestand und buchen Sie eine
:doc:`Inventur <inventuren>`.
