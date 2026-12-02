Avocado
#######

Über Avocado können Sie Artikellisten und Bestandsdaten
bereitstellen, Bestellungen übernehmen und Sendungsdaten
für den Marktplatz ausgeben. Die Anbindung arbeitet mit
Dateien und einem Webhook für den Bestellimport.

Plugin einrichten
~~~~~~~~~~~~~~~~~

Öffnen Sie :menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
und wählen Sie :guilabel:`Avocado Plugin`.

* Hinterlegen Sie unter :guilabel:`Bilder-URL (URL muss mit web/uploads verknüpft sein)`
  die von Avocado erreichbare URL Ihrer Artikelbilder.
* Mit :guilabel:`Variantennamen-Zuordnung` und
  :guilabel:`Variantentitel-Zuordnung (Farben)` lassen sich
  Bezeichnungen für den Export ersetzen. Schreiben Sie
  pro Zeile ein Wertepaar im Format ``Quelle||Ziel``.
* Standardmäßig dient die Artikelnummer als Handle
  (Artikelkennung). Mit :guilabel:`id statt Artikelnummer als handle verwenden`
  verwenden Sie stattdessen die interne Artikel-ID.
  Ändern Sie diese Einstellung nicht nachträglich, ohne die
  Artikelzuordnung bei Avocado zu prüfen.
* Begrenzen Sie bei Bedarf mit :guilabel:`Max. Lagerbestand pro Artikel`
  den angebotenen Bestand. Für Artikel ohne aktive
  Lagerverwaltung legt die Option
  :guilabel:`Artikel ohne aktiver Lagerverwaltung: Eingetragenen Bestand statt 999 exportieren`
  fest, ob statt 999 der eingetragene Bestand exportiert wird.
* Legen Sie den :guilabel:`Bestellnummernkreis` und die
  :guilabel:`Versandart` für importierte Bestellungen fest.
  Mit :guilabel:`Preisaufschlag (%)` können Sie den
  exportierten Preis anpassen.

In den Versandarten steht außerdem das Feld
:guilabel:`Avocado Versandart` für die Zuordnung des
Versanddienstes zur Verfügung.

Artikel für den Export vorbereiten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pflegen Sie die Artikelstammdaten einschließlich Hersteller,
Bildern und Varianten. Der Export berücksichtigt aktive
Artikel mit Hersteller und verfügbarem Bestand.

In den zusätzlichen Artikelfeldern können Sie folgende
Angaben pflegen:

* :guilabel:`Avocado Kategorie` für die Marktplatzkategorie;
* :guilabel:`Avocado Titel` und :guilabel:`Avocado Langbeschreibung`
  für abweichende Produkttexte;
* :guilabel:`Avocado Preis` für abweichende Angebotspreise;
* :guilabel:`Avocado Max. Lagerbestand` und
  :guilabel:`Avocado Eingestellter Lagerbestand` für den Bestand;
* :guilabel:`Avocado ID` und :guilabel:`Avocado Art.-Nr.`
  für die Artikelzuordnung;
* :guilabel:`An Avocado nicht exportieren`, wenn ein Artikel
  nicht in der Liste erscheinen soll.

Auch auf Kategorieebene können Sie abweichende
Bestandsgrenzen und Preisaufschläge hinterlegen.

Artikellisten und Zuordnungen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Erstellen Sie in den Plugin-Einstellungen über
   :guilabel:`CSV-Produktliste für alle Artikel erstellen`
   eine vollständige Liste. Über
   :guilabel:`CSV-Produktliste für exportierte Artikel erstellen`
   können Sie die Liste auf bereits exportierte Artikel
   beschränken. Für eine Artikelauswahl steht in der
   Artikelliste die Aktion
   :menuselection:`Avocado --> Artikelliste herunterladen`
   zur Verfügung.
2. Kontrollieren Sie die CSV-Datei (Trennzeichen Semikolon),
   insbesondere Kennungen, Varianten, UVP und Bilder.
   Stellen Sie die Datei für den Import bei Avocado bereit.
3. Liegt anschließend eine Zuordnung von Warexo-Artikeln zu
   Avocado-IDs vor, können Sie diese über
   :guilabel:`Avocado-Id importieren` einlesen. Diese Datei
   verwendet ein Komma als Trennzeichen. In der ersten
   Spalte steht der Handle, entsprechend Ihrer Einstellung
   also Artikelnummer oder interne ID. In die zweite Spalte
   gehört die Avocado-ID. Eine bestehende Avocado-ID kann
   dabei überschrieben werden.

Bestände und Bestellungen
~~~~~~~~~~~~~~~~~~~~~~~~~

In den Plugin-Einstellungen finden Sie die
:guilabel:`Angebotsdatei für automatischen Angebotsimport`,
die :guilabel:`Produktliste`, den :guilabel:`Stock Dump Cron`
und den :guilabel:`Webhook für Bestellimport`.
Lassen Sie die Anbindung dieser Dateien und des Webhooks
für Ihr Marktplatzkonto einrichten. Der Cron zur
Bestandsdatei sollte laut Plugin stündlich oder täglich
ausgeführt werden.

Prüfen Sie bei der ersten importierten Bestellung die
Artikelzuordnung, Versandart und Bestellnummer. Für
versendete Bestellungen stellt die Funktion
:guilabel:`Sendungsdaten` eine CSV-Datei bereit. Die Ausgabe
enthält die passenden Sendungen des aktuellen Tages,
sofern der Versanddienst zugeordnet ist.

Bei Avocado-Bestellungen wird die gewöhnliche
Warexo-Versandbestätigung nicht verschickt. Stornierungen
werden über das Plugin nicht automatisch an Avocado
übertragen. Kontrollieren Sie solche Vorgänge direkt
beim Marktplatz.

Fehlt ein Artikel im Export oder schlägt ein Vorgang fehl,
prüfen Sie die Stammdaten, den Bestand und die Einstellungen
sowie die Funktion :guilabel:`Log ansehen`.

Siehe auch :doc:`/System/hintergrundjobs` und
:doc:`/Vertriebskanaele/arbeitsablauf`.
