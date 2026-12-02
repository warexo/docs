Adcell
######

Das Adcell-Plugin ordnet Affiliate-Transaktionen vorhandenen
Warexo-Bestellungen zu. Es importiert keine eigenen Bestellungen.

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Adcell`.

1. Hinterlegen Sie :guilabel:`Benutzer` und :guilabel:`API-Passwort`
   Ihres Adcell-Kontos.
2. Tragen Sie unter :guilabel:`Programm-IDs` die Affiliate-Programme
   ein, die Warexo abfragen soll. Trennen Sie mehrere IDs durch
   Kommas.
3. Entscheiden Sie, ob :guilabel:`Versandstatus sofort an Adcell übertragen`
   aktiviert werden soll. Mit dieser Option kann die Provision
   bereits beim Versand freigegeben werden, also auch vor einer
   möglichen Retoure.

Transaktionen prüfen
~~~~~~~~~~~~~~~~~~~~

Warexo fragt offene Affiliate-Transaktionen beim Eingang neuer
Bestellungen und über einen täglichen Hintergrundjob ab.
Die Transaktionsreferenz muss zur Bestellnummer in Warexo passen.

Im zugehörigen Angebot finden Sie zusätzliche Adcell-Felder,
unter anderem die Transaktions-ID, den Netto-Warenkorbwert,
die Publisher- und Netzwerk-Provision sowie den
Transaktionsstatus und den Freigabezeitpunkt.

Fehlt die Zuordnung, vergleichen Sie die Bestellnummer in
beiden Systemen und prüfen Sie die konfigurierten Programm-IDs
sowie die Ausführung der Hintergrundjobs.

Bei einer vollständigen Auftragsstornierung überträgt Warexo
die Stornierung zugeordneter, noch offener Adcell-Transaktionen. Bei einer Teilstornierung
oder Retoure sollten Sie die Provision in Adcell selbst prüfen:
Das Plugin korrigiert sie nicht automatisch auf Positionsebene.

Siehe auch :doc:`/System/hintergrundjobs` und
:doc:`/Buchhaltung/provisionen`.
