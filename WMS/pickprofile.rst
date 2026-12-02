Pickprofile
###########

Ein Pickprofil legt fest, welche kommissionierbaren Aufträge gemeinsam
bearbeitet werden sollen. Statt für jeden Durchgang zuerst in der
Warenwirtschaft eine Pickliste zu erstellen, können Sie die Aufträge
im WMS auswählen und auf freie Packboxen eines Kommissionierwagens verteilen.

Pickprofile einrichten
~~~~~~~~~~~~~~~~~~~~~~

Die Profile werden im jeweiligen Mandanten unter
:menuselection:`Einstellungen --> Mandant --> Stamm` im Feld
:guilabel:`WMS Pickprofile` hinterlegt.

Die Konfiguration erfolgt zeilenweise. Jede Zeile enthält eine interne
Kennung, einen Anzeigenamen und eine DQL-Bedingung, getrennt durch
``||``. Optional sind zusätzliche DQL-Joins und die Sortierung
``locationsort`` möglich.

Ein einfaches Profil ohne zusätzliche fachliche Einschränkungen sieht
beispielsweise so aus:

.. code-block:: text

   standard||Offene Aufträge||1 = 1||||locationsort

Warexo filtert unabhängig von dieser Bedingung unter anderem stornierte,
bereits versendete und nicht kommissionierbare Aufträge aus.
Die Anzahl der Aufträge im Profil kann daher kleiner sein als die Anzahl
der offenen Aufträge in der Warenwirtschaft.

Ein Profil nur für Auftragsnummern, die mit ``WEB-``
beginnen, lässt sich zum Beispiel so hinterlegen:

.. code-block:: text

   web||Webshop-Aufträge||e.orderNumber LIKE 'WEB-%'||||locationsort

Verwenden Sie dieses Beispiel nur, wenn Ihr Nummernkreis
tatsächlich diesem Muster entspricht. Die internen DQL-Aliasse
sind ``e`` für den Auftrag, ``offer`` für das Angebot,
``shipping`` für die Versandart und ``payment`` für die
Zahlungsart. Zwischen Bedingung und Sortierung bleibt bei
einem Profil ohne zusätzliche Joins ein leeres Feld.

Mit ``locationsort`` wird die Auftragsreihenfolge anhand
der kleinsten Lagerplatzsortierung der benötigten Artikel
ermittelt. Das Profil erscheint nur, wenn mindestens
ein passender kommissionierbarer Auftrag gefunden wird.

Legen Sie weitergehende DQL-Joins und dynamisch per Twig
erzeugte Profile zusammen mit Ihrem Administrator fest.
Kontrollieren Sie insbesondere die Auswahl der Aufträge,
bevor Sie eine Kommissionierung starten.

Kommissionierwagen verwenden
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Richten Sie ein Warenlager mit Boxenplätzen für den Kommissionierwagen ein.
Warexo benötigt freie Packboxen, um die ausgewählten Aufträge dem Wagen
zuzuordnen. Siehe :doc:`/Wareneingang/Einstellungen/warenlager` und
:doc:`/Wareneingang/Einstellungen/lagerplaetze`.

#. Öffnen Sie :menuselection:`Kommissionierung --> Pickprofile`.
#. Neben dem Profilnamen steht die Zahl der passenden Aufträge.
   Drücken Sie :guilabel:`ansehen`, um sie einzusehen.
#. Kontrollieren Sie die Aufträge und entfernen Sie bei Bedarf einzelne
   über das rote Kreuz aus der aktuellen Auswahl.
#. Wählen Sie den :guilabel:`Kommissionierwagen` aus.
#. Drücken Sie :guilabel:`Kommissionierung starten`.

Warexo belegt freie Packboxen, erzeugt eine Pickliste und wechselt zur
Artikelentnahme. Sind nicht ausreichend Boxen frei, können weniger
Aufträge als ausgewählt übernommen werden. Ohne freie Box kann die
Kommissionierung nicht starten.

Verwenden Sie danach die Schritte unter :doc:`kommissionierung`.
