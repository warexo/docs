Arriva
######

Mit dem Arriva-Plugin beauftragen Sie Warensendungen
aus einem Warexo-Auftrag und erzeugen die zugehörigen Labels.

Einrichtung
~~~~~~~~~~~

1. Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
   und wählen Sie :guilabel:`Arriva`.
2. Hinterlegen Sie :guilabel:`Benutzer`,
   :guilabel:`Passwort` und :guilabel:`Kundenname`
   aus Ihren Schnittstellen-Zugangsdaten.
3. Legen Sie fest, ob :guilabel:`Live Modus` verwendet wird.
   Aktivieren Sie ihn erst, wenn die Einrichtung für den
   tatsächlichen Versand vorgesehen ist.
4. Legen Sie eine :doc:`Versandart </System/versandarten>`
   mit dem Handler ``arriva`` an und wählen Sie das
   :guilabel:`Arriva Warensendungsprodukt`.

Zur Auswahl stehen im Plugin Warensendung Kompakt Plus
(max. 50 g), Gross Plus (max. 500 g) und Maxi Plus
(max. 1000 g). Verwenden Sie das Produkt, das zu Ihrer
Sendung und Ihrem Vertrag passt.

Sendung beauftragen
~~~~~~~~~~~~~~~~~~~

1. Öffnen Sie den Auftrag mit der Arriva-Versandart.
   Prüfen Sie die Lieferadresse und das Gewicht.
2. Wählen Sie im Menü :guilabel:`Arriva` die Aktion
   :guilabel:`Beauftragen`.
3. Kontrollieren Sie das Ergebnis. Über
   :guilabel:`Label herunterladen` oder
   :guilabel:`Label drucken` erhalten Sie das Label.

Bei einer fehlerhaften Beauftragung können Sie eine
vorhandene Sendung über :guilabel:`Stornieren`
stornieren oder über :guilabel:`Neu beauftragen`
neu anlegen. Prüfen Sie dabei den Status der bisherigen
Sendung. Die Labelstornierung ist keine Stornierung
des Warexo-Auftrags.

Für automatisierte Abläufe stehen auch die Workflow-Aktionen
:guilabel:`Arriva-Label erstellen` und
:guilabel:`Arriva-Label neu erstellen` zur Verfügung.

Siehe :doc:`/Versand/label` und :doc:`/Automatisierung/index`.
