Benutzerdefinierte API-Integrationen (Beta)
#############################################

Mit :guilabel:`Benutzerdef. API-Integrationen` können
Administratoren eigene Vertriebskanäle an eine Fremdsystem-API
anbinden. Die Funktion ist als Beta gekennzeichnet und setzt
Kenntnisse der API und der Warexo-Datenstruktur voraus.

Richten Sie das Plugin unter
:menuselection:`Systemverwaltung --> Schnittstellen --> Plugins`
ein. Die Konfiguration erfolgt pro Vertriebskanal.

Unter den zusätzlichen Feldern des Kanals stehen je nach
Vorgang folgende Angaben bereit:

* API-URL und Authentifizierung.
* API-Route, HTTP-Methode und Header.
* Request und Response Mapping.
* Zuordnungen für Kategorie-, Hersteller-, Artikel- und Bestelldaten.
* Einstellungen für Fehlermeldungen und Exporte.

Die Route und das Mapping müssen zur API des Zielsystems passen.
Verwenden Sie für jeden Datensatz eine eindeutige Zuordnung und
speichern Sie keine Zugangsdaten in öffentlichen Beispielen.

Abläufe konfigurieren
~~~~~~~~~~~~~~~~~~~~~

Konfigurieren Sie getrennt den Stammdatenimport, das Anhängen
vorhandener Artikel, den Bestellimport sowie Artikel-, Bestands-
und Versandexporte. Eine erfolgreiche Authentifizierung bestätigt
noch nicht die fachliche Zuordnung.

Kontrollieren Sie die verknüpfte Kennung und die Fachwerte bei
einem bekannten Datensatz. Bei fehlerhaftem Antwort-Mapping
darf ein Vorgang nicht als erfolgreich betrachtet werden.

Die Warexo-API selbst ist unter :doc:`/Daten-Im-Export/api`
dokumentiert.
