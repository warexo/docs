GO! Express
###########

Das Plugin :guilabel:`Go Express` ermöglicht es,
Sendungen zu beauftragen, freizugeben und die
Versandlabels in Warexo zu erstellen.

Einrichtung
~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Go Express`.

* Hinterlegen Sie :guilabel:`Benutzer`,
  :guilabel:`Passwort`, :guilabel:`WSDL-Url` und
  :guilabel:`AX4 ID Versender` gemäß den
  Angaben des Versanddienstleisters.
* Prüfen Sie den :guilabel:`Live Modus` sowie die
  Option :guilabel:`Sendung automatisch freigeben`.
  Wenn Sie zunächst alle Sendungsdaten kontrollieren
  möchten, lassen Sie die automatische Freigabe aus.
* Üblicherweise werden die Absenderdaten aus den
  Mandanteneinstellungen verwendet. Mit der Option
  :guilabel:`Diese Adress- und Bankdaten verwenden anstatt den Daten aus den Mandanteneinstellungen`
  können Sie abweichende Angaben hinterlegen.
* Pflegen Sie bei Bedarf :guilabel:`Paketinhalt`,
  :guilabel:`Zustellhinweise`,
  :guilabel:`Abholzeit von` und :guilabel:`Abholzeit bis`.
  Für den Labeldruck steht auch
  :guilabel:`Label um 90 grad drehen` zur Verfügung.

Legen Sie eine :doc:`Versandart </System/versandarten>`
mit dem Handler ``goexpress`` an. Unter
:guilabel:`Go Express Service` stehen unter anderem
Overnight, Overnight Letter, International,
International Letter und Overnight Basis zur Auswahl.
Weitere Felder der Versandart bestimmen,
ob die Sendung unfrei erfolgt, selbst angeliefert
oder selbst abgeholt wird. Stimmen Sie die Auswahl
mit dem gebuchten Service ab.

Sendung beauftragen und freigeben
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Öffnen Sie den Auftrag mit der entsprechenden
   Versandart. Kontrollieren Sie die Empfänger-
   und Abholdaten.
2. Wählen Sie im Menü :guilabel:`Go Express`
   :guilabel:`Beauftragen`, um die Sendung anzulegen.
3. Ist die automatische Freigabe deaktiviert,
   wählen Sie nach der Kontrolle
   :guilabel:`Sendung freigeben`. Beim erstmaligen
   Beauftragen steht auch eine kombinierte Aktion
   für Beauftragung und Freigabe zur Verfügung.
4. Laden Sie das Label über :guilabel:`Label herunterladen`
   herunter oder wählen Sie :guilabel:`Label drucken`.

Das Angebot enthält zusätzliche Felder für den
Freigabezeitpunkt sowie das Abhol- und Zustelldatum.
Bei einer Änderung der Sendungsdaten können Sie über
:guilabel:`Stornieren` oder :guilabel:`Neu beauftragen`
die Sendung bearbeiten. Prüfen Sie nach der Aktion
die Rückmeldung des Dienstleisters, insbesondere
wenn die Sendung bereits freigegeben war.

Siehe :doc:`/Versand/label`.
