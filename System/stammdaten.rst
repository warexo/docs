Steuersätze, Währungen und Sprachen
###################################

Diese Einstellungen bilden die Grundlage für Artikelpreise,
Aufträge und Dokumente. Prüfen Sie den aktiven Mandanten,
bevor Sie Stammdaten ändern.

Steuersätze
~~~~~~~~~~~

Öffnen Sie :menuselection:`Einstellungen --> Mandant --> Steuersätze`.

* Unter :guilabel:`Titel` geben Sie dem Steuersatz eine verständliche
  Bezeichnung.
* Unter :guilabel:`Wert` hinterlegen Sie den Prozentsatz.
* Das Feld :guilabel:`Land` dient zur Zuordnung länderspezifischer
  Steuersätze. :guilabel:`Ermäßigter Steuersatz` kennzeichnet den
  ermäßigten Satz für die Zuordnung.

Weisen Sie dem Artikel den vorgesehenen Steuersatz zu.
Prüfen Sie bei Bestellungen aus anderen Ländern auch die
Länder-, Kunden- und Mandanteneinstellungen. Der Steuersatz
im Artikel allein bestimmt nicht alle Geschäftsfälle.

Erstellen Sie nach einer Änderung ein neues Angebot mit einem
betroffenen Artikel. Vergleichen Sie Netto- und Bruttobetrag
sowie die Steuerangaben mit den Vorgaben Ihrer Buchhaltung.

Für die Umstellung der länderspezifischen Zuordnung bei
OSS siehe :doc:`/How-To/oss-steueranpassung`.
Welche Steuersätze anzuwenden sind, muss fachlich geklärt werden.

Währungen
~~~~~~~~~

Die Währungen finden Sie unter
:menuselection:`Einstellungen --> Mandant --> Währungen`.
Hinterlegen Sie Titel, :guilabel:`ISO-3` (zum Beispiel EUR oder CHF),
:guilabel:`Kurs` und das gewünschte :guilabel:`Zeichen`.
Die Sortierung bestimmt die Reihenfolge der Einträge.

Die Standardwährung wird in den Mandanteneinstellungen festgelegt.
Warexo aktualisiert die Währungskurse im täglichen Cron anhand
der von der Schnittstelle zur Europäischen Zentralbank gelieferten
Daten. Bei der automatischen Umrechnung verwendet Warexo den
hinterlegten Kurs als Faktor bzw. das Verhältnis der Kurse zweier
Währungen. Für die Standardwährung setzt die
Kursaktualisierung den Wert 1.

Kontrollieren Sie in einem Angebot in Fremdwährung den
umgerechneten Betrag und die Währung auf dem erzeugten Dokument.
Prüfen Sie auch den Kurs selbst, wenn die automatische
Aktualisierung nicht funktioniert. Siehe :doc:`hintergrundjobs`.

Sprachen
~~~~~~~~

Unter :menuselection:`Einstellungen --> Mandant --> Sprachen`
verwalten Sie die Sprachen für Ihre Artikeltexte und Kundendokumente.

:guilabel:`Aktiv`
    Schaltet die Sprache für die Verwendung frei.
:guilabel:`Titel`, :guilabel:`Sprachkürzel` und :guilabel:`Full locale`
    Bezeichnung und technische Sprachkennung, beispielsweise
    Deutsch, ``de`` und ``de_DE``.
Standard
    Legt die Standardsprache fest.

Pflegen Sie bei einer zusätzlich aktivierten Sprache die übersetzten
Artikeltexte und Textbausteine. Kontrollieren Sie anschließend
in einem Angebot mit dieser Sprache, ob die vorgesehenen
Dokumenttexte verwendet werden. Das Anlegen der Sprache allein
übersetzt keine bestehenden Produkttexte.

Siehe :doc:`/Dokumente/dokumente-bearbeiten` und
:doc:`/Kunden/kommunikation`.
