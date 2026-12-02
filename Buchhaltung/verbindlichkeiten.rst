Verbindlichkeiten und Eingangsrechnungen
########################################

Verbindlichkeiten erfassen Beträge, die Sie einem Gläubiger schulden.
Dazu können beispielsweise Rechnungen für einen Wareneinkauf oder
eine Dienstleistung gehören. Der Bereich ist von
Kundenforderungen aus dem Verkauf getrennt.

Verbindlichkeit erfassen
~~~~~~~~~~~~~~~~~~~~~~~~

#. Öffnen Sie :menuselection:`Kreditorenverwaltung --> Verbindlichkeiten`
   und legen Sie eine neue Verbindlichkeit an.
#. Hinterlegen Sie den Gläubiger bzw. den Lieferanten und prüfen
   Sie die Adressdaten.
#. Erfassen Sie die Positionen mit Menge, Beschreibung, Betrag
   und Steuer. Berücksichtigen Sie gegebenenfalls Kostenstelle,
   Konto und abweichende Buchungsinformationen.
#. Tragen Sie die :guilabel:`Eingangsrechnungsnummer`,
   das :guilabel:`Eingangsrechnungsdatum` und die Rechnungsdatei ein,
   wenn Sie eine vorliegende Rechnung erfassen.
#. Prüfen Sie Zahlungsart und Fälligkeit im Feld
   :guilabel:`Zahlbar bis` und speichern Sie die Verbindlichkeit.

Beim Wareneinkauf prüfen Sie zuvor die zugehörige Lieferantenbestellung
und den Wareneingang. Die Erfassung der Eingangsrechnung ersetzt
nicht die Lagerbuchung. Siehe :doc:`/Wareneingang/Einkauf/bestellungen`.

Zahlung und Abschluss
~~~~~~~~~~~~~~~~~~~~~~

Die Verbindlichkeit enthält einen eigenen Bereich für Zahlungen.
Kontrollieren Sie bei der Abwicklung die Eingangsrechnungs- oder
Gutschriftsnummer. Warexo verlangt eine dieser Nummern, bevor die
Auszahlung einer Verbindlichkeit erfasst werden kann.

Beachten Sie die Zahlungsart. Eine Zahlungsbuchung in Warexo ist
nicht in jedem Fall dieselbe Aktion wie eine Überweisung bei Ihrer
Bank. Prüfen Sie den tatsächlich ausgeführten Geldfluss, bevor
Sie die Verbindlichkeit als erledigt betrachten.

Überweisungsdatei erstellen
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für Verbindlichkeiten mit der vorgesehenen
Überweisungs-Zahlungsart steht in der Liste die Aktion
:guilabel:`SEPA-Datei herunterladen` zur Verfügung.

#. Wählen Sie ausschließlich die zu bezahlenden
   Verbindlichkeiten aus.
#. Kontrollieren Sie, ob Eingangsrechnungs- oder
   Gutschriftsnummer sowie Kontoinhaber, IBAN und BIC
   vollständig sind.
#. Laden Sie die XML-Datei herunter und prüfen Sie
   diese vor der Weiterverarbeitung bei Ihrer Bank.

Warexo verwendet für die Datei die Summe der
Verbindlichkeit. Bei bereits geleisteten Teilzahlungen
muss der zu überweisende Restbetrag deshalb gesondert
geprüft werden. Die heruntergeladene Datei löst für
sich noch keine Zahlung aus und bestätigt keinen
erfolgreichen Geldtransfer.

Eingangsrechnungen und Gutschriften finden
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Unter :menuselection:`Kreditorenverwaltung --> Eingangsrechnungen`
finden Sie die entsprechenden Rechnungsbelege. Die Liste
:menuselection:`Kreditorenverwaltung --> Gutschriften` enthält
Gutschriften aus der Kreditorenverwaltung. Dort können Sie
unter anderem deren PDF-Dokumente herunterladen.

Verwenden Sie für Gutschriften an Endkunden aus einem Verkaufsauftrag
dagegen :doc:`/Auftragsbearbeitung/rechnungskorrekturen`.

Einträge aus einem elektronischen Rechnungseingang prüfen Sie auf
korrekte Zuordnung zum Gläubiger, Rechnungsnummer, Betrag und
Zahlungsbedingungen, bevor Sie die Bearbeitung fortsetzen.
