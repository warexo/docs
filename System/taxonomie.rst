Status, Retourengründe und Vertragsgruppen
##########################################

Unter :menuselection:`Einstellungen --> Taxonomie` pflegen
Sie Bezeichnungen, mit denen Mitarbeiter Datensätze einordnen
und wiederfinden können.

Status und Bestellstatus
~~~~~~~~~~~~~~~~~~~~~~~~

Unter :guilabel:`Status` richten Sie Statuswerte für den jeweiligen
Datensatztyp (:guilabel:`Entity`) ein. Vergeben Sie einen
:guilabel:`Titel`, einen eindeutigen :guilabel:`Wert` und bei Bedarf
eine :guilabel:`Farbe`. Ein Status für einen Kommissionsvertrag
ist nicht automatisch ein Bestellstatus.

Unter :guilabel:`Bestellstatus` verwalten Sie die Statuswerte
für Aufträge. Zusätzlich stehen :guilabel:`Sortierung`,
:guilabel:`Titel im Vertriebskanal` und :guilabel:`Versteckt`
zur Verfügung.

Beispiel: Legen Sie den Bestellstatus „Rückfrage erforderlich“
mit einem eigenen eindeutigen Wert an. Ordnen Sie ihn im
Auftrag zu und verwenden Sie ihn in der Auftragsliste zur
Auswahl der noch zu klärenden Bestellungen.

Ändern Sie bestehende Werte nicht ungeprüft. Sie können in
Workflows oder der Zuordnung eines Vertriebskanals verwendet
werden. Ein manueller Bestellstatus allein ersetzt weder
eine Lagerbuchung noch die Erfassung eines Zahlungseingangs
oder die Versandaktion.

Siehe :doc:`/Auftragsbearbeitung/auftraege-bearbeiten` und
:doc:`/Automatisierung/workflows`.

Retourengründe
~~~~~~~~~~~~~~

Unter :guilabel:`Retourengründe` legen Sie die verfügbaren
Gründe an, beispielsweise „Falsche Größe“. Ein Grund kann
als Standard gekennzeichnet oder über :guilabel:`Versteckt`
aus der regulären Auswahl ausgeblendet werden.

Wählen Sie den passenden Grund bei der
:doc:`Retourenerfassung </Auftragsbearbeitung/retouren>`.
Der Grund beschreibt die Ursache; welche Erstattung und
Lagerbuchung vorgenommen wird, bestimmt die weitere
Retourenbearbeitung.

Vertragsgruppen
~~~~~~~~~~~~~~~

Für Abonnements und Kommissionsverträge können Sie
:guilabel:`Vertragsgruppen` anlegen. Hinterlegen Sie Titel,
Status, Gruppierung, zusätzliche Informationen und gegebenenfalls
den vorgesehenen Mandanten. Weisen Sie dem jeweiligen
Vertrag seine Gruppe zu.

Verwenden Sie Gruppen beispielsweise, um Verträge einer
gemeinsamen Vereinbarung zusammenzufassen. Die
Vertragsgruppe ersetzt nicht die individuellen Artikel,
Konditionen oder Abrechnungsintervalle der Verträge.

Siehe :doc:`/Auftragsbearbeitung/abonnements` und
:doc:`/Buchhaltung/provisionen`.

Objektpools
~~~~~~~~~~~

Legen Sie unter :guilabel:`Objektpools` einen Pool mit
einem Titel und der :guilabel:`Entity` Artikel an.
Markieren Sie Artikel in der Produktliste und wählen Sie
:guilabel:`Zum Pool hinzufügen` oder
:guilabel:`Aus dem Pool entfernen`. Wählen Sie jeweils
den vorgesehenen Pool. So lässt sich eine Auswahl von
Artikeln zusammenfassen, ohne deren Kategorien zu ändern.

Objektpools sind keine Objektgruppen der Benutzerverwaltung.
Zugriffsbeschränkungen konfigurieren Sie unter
:doc:`benutzerverwaltung`.
