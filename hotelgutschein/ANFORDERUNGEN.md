# Anforderungskatalog – MeinHotel Gutschein (Österreich & Deutschland)

> Stand: 3. Dezember 2026 · Version 0.4 (Plattform als Ausstellerin, begrenztes Netz mit Kontingent, Provision 11 % / ÖHV 9 %, Einlösung vor Ort oder bei Buchung)
> Priorität: **M** = Muss (MVP), **S** = Soll (Phase 2), **K** = Kann (Phase 3)
> Bezug: [KONZEPT.md](./KONZEPT.md)

## 1. Funktionale Anforderungen

### 1.1 Shop und Kauf (Endkunde)

| ID | Anforderung | Prio |
|---|---|---|
| F-SHOP-01 | Startseite mit Wertgutschein, Themengutscheinen und Hotelsuche („Wo einlösbar?" mit Karte und Filtern: Land AT/DE, Bundesland, Sterne, Tags) | M |
| F-SHOP-02 | Betragswahl: vordefinierte Beträge (Presets) **und** freier Betrag, Min/Max/Schrittweite im Admin konfigurierbar | M |
| F-SHOP-03 | Personalisierung: Motiv/Design, Widmungstext (max. 300 Zeichen), Name Schenkende:r und Beschenkte:r | M |
| F-SHOP-04 | Versand sofort oder zeitgesteuert (Datum/Uhrzeit) an Käufer oder direkt an Beschenkte:n | S |
| F-SHOP-05 | Warenkorb mit mehreren Gutscheinen | M |
| F-SHOP-06 | Gast-Checkout ohne Konto; Konto optional nach Kauf anlegen | M |
| F-SHOP-07 | Zahlarten: Kreditkarte (3-D Secure), Apple Pay, Google Pay, PayPal; Phase 2: Klarna, SEPA-Lastschrift, österreichische Online-Überweisung | M/S |
| F-SHOP-08 | Rechnung bzw. Kaufbeleg als PDF per E-Mail | M |
| F-SHOP-09 | Sprachen de-AT, de-DE (MVP), en (Phase 2); Währung ausschließlich EUR; Käuferland AT/DE wird im Checkout erfasst | M |
| F-SHOP-10 | Firmenkunden: Sammelbestellung (CSV-Upload von Empfängern), Rechnung auf Firma | K |
| F-SHOP-11 | Rabattcode-Feld im Checkout und Rabatt-Links (`/r/<slug>`), die den Code automatisch setzen (Persistenz bis Kaufabschluss, max. 30 Tage) | M |
| F-SHOP-12 | Checkout zeigt Gutscheinwert, Rabatt (inkl. erreichter Staffelstufe und Hinweis „ab X € weitere Y %") und Zahlbetrag; Beleg weist alle drei aus | M |
| F-SHOP-13 | Co-Branding-Landingpage je Rabattkampagne (Partnerlogo, Text, voreingestellter Code) | S |
| F-SHOP-14 | Zugangsprüfung je Kampagne: offen, E-Mail-Domain (mit Bestätigungsmail an diese Adresse), importierte E-Mail-Liste oder Einzelcode | M |

### 1.2 Gutschein-Ausgabe

| ID | Anforderung | Prio |
|---|---|---|
| F-VOU-01 | Ausstellung **erst nach bestätigter Zahlung** (PSP-Webhook, idempotent) | M |
| F-VOU-02 | Eindeutiger, nicht erratbarer Code (≥ 60 Bit Entropie, Alphabet ohne 0/O/1/I) + 4-stellige PIN; in der DB nur Hash + letzte 4 Zeichen | M |
| F-VOU-03 | Print-at-Home-PDF (A4 und A5) mit Design, Betrag, Code, QR, Gültigkeit, Widmung, Einlösehinweisen, Link zur Hotelsuche | M |
| F-VOU-04 | Online-Ansicht des Gutscheins über einen sicheren Link (signiertes Token) und im Kundenkonto | M |
| F-VOU-05 | Apple-Wallet-Pass (.pkpass) und Google-Wallet-Pass | M |
| F-VOU-06 | Wallet-Pass wird nach Einlösung/Restwertänderung aktualisiert (Push) | S |
| F-VOU-07 | Gültigkeit je **Käuferland** (AT/DE) konfigurierbar; Erinnerungs-Mail vor Ablauf (z. B. 90/30 Tage) | M |
| F-VOU-08 | Neuer Gutschein ist **offen**: einlösbar bei allen aktiven Hotels in AT und DE | M |
| F-VOU-09 | **Hotelbindung:** Mit der ersten erfolgreichen Einlösung wird der Gutschein an dieses Hotel gebunden; Restwert nur dort einlösbar. Hinweis im Checkout, im PDF, im Wallet-Pass und in der Einlöse-Mail | M |
| F-VOU-10 | **Bindung lösen:** automatisch bei Storno der einzigen Einlösung, bei Kündigung des Hotels und bei Pause > konfigurierbarer Frist (Standard 6 Monate); manuell durch Admin. Jede Bindungsänderung als `VoucherBindingEvent` protokolliert, Inhaber:in per E-Mail informiert | M |
| F-VOU-11 | Hotelbindung global per Einstellung abschaltbar (dann Restwert bei allen Hotels einlösbar) | S |

### 1.3 Kundenkonto

| ID | Anforderung | Prio |
|---|---|---|
| F-ACC-01 | Registrierung/Login per E-Mail + Passwort und Magic Link; optional „Mit Apple/Google anmelden" | M |
| F-ACC-02 | Übersicht „Meine Gutscheine": Restwert, Status (offen / gebunden an Hotel X mit Link zum Hotel), Gültigkeit, Einlösehistorie | M |
| F-ACC-03 | Gutschein per Code + PIN zum Konto hinzufügen | M |
| F-ACC-04 | PDF erneut laden, Wallet-Pass erneut hinzufügen | M |
| F-ACC-05 | Bestellhistorie, Belege | M |
| F-ACC-06 | Gutschein übertragen/verschenken an E-Mail oder Konto; alter Code wird ungültig, neuer Code wird ausgestellt; Hotelbindung bleibt bestehen | S |
| F-ACC-07 | Gutschein aufteilen (Split, z. B. 200 → 2 × 100), sofern Restwert ≥ 2 × Mindestbetrag | K |
| F-ACC-08 | Tauschbörse: Angebot einstellen (biete Gutschein X, z. B. gebundener Restwert Hotel A, suche Hotel/Region/Thema/Stückelung Y), Gegenangebote, beidseitige Bestätigung, atomarer Tausch, **nur wertgleich, kein Verkauf gegen Geld**. Bindungen werden mitgetauscht | K |
| F-ACC-09 | Konto löschen (DSGVO), Datenexport | M |

### 1.4 Hotel-Portal

| ID | Anforderung | Prio |
|---|---|---|
| F-HOT-01 | Bewerbung (offen für alle Hotels) mit Land (AT/DE), optional ÖHV-Mitgliedsnummer bzw. Zugehörigkeit zu einer Partnergruppe, Stammdaten, UID/USt-IdNr. (VIES-Prüfung), Firmenbuch/Handelsregister, IBAN, Bildern, Beschreibung, Tags, AGB-Zustimmung (Partnervertrag, versioniert) | M |
| F-HOT-02 | Mehrere Benutzer je Hotel mit Rollen (Owner, Rezeption, Buchhaltung); 2FA Pflicht für Owner/Buchhaltung | M |
| F-HOT-03 | Gutschein prüfen per QR-Scan (Kamera im Browser) oder Code-Eingabe → Restwert, Gültigkeit, Status, Bindung; **ohne** Käuferdaten. Ist der Gutschein an ein anderes Hotel gebunden: Anzeige „nur in Hotel Y einlösbar", Einlösung gesperrt | M |
| F-HOT-04a | **Einlösung bei Buchung:** Hotel löst mit Code + PIN ein, die der Gast telefonisch, per E-Mail oder über einen Einlöse-Link des Hotels übermittelt; Pflichtfelder Buchungsnummer und Anreisedatum; Kennzeichnung als Buchungseinlösung | M |
| F-HOT-04b | **Rückbuchung bei Buchungsstorno:** ganz oder teilweise (gemäß Stornobedingungen des Hotels) bis zum Anreisedatum durch das Hotel, danach durch den Admin; bereits abgerechnete Beträge werden in der nächsten Abrechnung verrechnet (inkl. anteiliger Provision) | M |
| F-HOT-04c | Bei jeder Einlösung bestätigt das Hotel, dass der Betrag für Leistungen des Hotelbetriebs verwendet wird (keine Barauszahlung, keine Fremdleistungen) | M |
| F-HOT-04 | **Einlösung vor Ort:** voll oder Teilbetrag nach PIN-Eingabe, Pflichtfeld Buchungs-/Rechnungsnummer; bei offenem Gutschein Bestätigungsdialog „Gutschein wird an Ihr Hotel gebunden" | M |
| F-HOT-05 | Storno einer Einlösung innerhalb eines konfigurierbaren Zeitfensters (Default 24 h) | M |
| F-HOT-06 | Reservierung (Hold) eines Betrags ohne sofortige Einlösung; Capture oder Release; automatische Freigabe nach Ablauf (für PMS-Anbindung) | K |
| F-HOT-07 | Übersicht Einlösungen, Abrechnungen, Belege (PDF), Export CSV | M |
| F-HOT-11 | Anzeige der aktuell gültigen Provision mit Herkunft (Standard, Gruppe „ÖHV-Mitglied", individuell), Gültigkeit und angekündigten Änderungen | M |
| F-HOT-08 | Teilnahme pausieren (z. B. Saisonschließung); Hinweis, dass gebundene Restwerte nach Ablauf der Freigabefrist für alle Hotels freigegeben werden | M |
| F-HOT-09 | API (REST + Webhooks) für PMS-Integration, API-Keys pro Hotel | K |
| F-HOT-10 | Hotelprofil für die öffentliche Hotelsuche pflegen (Freigabe durch Admin bei Änderungen) | S |

### 1.5 Administration

| ID | Anforderung | Prio |
|---|---|---|
| F-ADM-01 | Dashboard mit KPIs (verkauft, eingelöst, offener Float, davon offen/gebunden, Breakage, nach Land, Bundesland, Thema, Zeitraum) | M |
| F-ADM-02 | Hotel-Onboarding: Bewerbungs-Queue, **Vorabprüfung mit Checkliste**, Rückfrage, Warteliste, Partnervereinbarung versenden und digital signieren lassen (versioniert), freischalten, ablehnen, pausieren, kündigen (durch MeinHotel oder Hotel, mit Kündigungsfrist und Stichtag); Statusverlauf | M |
| F-ADM-02a | **Kontingent** aktiver Partnerhotels je Land (Standard AT 500); Anzeige belegt/frei; bei Erreichen automatisch Warteliste | M |
| F-ADM-02b | **Kündigungsfolgen** automatisch: am Stichtag Status GEKÜNDIGT, keine neuen Einlösungen, gebundene Restwerte freigeben, Inhaber:innen informieren, Schlussabrechnung | M |
| F-ADM-02c | **Schwellenüberwachung begrenztes Netz:** Zahlungsvolumen der letzten 12 Monate je Land; Warnung bei 75 % und 90 % von 1 Mio. EUR | M |
| F-ADM-03 | Provision: Standard-Provision, **Provisionsgruppen** (z. B. „ÖHV-Mitglied") und **hotelindividuelle Konditionen**; jeweils Prozent, optional Fixgebühr je Einlösung und Staffel nach Jahreseinlösung; Gültigkeit von/bis; versioniert | M |
| F-ADM-03a | Vorrangregel: Hotel-individuell > Gruppe > Standard; bei mehreren Gruppen die günstigste (konfigurierbar: Priorität). Maßgeblich ist die am Einlösetag gültige Kondition; jede Einlösung speichert die angewandte Regel-Version | M |
| F-ADM-03b | Gruppenmitgliedschaft verwalten: Zuordnung, Mitgliedsnummer, Nachweis, geprüft am/von, gültig bis; Erinnerung zur jährlichen Prüfung; bei Ablauf Rückfall auf Standard ab nächster Abrechnungsperiode mit Vorankündigung an das Hotel | M |
| F-ADM-03c | Import/Abgleich einer Mitgliederliste (CSV) zur Prüfung der ÖHV-Mitgliedschaft; Treffer werden zur Bestätigung vorgeschlagen, nicht automatisch übernommen | S |
| F-ADM-03d | Simulation: „Welche Provision gilt für Hotel X am Datum Y und warum?" | M |
| F-ADM-15 | Rabattkampagnen: CRUD mit Art (Prozent/Fix), **Staffel nach Bestellwert oder Menge**, Zeitraum, Limits (gesamt, je Käufer:in, max. Rabatt je Bestellung), Budget-Deckel, Themen- und Betragsfilter, Zugangsregel, Co-Finanzierungsanteil, Übertragungssperre (optional), aktiv/inaktiv | M |
| F-ADM-16 | Codes und Links erzeugen: ein Sammelcode, Rabatt-Link mit Slug, N Einzelcodes (CSV-Export); Codes deaktivierbar | M |
| F-ADM-17 | Margenvorschau je Kampagne: erwarteter Deckungsbeitrag = durchschnittliche Provision − Rabatt − PSP-Kosten (± Co-Finanzierung); Warnung, wenn negativ; Freigabe einer negativen Kampagne nur mit Begründung | M |
| F-ADM-18 | Kampagnenauswertung: Nutzungen, Umsatz (Gutscheinwert/bezahlt), Rabattsumme, Budgetverbrauch, Einlösequote; Co-Finanzierungsabrechnung an den Partner (Rechnung/Export) | S |
| F-ADM-19 | Partnerzugang (read-only) für Rabattpartner: Nutzung und Budget der eigenen Kampagne, Einzelcodes laden, keine Kundendaten außer Anzahl | K |
| F-ADM-04 | Gutscheinsuche (Code, letzte 4 Zeichen, E-Mail, Bestellnr.), Detail mit vollständigem Ledger | M |
| F-ADM-05 | Gutschein sperren/entsperren, Gültigkeit verlängern, Hotelbindung lösen (mit Begründung), manuelle Korrekturbuchung (**4-Augen-Prinzip**, Begründung Pflicht) | M |
| F-ADM-06 | Bestellungen: Rückerstattung (Widerruf 14 Tage, nur nicht eingelöste Beträge), Chargeback-Handling | M |
| F-ADM-07 | Themengutscheine: CRUD, Bild, PDF-Design, Presets, Hotelzuordnung (manuell oder Regel), Verkaufszeitraum, Landingpage | S |
| F-ADM-08 | Abrechnungslauf: Vorschau → Freigabe → Belege erzeugen → Auszahlung/Export (SEPA pain.001, CSV, BMD für AT, DATEV für DE); Provisionsrechnung an DE-Hotels mit Reverse-Charge-Vermerk, falls der Betreiber in AT sitzt | M |
| F-ADM-09 | Globale Einstellungen: Presets, Min/Max, Gültigkeit je Käuferland, Hotelbindung an/aus, Freigabefrist bei Hotelpause, Storno-Fenster, Steuersätze AT/DE, Zahlarten, Limits, Feature-Flags | M |
| F-ADM-10 | CMS für Texte, FAQ, E-Mail-Vorlagen, AGB-Versionen (mehrsprachig) | S |
| F-ADM-11 | Benutzer- und Rollenverwaltung (Admin, Support, Finance, Marketing für Kampagnen, Read-only/Partner) | M |
| F-ADM-12 | Audit-Log aller schreibenden Aktionen, filterbar und exportierbar | M |
| F-ADM-13 | Reports/Exporte (CSV/XLSX): Deckungsbeitrag je Hotel, Provisionsgruppe und Kampagne; aggregiertes Partnerreporting (z. B. Einlösungen bei ÖHV-Mitgliedern je Bundesland) | S |
| F-ADM-14 | Betrugsregeln: Limits je Karte/E-Mail/IP/Tag, Blocklisten, Review-Queue für verdächtige Bestellungen; zusätzlich Erkennung von Rabatt-Missbrauch (viele rabattierte Käufe aus einer Quelle, Wegwerf-E-Mails) | M |

### 1.6 Benachrichtigungen

| ID | Anforderung | Prio |
|---|---|---|
| F-NOT-01 | Transaktionsmails: Kaufbestätigung, Gutschein, Einlösung inkl. Restwert und Hotelbindung, Bindung aufgehoben, Ablauferinnerung, Übertragung, Tausch | M |
| F-NOT-02 | Hotel: neue Abrechnung, Auszahlung erfolgt, Freischaltung, Änderung der Provision (mit Vorlauf), Ablauf der Gruppenmitgliedschaft | M |
| F-NOT-03 | Admin: neue Hotelanmeldung, Betrugsverdacht, fehlgeschlagene Webhooks/Auszahlungen | M |

## 2. Nicht-funktionale Anforderungen

| ID | Anforderung |
|---|---|
| NF-01 | **Korrektheit:** Ledger mit doppelter Buchführung, Summe aller Buchungen = Restwert; täglicher automatischer Abgleich (Reconciliation) mit PSP-Auszahlungen |
| NF-02 | **Konsistenz:** Einlösung transaktional mit Sperre; parallele Einlösungen dürfen den Restwert nie unter 0 bringen (Test mit Nebenläufigkeit) |
| NF-03 | **Idempotenz:** alle zahlungs- und wertrelevanten Endpunkte akzeptieren `Idempotency-Key` |
| NF-04 | **Sicherheit:** OWASP ASVS L2, Rate-Limit auf Code-Prüfung (z. B. 10/min je Hotel-User, 5 Fehlversuche PIN → Sperre 15 min), CSP, HSTS, 2FA, Secrets im Vault, Pentest vor Go-Live |
| NF-05 | **Datenschutz:** DSGVO, EU-Hosting, AV-Verträge, Löschkonzept, Datenminimierung im Hotel-Portal |
| NF-06 | **Barrierefreiheit:** WCAG 2.1 AA (BaFG/BFSG) |
| NF-07 | **Performance:** Code-Prüfung < 300 ms (p95), Shop-Seiten LCP < 2,5 s |
| NF-08 | **Verfügbarkeit:** 99,9 % für Einlösung; Backups täglich + Point-in-Time-Recovery, RPO ≤ 15 min, RTO ≤ 4 h |
| NF-09 | **Nachvollziehbarkeit:** Audit-Log unveränderbar (append-only), Aufbewahrung mindestens 10 Jahre (AT: § 132 BAO 7 Jahre; DE: Buchungsbelege 8 Jahre, Bücher/Abschlüsse 10 Jahre) |
| NF-10 | **Skalierbarkeit:** horizontale Skalierung der API, Hintergrundjobs über Queue, Lastspitzen (Weihnachten, Muttertag) einplanen: 20× Normallast |
| NF-11 | **Qualität:** Testabdeckung Domänenlogik ≥ 90 %, E2E-Tests für Kauf, Einlösung, Abrechnung; CI/CD mit Staging |
| NF-12 | **Betrieb:** strukturiertes Logging, Metriken, Alerting, Fehler-Tracking (z. B. Sentry, EU-Region) |
| NF-13 | **Wartbarkeit:** OpenAPI-Spezifikation, typisierte Clients, Architektur-Entscheidungen als ADRs dokumentiert |

## 3. Akzeptanzkriterien (Beispiele)

**AK-1 Kauf:** Wenn ein Gast 150 € bezahlt und der PSP-Webhook „succeeded" zweimal eintrifft, dann existiert genau
**ein** Gutschein mit Restwert 150 € und genau **eine** ISSUE-Buchung, und genau **eine** E-Mail mit PDF wurde versandt.

**AK-2 Teil-Einlösung und Bindung:** Offener Gutschein 150 €, Hotel A (AT) löst 90 € ein → Restwert 60 €, gebunden an
Hotel A, Wallet-Pass zeigt 60 € und „einlösbar in Hotel A". Hotel B (DE) kann den Gutschein prüfen, aber nicht
einlösen („nur in Hotel A einlösbar"). Ein Einlöseversuch über 70 € in Hotel A wird mit „Restwert unzureichend" abgelehnt.

**AK-3 Parallelität:** Zwei Hotels lösen gleichzeitig je 50 € von einem offenen 150-€-Gutschein ein → genau eine
Einlösung erfolgreich, der Gutschein ist an dieses Hotel gebunden, die andere schlägt mit „an anderes Hotel gebunden" fehl.

**AK-3b Bindung lösen:** Hotel A storniert die einzige Einlösung im Storno-Fenster → Gutschein wieder offen, Restwert 150 €.
Hotel A wird gekündigt → alle an Hotel A gebundenen Gutscheine sind wieder offen, Inhaber:innen erhalten eine E-Mail.

**AK-4 Abrechnung:** Hotel mit 11 % Provision löst im Monat 1.000 € ein → Abrechnung: Brutto 1.000 €, Provision 110 €
zzgl. USt auf die Provision gemäß Konstellation, Auszahlung entsprechend; Beleg-PDF vorhanden.

**AK-7 Provisionsgruppen:** Standard 11 %, Gruppe „ÖHV-Mitglied" 9 %, Hotel B individuell 8 % bis 31.03.
- ÖHV-Hotel A löst 500 € ein → Provision 45 €; Nicht-Mitglied C löst 500 € ein → 55 €.
- Hotel B (auch ÖHV-Mitglied) löst am 15.03. 500 € ein → 40 € (individuell vor Gruppe); am 15.04. → 45 € (Gruppe).
- Die ÖHV-Mitgliedschaft von Hotel A endet am 10.05. → Einlösungen im Mai noch 9 %, ab 1.6. (nächste Periode) 11 %.
- Eine Änderung der Gruppenprovision am 1.7. verändert bereits abgerechnete Einlösungen nicht.

**AK-8 Käuferrabatt mit Staffel:** Kampagne „Firma XY": ab 100 € 3 %, ab 500 € 5 %, nur `@firma-xy.at`, max. 3 Bestellungen
je Käufer:in. Bestellung 4 × 150 € = 600 € Gutscheinwert → Rabatt 30 €, bezahlt 570 €; es entstehen 4 Gutscheine zu je 150 €.
Löst ein Hotel einen davon voll ein, erhält es 150 € abzüglich **seiner** Provision (Rabatt ohne Einfluss).
Widerruf eines nicht eingelösten Gutscheins erstattet den anteilig bezahlten Betrag (142,50 €), nicht 150 €.
Die 4. Bestellung derselben Person wird abgelehnt; eine Adresse `@gmail.com` erhält keinen Rabatt.

**AK-10 Buchungseinlösung und Storno:** Hotel A löst am 05.03. bei Buchung 300 € eines offenen 300-€-Gutscheins ein
(Anreise 20.05.) → Gutschein an Hotel A gebunden, Restwert 0. Die Märzabrechnung zahlt 300 € − 11 % aus. Der Gast
storniert am 10.04., laut Stornobedingungen behält das Hotel 20 % → Rückbuchung 240 € auf den Gutschein (weiter an
Hotel A gebunden), in der Aprilabrechnung werden 240 € − 11 % (= 213,60 €) von der Auszahlung abgezogen.

**AK-11 Kontingent:** Kontingent AT = 500, 500 Hotels aktiv → eine neue Bewerbung landet auf der Warteliste. Kündigt
ein Hotel, wird ein Platz frei und der Admin erhält eine Benachrichtigung zur Warteliste.

**AK-9 Budget-Deckel:** Kampagne mit 1.000 € Rabattbudget: Die Bestellung, die das Budget überschreiten würde, erhält nur den
Restbudget-Rabatt oder wird ohne Rabatt angeboten (konfigurierbar). Parallele Bestellungen überschreiten das Budget nie.

**AK-5 Übertragung:** Nach Übertragung ist der alte Code ungültig (Prüfung im Hotel-Portal ergibt „übertragen/ungültig"),
der neue Code hat denselben Restwert und dieselbe Hotelbindung, das Ledger zeigt TRANSFER_OUT und TRANSFER_IN.

**AK-6 Tausch:** Ein Tausch wird nur ausgeführt, wenn beide Parteien bestätigt haben und beide Gutscheine zum Zeitpunkt
der Ausführung noch aktiv sind und den vereinbarten Wert haben. Andernfalls wird keiner der beiden verändert.

## 4. Abgrenzungen (nicht im MVP)

- Kein Weiterverkauf von Gutscheinen zwischen Nutzern gegen Geld.
- Keine Barauszahlung von Restwerten (außer gesetzlich erforderlich, z. B. Widerruf).
- Keine eigene Buchungsmaschine (Zimmerbuchung erfolgt weiterhin direkt beim Hotel).
- Nur Österreich und Deutschland, nur EUR (keine Schweiz, keine Fremdwährung).
- Keine Aufteilung einer Einlösung auf mehrere Hotels.
- Keine Kombination mehrerer Rabattcodes in einer Bestellung.
- Rabatte gelten nur für Käufer:innen; Hotels erhalten nie weniger als Gutscheinwert minus Provision.
