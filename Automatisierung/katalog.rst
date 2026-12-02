Workflow-Katalog
################

Die folgende Übersicht enthält die in Warexo hinterlegten Ereignis- und
Aktionsbezeichnungen. Wählen Sie im Workflow zuerst das Ereignis. Welche
Aktionen und Bedingungen danach verfügbar sind, hängt vom Datensatz,
den aktiven Plugins und der Warexo-Version ab. Die interne Kennung hilft
Ihnen, eine Aktion in der API oder im Support eindeutig zu benennen.

Die Übersicht umfasst die im Anwendungscode fest definierten Einträge.
Mandantenspezifische Workflow-Events und dynamisch von Plugins ergänzte
Aktionen erscheinen zusätzlich in der Oberfläche. Für die praktische
Einrichtung siehe :doc:`workflows`.

Allgemeine Aktionen
~~~~~~~~~~~~~~~~~~~

Aktionen
^^^^^^^^

* E-Mail senden (``SEND_EMAIL``)
* E-Mail senden (aus Textbaustein) (``SEND_EMAIL_FROM_TEMPLATE``)
* Dokument drucken (``PRINT_DOCUMENT``)
* Externe Datei drucken (``PRINT_FILE``)
* Dokument herunterladen (``DOWNLOAD_DOCUMENT``)
* Dokument per E-Mail senden (``SEND_DOCUMENT_PER_EMAIL``)
* Sammeldokument per E-Mail senden (``SEND_COMBINED_DOCUMENT_PER_EMAIL``)
* Sammeldokument drucken (``PRINT_COMBINED_DOCUMENT``)
* Dokument per FTP hochladen (``SEND_DOCUMENT_FTP``)
* PHP-Skript ausführen (``EXECUTE_SCRIPT``)
* Eintrag zur Historie hinzufügen (``LOG_ENTITY``)
* URL aufrufen (``FETCH_URL``)
* HTTP Request (``HTTP_REQUEST``)
* HTTP Request Access Token (``HTTP_REQUEST_ACCESS_TOKEN``)
* Datei auf den lokalen Rechner herunterladen (``DOWNLOAD_ACTION``)
* CSV-Import ausführen (``RUN_CSV_IMPORT``)
* Report erstellen (``RUN_REPORT``)
* Report sofort erstellen und herunterladen (``RUN_AND_DOWNLOAD_REPORT``)
* JavaScript ausführen (``EXECUTE_JAVASCRIPT``)
* Als Benutzer einloggen (``LOGIN_AS_USER``)
* Benutzerdef. Workflowaktion (Event) ausführen (``EXECUTE_WORKFLOW_ACTION``)
* Benutzerdef. Workflowaktion (Event) im Hintergrund ausführen (``EXECUTE_WORKFLOW_ACTION_IN_BACKGROUND``)
* Interne Nachricht senden (``SEND_MESSAGE_TO_USER``)
* Rote Fehlermeldung anzeigen (``SHOW_FLASHBAG_ERROR``)
* Blaue Meldung anzeigen (``SHOW_FLASHBAG_NOTICE``)
* Benutzerdefiniert (``CUSTOM_ACTION``)

Aufträge und Picklisten
~~~~~~~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Aufträge bearbeiten (``ORDER_FULFILLMENT``)
* Bestellung storniert (``ORDER_STORNO``)
* Teillieferung storniert (Hauptauftrag-Storno) (``PARTIAL_ORDER_STORNO_BY_MAIN_ORDER_STORNO``)
* Teilstornierung (``ORDER_STORNO_ITEM``)
* Teilgutschrift erstellt (``ORDER_CREDIT_ITEM``)
* Bestellung versendet (``ORDER_SEND``)
* WAWI-Bestellung eingegangen (``ORDER_PLACED``)
* Shop-Bestellung eingegangen (``ORDER_IMPORTED``)
* Bestellung bezahlt (``ORDER_PAID``)
* Bestellstatus gesetzt (``ORDER_STATUS``)
* Shop-Bestellung aktualisiert (``ORDER_IMPORTED_EXISTED``)
* Retoure gebucht (``ORDER_RETURNED``)
* Prüfung der Retoure (``ORDER_RETURN_STARTED``)
* Pickliste erstellt (``PICKLIST_CREATED``)
* Pickliste gelöscht (``PICKLIST_REMOVED``)
* Einkaufsliste erstellt (``ORDER_BUYINGLIST_CREATED``)
* Kommissionierung gestartet (``ORDER_PICKING_STARTED``)
* Kommissionierung abgeschlossen (``ORDER_PICKING_FINISHED``)
* Pickprofil-Kommissionierung gestartet (``PICK_PROFILE_PICKING_STARTED``)
* WMS-Kommissionerung: Artikelentnahme abgeschlossen (``PICKLIST_FETCHED``)
* Fehler im Workflow 'Kommissionierung abgeschlossen' (``ORDER_PICKING_WORKFLOW_ERROR``)
* Vor dem Versenden (``ORDER_BEFORE_SEND``)
* Prüfung vor dem Versenden (``ORDER_CHECK_SEND``)
* Prüfung der Kommissionierung (``ORDER_CHECK_PICKING``)
* Erste Mahnung versenden (``ORDER_SEND_REMIND1``)
* Zweite Mahnung versenden (``ORDER_SEND_REMIND2``)
* Dritte Mahnung versenden (``ORDER_SEND_REMIND3``)
* Inkasso (``ORDER_COLLECTION``)
* Lieferantenbestellung erstellt (für On-Demand Artikel) (``VENDORORDER_FOR_ORDER_CREATED``)
* Packbox abgescannt (``PACKBOX_PICKED``)
* Teillieferung erstellt (``ORDER_SPLITTED``)
* Teillieferung gelöscht (``ORDER_STORNO_PARTIAL_SHIPPING``)
* Bestellung kann nicht gepickt werden (``ORDER_CANNOT_BE_PICKED``)
* Lieferung verschoben (``SHIPPING_ON_HOLD``)
* Bestellung ist versandbereit (``ORDER_IS_READY_TO_SHIPPING``)
* Geplantes Versanddatum erreicht (``ORDER_ESTIMATED_SHIPPING_DATE_REACHED``)
* Abonnementvertrag-Bestellung angelegt (``SUBSCRIPTION_CONTRACT_ORDER_PLACED``)
* Gewicht bei der Bestellung geändert (``SET_ORDER_WEIGHT``)
* Interne Notiz bei der Bestellung hinterlegt (``ORDER_SET_INTERNAL_NOTE``)
* Vor der Bestellstornierung (``ORDER_CHECK_ORDER_CAN_STORNO``)
* Bestellung gebündelt (Sammellieferung) (``ORDER_BUNDLED``)
* Alle Teillieferungen versendet (``ALL_PARTIAL_ORDERS_SHIPPED``)
* IPN ist eingegangen (``EXTERNAL_PAYMENT_NOTIFIED``)
* Teilzahlung eingegangen (``ORDER_PARTIAL_PAYMENT``)
* Bestellung mit einer Bestellung kombiniert (Bestellpositionen verschoben) (``ORDER_MERGED_STORNO``)
* Bestellung mit einer Bestellung kombiniert (als Hauptbestellung) (``ORDER_MAIN_MERGED``)
* Bestellung mit einer Bestellung zusammengefügt (Sammelrechnung) (``ORDER_MAIN_INVOICE_MERGED``)
* Erstattung manuell angelegt/entfernt (``MANUAL_ORDER_REFUND``)
* Rechnung erstellt (``ORDER_INVOICE_CREATED``)
* Rechnung storniert (``ORDER_INVOICE_CANCELED``)
* Abschlagsrechnung erstellt (``PAYMENT_INVOICE_CREATED``)
* Rechnungskorrektur erstellt (``ORDER_CREDITNOTE_CREATED``)
* Kommissionierung: Artikel defekt (``PICKING_PRODUCT_DEFECT``)
* Externe Aktion für die Bestellung (anonymousgateway) (``ORDER_ANONYMOUS_GATEWAY_ACTION``)
* Zahlungseingänge entfernt (``ORDER_PAYMENT_REMOVED``)
* Retourenlabel gescannt (``RETURN_LABEL_SCANNED``)
* Versandlabel gescannt (``SHIPPING_LABEL_SCANNED``)
* Bestellung über eine Schnittstelle erstattet (``ORDER_REFUND_VIA_PAYMENT_API``)
* Bestellung: Interne Kommentar hinterlegt (``ORDER_INTERNAL_COMMENT_PLACED``)
* Vorkasse-Erinnerung gesendet (``ORDER_PREPAYMENT_REMINDED``)
* Abholung an der Kasse gebucht (``POS_ORDER_PICKUP``)
* POS-Auftrag importiert (``POS_ORDER_IMPORTED``)
* PayPal-Fall eröffnet (``PAYPAL_PAYMENT_BY_CUSTOMER_REFUNDED``)
* Zahlungsanweisungen gesendet (``ORDER_SEND_PAYMENT_INSTRUCTIONS``)
* Versandart im Auftrag geändert (``ORDER_SHIPPING_CHANGED``)
* Bestellung geöffnet (``ORDER_PREVIEW``)
* Auftragsaufgabe angelegt (``ORDER_TASK_CREATED``)

Aktionen
^^^^^^^^

* Bestellstatus setzen (``SET_ORDER_STATUS``)
* Angebotsstatus setzen (``ORDER_SET_OFFER_STATUS``)
* Bestellung als bezahlt markieren (``SET_ORDER_PAID``)
* Sammellieferung automatisch erstellen (``COMBINE_ORDERS_TO_SHIP``)
* Rechnung auf Netto-Modus umstellen (``SWITCH_TO_NETTO_MODE``)
* Bestellung versenden (``SET_ORDER_SENT``)
* Bestand ausbuchen (``ORDER_OUTBOX``)
* Versandbestätigungsmail senden (``SEND_SHIPPING_MAIL``)
* Bestellung als versendet markieren (setzt nur das Versanddatum) (``SET_ORDER_STATUS_SENT``)
* Bestellung stornieren (``SET_ORDER_STORNO``)
* Ware bestellen (On-Demand/Dropshipping-Artikel) (``ORDER_CREATE_VENDOR_ORDERS``)
* Auftrag bearbeiten (``ORDER_FULFILLMENT``)
* Rechnungsnummer vergeben (``ORDER_CREATE_INVOICE``)
* Zahlungsanweisungen senden (``ORDER_SEND_PAYINSTRUCTIONS``)
* Zahlungen löschen (``ORDER_REMOVE_PAYMENTS``)
* Mediadateien (pdf) drucken (``PRINT_ORDER_ITEMS``)
* Bestellte Downloadlinks versenden (``SEND_DOWNLOAD_LINKS``)
* Bestellte Kaufgutscheine erstellen und optionell per E-Mail senden (``ORDER_SEND_SALE_VOUCHERS``)
* Erstellte Kaufgutscheine per E-Mail senden (im Text- und PDF-Format) (``ORDER_ONLY_SEND_SALE_VOUCHERS``)
* Erstellte Kaufgutscheine im PDF-Format per E-Mail senden (``ORDER_ONLY_SEND_SALE_VOUCHERS_AS_PDF``)
* Pickliste(n) drucken (``ORDER_PRINT_PICKLIST``)
* Pickliste(n) inkl. Teillieferungen drucken (``ORDER_PRINT_PICKLIST_AND_PARTIAL_SHIPPINGS``)
* Einzelne Pickliste für jede Bestellung/Teillieferung drucken (``ORDER_PRINT_ONE_PICKLIST_FOR_ORDER``)
* Pickliste(n) erstellen (``ORDER_CREATE_PICKLIST``)
* Pickliste löschen (``ORDER_REMOVE_PICKLIST``)
* Virtuelle Pickliste aktualisieren (``ORDER_CHECK_VIRTUAL_PICKLIST``)
* Picklisten löschen (``ORDER_REMOVE_PICKLISTS``)
* Bestellung aus der Pickliste entfernen (``ORDER_REMOVE_FROM_PICKLIST``)
* Pickliste im Hintergrund kommissionieren (``ORDER_BACKGROUND_PICK``)
* Packbox zuweisen (``ORDER_ASSIGN_PACKBOX``)
* Packbox freigeben (``ORDER_REMOVE_PACKBOX``)
* Ware reservieren (veraltet) (``ORDER_SET_RESERVE_STOCK``)
* Bestand reservieren (``ORDER_SET_RESERVE_STOCK_NEW``)
* Artikel automatisch ins Lager buchen (falls nicht auf Lager) (``ORDER_PLACE_ON_WAREHOUSE``)
* Artikel automatisch ins Lager buchen (``ORDER_FORCE_PLACE_ON_WAREHOUSE``)
* Pickliste auf den Lagerplatz umbuchen (``ORDER_RELOCATE_PICKLIST``)
* (Externes) Lager zuweisen (``ORDER_SET_WAREHOUSE``)
* Kommissionierlager zuweisen (``ORDER_ASSIGN_WAREHOUSE_FOR_PICKING``)
* Kommissionierlager entfernen (``ORDER_REMOVE_WAREHOUSE_FOR_PICKING``)
* Kostenstelle zuweisen (``ORDER_SET_COSTCENTER``)
* Ausfuhrland aus dem Kundenkonto übernehmen (``ORDER_TRANSFER_EXPORT_COUNTRY_FROM_CUSTOMER``)
* Rabatte anwenden (``ORDER_CALC_DISCOUNT``)
* Einkaufsliste(n) drucken (``ORDER_PRINT_ORDERBUYINGLIST``)
* Einkaufsliste für Aufträge (mit einem Bestellstatus) drucken (``ORDER_PRINT_ORDERBUYINGLIST_FOR_STATUS``)
* Einkaufsliste(n) erstellen (``ORDER_CREATE_ORDERBUYINGLIST``)
* Einzeleinkaufsliste erstellen und in einem Format (Report) herunterladen (``ORDER_CREATE_SINGLE_ORDERBUYINGLIST_AND_DOWNLOAD_AS_REPORT``)
* Sammeleinkaufsliste erstellen (``ORDER_CREATE_COMBINED_ORDERBUYINGLIST``)
* Lieferantenbestellung(en) nach der Einkaufsliste erstellen (``ORDER_CREATE_VENDOR_ORDER_BY_ORDERBUYINGLIST``)
* Einkaufsliste(n) per EMail senden (``ORDER_SEND_ORDERBUYINGLIST_PER_EMAIL``)
* Gruppe zuweisen (``ORDER_ASSIGN_GROUP``)
* Auftragsbearbeiter zuweisen (``ORDER_ASSIGN_CLERK``)
* Auftragsbearbeiter entfernen (``ORDER_REMOVE_CLERK``)
* Vermittler zuweisen (``ORDER_ASSIGN_AGENT``)
* Vermittler aus den vorherigen Bestellungen übernehmen (``ORDER_TRANSFER_AGENT``)
* Abrechnungsdatum setzen (Vermittlerprovisionen) (``ORDER_SET_AGENT_PAYOFF_DATE``)
* Für jede Bestellposition die Artikeletikette drucken (``ORDER_PRINT_PRODUCT_LABELS``)
* Versandart zuweisen (``ORDER_ASSIGN_SHIPPING``)
* Versandart automatisch auswählen (``ORDER_ASSIGN_GOOD_SHIPPING``)
* Zahlungsart zuweisen (``ORDER_ASSIGN_PAYMENT``)
* Versandkosten setzen (``ORDER_SET_SHIPPING_COSTS``)
* Retourenkosten setzen (``ORDER_SET_RETURN_COSTS``)
* Geplantes Versanddatum setzen (``ORDER_SET_ESTIMATED_SHIPPING_DATE``)
* Versandkosten berechnen (``ORDER_CALCULATE_SHIPPING_COSTS``)
* Zubehör hinzufügen (``ORDER_ADD_ACCESSORIES``)
* Transaktionsnummer setzen (``ORDER_SET_TRANSACTION_CODE``)
* Trackingcode setzen (``ORDER_SET_TRACKING_CODE``)
* Feldwert setzen (``ORDER_SET_OFFERFIELD``)
* Kundenfeldwert setzen (``ORDER_SET_CUSTOMERFIELD``)
* Debitorennummer vergeben (im Kundenkonto) (``ORDER_SET_CUSTOMERRECEIVABLEACCOUNT``)
* Extrafeld setzen (``ORDER_SET_METAFIELD``)
* Artikel zur Bestellung hinzufügen (``ORDER_ADD_PRODUCT``)
* Freie Position zur Bestellung hinzufügen (``ORDER_ADD_FREE_POSITION``)
* Teillieferungen erstellen (nach dem Gewicht) (``ORDER_SPLIT_ON_WEIGHT``)
* Teillieferungen erstellen (nach den Breite/Höhe/Länge) (``ORDER_SPLIT_ON_MEASURE``)
* Teillieferungen erstellen (nach den Warengruppen und Gewicht) (``ORDER_SPLIT_ON_WEIGHT_AND_PRODUCT_GROUP``)
* Einzelne Teillieferungen erstellen (nach einer twig-Bedingung) (``ORDER_SPLIT_SEPARATE_BY_CONDITION``)
* Gruppierte Teillieferungen erstellen (``ORDER_SPLIT_GROUPED_BY_CONDITION``)
* Teillieferungen erstellen (nach Volumen) (``ORDER_SPLIT_ON_VOLUME``)
* Teillieferung für Bestellposition erstellen (``ORDER_SPLIT_ORDER_ITEM``)
* Einzelne Teillieferungen für jede Bestellposition erstellen (``ORDER_SPLIT_ORDER_ITEMS_SEPARATE``)
* Teillieferungen für lieferbare Positionen erstellen (``ORDER_CREATE_PARTIAL_SHIPPING_FOR_AVAILABLE``)
* Teillieferung für alle Positionen im Mandanten erstellen (Dropshipping) (``ORDER_SPLIT_IN_CLIENT``)
* Bestellung splitten (``ORDER_SPLIT_BY_CONDITION``)
* Kundenbonität setzen (``ORDER_SET_CUSTOMER_BONI``)
* Ust.-ID prüfen (``ORDER_CHECK_VATID``)
* Kundengruppe zuordnen (``ORDER_ASSIGN_CUSTOMER_GROUP``)
* Kundengruppe entfernen (``ORDER_REMOVE_CUSTOMER_GROUP``)
* Kundendaten in Shop exportieren (``ORDER_EXPORT_CUSTOMER_IN_SHOP``)
* Lagerbestand in Shop exportieren (``ORDER_EXPORT_STOCK_IN_SHOP``)
* Lagerbestand in Vertriebskanäle exportieren (``ORDER_EXPORT_STOCK_IN_SALES_CHANNELS``)
* Workflow-Event 'Lagerbestand aktualisiert' auslösen (``ORDER_RAISE_STOCK_UPDATED_EVENT``)
* Versandbestätigungsmail nicht versenden (``ORDER_NOT_SEND_SHIPPING_MAIL``)
* Bestellbestätigungsmail nicht versenden (``ORDER_NOT_SEND_ORDER_MAIL``)
* Stornobestätigungsmail nicht versenden (``ORDER_NOT_SEND_STORNO_MAIL``)
* Zahlungsbestätigungsmail nicht versenden (``ORDER_NOT_SEND_PAID_MAIL``)
* Versandkosten nicht erstatten (``ORDER_CONVERT_SHIPPING_COSTS``)
* Zus. Kosten in eine Bestellposition umwandeln (``ORDER_CONVERT_COSTS``)
* Zus. Kosten in eine Bestellposition umwandeln und stornieren (``ORDER_CONVERT_COSTS_AND_CANCEL``)
* Zahlungsgebühren als nicht erstattungsfähig markieren (``ORDER_CONVERT_PAYMENT_COSTS``)
* Bestellung aus der Statistik ausschließen (``ORDER_EXCLUDE_FROM_STATISTIC``)
* Bestellung aus der gesamten Statistik aller Mandanten ausschließen (``ORDER_EXCLUDE_FROM_ALLCLIENTS_STATISTIC``)
* Bestellung aus der Sammellieferung ausschließen (``ORDER_EXCLUDE_FROM_COMBINED_SHIPPING``)
* Reservierungen in der Bestellung korrigieren (``ORDER_REPAIR_ORDER_RESERVATIONS``)
* Zum Report hinzufügen (``ORDER_ADD_TO_REPORT``)
* Bestellung sofort exportieren (``ORDER_REPORT_ORDER``)
* Bestellungen sofort exportieren (in einer CSV-Datei) (``ORDER_REPORT_ORDERS``)
* SEPA-Datei erstellen (Lastschrift) und herunterladen (``ORDER_CREATE_SEPA_DEBITNOTE_FILE``)
* SEPA-Datei erstellen (Sammellastschrift) und herunterladen (``ORDER_CREATE_COMBINED_SEPA_DEBITNOTE_FILE``)
* Kaufgutscheine drucken (``ORDER_PRINT_SALE_VOUCHERS``)
* Manifestierung löschen (Tagesabshluss) (``ORDER_REMOVE_DAILY_CLOSING_DATE``)
* Vertriebskanal setzen (``ORDER_SET_SALES_CHANNEL``)
* Bestellbestätigung senden (``ORDER_SEND_CONFIRMATION``)
* Bestellpositionen nach dem Artikelfeld sortieren (``ORDER_SORT_ITEMS``)
* Bestellpositionen nach dem Artikel-Extrafeld sortieren (``ORDER_SORT_ITEMS_BY_METAFIELD``)
* Bestellung im Format EDIFACT DESADV exportieren (``ORDER_EDIFACT_DESADV_EXPORT``)
* Benutzerdef. Workflowaktion (Event) für die Bestellungen ausführen (``ORDER_MASS_ACTION_WITH_LIMIT``)
* Benutzerdef. Workflowaktion (Event) für Hauptbestellung ausführen (``ORDER_EXECUTE_WORKFLOW_ACTION_FOR_PARENT``)
* Benutzerdef. Workflowaktion (Event) für andere Bestellungen in Sammellieferungen ausführen (``ORDER_EXECUTE_WORKFLOW_ACTION_FOR_COMBINED_SHIPPINGS``)
* Benutzerdef. Workflowaktion (Event) für Bestellung und alle Teillieferungen ausführen (``ORDER_EXECUTE_WORKFLOW_ACTION_FOR_ORDER_AND_PARTIAL_ORDERS``)
* Benutzerdef. Workflowaktion (Event) für den Kunden ausführen (``ORDER_EXECUTE_WORKFLOW_ACTION_FOR_CUSTOMER``)
* Abonnementvertrag anlegen (``ORDER_CREATE_SUBSCRIPTION_CONTRACT``)
* Kundenguthaben verrechnen (Teilzahlung anlegen) (``ORDER_ADD_PAYMENT_FROM_BALANCE``)
* Rechnungsempfänger aktualisieren (``ORDER_UPDATE_INVOICE_CUSTOMER``)
* Skonto berechnen (``ORDER_UPDATE_CASH_DISCOUNT``)
* Abw. Lieferadresse löschen (``ORDER_REMOVE_SHIPPING_ADDRESS``)
* Bestand auf Lager temporär nach twig-Formel reservieren (``ORDER_TEMP_RESERVE_STOCK_FOR_PICKING``)
* Temporär auf Lager reservierten Bestand löschen (``ORDER_REMOVE_RESERVED_STOCK_FOR_PICKING``)
* Fehlermeldung anzeigen (``RAISE_ORDER_ERROR``)

Angebote
~~~~~~~~

Ereignisse
^^^^^^^^^^

* Angebot aktualisiert (``OFFER_UPDATED``)
* Angebot erstellt (``OFFER_CREATED``)
* Angebot importiert (``OFFER_IMPORTED``)
* Angebot erstellt/aktualisiert (``OFFER_CREATED_UPDATED``)
* Neues Angebot (``OFFER_NEW``)
* Angebotsbindefrist abgelaufen (``OFFER_VALID_TIL_DATE_REACHED``)
* Angebot dupliziert (``OFFER_CLONE``)
* Angebot für Zeitabrechnung angelegt (``TIME_TRACKING_OFFER_CREATED``)
* Angebot geöffnet (``OFFER_PREVIEW``)

Aktionen
^^^^^^^^

* Versandart zuweisen (``OFFER_ASSIGN_SHIPPING``)
* Versandart automatisch auswählen (``OFFER_ASSIGN_GOOD_SHIPPING``)
* Versandkosten setzen (``OFFER_SET_SHIPPING_COSTS``)
* Versandkosten berechnen (``OFFER_CALCULATE_SHIPPING_COSTS``)
* Zahlungsart zuweisen (``OFFER_ASSIGN_PAYMENT``)
* Zahlungsart-Aufschlag setzen (``OFFER_SET_PAYMENT_COSTS``)
* Bestell/Angebotstatus setzen (``OFFER_SET_STATUS``)
* Zubehör hinzufügen (``OFFER_ADD_ACCESSORIES``)
* Extrafeld setzen (``OFFER_SET_METAFIELD``)
* Feldwert setzen (``OFFER_SET_FIELD_VALUE``)
* Artikel zum Angebot hinzufügen (``OFFER_ADD_PRODUCT``)
* Brutto/Netto-Modus setzen (``SET_OFFER_MODE``)
* Rabatte anwenden (``OFFER_CALC_DISCOUNT``)
* Fehlermeldung anzeigen (``RAISE_OFFER_ERROR``)
* Angebotstatus setzen (``OFFER_SET_OFFER_STATUS``)
* Angebot löschen (``OFFER_DELETE``)
* Angebotsbearbeiter zuweisen (``OFFER_ASSIGN_CLERK``)
* Reservierungen im Angebot korrigieren (``OFFER_REPAIR_OFFER_RESERVATIONS``)

Artikel und Bestände
~~~~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Produkt importiert (``PRODUCT_IMPORTED``)
* Lagerbestand importiert (``PRODUCT_STOCK_IMPORTED``)
* Artikeldaten prüfen (``PRODUCT_CHECK``)
* Artikel aktualisiert (``PRODUCT_UPDATED``)
* Artikel angelegt (``PRODUCT_CREATED``)
* Artikel angelegt/aktualisiert (``PRODUCT_CREATED_UPDATED``)
* Artikel ins Lager gebucht (``PRODUCT_DELIVERED``)
* Artikel: Wareneingang prüfen (``PRODUCT_CHECK_DELIVERY``)
* Externe Aktion für den Artikel (anonymousgateway) (``PRODUCT_ANONYMOUS_GATEWAY_ACTION``)
* Lagerbestand aktualisiert (``PRODUCT_STOCK_UPDATED``)
* Nach Materialien berechneter Lagerbestand aktualisiert (``PRODUCT_CALCULATED_STOCK_UPDATED``)
* Artikel/Material versendet (``PRODUCT_SHIPPED``)
* Neuer Artikel (``PRODUCT_NEW``)
* Artikel kopiert (``PRODUCT_CLONE``)
* Inventur gebucht (Artikel auf Lager) (``PRODUCT_INVENTORY_BOOKED``)
* Artikel in Shop exportiert (``PRODUCT_EXPORTED``)

Aktionen
^^^^^^^^

* Ins Lager buchen (``PLACE_PRODUCT_ON_WAREHOUSE``)
* Lagerbestand ausbuchen (``OUTBOX_PRODUCT_FROM_WAREHOUSE``)
* Ins Lager buchen (Lagerbestand aktualisieren) (``UPDATE_PRODUCT_STOCK_ON_WAREHOUSE``)
* Fehlermeldung anzeigen (``RAISE_ERROR``)
* Artikeldaten prüfen (``CHECK_PRODUCT``)
* Lieferantenpreise anlegen (``PRODUCT_SET_VENDOR_PRODUCT``)
* Verkaufskondition anlegen (``PRODUCT_ADD_SALE_CONDITION``)
* EKP in Lieferantenpreise übernehmen (``PRODUCT_TRANSFER_VENDOR_PRODUCT_FROM_BASE``)
* Preise anlegen (``PRODUCT_SET_CUSTOMER_PRICE``)
* Staffelpreise löschen (``PRODUCT_REMOVE_SCALE_PRICES``)
* Artikel klonen (``PRODUCT_CLONE``)
* Artikelnummer vergeben (``PRODUCT_ASSIGN_SKU``)
* Staffelpreise anlegen (``PRODUCT_ADD_SCALE_PRICE``)
* In Shop exportieren (``EXPORT_PRODUCT_IN_SHOP``)
* In Shop im Hintergrund exportieren (``BACKGROUND_EXPORT_PRODUCT_IN_SHOP``)
* Lagerbestand in Shop exportieren (``EXPORT_PRODUCT_STOCK_IN_SHOP``)
* Lagerbestand in Vertriebskanäle exportieren (``EXPORT_PRODUCT_STOCK_IN_SALES_CHANNELS``)
* Artikelpreise in Shop exportieren (``EXPORT_PRODUCT_PRICES``)
* In Vertriebskanal exportieren (``EXPORT_PRODUCT_IN_SALES_CHANNEL``)
* In Vertriebskanal im Hintergrund exportieren (``BACKGROUND_EXPORT_PRODUCT_IN_SALES_CHANNEL``)
* Feldwert setzen (``SET_FIELD_VALUE``)
* Feldwert bei allen Varianten setzen (``SET_VARIANTS_FIELD_VALUE``)
* Feldwert beim Vaterartikel setzen (``PRODUCT_PARENT_SET_FIELD``)
* Feldwert vom Stammartikel vererben (``INHERIT_PRODUCT_FIELD``)
* Extrafeld vom Stammartikel vererben (``INHERIT_PRODUCT_METAFIELD``)
* Feldwert in den Stammartikel übernehmen (``INHERIT_PRODUCT_FIELD_TO_PARENT``)
* Extrafeld setzen (``PRODUCT_SET_METAFIELD``)
* Wert zum Extrafeld hinzufügen (JSON-Array) (``PRODUCT_ADD_VALUE_TO_METAFIELD``)
* Extrafeld beim Vaterartikel setzen (``PRODUCT_PARENT_SET_METAFIELD``)
* Extrafeld bei allen Varianten setzen (``PRODUCT_VARIANTS_SET_METAFIELD``)
* Kategorie zuordnen (``ASSIGN_CATEGORY``)
* Elternkategorien zuordnen (``ASSIGN_PARENT_CATEGORIES``)
* Hauptkategorie setzen (``SET_MAIN_CATEGORY``)
* Status setzen (``PRODUCT_SET_STATUS``)
* Option zuordnen (``ASSIGN_OPTION``)
* Kategorie entfernen (``REMOVE_CATEGORY``)
* Option entfernen (``REMOVE_OPTION``)
* Attribut zuordnen (``ASSIGN_ATTRIBUTE``)
* Mandanten zuweisen (``ASSIGN_CLIENT``)
* Mandanten entfernen (``REMOVE_CLIENT``)
* Vertriebskanal zuordnen (``ASSIGN_SALES_CHANNEL``)
* Vertriebskanal entfernen (``REMOVE_SALES_CHANNEL``)
* Vaterartikel setzen (``PRODUCT_ASSIGN_PARENT``)
* Hersteller an die Varianten vererben (``PRODUCT_INHERIT_MANUFACTURER``)
* Kategorien an die Varianten vererben (``PRODUCT_INHERIT_CATEGORIES``)
* Attribut an die Varianten vererben (``PRODUCT_INHERIT_ATTRIBUTE``)
* Attribute an die Varianten vererben (``PRODUCT_INHERIT_ATTRIBUTES``)
* Variantenbilder löschen (``PRODUCT_DELETE_VARIANT_PICTURES``)
* Produktbilder aus der ersten Variante in den Stammartikel übernehmen (``PRODUCT_TRANSFER_PICTURES_IN_PARENT``)
* EAN zuweisen (``PRODUCT_ASSIGN_EAN``)
* EAN den Endvarianten zuweisen (``PRODUCT_ASSIGN_EAN_FOR_VARIANTS``)
* Artikelpreise bei dazugehörigen Set-Artikeln nach Preisformel aktualisieren (``PRODUCT_UPDATE_PRICES_WITH_THIS_MATERIAL``)
* Lagerplatz zuweisen (Festplatzsystem) (``PRODUCT_ASSIGN_STORAGE_LOCATION``)
* Lagerplatz entfernen (Festplatzsystem) (``PRODUCT_REMOVE_STORAGE_LOCATION``)
* Lieferstatus setzen (``PRODUCT_ASSIGN_DELIVERYSTATUS``)
* Steuersatz setzen (``PRODUCT_SET_TAX``)
* Etikette herunterladen (``DOWNLOAD_LABELS``)

Lieferantenbestellungen
~~~~~~~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Wareneingang (Lieferantenbestellung, Lagerbuchung) (``VENDORORDER_DELIVERED``)
* Lieferantenbestellung erstellt (``VENDORORDER_CREATED``)
* Lieferantenbestellung an den Lieferanten per E-Mail gesendet (``VENDORORDER_EMAIL_SENT``)
* Lieferantenbestellung aktualisiert (``VENDORORDER_UPDATED``)
* Wareneingang prüfen (Lieferantenbestellung, Lagerbuchung) (``VENDORORDER_CHECK_DELIVERY``)
* Lieferantenbestellung: Interne Kommentar hinterlegt (``VENDORORDER_INTERNAL_COMMENT_PLACED``)

Aktionen
^^^^^^^^

* Nicht versendete Bestellungen als versandbereit markieren (``SET_ORDERS_AS_READY_TO_SHIPPING``)
* Interne Bestellung anlegen (``VENDORORDER_CREATE_INTERNAL_ORDER``)
* EK-Preise in die Lieferantenkonditionen übernehmen (``VENDORORDER_TRANSFER_PRICES_TO_CONDITIONS``)
* Für jede Bestellposition die Seriennummer-MHD Labels drucken (``VENDORORDER_PRINT_PRODUCT_SERIALNUMBER_LABELS``)
* EDI-Exportdatum setzen (``VENDORORDER_SET_EXPORT_DATE``)
* Versandkosten berechnen (``VENDORORDER_CALCULATE_SHIPPING_COSTS``)
* Bestellpositionen in Lieferantenbestellung aktualisieren (EAN, Lief. Titel, Lief. ArtNr.) (``VENDORORDER_UPDATE_PRODUCT_DATA``)
* Bestellstatus setzen (``VENDORORDER_SET_STATUS``)
* Benutzerdef. Workflowaktion (Event) für OnDemand/Dropshipping-Aufträge ausführen (``VENDORORDER_EXECUTE_ACTION_FOR_ONDEMAND_ORDERS``)
* Lieferantenbestellungen sofort exportieren (in einer CSV-Datei) (``VENDORORDER_REPORT_ORDERS``)
* Lieferantenbestellungen sofort exportieren und herunterladen (in einer CSV-Datei) (``VENDORORDER_RUN_AND_DOWNLOAD_REPORT``)
* 'Ware bestellt'-Aktion für Bestellungen ausführen (``VENDORORDER_SET_ORDER_STATUS_ORDERED``)
* Alle Artikel in den Vertriebskanal im Hintergrund exportieren (``VENDORORDER_BACKGROUND_EXPORT_PRODUCT_IN_SALES_CHANNEL``)
* Fehlermeldung anzeigen (``RAISE_VENDORORDER_ERROR``)

Lagerbuchungen
~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Lagerbuchungsentwurf erstellt (``VENDORORDER_DELIVERY_SUBMISSION_CREATED``)

Aktionen
^^^^^^^^

* Für jede Position ein Dokument ausdrucken (``VENDORORDERDELIVERY_PRINT_PRODUCT_DOCUMENT``)
* Seriennummern für Positionen generieren (``VENDORORDERDELIVERY_GENERATE_SERIALNUMBER``)
* Seriennummern für Positionen aktualisieren (``VENDORORDERDELIVERY_UPDATE_SERIALNUMBER``)
* Lagerbuchung sofort exportieren (in einer CSV-Datei) (``VENDORORDERDELIVERY_REPORT_DELIVERIES``)

Lieferanten
~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Lieferanten aktualisiert (``VENDOR_UPDATED``)
* Lieferanten angeleget (``VENDOR_CREATED``)

Aktionen
^^^^^^^^

* Feldwert setzen (``VENDOR_SET_FIELD_VALUE``)
* Extrafeld setzen (``VENDOR_SET_METAFIELD``)
* Fortlaufende Lieferantennummer vergeben (``VENDOR_ASSIGN_VENDOR_NUMBER``)

Kunden
~~~~~~

Ereignisse
^^^^^^^^^^

* Kundendaten importiert (``CUSTOMER_IMPORTED``)
* Neuer Kunde importiert (``NEW_CUSTOMER_IMPORTED``)
* Kundendaten aktualisiert (``CUSTOMER_UPDATED``)
* Kunden angelegt (``CUSTOMER_CREATED``)
* Neuer Kunde (``CUSTOMER_NEW``)
* Kundendaten gelöscht (``CUSTOMER_ANONYMIZED``)
* Neuer Kunde im Ticketsystem angelegt (``CONTACT_CUSTOMER_CREATED``)

Aktionen
^^^^^^^^

* In Shop exportieren (``EXPORT_IN_SHOP``)
* Feldwert setzen (``CUSTOMER_SET_FIELD_VALUE``)
* Extrafeld setzen (``CUSTOMER_SET_METAFIELD``)
* Kundengruppe zuordnen (``ASSIGN_GROUP``)
* Kundengruppe entfernen (``REMOVE_GROUP``)
* Kundensprache setzen (``CUSTOMER_SET_LANGUAGE``)
* Gutschein erstellen und per E-Mail versenden (``CUSTOMER_CREATE_VOUCHER``)

Kategorien
~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Kategorie aktualisiert (``CATEGORY_UPDATED``)
* Kategorie angelegt (``CATEGORY_CREATED``)
* Neue Kategorie (``CATEGORY_NEW``)
* Kategorie kopiert (``CATEGORY_CLONE``)

Aktionen
^^^^^^^^

* In Shop exportieren (``EXPORT_CATEGORY_IN_SHOP``)
* Feldwert setzen (``CATEGORY_SET_FIELD_VALUE``)
* Extrafeld setzen (``CATEGORY_SET_METAFIELD``)
* Mandanten zuweisen (``CATEGORY_ASSIGN_CLIENT``)
* Mandanten entfernen (``CATEGORY_REMOVE_CLIENT``)
* Elternkategorie zuweisen (``CATEGORY_ASSIGN_PARENT``)
* Report für alle Artikel erstellen und herunterladen (``CATEGORY_RUN_AND_DOWNLOAD_REPORT_FOR_PRODUCTS``)

Hersteller
~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Hersteller aktualisiert (``MANUFACTURER_UPDATED``)
* Hersteller angelegt (``MANUFACTURER_CREATED``)
* Neuer Hersteller (``MANUFACTURER_NEW``)
* Hersteller kopiert (``MANUFACTURER_CLONE``)

Aktionen
^^^^^^^^

* In Shop exportieren (``EXPORT_MANUFACTURER_IN_SHOP``)
* Feldwert setzen (``MANUFACTURER_SET_FIELD_VALUE``)
* Extrafeld setzen (``MANUFACTURER_SET_METAFIELD``)
* Mandanten zuweisen (``MANUFACTURER_ASSIGN_CLIENT``)
* Mandanten entfernen (``MANUFACTURER_REMOVE_CLIENT``)
* Report für alle Artikel erstellen und herunterladen (``MANUFACTURER_RUN_AND_DOWNLOAD_REPORT_FOR_PRODUCTS``)

Attribute
~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Attribut aktualisiert (``ATTRIBUTE_UPDATED``)
* Attribut angelegt (``ATTRIBUTE_CREATED``)
* Neues Attribut (``ATTRIBUTE_NEW``)
* Attribut kopiert (``ATTRIBUTE_CLONE``)

Aktionen
^^^^^^^^

* In Shop exportieren (``EXPORT_ATTRIBUTE_IN_SHOP``)
* Feldwert setzen (``ATTRIBUTE_SET_FIELD_VALUE``)
* Extrafeld setzen (``ATTRIBUTE_SET_METAFIELD``)
* Mandanten zuweisen (``ATTRIBUTE_ASSIGN_CLIENT``)
* Mandanten entfernen (``ATTRIBUTE_REMOVE_CLIENT``)

Kontakte und Tickets
~~~~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Ticket per E-Mail eröffnet (``CONTACT_IMPORTED``)
* Ticket im Kundenkonto eröffnet (``CONTACT_CREATED_IN_CUSTOMER_ACCOUNT``)
* Ticket aktualisiert (``CONTACT_UPDATED``)
* Ticket angelegt (``CONTACT_CREATED``)
* Ticket Kundenantwort (``CONTACT_REPLIED``)
* Ticket beantwortet (vom Ticketbearbeiter) (``CONTACT_USER_REPLIED``)
* Ticket Status geändert (``CONTACT_STATUS_CHANGED``)
* Ticketbearbeiter geändert (``CONTACT_CLERK_CHANGED``)
* Ticket angesehen (``CONTACT_PREVIEW``)

Aktionen
^^^^^^^^

* Benutzer hinzufügen (``ASSIGN_CONTACT_USER``)
* Ticketbearbeiter setzen (``ASSIGN_CONTACT_CLERK``)
* Status zuweisen (``ASSIGN_CONTACT_STATUS``)
* Ticket löschen und Kunden sperren (``DELETE_CONTACT_AND_BLOCK_CUSTOMER``)
* Antwort senden (``CONTACT_REPLY``)

CSV-Import
~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* CSV-Zeile importiert (``CSV_ROW_IMPORTED``)
* CSV-Zeilen in einem Aufruf importiert (``CSV_ROWS_IMPORTED``)
* CSV-Datei importiert (``CSV_IMPORTED``)
* CSV-Import aktualisiert (``CSVIMPORT_UPDATED``)

Aktionen
^^^^^^^^

* Ins Lager buchen (Bestandsabgleich) (``PLACE_ON_WAREHOUSE``)
* Bestand einbuchen/ausbuchen (``CSV_BOOK_STOCK``)
* Aus dem Lager ausbuchen (``REMOVE_FROM_WAREHOUSE``)
* Aus allen Lagerplätzen ausbuchen (``REMOVE_ALL_FROM_WAREHOUSE``)
* In Shop exportieren (``CSV_EXPORT_IN_SHOP``)
* Artikelpreise in Shop exportieren (``CSV_EXPORT_PRICES_IN_SHOP``)
* Artikelfeld in Shop exportieren (``CSV_EXPORT_PRODUCT_FIELD_IN_SHOP``)
* Artikel in Vertriebskanal im Hintergrund exportieren (``CSV_BACKGROUND_EXPORT_PRODUCT_IN_SALES_CHANNEL``)
* Lagerbestand in Shop exportieren (``CSV_STOCK_EXPORT_IN_SHOP``)
* Event 'Daten aktualisiert' auslösen (``CSV_RAISE_UPDATE_EVENT``)
* Aktualisierungsdatum setzen (``CSV_SET_UPDATE_DATE``)
* Bestand ohne MHD in Bestand mit MHD umbuchen (``CONVERT_BEST_BEFORE_BOOKINGS``)
* Bilder im Hintergrund herunterladen (``CSV_DOWNLOAD_PICTURES``)
* Bilder synchron herunterladen (``CSV_DOWNLOAD_SYNCHRONOUS_PICTURES``)

Reporting
~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Reporting: CSV-Zeile exportieren (``REPORTROW_EXPORT_CONDITION``)
* Reporting: Reportgenerierung abgeschlossen (``REPORT_FINISHED``)

Aktionen
^^^^^^^^

* CSV-Zeile (``REPORTROW_CANEXPORT``)
* Report per FTP hochladen (``REPORT_COPY_TO_FTP``)

Zeitgesteuerte Aufgaben
~~~~~~~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Minütlicher Cronjob (``MINUTELY_CRON``)
* Stündlicher Cronjob (``HOURLY_CRON``)
* Täglicher Cronjob (``DAILY_CRON``)
* Wöchentlicher Cronjob (``WEEKLY_CRON``)
* Monatlicher Cron (``MONTHLY_CRON``)
* Jährlicher Cron (``YEARLY_CRON``)
* Externe Aktion (anonymousgateway) (``COMMON_ANONYMOUS_GATEWAY_ACTION``)

Aktionen
^^^^^^^^

* Produkte in Shop exportieren (``EXPORT_PRODUCTS_IN_SHOP``)
* Zuweisung Kategorie-Produkte in Shop exportieren (``EXPORT_CATEGORY2PRODUCTS_IN_SHOP``)
* Lagerbestand in Shop exportieren (``CRON_EXPORT_PRODUCT_STOCK_IN_SHOP``)
* Lagerbestand aus dem Shop importieren (``CRON_IMPORT_PRODUCT_STOCK_FROM_SHOP``)
* Kategorien in Shop exportieren (``EXPORT_CATEGORIES_IN_SHOP``)
* Bestell. Reservierungen korrigieren (``REPAIR_ORDER_RESERVATIONS``)
* Bestell. Reservierungen älter als X Tage aufheben (``RESET_ORDER_RESERVATIONS``)
* Lagerplätze sortieren (``SORT_WAREHOUSE_LOCATIONS``)
* Verkäufe letzter 30 Tage auswerten (``UPDATE_SALE_MONTH_STATISTICS``)
* Verkäufe letzter 90 Tage auswerten (``UPDATE_SALE_3MONTH_STATISTICS``)
* Verkäufe letzter 365 Tage auswerten (``UPDATE_SALE_YEAR_STATISTICS``)
* Ausbuchungen letzter 365 Tage auswerten (``UPDATE_PRODUCT_YEAR_OUTBOXES``)
* Ausbuchungen letzter 30 Tage auswerten (``UPDATE_PRODUCT_MONTH_OUTBOXES``)
* Ausbuchungen letzter 90 Tage auswerten (``UPDATE_PRODUCT_3MONTH_OUTBOXES``)
* Ausbuchungen letzter 180 Tage auswerten (``UPDATE_PRODUCT_6MONTH_OUTBOXES``)
* Einbuchungen letzter 365 Tage auswerten (``UPDATE_PRODUCT_YEAR_RECEIPTS``)
* Min/Max. Lagerbestand nach Verkäufen auswerten (``UPDATE_MIN_MAX_STOCKS``)
* Anzahl der aktiven Artikel pro Kategorie berechnen (``UPDATE_CATEGORY_PRODUCT_AMOUNTS``)
* Verkäufe letzter x Tage auswerten (``UPDATE_SALE_CUSTOM_PERIOD_STATISTICS``)
* Verkäufe für benutzerdefinierten Zeitraum auswerten (``UPDATE_SALE_CUSTOM_FREE_PERIOD_STATISTICS``)
* Warenausgänge für benutzerdefinierten Zeitraum auswerten (``UPDATE_OUTBOX_CUSTOM_FREE_PERIOD_STATISTICS``)
* Wareneingänge für benutzerdefinierten Zeitraum auswerten (``UPDATE_RECEIPT_CUSTOM_FREE_PERIOD_STATISTICS``)
* Artikelpreise nach Preisformel aktualisieren (``UPDATE_PRODUCT_PRICES``)
* Geänderte Lieferzeiten der Set-Artikel in Vertriebskanäle exportieren (``EXPORT_MATERIAL_DELIVERY_TIMES``)
* Lieferzeiten der Set-Artikel aktualisieren (``UPDATE_MATERIAL_DELIVERY_TIMES``)
* Währungskurse aktualisieren (``FETCH_CURRENCY_RATES``)
* Ausgebuchte Seriennummern/Chargennummern löschen (``REMOVE_SOLD_SERIAL_NUMBERS``)
* Aktion für die Bestellungen ausführen (``EXECUTE_ORDER_ACTION``)
* Aktion für die Angebote ausführen (``EXECUTE_OFFER_ACTION``)
* Aktion für die Auftragsaufgaben ausführen (``EXECUTE_ORDER_TASK_ACTION``)
* Aktion für die Lieferantenbestellungen ausführen (``EXECUTE_VENDORORDER_ACTION``)
* Aktion für die Kunden ausführen (``EXECUTE_CUSTOMER_ACTION``)
* Aktion für die Verbindlichkeiten ausführen (``EXECUTE_LIABILITY_ACTION``)
* Aktion für die Kommissionsverträge ausführen (``EXECUTE_COMMISSIONCONTRACT_ACTION``)
* Aktion für die Tickets (CRM) ausführen (``EXECUTE_CONTACT_ACTION``)
* Aktion für die Artikel ausführen (``EXECUTE_PRODUCT_ACTION``)
* Dashboard-Statistik auswerten (``CALC_DASHBOARD_STATISTIC``)

Dokumente
~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Dokument drucken (manueller Druck) (``DOCUMENT_PRINT``)
* Dokument heruntergeladen (``DOCUMENT_DOWNLOAD``)
* Druckjob abgeschlossen (``PRINT_JOB_COMPLETED``)

Aktionen
^^^^^^^^

* Drucken (``DOCUMENT_PRINT_SETTINGS``)

Banktransaktionen
~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* HBCI: Zahlungseingang zuweisen (``HBCI_ASSIGN_PAYMENT``)
* HBCI: Zahlungsausgang zuweisen (``HBCI_ASSIGN_OUTPAYMENT``)

Aktionen
^^^^^^^^

* Im DATEV verbuchen (``HBCI_ASSIGN_PAYMENT_DATEV``)
* Verbindlichkeit erstellen/zuweisen (``HBCI_ASSIGN_OR_CREATE_LIABILITY``)
* Ignorieren (``HBCI_IGNORE_PAYMENT``)

Kontobuchungen
~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* DATEV-Buchung erstellt (``ACCOUNT_BOOKING_PLACED``)

Aktionen
^^^^^^^^

* DATEV-Buchung erstellen (Soll) (``ACCOUNT_BOOKING_CREATE_BOOKING``)

Verbindlichkeiten
~~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Umsatzsteuerliche Gutschrift erstellt (``LIABILITY_GUTSCHRIFT_CREATED``)
* Verbindlichkeit für Vermittlerprovisionen erstellt (``AGENT_LIABILITY_CREATED``)
* Eingangsrechnung gebucht (Lieferantenbestellungen) (``VENDORORDER_LIABILITY_CREATED``)
* Retoure für Verbindlichkeit gebucht (``LIABILITY_RETURNED``)

Aktionen
^^^^^^^^

* Auftragsbearbeiter zuweisen (``LIABILITY_ASSIGN_CLERK``)
* Status setzen (``LIABILITY_SET_STATUS``)
* Gutschrift erstellen (``LIABILITY_CREATE_CREDITNOTE``)
* Auszahlung anlegen (``LIABILITY_ADD_PAYMENT``)

Kreditorenbelege
~~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Verbindlichkeit eingegangen (``LIABILITY_CREATED``)
* Verbindlichkeit abgeschlossen (``LIABILITY_COMPLETED``)
* Verbindlichkeit aktualisiert (``LIABILITY_UPDATED``)

Aktionen
^^^^^^^^

* Gutschrift erstellen (``CREATE_GUTSCHRIFT``)

Kommissionsverträge
~~~~~~~~~~~~~~~~~~~

Aktionen
^^^^^^^^

* Fehlermeldung anzeigen (``RAISE_COMMISSION_CONTRACT_ERROR``)

Kassenberichte
~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Kassenbericht erstellt (``CASH_REPORT_COMPLETED``)

Abonnements
~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Abonnementvertrag gekündigt (``SUBSCRIPTION_CONTRACT_TERMINATED``)
* Kündigungsprozess des Abonnementvertrags (``SUBSCRIPTION_CONTRACT_TERMINATING``)
* Zahlungsverzug des Abonnementvertrags (Erinnerung) (``SUBSCRIPTION_CONTRACT_REMIND``)
* Abonnementvertrag gesperrt (``SUBSCRIPTION_CONTRACT_BLOCKED``)
* Abonnementvertragssperre aufgehoben (``SUBSCRIPTION_CONTRACT_DEBLOCKED``)
* Abonnementvertrag: Benachrichtigung über die bevorstehende Lieferung (``SUBSCRIPTION_CONTRACT_COMING_ORDER``)

Aktionen
^^^^^^^^

* Abonnementvertrag kündigen (``SUBSCRIPTION_CONTRACT_TERMINATE``)
* Abonnementvertrag sperren (``SUBSCRIPTION_CONTRACT_BLOCK``)
* Artikelpreise in Abonnementvertrag übernehmen (``SUBSCRIPTION_CONTRACT_TRANSFER_PRODUCT_PRICE``)

Gutscheinserien
~~~~~~~~~~~~~~~

Ereignisse
^^^^^^^^^^

* Gutscheinserie aktualisiert (``VOUCHERSERIE_UPDATED``)
* Gutscheinserie angeleget (``VOUCHERSERIE_CREATED``)

Aktionen
^^^^^^^^

* Feldwert setzen (``VOUCHERSERIE_SET_FIELD_VALUE``)
* Gutscheine als eingelöst markieren (``VOUCHERSERIE_SET_VOUCHERS_AS_USED``)
* Gutscheine in Shop exportieren (``VOUCHERSERIE_EXPORT_VOUCHERS``)

Amazon
~~~~~~

Ereignisse
^^^^^^^^^^

* Amazon-Bestellung: Adresse importiert (``AMAZON_ORDER_ADDRESS_IMPORTED``)

Aktionen
^^^^^^^^

* Amazon Prime Label erstellen (``CREATE_PRIME_LABEL``)

DHL
~~~

Ereignisse
^^^^^^^^^^

* DHL-Retourenlabel manuell erstellt (``DHLRETURN_LABEL_CREATED``)
* DHL-Label manuell erstellt (``DHL_LABEL_CREATED``)
* DHL-Label in Workflows erstellt (``DHL_LABEL_CREATED_WORKFLOW``)
* DHL-Label konnte nicht erstellt werden (``DHL_LABEL_FAILED``)

Aktionen
^^^^^^^^

* DHL-Label erstellen (``CREATE_DHL_LABEL``)
* Adresse prüfen (DHL) (``DHL_VALIDATE_ADDRESS``)
* DHL-Labels erstellen (``CREATE_DHL_LABELS``)
* DHL-Label neu erstellen (``CREATE_NEW_DHL_LABEL``)
* DHL-Retoure erstellen (``CREATE_DHL_RETURN_LABEL``)
* DHL-Retouren erstellen (``CREATE_DHL_RETURN_LABELS``)

DHL Express
~~~~~~~~~~~

Aktionen
^^^^^^^^

* DHL-Express Label erstellen (``CREATE_DHLEXPRESS_LABEL``)
* DHL-Express Label neu erstellen (``CREATE_NEW_DHLEXPRESS_LABEL``)
* DHL-Express Abholung beauftragen (``DHLEXPRESS_PICKUP``)
* DHL-Express Labels erstellen (``CREATE_DHLEXPRESS_LABELS``)

DPD
~~~

Ereignisse
^^^^^^^^^^

* DPD-Label konnte nicht erstellt werden (``DPD_LABEL_FAILED``)

Aktionen
^^^^^^^^

* DPD-Label erstellen (``CREATE_DPD_LABEL``)
* DPD-Label neu erstellen (``CREATE_NEW_DPD_LABEL``)
* DPD-Retoure erstellen (``CREATE_DPD_RETURN_LABEL``)

GLS
~~~

Ereignisse
^^^^^^^^^^

* GLS-Label erstellt (``GLS_LABEL_CREATED``)
* GLS-Label konnte nicht erstellt werden (``GLS_LABEL_FAILED``)

Aktionen
^^^^^^^^

* GLS-Label erstellen (``CREATE_GLS_LABEL``)
* GLS-Label neu erstellen (``CREATE_NEW_GLS_LABEL``)

Hermes
~~~~~~

Aktionen
^^^^^^^^

* Hermes-Label erstellen (``CREATE_HERMES_LABEL``)
* Hermes-Label neu erstellen (``CREATE_NEW_HERMES_LABEL``)

UPS
~~~

Ereignisse
^^^^^^^^^^

* UPS-Label konnte nicht erstellt werden (``UPS_LABEL_FAILED``)

Aktionen
^^^^^^^^

* UPS-Label erstellen (``CREATE_UPS_LABEL``)
* UPS-Label neu erstellen (``CREATE_NEW_UPS_LABEL``)

FedEx
~~~~~

Aktionen
^^^^^^^^

* Fedex-Label erstellen (``CREATE_FEDEX_LABEL``)
* Fedex-Label neu erstellen (``CREATE_NEW_FEDEX_LABEL``)

Internetmarke
~~~~~~~~~~~~~

Aktionen
^^^^^^^^

* Internetmarke-Label erstellen (``CREATE_INTERNETMARKE_LABEL``)
* Internetmarke-Label neu erstellen (``CREATE_NEW_INTERNETMARKE_LABEL``)

Arriva
~~~~~~

Aktionen
^^^^^^^^

* Arriva-Label erstellen (``CREATE_ARRIVA_LABEL``)
* Arriva-Label neu erstellen (``CREATE_NEW_ARRIVA_LABEL``)

GO! Express
~~~~~~~~~~~

Aktionen
^^^^^^^^

* GoExpress-Label erstellen (``CREATE_GOEXPRESS_LABEL``)
* GoExpress-Label erstellen und freigeben (``CREATE_GOEXPRESS_LABEL_AND_ENABLE``)
* GoExpress-Lieferung freigeben (``GOEXPRESS_ENABLE``)
* GoExpress-Label neu erstellen (``CREATE_NEW_GOEXPRESS_LABEL``)
