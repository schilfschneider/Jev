# Hotelgutschein-Plattform DACH – Grundkonzept

> Arbeitstitel: **„HotelWert DACH"** (Platzhalter, Marke noch festzulegen)
> Stand: 3. Dezember 2026 · Version 0.1 (Diskussionsgrundlage)
> Zielgruppe: ÖHV-Mitglieder (Geschäftsführung, Eigentümer, Führungskräfte), Projektteam, Stakeholder aus Politik und Partnerverbänden

---

## 1. Executive Summary

Eine Online-Plattform (Web + App) verkauft **Hotel-Wertgutscheine** für den gesamten DACH-Raum. Endkunden wählen einen
freien oder vordefinierten Betrag (oder einen Themengutschein, z. B. „Wellness", „Kulinarik", „Familie"), bezahlen
online und erhalten sofort einen **Print-at-Home-Gutschein (PDF)** per E-Mail, eine **Online-Ansicht** im Kundenkonto
und einen **Wallet-Pass** (Apple Wallet / Google Wallet).

Teilnehmende Hotels werden von der Administration geprüft und freigeschaltet. Sie lösen Gutscheine über ein
**Hotel-Portal** (ganz oder teilweise) ein und erhalten den eingelösten Betrag **abzüglich Provision** periodisch
überwiesen. Kunden können Gutscheine **verschenken/übertragen** und untereinander **tauschen**.

**Strategischer Nutzen für die Hotellerie:**

- Direktvertriebskanal mit planbarer, transparenter Provision statt reiner OTA-Abhängigkeit.
- Vorauszahlung durch den Kunden (Liquidität beim Betreiber, Planbarkeit für Betriebe).
- Neukundengewinnung: Gutscheine werden verschenkt → Beschenkte sind oft Erstgäste.
- Verbandslösung (z. B. unter ÖHV-Dach) stärkt die Verhandlungsposition gegenüber großen Gutscheinplattformen.

---

## 2. Hintergrundwissen: was Betriebe und Politik wissen sollten

### 2.1 Gutscheine im Vergleich zu Wertgutscheinen

| Typ | Beschreibung | Relevanz für die Plattform |
|---|---|---|
| **Wertgutschein (Mehrzweck)** | Fester Geldbetrag, bei vielen Hotels einlösbar | Kernprodukt |
| **Themengutschein** | Wertgutschein mit Thema/Hotelauswahl (z. B. „Wellness Tirol") | Marketingprodukt, eingeschränkter Hotelkreis |
| **Hotelgebundener Gutschein** | Nur in einem Hotel einlösbar | Option für Phase 2 („Shop-in-Shop" je Hotel) |
| **Leistungsgutschein** | „2 Nächte inkl. Frühstück" | Optional später, steuerlich ein Einzweckgutschein |

### 2.2 Gültigkeitsdauer und Verjährung: im DACH-Raum unterschiedlich

| Land | Grundregel | Quelle / Hinweis |
|---|---|---|
| **Österreich** | Allgemeine Verjährung 30 Jahre. Eine einseitige Befristung von Wertgutscheinen in AGB auf **2 Jahre oder weniger** sah der OGH als **gröblich benachteiligend** an (u. a. OGH 7 Ob 22/12d). Bei Paylife-Gutscheinkarten wurde eine 12-Monats-Frist als unzulässig beurteilt (OGH 4 Ob 232/22d). Längere Fristen (z. B. 5 Jahre bei Reisegutscheinen) wurden im Einzelfall akzeptiert. | [WKO: Befristung von Gutscheinen](https://www.wko.at/vertragsrecht/gutscheine-befristung), [OGH 7 Ob 22/12d](https://verbraucherrecht.at/system/files/typo3/OGH_28.06.2012_7_Ob_22_12d.pdf), [VKI zu OGH 4 Ob 232/22d](https://vki.at/system/files/2023-06/2023-06-01_PA_Paylife_Gutscheinkarten_OGH.pdf) |
| **Deutschland** | Regelverjährung 3 Jahre ab Ende des Kaufjahres (§ 195, § 199 BGB) | [§ 195 BGB](https://www.gesetze-im-internet.de/bgb/__195.html) |
| **Schweiz** | Allgemeine Verjährung 10 Jahre (Art. 127 OR) | [Art. 127 OR (fedlex)](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/de#art_127) |

**Konsequenz für das System:** Die Gültigkeitsdauer muss **je Land und je Gutscheintyp konfigurierbar** sein. Empfehlung
für den Start: keine kurze Befristung für AT-Gutscheine. Eine juristische Prüfung der AGB ist Pflicht, bevor die
Plattform live geht.

### 2.3 Umsatzsteuer: Mehrzweckgutschein

Seit der EU-Gutscheinrichtlinie (RL (EU) 2016/1065) gilt: Bei einem **Mehrzweckgutschein** (Wert fest, Leistung/Ort/
Steuersatz bei Ausgabe offen) entsteht die Umsatzsteuer erst **bei Einlösung** durch das Hotel, nicht beim Verkauf.
Ein plattformweiter Wertgutschein für Hotels in drei Ländern ist eindeutig ein Mehrzweckgutschein.
Quellen: [WKO – USt-Behandlung von Gutscheinen](https://www.wko.at/steuern/umsatzsteuerliche-behandlung-von-gutscheinen),
[IHK Köln](https://www.ihk.de/koeln/hauptnavigation/recht-steuern/steuern/gutscheine-im-umsatzsteuerrecht-5104148),
[KPMG Tax News 06/2024](https://kpmg.com/at/de/media/newsletter/tax-news/2024/06/tn-ust-behandlung-von-gutscheinen.html).

- Die **Provision** der Plattform an das Hotel ist eine eigene, steuerpflichtige Vermittlungs- bzw. Dienstleistung und
  wird separat abgerechnet.
- Beherbergungssteuersätze zur Orientierung: **AT 10 %**, **DE 7 %** (Übernachtung), **CH 3,8 %** Sondersatz
  (befristet bis Ende 2027, Verlängerung politisch in Diskussion). Quellen: [ESTV Steuersätze](https://www.estv.admin.ch/de/mwst-steuersaetze-schweiz),
  [KMU-Portal Bund](https://www.kmu.admin.ch/de/erhoehung-der-mehrwertsteuer-per-1-januar-2024).
- Die Vermittlerkonstellation (wer gilt als Aussteller?) muss eine Steuerberatung festlegen. Laut einschlägiger
  Fachliteratur kann je nach Vertragsgestaltung beim Vermittler Umsatzsteuer anfallen ([iww.de](https://www.iww.de/astw/umsatzsteuer/gestaltung-umsatzsteuer-bei-vermittlung-von-mehrzweckgutscheinen-f174470)).

### 2.4 Zahlungsdiensterecht: ein kritischer Punkt

Ein Gutschein, der bei **vielen unabhängigen Hotels** einlösbar ist, kann aufsichtsrechtlich als Zahlungsinstrument
oder E-Geld gelten (PSD2, in AT umgesetzt durch ZaDiG 2018 / E-Geldgesetz 2010, in DE durch ZAG).
Die Ausnahme für **„begrenzte Netze"** greift nur unter engen Voraussetzungen. Sie ist für Instrumente gedacht,
die in einem bestimmten Geschäft, einer Kette oder für eine sehr begrenzte Auswahl an Waren/Dienstleistungen genutzt
werden. Ab 1 Mio. EUR Zahlungsvolumen in 12 Monaten besteht eine **Anzeigepflicht bei der FMA**.
Quellen: [FMA – vom ZaDiG 2018 ausgenommene Dienste](https://www.fma.gv.at/en/financial-service-providers/payment-institutions/services-exempted-from-the-scope-of-zadig-2018/),
[EBA-Leitlinien EBA/GL/2022/02](https://www.eba.europa.eu/eba-response/26986),
[CMS zur BaFin-Praxis](https://cms.law/en/deu/legal-updates/psd-2-will-electronic-vouchers-loyalty-schemes-fuel-and-store-cards-require-a-licence-under-the-german-payment-services-act-in-future).

**Empfehlung:** Vor Projektstart ein Rechtsgutachten (FMA/BaFin/FINMA) einholen. Mögliche Wege:

1. **Begrenztes Netz:** nur Beherbergungs- und Hotelleistungen, Hotels vertraglich an eine Partnerorganisation
   gebunden (z. B. ÖHV-Mitgliedschaft), mit Anzeige an die FMA.
2. **Kooperation mit lizenziertem E-Geld- oder Zahlungsinstitut** (White-Label). Das technisch sauberste Modell, aber
   mit Kosten.

Die Architektur bleibt so **modular**, dass ein lizenzierter Partner Gutschein-Ledger und Treuhandkonto übernehmen kann.

### 2.5 Weitere Rahmenbedingungen

- **DSGVO / revDSG (CH):** Datenminimierung, Auftragsverarbeitungsverträge mit Hotels, Hosting in der EU.
- **Barrierefreiheit:** Das Barrierefreiheitsgesetz (AT, BaFG) bzw. das BFSG (DE) setzen den European Accessibility
  Act um und gelten seit 28.06.2025 für E-Commerce-Dienste. Die Plattform muss WCAG 2.1 AA erfüllen.
- **Fernabsatz / Widerruf:** 14 Tage Widerrufsrecht beim Online-Kauf, Prozess für Rückerstattung nicht eingelöster
  Gutscheine vorsehen.
- **Geldwäsche / Betrug:** Limits für Betrag und Anzahl je Kunde, Velocity-Checks, 3-D-Secure, Sperre bei Chargebacks.
- **Breakage (nie eingelöste Gutscheine):** Bilanziell eine Verbindlichkeit. Ihre Behandlung, etwa als Anteil für
  Marketing oder Förderzweck, ist vertraglich und steuerlich zu klären. In AT ist sie wegen der langen Verjährung
  kaum planbar.

---

## 3. Rollen und Akteure

| Rolle | Beschreibung |
|---|---|
| **Gast / Käufer** | Kauft ohne oder mit Konto, verwaltet seine Gutscheine, verschenkt und tauscht sie |
| **Beschenkte:r** | Erhält den Gutschein (PDF, E-Mail, Wallet) und kann ihn ins eigene Konto übernehmen |
| **Hotel (Partner)** | Registriert sich, wird freigeschaltet, löst ein, sieht Abrechnungen. Mehrere Benutzer je Hotel (Rezeption, Buchhaltung, GF) |
| **Hotelgruppe** | Übergeordnete Sicht auf mehrere Hotels (optional) |
| **Plattform-Admin** | Vollzugriff: Hotels, Gutscheine, Themen, Provisionen, Auszahlungen, Inhalte |
| **Support / Finance** | Eingeschränkte Admin-Rollen (Kundendienst, Buchhaltung) |
| **Partner / Verband** | Z. B. ÖHV, ÖHV-Partnerverbände in DE/CH, Reporting-Zugang (nur lesen) |

---

## 4. Kernprozesse

### 4.1 Kauf

```
Gast wählt Betrag (frei / Preset) oder Themengutschein
  → Personalisierung (Motiv, Widmungstext, Name Beschenkte:r, Versandzeitpunkt)
  → Checkout (Gast-Checkout oder Login) → Zahlung (Karte, Apple/Google Pay, PayPal, Klarna, SEPA, TWINT für CH)
  → Webhook "Zahlung erfolgreich"
  → Gutschein wird erzeugt: Code + PIN + QR, Status AKTIV, Buchung im Ledger
  → E-Mail mit PDF (Print-at-Home) + Wallet-Links (an Käufer oder zeitgesteuert an Beschenkte:n)
```

- **Beträge:** Presets (z. B. 50/100/150/200/300/500) und ein freier Betrag mit konfigurierbarem Minimum/Maximum
  (z. B. 25–2.000) und Schrittweite.
- **Währung:** EUR oder CHF. Der Gutschein ist **währungsgebunden**. CHF-Gutscheine sind nur bei CH-Hotels einlösbar,
  EUR-Gutscheine bei AT/DE-Hotels (Umrechnung als Option für Phase 2).
- **Codes:** kryptografisch zufällig, z. B. `HW-7K3M-Q9XP-2RTD` (ohne verwechselbare Zeichen), dazu eine separate
  4-stellige PIN. Der QR-Code enthält nur eine signierte Referenz, keinen Wert.

### 4.2 Einlösung im Hotel

```
Rezeption scannt QR / gibt Code ein  → System zeigt Restwert, Status, Gültigkeit (ohne personenbezogene Daten)
  → PIN-Eingabe (vom Gast)
  → Variante A: Sofort-Einlösung (Betrag X ≤ Restwert)
  → Variante B: Reservierung/Vorautorisierung (Betrag wird bei Buchung geblockt, beim Check-out final eingelöst oder freigegeben)
  → Teilbetrag möglich → Restwert bleibt auf dem Gutschein
  → Beleg für Hotel + Info-Mail an Gutscheininhaber:in
```

- Einlösung über das **Hotel-Portal** (Web, mobil optimiert), optional später über eine **API/PMS-Schnittstelle**
  (z. B. Protel, Mews, Apaleo, ASA, Casablanca).
- Eine Einlösung kann innerhalb eines Zeitfensters (z. B. 24 h) **storniert** werden. Danach nur durch den Admin.
- Mehrere Gutscheine pro Aufenthalt kombinierbar.

### 4.3 Abrechnung und Auszahlung

- Abrechnungsperiode konfigurierbar (z. B. 14-tägig oder monatlich).
- **Auszahlung = eingelöste Beträge − Provision (− ggf. Transaktionsgebühren)**.
- Provision je Hotel, Hotelkategorie, Gutscheintyp oder Thema konfigurierbar (Prozent und/oder fix), mit Gültigkeitszeitraum.
- Automatisch erzeugt: Abrechnungsbeleg/Gutschrift (PDF) und Provisionsrechnung mit korrekter USt (Reverse Charge bei
  grenzüberschreitender B2B-Leistung beachten).
- Auszahlung per SEPA-Sammelüberweisung (EUR) bzw. CH-Zahlung (CHF), über Zahlungsdienstleister (z. B. Stripe Connect,
  Adyen for Platforms, Mangopay) oder per Bankdatei (pain.001).

### 4.4 Hotel-Onboarding und Freischaltung

```
Hotel registriert sich (Stammdaten, UID, Bankverbindung, Ansprechpartner, Bilder, Beschreibung, Themen-Tags)
  → KYC/KYB-Prüfung (Firmenbuch/Handelsregister, IBAN-Validierung, ggf. über Zahlungsdienstleister)
  → Admin prüft und schaltet frei (Status: ENTWURF → IN_PRÜFUNG → AKTIV → PAUSIERT → GEKÜNDIGT)
  → Hotel erscheint in der Hotelsuche ("Wo kann ich einlösen?")
```

Optional: automatische Vorbefüllung bzw. Rabattstufe für **Verbandsmitglieder** (z. B. ÖHV-Mitgliedsnummer).

### 4.5 Kundenkonto, Übertragen und Tauschen

- **Meine Gutscheine:** Liste mit Restwert, Gültigkeit, Historie der Einlösungen, PDF erneut laden, zum Wallet hinzufügen.
- **Gutschein hinzufügen:** Code + PIN eingeben, dann wird er dem Konto zugeordnet (z. B. für Beschenkte).
- **Übertragen / Verschenken:** an eine E-Mail-Adresse oder ein anderes Konto. Der alte Code wird ungültig, ein neuer
  Code wird erzeugt (verhindert, dass der Vorbesitzer den Gutschein weiter einlöst).
- **Tauschen:** Ein reiner EUR-Wertgutschein ist zwischen Nutzern **gleichwertig und frei übertragbar**. Tauschen ist
  daher fachlich vor allem sinnvoll bei:
  - **Themen- oder hotelgebundenen Gutscheinen** (z. B. „Wellness Tirol" gegen „Kulinarik Bayern"),
  - **Währungen** (EUR gegen CHF, wenn Umrechnung nicht angeboten wird),
  - **Stückelung** (z. B. 1 × 200 gegen 2 × 100).
- **Tauschbörse (Phase 2):** Angebot einstellen („biete X, suche Y"), Gegenangebot, beidseitige Bestätigung,
  **atomarer Tausch** (beide Gutscheine werden gleichzeitig neu codiert und umgebucht). Nur wertgleicher Tausch,
  **kein Verkauf gegen Geld** zwischen Nutzern, um Zahlungsdiensterecht, Betrug und Schwarzmarkt zu vermeiden.

### 4.6 Wallet

- **Apple Wallet:** `.pkpass` (signiert mit Pass Type ID Zertifikat), Typ „storeCard" oder „coupon", mit Barcode (QR),
  Restwert, Gültigkeit. **Aktualisierung per Push** (Apple Web Service), wenn sich der Restwert ändert.
- **Google Wallet:** Generic Pass oder Gift Card Pass über die Google Wallet API („Save to Google Wallet"-Link,
  JWT-signiert), Updates über die API.
- Der Wallet-Pass enthält nur Code/QR und Anzeigewerte. Die Wahrheit liegt immer im Backend.

---

## 5. Administration (Backoffice)

| Bereich | Funktionen |
|---|---|
| **Dashboard** | KPIs: Umsatz verkauft, eingelöst, offene Verbindlichkeit (Float), Breakage-Quote, Top-Hotels, Top-Themen, Conversion, Rückerstattungen. Filter nach Land, Zeitraum, Thema |
| **Gutscheine** | Suche (Code, E-Mail, Bestellnummer), Detail mit Ledger-Historie, Sperren/Entsperren, Gültigkeit verlängern, manuelle Korrektur (4-Augen-Prinzip), PDF neu senden |
| **Bestellungen** | Zahlungsstatus, Rückerstattung (voll/teilweise), Chargebacks |
| **Hotels** | Onboarding-Queue, Freischaltung, Stammdaten, Provisionsmodell, Benutzer, Pausieren, Dokumente |
| **Themengutscheine** | Anlegen mit Name, Beschreibung, Bild, Design/PDF-Vorlage, Preset-Beträge, zugeordnete Hotels (manuell oder per Regel: Tags, Region, Sterne), Verkaufszeitraum, Landingpage-Inhalte |
| **Abrechnung** | Perioden, Abrechnungsläufe (Vorschau → Freigabe → Export/Auszahlung), Belege, Export für Buchhaltung (BMD, DATEV, CSV) |
| **Inhalte / CMS** | Startseite, FAQ, AGB-Versionen, E-Mail-Vorlagen (mehrsprachig: de-AT, de-DE, de-CH, en) |
| **Einstellungen** | Beträge, Min/Max, Gültigkeit je Land, Währungen, Steuersätze, Zahlarten, Limits und Betrugsregeln, Feature-Flags |
| **Benutzer & Rollen** | RBAC, 2FA-Pflicht für Admins, Audit-Log aller Änderungen |
| **Reports** | Exporte (CSV/XLSX), Verbands-Reporting (z. B. Wertschöpfung je Bundesland) |

---

## 6. Systemarchitektur (Vorschlag)

```
┌───────────────────────────────────────────────────────────────────────┐
│ Frontends                                                             │
│  • Shop/Website (Next.js, SSR, SEO, i18n)                             │
│  • Kundenkonto (Teil der Website)                                     │
│  • Hotel-Portal (Next.js, mobil optimiert, QR-Scanner via Kamera)     │
│  • Admin-Backoffice (Next.js)                                         │
│  • App (React Native / Expo) – Phase 2, nutzt dieselbe API            │
└──────────────────────────────┬────────────────────────────────────────┘
                               │ REST/JSON (OpenAPI) + Auth (OIDC/JWT)
┌──────────────────────────────▼────────────────────────────────────────┐
│ Backend (modularer Monolith, TypeScript/NestJS)                       │
│  Module: Catalog · Orders · Payments · Vouchers · Ledger · Redemption │
│          Hotels · Settlement · Transfers/Swap · Wallet · Documents    │
│          Notifications · Admin · Audit · Reporting                    │
└───────┬─────────────┬─────────────┬─────────────┬────────────────────┘
        │             │             │             │
   PostgreSQL     Redis/Queue    Object Storage   Externe Dienste
   (Ledger,       (BullMQ:       (PDFs, Bilder)   • Payment PSP (Stripe/Adyen)
    Stammdaten)    Mails, PDFs,                   • Apple/Google Wallet
                   Wallet-Push,                   • E-Mail (Postmark/SES)
                   Abrechnung)                    • KYB / IBAN-Check
```

**Grundprinzipien:**

1. **Doppelte Buchführung im Ledger:** Jeder Gutscheinwert ist eine Summe von Buchungen (Kauf, Einlösung,
   Storno, Rückerstattung, Verfall, Tausch). Kein „Saldo-Feld", das direkt überschrieben wird. Prüfbar und revisionssicher.
2. **Idempotenz:** Zahlungs-Webhooks und Einlösungen mit Idempotency-Key, damit keine Doppelbuchungen entstehen.
3. **Nebenläufigkeit:** Einlösung mit Zeilensperre bzw. optimistischem Locking, damit ein Gutschein nicht parallel
   in zwei Hotels eingelöst wird.
4. **Beträge in Minor Units** (Cent/Rappen) als Integer, Währung immer mitführen.
5. **Mandanten-/Länderfähigkeit:** Land, Währung, Steuer, Gültigkeit, Sprache als Konfiguration.
6. **Security by Design:** OWASP ASVS Level 2, Rate-Limits für Code-Abfragen (Brute-Force-Schutz), PIN-Hashing, 2FA für
   Hotels und Admins, Audit-Log, Verschlüsselung at rest, Hosting in der EU.

---

## 7. Datenmodell (Kern)

| Entität | Wichtige Felder |
|---|---|
| `User` | id, email, name, locale, country, roles[], 2fa, createdAt |
| `Hotel` | id, name, legalName, uid/vat, country, address, geo, stars, tags[], status, payoutAccount (IBAN/BIC), currency, commissionPlanId, memberAssociation (z. B. ÖHV-Nr.) |
| `HotelUser` | hotelId, userId, role (OWNER, FRONTDESK, ACCOUNTING) |
| `Theme` | id, slug, name (i18n), description, image, pdfTemplateId, presetAmounts[], hotelSelectionRule, salesFrom/To, active |
| `Product` | id, type (VALUE, THEME), themeId?, currency, minAmount, maxAmount, presets[] |
| `Order` | id, buyerId?, email, items[], total, currency, paymentStatus, pspReference, createdAt |
| `Voucher` | id, codeHash, codeLast4, pinHash, currency, initialAmount, status (ACTIVE, BLOCKED, REDEEMED, EXPIRED, REFUNDED, TRANSFERRED), themeId?, ownerId?, validUntil, orderId, designId, message |
| `LedgerEntry` | id, voucherId, type (ISSUE, REDEEM, REDEEM_REVERSAL, HOLD, HOLD_RELEASE, REFUND, EXPIRE, TRANSFER_OUT, TRANSFER_IN), amount (±), hotelId?, settlementId?, createdBy, createdAt, idempotencyKey |
| `Redemption` | id, voucherId, hotelId, amount, status (HELD, CAPTURED, REVERSED), reference (Buchungsnr.), createdBy |
| `CommissionPlan` | id, percent, fixedFee, validFrom/To, scope (hotel/theme/global) |
| `Settlement` | id, hotelId, periodFrom/To, grossRedeemed, commission, vatOnCommission, payoutAmount, status (DRAFT, APPROVED, PAID), documents |
| `Transfer` | id, voucherId, fromUserId, toEmail/toUserId, status, newVoucherId |
| `SwapOffer` | id, offeredVoucherId, wantedCriteria, counterVoucherId?, status, expiresAt |
| `WalletPass` | voucherId, platform (APPLE/GOOGLE), serial, deviceRegistrations[], lastPushedAt |
| `AuditLog` | actor, action, entity, before, after, ip, timestamp |

---

## 8. Geschäftsmodell und Kennzahlen (Planungsparameter, nicht verifiziert)

Die folgenden Werte sind **Annahmen zur Modellierung** und müssen durch Marktvergleich bzw. Mitgliederbefragung
validiert werden:

- Provision: konfigurierbar. Als Diskussionsbasis eine Spanne von z. B. 8–15 %, gestaffelt (Verbandsmitglieder niedriger).
- Zahlungsgebühren (PSP): abhängig von Zahlart und Volumen, laut aktuellen Konditionen des gewählten PSP.
- Zinsertrag auf den Float (vereinnahmt, noch nicht eingelöst): **nur zulässig, wenn regulatorisch abgesichert**
  (bei E-Geld-Modellen meist Treuhand- bzw. Sicherungspflicht).
- KPIs: GMV verkauft, Einlösequote nach 12/24/36 Monaten, durchschnittlicher Gutscheinwert, Anteil Neugäste
  (Befragung beim Check-in), Zeit bis zur Auszahlung, Anzahl aktiver Hotels je Region.

---

## 9. Roadmap

| Phase | Inhalt | Ergebnis |
|---|---|---|
| **0 – Klärung (4–6 Wochen)** | Rechtsgutachten (Zahlungsdienste, AGB, USt), PSP-Auswahl, Marke, Betreibergesellschaft, Pilotregion | Go/No-Go, Betreibermodell |
| **1 – MVP (ca. 3–4 Monate)** | Shop (EUR, AT), Wertgutschein frei/Preset, PDF + E-Mail, Kundenkonto, Hotel-Portal (Einlösen, Teilbetrag), Admin (Hotels freischalten, Gutscheine, Einstellungen), monatliche Abrechnung mit Export, Apple/Google Wallet | Pilot mit 20–50 Hotels |
| **2 – Ausbau** | Themengutscheine mit Landingpages, Übertragen/Verschenken, DE + CH (CHF, TWINT), Reservierung/Hold, automatisierte Auszahlung, Wallet-Push-Updates | DACH-Rollout |
| **3 – Skalierung** | Tauschbörse, native App, PMS-Schnittstellen, B2B/Firmengutscheine (Mitarbeiterincentives), Hotel-Shop-in-Shop, Partnerverbände | Marktposition |

---

## 10. Offene Entscheidungen

1. **Betreibermodell:** Verband (ÖHV-Tochter), Kooperation mit einem bestehenden Anbieter oder Joint Venture mit
   Partnerverbänden in DE und CH?
2. **Regulatorik:** begrenztes Netz oder lizenzierter Partner? (bestimmt Ledger- und Kontenmodell)
3. **Wer ist Gutscheinaussteller** im steuerlichen Sinn: Plattform oder Hotels (Vermittlungsmodell)?
4. **Gültigkeit** je Land (Empfehlung: AT ≥ 5 Jahre oder unbefristet, DE gesetzliche 3 Jahre, CH ≥ 5 Jahre)?
5. **Provisionsmodell** und Mitgliedsvorteil.
6. **Teilnahmeregeln** für Hotels (nur Mitglieder? Mindestqualität? Blackout-Dates erlaubt?).

---

*Rechtlicher Hinweis: Die rechtlichen und steuerlichen Ausführungen sind eine fachliche Orientierung auf Basis
öffentlich zugänglicher Quellen (Stand Dezember 2026) und ersetzen keine Rechts- oder Steuerberatung.*
