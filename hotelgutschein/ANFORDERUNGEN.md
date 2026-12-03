# Anforderungskatalog – Hotelgutschein-Plattform DACH

> Stand: 3. Dezember 2026 · Version 0.1
> Priorität: **M** = Muss (MVP), **S** = Soll (Phase 2), **K** = Kann (Phase 3)
> Bezug: [KONZEPT.md](./KONZEPT.md)

## 1. Funktionale Anforderungen

### 1.1 Shop und Kauf (Endkunde)

| ID | Anforderung | Prio |
|---|---|---|
| F-SHOP-01 | Startseite mit Wertgutschein, Themengutscheinen und Hotelsuche („Wo einlösbar?" mit Karte und Filtern: Land, Region, Sterne, Tags) | M |
| F-SHOP-02 | Betragswahl: vordefinierte Beträge (Presets) **und** freier Betrag, Min/Max/Schrittweite im Admin konfigurierbar | M |
| F-SHOP-03 | Personalisierung: Motiv/Design, Widmungstext (max. 300 Zeichen), Name Schenkende:r und Beschenkte:r | M |
| F-SHOP-04 | Versand sofort oder zeitgesteuert (Datum/Uhrzeit) an Käufer oder direkt an Beschenkte:n | S |
| F-SHOP-05 | Warenkorb mit mehreren Gutscheinen | M |
| F-SHOP-06 | Gast-Checkout ohne Konto; Konto optional nach Kauf anlegen | M |
| F-SHOP-07 | Zahlarten: Kreditkarte (3-D Secure), Apple Pay, Google Pay, PayPal; Phase 2: Klarna, SEPA-Lastschrift, TWINT (CH) | M/S |
| F-SHOP-08 | Rechnung bzw. Kaufbeleg als PDF per E-Mail | M |
| F-SHOP-09 | Mehrsprachigkeit de-AT, de-DE, de-CH, en; Währung EUR (MVP), CHF (Phase 2) | M/S |
| F-SHOP-10 | Firmenkunden: Sammelbestellung (CSV-Upload von Empfängern), Rechnung auf Firma | K |
| F-SHOP-11 | Rabattcodes/Aktionen (z. B. +10 % Bonuswert), getrennt im Ledger als Bonus verbucht | S |

### 1.2 Gutschein-Ausgabe

| ID | Anforderung | Prio |
|---|---|---|
| F-VOU-01 | Ausstellung **erst nach bestätigter Zahlung** (PSP-Webhook, idempotent) | M |
| F-VOU-02 | Eindeutiger, nicht erratbarer Code (≥ 60 Bit Entropie, Alphabet ohne 0/O/1/I) + 4-stellige PIN; in der DB nur Hash + letzte 4 Zeichen | M |
| F-VOU-03 | Print-at-Home-PDF (A4 und A5) mit Design, Betrag, Code, QR, Gültigkeit, Widmung, Einlösehinweisen, Link zur Hotelsuche | M |
| F-VOU-04 | Online-Ansicht des Gutscheins über einen sicheren Link (signiertes Token) und im Kundenkonto | M |
| F-VOU-05 | Apple-Wallet-Pass (.pkpass) und Google-Wallet-Pass | M |
| F-VOU-06 | Wallet-Pass wird nach Einlösung/Restwertänderung aktualisiert (Push) | S |
| F-VOU-07 | Gültigkeit je Land/Produkt konfigurierbar; Erinnerungs-Mail vor Ablauf (z. B. 90/30 Tage) | M |
| F-VOU-08 | Währungsbindung: EUR-Gutscheine nur bei EUR-Hotels, CHF nur bei CHF-Hotels | M |

### 1.3 Kundenkonto

| ID | Anforderung | Prio |
|---|---|---|
| F-ACC-01 | Registrierung/Login per E-Mail + Passwort und Magic Link; optional „Mit Apple/Google anmelden" | M |
| F-ACC-02 | Übersicht „Meine Gutscheine": Restwert, Status, Gültigkeit, Einlösehistorie (Hotel, Datum, Betrag) | M |
| F-ACC-03 | Gutschein per Code + PIN zum Konto hinzufügen | M |
| F-ACC-04 | PDF erneut laden, Wallet-Pass erneut hinzufügen | M |
| F-ACC-05 | Bestellhistorie, Belege | M |
| F-ACC-06 | Gutschein übertragen/verschenken an E-Mail oder Konto; alter Code wird ungültig, neuer Code wird ausgestellt | S |
| F-ACC-07 | Gutschein aufteilen (Split, z. B. 200 → 2 × 100), sofern Restwert ≥ 2 × Mindestbetrag | K |
| F-ACC-08 | Tauschbörse: Angebot einstellen (biete Gutschein X, suche Thema/Währung/Stückelung Y), Gegenangebote, beidseitige Bestätigung, atomarer Tausch, **nur wertgleich, kein Verkauf gegen Geld** | K |
| F-ACC-09 | Konto löschen (DSGVO), Datenexport | M |

### 1.4 Hotel-Portal

| ID | Anforderung | Prio |
|---|---|---|
| F-HOT-01 | Selbstregistrierung mit Stammdaten, UID, Bankdaten, Bildern, Beschreibung, Tags, AGB-Zustimmung (Partnervertrag, versioniert) | M |
| F-HOT-02 | Mehrere Benutzer je Hotel mit Rollen (Owner, Rezeption, Buchhaltung); 2FA Pflicht für Owner/Buchhaltung | M |
| F-HOT-03 | Gutschein prüfen per QR-Scan (Kamera im Browser) oder Code-Eingabe → Restwert, Gültigkeit, Status; **ohne** Käuferdaten | M |
| F-HOT-04 | Einlösen (voll oder Teilbetrag) nach PIN-Eingabe, Pflichtfeld Buchungs-/Rechnungsnummer | M |
| F-HOT-05 | Storno einer Einlösung innerhalb eines konfigurierbaren Zeitfensters (Default 24 h) | M |
| F-HOT-06 | Reservierung (Hold) eines Betrags bei Buchung; Capture oder Release; automatische Freigabe nach Ablauf | S |
| F-HOT-07 | Übersicht Einlösungen, Abrechnungen, Belege (PDF), Export CSV | M |
| F-HOT-08 | Teilnahme pausieren (z. B. Saisonschließung) | M |
| F-HOT-09 | API (REST + Webhooks) für PMS-Integration, API-Keys pro Hotel | K |
| F-HOT-10 | Hotelprofil für die öffentliche Hotelsuche pflegen (Freigabe durch Admin bei Änderungen) | S |

### 1.5 Administration

| ID | Anforderung | Prio |
|---|---|---|
| F-ADM-01 | Dashboard mit KPIs (verkauft, eingelöst, offener Float, Breakage, Umsatz nach Land/Thema/Zeitraum) | M |
| F-ADM-02 | Hotel-Onboarding-Queue: prüfen, Rückfrage, freischalten, ablehnen, pausieren, kündigen (mit Statusverlauf) | M |
| F-ADM-03 | Provisionsmodelle anlegen (Prozent + Fix, Gültigkeitszeitraum, Geltung global/Thema/Hotel) und zuordnen | M |
| F-ADM-04 | Gutscheinsuche (Code, letzte 4 Zeichen, E-Mail, Bestellnr.), Detail mit vollständigem Ledger | M |
| F-ADM-05 | Gutschein sperren/entsperren, Gültigkeit verlängern, manuelle Korrekturbuchung (**4-Augen-Prinzip**, Begründung Pflicht) | M |
| F-ADM-06 | Bestellungen: Rückerstattung (Widerruf 14 Tage, nur nicht eingelöste Beträge), Chargeback-Handling | M |
| F-ADM-07 | Themengutscheine: CRUD, Bild, PDF-Design, Presets, Hotelzuordnung (manuell oder Regel), Verkaufszeitraum, Landingpage | S |
| F-ADM-08 | Abrechnungslauf: Vorschau → Freigabe → Belege erzeugen → Auszahlung/Export (SEPA pain.001, CSV, BMD/DATEV) | M |
| F-ADM-09 | Globale Einstellungen: Presets, Min/Max, Gültigkeit je Land, Steuersätze, Zahlarten, Limits, Feature-Flags | M |
| F-ADM-10 | CMS für Texte, FAQ, E-Mail-Vorlagen, AGB-Versionen (mehrsprachig) | S |
| F-ADM-11 | Benutzer- und Rollenverwaltung (Admin, Support, Finance, Read-only/Verband) | M |
| F-ADM-12 | Audit-Log aller schreibenden Aktionen, filterbar und exportierbar | M |
| F-ADM-13 | Reports/Exporte (CSV/XLSX), z. B. Wertschöpfung je Bundesland/Region für Verbandskommunikation | S |
| F-ADM-14 | Betrugsregeln: Limits je Karte/E-Mail/IP/Tag, Blocklisten, Review-Queue für verdächtige Bestellungen | M |

### 1.6 Benachrichtigungen

| ID | Anforderung | Prio |
|---|---|---|
| F-NOT-01 | Transaktionsmails: Kaufbestätigung, Gutschein, Einlösung, Restwert, Ablauferinnerung, Übertragung, Tausch | M |
| F-NOT-02 | Hotel: neue Abrechnung, Auszahlung erfolgt, Freischaltung | M |
| F-NOT-03 | Admin: neue Hotelanmeldung, Betrugsverdacht, fehlgeschlagene Webhooks/Auszahlungen | M |

## 2. Nicht-funktionale Anforderungen

| ID | Anforderung |
|---|---|
| NF-01 | **Korrektheit:** Ledger mit doppelter Buchführung, Summe aller Buchungen = Restwert; täglicher automatischer Abgleich (Reconciliation) mit PSP-Auszahlungen |
| NF-02 | **Konsistenz:** Einlösung transaktional mit Sperre; parallele Einlösungen dürfen den Restwert nie unter 0 bringen (Test mit Nebenläufigkeit) |
| NF-03 | **Idempotenz:** alle zahlungs- und wertrelevanten Endpunkte akzeptieren `Idempotency-Key` |
| NF-04 | **Sicherheit:** OWASP ASVS L2, Rate-Limit auf Code-Prüfung (z. B. 10/min je Hotel-User, 5 Fehlversuche PIN → Sperre 15 min), CSP, HSTS, 2FA, Secrets im Vault, Pentest vor Go-Live |
| NF-05 | **Datenschutz:** DSGVO/revDSG, EU-Hosting, AV-Verträge, Löschkonzept, Datenminimierung im Hotel-Portal |
| NF-06 | **Barrierefreiheit:** WCAG 2.1 AA (BaFG/BFSG) |
| NF-07 | **Performance:** Code-Prüfung < 300 ms (p95), Shop-Seiten LCP < 2,5 s |
| NF-08 | **Verfügbarkeit:** 99,9 % für Einlösung; Backups täglich + Point-in-Time-Recovery, RPO ≤ 15 min, RTO ≤ 4 h |
| NF-09 | **Nachvollziehbarkeit:** Audit-Log unveränderbar (append-only), Aufbewahrung gemäß BAO/HGB (7 bzw. 10 Jahre) |
| NF-10 | **Skalierbarkeit:** horizontale Skalierung der API, Hintergrundjobs über Queue, Lastspitzen (Weihnachten, Muttertag) einplanen: 20× Normallast |
| NF-11 | **Qualität:** Testabdeckung Domänenlogik ≥ 90 %, E2E-Tests für Kauf, Einlösung, Abrechnung; CI/CD mit Staging |
| NF-12 | **Betrieb:** strukturiertes Logging, Metriken, Alerting, Fehler-Tracking (z. B. Sentry, EU-Region) |
| NF-13 | **Wartbarkeit:** OpenAPI-Spezifikation, typisierte Clients, Architektur-Entscheidungen als ADRs dokumentiert |

## 3. Akzeptanzkriterien (Beispiele)

**AK-1 Kauf:** Wenn ein Gast 150 € bezahlt und der PSP-Webhook „succeeded" zweimal eintrifft, dann existiert genau
**ein** Gutschein mit Restwert 150 € und genau **eine** ISSUE-Buchung, und genau **eine** E-Mail mit PDF wurde versandt.

**AK-2 Teil-Einlösung:** Gutschein 150 €, Hotel löst 90 € ein → Restwert 60 €, Status ACTIVE, Wallet-Pass zeigt 60 €.
Ein zweiter Einlöseversuch über 70 € wird mit „Restwert unzureichend" abgelehnt.

**AK-3 Parallelität:** Zwei Hotels lösen gleichzeitig je 100 € von einem 150-€-Gutschein ein → genau eine Einlösung
erfolgreich, die andere schlägt fehl.

**AK-4 Abrechnung:** Hotel mit 10 % Provision löst im Monat 1.000 € ein → Abrechnung: Brutto 1.000 €, Provision 100 €
zzgl. USt auf die Provision gemäß Konstellation, Auszahlung entsprechend; Beleg-PDF vorhanden.

**AK-5 Übertragung:** Nach Übertragung ist der alte Code ungültig (Prüfung im Hotel-Portal ergibt „übertragen/ungültig"),
der neue Code hat denselben Restwert, das Ledger zeigt TRANSFER_OUT und TRANSFER_IN.

**AK-6 Tausch:** Ein Tausch wird nur ausgeführt, wenn beide Parteien bestätigt haben und beide Gutscheine zum Zeitpunkt
der Ausführung noch aktiv sind und den vereinbarten Wert haben. Andernfalls wird keiner der beiden verändert.

## 4. Abgrenzungen (nicht im MVP)

- Kein Weiterverkauf von Gutscheinen zwischen Nutzern gegen Geld.
- Keine Barauszahlung von Restwerten (außer gesetzlich erforderlich, z. B. Widerruf).
- Keine eigene Buchungsmaschine (Zimmerbuchung erfolgt weiterhin direkt beim Hotel).
- Keine Währungsumrechnung EUR↔CHF.
