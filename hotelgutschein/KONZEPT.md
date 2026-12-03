# Hotelgutschein-Plattform Österreich & Deutschland – Grundkonzept

> Arbeitstitel: **„HotelWert"** (Platzhalter, Marke noch festzulegen)
> Stand: 3. Dezember 2026 · Version 0.2 (Fokus AT + DE, Einlösung in einem Hotel)
> Zielgruppe: ÖHV-Mitglieder (Geschäftsführung, Eigentümer, Führungskräfte), Projektteam, Stakeholder aus Politik und Partnerverbänden

---

## 1. Executive Summary

Eine Online-Plattform (Web, später App) verkauft **Hotel-Wertgutscheine in Euro** für teilnehmende Hotels in
**Österreich und Deutschland**.

**Das Grundprinzip in einem Satz:** *Ein Wertgutschein wird gekauft, der Gast wählt das Hotel erst bei der Einlösung,
und der Gutschein wird in diesem einen Hotel eingelöst.*

- Käufer wählen einen freien oder vordefinierten Betrag, optional ein Motiv oder Thema, und bezahlen online.
- Sie erhalten sofort einen **Print-at-Home-Gutschein (PDF)** per E-Mail, eine **Online-Ansicht** im Kundenkonto und
  einen **Wallet-Pass** (Apple Wallet / Google Wallet).
- Bis zur ersten Einlösung ist der Gutschein bei **allen teilnehmenden Hotels in AT und DE** gültig.
- Mit der **ersten Einlösung wird der Gutschein an dieses Hotel gebunden**. Gibt der Gast weniger aus, bleibt der
  **Restwert** auf dem Gutschein und kann beim nächsten Besuch **im selben Hotel** eingelöst werden.
- Das Hotel erhält den eingelösten Betrag **abzüglich Provision** periodisch überwiesen.
- Die Administration schaltet Hotels frei, steuert alle Einstellungen, erstellt Themengutscheine und hat
  Listen und Kennzahlen im Blick.
- Kunden sehen ihre Gutscheine im Login, können sie verschenken/übertragen und untereinander tauschen.

**Strategischer Nutzen für die Hotellerie:**

- Eigener Vertriebskanal der Branche mit planbarer, transparenter Provision.
- Vorauszahlung durch den Kunden. Das Geld fließt erst bei der Einlösung an das Hotel, das Hotel trägt also kein
  Vorleistungsrisiko.
- Neukundengewinnung: Gutscheine werden verschenkt, Beschenkte wählen „ihr" Hotel aktiv aus der Plattform.
- Durch die Hotelbindung ab der Ersteinlösung entsteht beim Restwert ein **Wiederkehranreiz** für dasselbe Haus.
- Eine Verbandslösung (ÖHV, gegebenenfalls mit einem deutschen Partnerverband) stärkt die Verhandlungsposition
  gegenüber großen Gutscheinplattformen.

---

## 2. Hintergrundwissen: was Betriebe und Politik wissen sollten

### 2.1 Gültigkeitsdauer und Verjährung

| Land | Grundregel | Quelle |
|---|---|---|
| **Österreich** | Allgemeine Verjährung 30 Jahre. Eine einseitige Befristung von Wertgutscheinen in AGB auf **2 Jahre oder weniger** sah der OGH als **gröblich benachteiligend** an (u. a. OGH 7 Ob 22/12d). Bei Paylife-Gutscheinkarten wurde eine Frist von 12 Monaten als unzulässig beurteilt (OGH 4 Ob 232/22d). Längere Fristen wurden im Einzelfall akzeptiert (z. B. 5 Jahre bei Reisegutscheinen). | [WKO](https://www.wko.at/vertragsrecht/gutscheine-befristung), [OGH 7 Ob 22/12d](https://verbraucherrecht.at/system/files/typo3/OGH_28.06.2012_7_Ob_22_12d.pdf), [VKI](https://vki.at/system/files/2023-06/2023-06-01_PA_Paylife_Gutscheinkarten_OGH.pdf) |
| **Deutschland** | Regelverjährung **3 Jahre ab Ende des Kaufjahres** (§§ 195, 199 BGB). Kürzere Befristungen in AGB sind regelmäßig angreifbar. | [§ 195 BGB](https://www.gesetze-im-internet.de/bgb/__195.html) |

**Konsequenz für das System:** Die Gültigkeit ist **je Land konfigurierbar**. Bei Verbraucherverträgen gilt in der Regel
der Verbraucherschutz des Wohnsitzlandes der Käufer:innen (Art. 6 Rom-I-VO). Die Plattform ordnet daher jedem Gutschein das
**Käuferland** zu. **Empfehlung:** In den AGB keine kurze Befristung. Für AT-Käufer:innen gilt die lange Verjährung,
für DE-Käufer:innen die gesetzlichen 3 Jahre ab Jahresende. Ein juristisches AGB-Review vor dem Go-Live ist Pflicht.

**Hotelbindung und Restwert:** Die Bindung des Restwerts an das Hotel der Ersteinlösung muss in den AGB **klar und
vorab** kommuniziert werden (Checkout, PDF, Einlöse-Bestätigung). Scheidet das gebundene Hotel aus der Plattform aus,
schließt es oder pausiert es länger als z. B. 6 Monate, wird der **Restwert automatisch wieder für alle Hotels
freigegeben**. Das ist verbraucherfreundlich und reduziert das Klagsrisiko.

### 2.2 Umsatzsteuer: Mehrzweckgutschein

Seit der EU-Gutscheinrichtlinie (RL (EU) 2016/1065) gilt: Bei einem **Mehrzweckgutschein** ist bei der Ausgabe nur
der Wert bekannt, nicht aber Leistung, Ort und Steuersatz. Die Umsatzsteuer entsteht deshalb erst **bei der Einlösung**
durch das Hotel. Ein Wertgutschein, der bei Hotels in zwei Ländern und für Leistungen mit unterschiedlichen
Steuersätzen einlösbar ist, ist eindeutig ein Mehrzweckgutschein.
Quellen: [WKO](https://www.wko.at/steuern/umsatzsteuerliche-behandlung-von-gutscheinen),
[IHK Köln](https://www.ihk.de/koeln/hauptnavigation/recht-steuern/steuern/gutscheine-im-umsatzsteuerrecht-5104148),
[KPMG 06/2024](https://kpmg.com/at/de/media/newsletter/tax-news/2024/06/tn-ust-behandlung-von-gutscheinen.html);
für DE Abschnitt 3.17 UStAE bzw. § 3 Abs. 13–15 UStG.

- Das **Hotel versteuert die tatsächliche Leistung** bei Einlösung nach den Regeln seines Landes:
  - **AT:** Beherbergung 10 % (§ 10 Abs. 2 UStG 1994), sonst je nach Leistung (z. B. Getränke 20 %).
  - **DE:** Übernachtung 7 %, Speisen in der Gastronomie seit 1. 1. 2026 dauerhaft 7 %, Getränke 19 %
    ([IHK Dresden](https://www.ihk.de/dresden/servicenavigation/presse-publikationen/meldungen/dauerhafte-steuersenkung-auf-speisen-seit-1-januar-in-kraft-6929266),
    [Grant Thornton](https://www.grantthornton.de/themen/2025/gastronomie-ab-2026-7-prozent-fuer-speisen-19-prozent-fuer-getraenke/)).
- Die **Provision** der Plattform ist eine eigene, steuerpflichtige Dienstleistung an das Hotel. Wenn ein
  österreichischer Betreiber ein deutsches Hotel abrechnet, ist das eine grenzüberschreitende B2B-Leistung
  (Reverse Charge).
- Die Vermittlerkonstellation (wer ist Aussteller des Gutscheins?) muss die Steuerberatung festlegen. Je nach
  Vertragsgestaltung kann beim Vermittler Umsatzsteuer anfallen
  ([iww.de](https://www.iww.de/astw/umsatzsteuer/gestaltung-umsatzsteuer-bei-vermittlung-von-mehrzweckgutscheinen-f174470)).

### 2.3 Zahlungsdiensterecht: der kritische Punkt

Der Gutschein ist bis zur Ersteinlösung bei **vielen unabhängigen Hotels** einlösbar. Damit kann er
aufsichtsrechtlich als Zahlungsinstrument bzw. E-Geld gelten. Die PSD2 ist in **AT durch das ZaDiG 2018 und das E-Geldgesetz 2010** umgesetzt,
in **DE durch das ZAG**. Die Ausnahme für **„begrenzte Netze"** greift nur unter engen Voraussetzungen, etwa für ein
Geschäft, eine Kette oder eine sehr begrenzte Auswahl an Waren und Dienstleistungen. Ab **1 Mio. EUR Zahlungsvolumen in 12 Monaten**
besteht eine Anzeigepflicht bei **FMA** bzw. **BaFin**. Die BaFin legt die Ausnahme traditionell eher streng aus.
Quellen: [FMA – vom ZaDiG 2018 ausgenommene Dienste](https://www.fma.gv.at/en/financial-service-providers/payment-institutions/services-exempted-from-the-scope-of-zadig-2018/),
[EBA-Leitlinien EBA/GL/2022/02](https://www.eba.europa.eu/eba-response/26986),
[CMS zur BaFin-Praxis](https://cms.law/en/deu/legal-updates/psd-2-will-electronic-vouchers-loyalty-schemes-fuel-and-store-cards-require-a-licence-under-the-german-payment-services-act-in-future),
[Bird & Bird zur BaFin-Verwaltungspraxis](https://www.twobirds.com/en/insights/2022/germany/bafin-announces-change-in-administrative-practice).

**Empfehlung:** Vor dem Projektstart ein Rechtsgutachten für AT und DE einholen. Mögliche Wege:

1. **Begrenztes Netz:** Nur Beherbergungs- und Hotelleistungen, Hotels vertraglich an eine Partnerorganisation
   gebunden (z. B. Verbandsmitgliedschaft), Anzeige an FMA und BaFin.
2. **Kooperation mit einem lizenzierten E-Geld- oder Zahlungsinstitut** (White-Label). Das ist regulatorisch am
   sichersten, verursacht aber laufende Kosten.

Die Architektur bleibt so **modular**, dass ein lizenzierter Partner Gutschein-Ledger und Treuhandkonto übernehmen kann.

### 2.4 Weitere Rahmenbedingungen

- **DSGVO:** Datenminimierung (Hotels sehen keine Käuferdaten), Auftragsverarbeitungsverträge, Hosting in der EU.
- **Barrierefreiheit:** BaFG (AT) und BFSG (DE) setzen den European Accessibility Act um und gelten seit 28.06.2025
  für E-Commerce. Die Plattform muss WCAG 2.1 AA erfüllen.
- **Fernabsatz:** 14 Tage Widerrufsrecht; Rückerstattung nur für nicht eingelöste Gutscheine.
- **Aufbewahrung:**
  - **AT:** 7 Jahre (§ 132 BAO).
  - **DE:** Buchungsbelege seit 1. 1. 2025 8 Jahre, Bücher und Jahresabschlüsse 10 Jahre (§ 147 AO, § 257 HGB;
    Bürokratieentlastungsgesetz IV, [IHK Karlsruhe](https://www.ihk.de/karlsruhe/fachthemen/steuerrecht/aktuelles/neuer-inhalt4-buerokratieentlastungsgesetz-6347138)).
  - Das System bewahrt die Daten **mindestens 10 Jahre** auf.
- **Betrug:** Limits je Kunde, Karte, IP und Tag, 3-D Secure, Sperre bei Chargebacks, Rate-Limits bei Code-Prüfungen.
- **Breakage (nie eingelöste Gutscheine):** Bilanziell eine Verbindlichkeit. In AT ist sie wegen der langen
  Verjährung kaum planbar, in DE frühestens nach 3 Jahren ab Jahresende. Die Verwendung ist vertraglich und steuerlich zu klären.

---

## 3. Rollen und Akteure

| Rolle | Beschreibung |
|---|---|
| **Käufer:in** | Kauft ohne oder mit Konto, verwaltet, verschenkt und tauscht Gutscheine |
| **Beschenkte:r / Inhaber:in** | Erhält den Gutschein (PDF, E-Mail, Wallet), sucht das Hotel aus, löst ein |
| **Hotel (Partner)** | Registriert sich, wird freigeschaltet, löst ein, sieht Abrechnungen. Mehrere Benutzer (Rezeption, Buchhaltung, GF) |
| **Plattform-Admin** | Vollzugriff auf Hotels, Gutscheine, Themen, Provisionen, Auszahlungen, Inhalte und Einstellungen |
| **Support / Finance** | Eingeschränkte Admin-Rollen |
| **Verband (Read-only)** | Reporting-Zugang, z. B. Einlösungen je Bundesland |

---

## 4. Kernprozesse

### 4.1 Gutschein-Lebenszyklus

```
          Kauf + Zahlung bestätigt
                   │
                   ▼
   ┌─────────────────────────────────┐
   │ AKTIV – OFFEN                   │  einlösbar bei ALLEN aktiven Hotels in AT + DE
   └───────────────┬─────────────────┘
                   │ Ersteinlösung in Hotel X (voll oder teilweise)
                   ▼
   ┌─────────────────────────────────┐
   │ AKTIV – GEBUNDEN an Hotel X     │  Restwert nur in Hotel X einlösbar
   └───────┬───────────────┬─────────┘
           │ Restwert = 0  │ Hotel X scheidet aus / pausiert > 6 Monate
           ▼               ▼
      EINGELÖST       zurück zu AKTIV – OFFEN (Restwert wieder für alle Hotels)

  Jederzeit möglich (je nach Regel): GESPERRT · ABGELAUFEN · ERSTATTET (nur wenn noch nie eingelöst)
```

- Wird die **Ersteinlösung storniert** (im Storno-Zeitfenster) und es gibt keine weitere Einlösung, fällt der
  Gutschein auf **AKTIV – OFFEN** zurück.
- Die Hotelbindung ist im Admin als **Einstellung** steuerbar (Standard: an). So kann sie später geändert werden,
  ohne die Software umzubauen.

### 4.2 Kauf

```
Betrag wählen (Preset oder frei) bzw. Themengutschein
  → Personalisierung (Motiv, Widmung, Name Beschenkte:r, Versandzeitpunkt)
  → Checkout (Gast oder Login), Angabe Land (AT/DE) für Rechnung und Gültigkeitsregel
  → Zahlung (Karte mit 3-D Secure, Apple Pay, Google Pay, PayPal; Phase 2: Klarna, SEPA-Lastschrift, österreichische Online-Überweisung (EPS bzw. Nachfolgeverfahren, aktuellen Stand prüfen))
  → Webhook "Zahlung erfolgreich"
  → Gutschein erzeugen: Code + PIN + QR, Status AKTIV-OFFEN, Ledger-Buchung ISSUE
  → E-Mail mit PDF + Wallet-Links (an Käufer:in oder zeitgesteuert an Beschenkte:n)
```

- **Beträge:** Presets (z. B. 50/100/150/200/300/500 €) und ein freier Betrag mit Minimum, Maximum und Schrittweite
  (z. B. 25–2.000 €, Schritte zu 5 €).
- **Währung:** ausschließlich **EUR**.
- **Codes:** kryptografisch zufällig, z. B. `HW-7K3M-Q9XP-2RTD`, plus separate 4-stellige PIN. Der QR-Code enthält nur
  eine signierte Referenz, keinen Wert.

### 4.3 Hotel finden und einlösen

```
Inhaber:in sucht Hotel auf der Plattform ("Wo einlösen?": Karte, Filter Land/Bundesland, Sterne, Themen)
  → bucht DIREKT beim Hotel (Telefon, Website, E-Mail) und gibt an, mit Gutschein zu bezahlen
  → Rezeption scannt QR / gibt Code ein → System zeigt Restwert, Gültigkeit, Status, Bindung
     (bei Bindung an ein anderes Hotel: Hinweis "nur in Hotel Y einlösbar", Einlösung gesperrt)
  → optional Reservierung (Hold) bei Buchung: Betrag wird geblockt, beim Check-out final eingelöst
  → PIN-Eingabe durch Gast, Betrag + Buchungs-/Rechnungsnummer
  → Einlösung (voll oder Teilbetrag) → Bindung an Hotel wird gesetzt
  → Beleg für Hotel + E-Mail an Inhaber:in mit Restwert und Hinweis auf Hotelbindung
```

- Mehrere Gutscheine pro Aufenthalt kombinierbar, sofern sie offen oder an dieses Hotel gebunden sind.
- **Storno** einer Einlösung innerhalb eines Zeitfensters (Standard 24 h) durch das Hotel, danach nur durch den Admin.
- Später: Einlösung per **API/PMS-Schnittstelle**.

### 4.4 Abrechnung und Auszahlung

- Abrechnungsperiode konfigurierbar (Standard: monatlich).
- **Auszahlung = eingelöste Beträge − Provision** (zzgl. USt auf die Provision, gegebenenfalls Reverse Charge).
- Provision je Hotel, Hotelkategorie oder Thema konfigurierbar (Prozent und/oder fix), mit Gültigkeitszeitraum.
- Automatisch erzeugt: Abrechnungsbeleg (Gutschrift) und Provisionsrechnung (PDF).
- Auszahlung per **SEPA-Sammelüberweisung** (pain.001) oder über einen Plattform-Zahlungsdienstleister
  (z. B. Stripe Connect, Adyen for Platforms, Mangopay).
- Export für die Buchhaltung: **BMD (AT)**, **DATEV (DE)**, CSV.

### 4.5 Hotel-Onboarding und Freischaltung

```
Registrierung (Stammdaten, Land AT/DE, UID/USt-IdNr., Firmenbuch/Handelsregister, IBAN, Ansprechpartner,
Bilder, Beschreibung, Themen-Tags, Partnervertrag)
  → automatische Checks (UID über VIES, IBAN-Validierung)
  → Admin prüft und schaltet frei: ENTWURF → IN_PRÜFUNG → AKTIV ↔ PAUSIERT → GEKÜNDIGT
  → Hotel erscheint in der Hotelsuche
```

Optional: Mitgliedsnummer (z. B. ÖHV) für einen Provisionsvorteil.

### 4.6 Kundenkonto, Übertragen und Tauschen

- **Meine Gutscheine:** Restwert, Status (offen oder gebunden an Hotel X), Gültigkeit, Einlösehistorie, PDF, Wallet.
- **Gutschein hinzufügen:** Code + PIN eingeben (z. B. für Beschenkte).
- **Übertragen / Verschenken:** an E-Mail oder Konto. Der alte Code wird ungültig, ein neuer Code wird erzeugt.
  Die Hotelbindung bleibt dabei erhalten.
- **Tauschen (Phase 3):** Durch die Hotelbindung wird Tauschen echt nützlich:
  - **Gebundene Restwerte:** z. B. „80 € Restwert Hotel A (Tirol)" gegen „80 € Restwert Hotel B (Bayern)".
  - **Themengutscheine:** z. B. „Wellness" gegen „Kulinarik".
  - **Stückelung:** z. B. 1 × 200 € gegen 2 × 100 €.

  Regeln: nur **wertgleich**, beidseitige Bestätigung, **atomare Ausführung**, **kein Verkauf gegen Geld** zwischen
  Nutzern (vermeidet Zahlungsdiensterecht, Betrug und Schwarzmarkt).

### 4.7 Wallet

- **Apple Wallet:** `.pkpass` (Typ „storeCard"), QR, Restwert, Gültigkeit, Bindungshinweis; Aktualisierung per Push.
- **Google Wallet:** Gift Card Pass bzw. Generic Pass über die Google Wallet API, Updates über die API.
- Der Pass zeigt nur Anzeigewerte. Maßgeblich ist immer der Stand im Backend.

---

## 5. Administration (Backoffice)

| Bereich | Funktionen |
|---|---|
| **Dashboard** | Verkauft, eingelöst, offene Verbindlichkeit (Float), Anteil gebundener Restwerte, Breakage, Top-Hotels, Top-Themen, Einlösungen je Bundesland AT/DE, Conversion |
| **Gutscheine** | Suche (Code, E-Mail, Bestellnummer), Detail mit Ledger, Sperren, Gültigkeit verlängern, **Bindung manuell lösen**, Korrekturbuchung (4-Augen-Prinzip), PDF neu senden |
| **Bestellungen** | Zahlungsstatus, Rückerstattung, Chargebacks |
| **Hotels** | Onboarding-Queue, Freischaltung, Pausieren mit automatischer Bindungsfreigabe, Provision, Benutzer, Dokumente |
| **Themengutscheine** | Name, Bild, PDF-Design, Presets, zugeordnete Hotels (manuell oder per Regel: Tags, Bundesland, Sterne), Verkaufszeitraum, Landingpage |
| **Abrechnung** | Läufe (Vorschau → Freigabe → Belege → SEPA/Export), BMD/DATEV/CSV |
| **Inhalte** | Texte, FAQ, E-Mail-Vorlagen (de-AT, de-DE, en), AGB-Versionen |
| **Einstellungen** | Beträge, Min/Max, Gültigkeit je Käuferland, **Hotelbindung an/aus**, Freigabefrist bei Hotelpause, Storno-Fenster, Zahlarten, Limits, Feature-Flags |
| **Benutzer & Rollen** | RBAC, 2FA-Pflicht, Audit-Log |
| **Reports** | CSV/XLSX, Verbandsreporting (Wertschöpfung je Bundesland) |

---

## 6. Systemarchitektur (Vorschlag)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Frontends                                                            │
│  • Shop + Hotelsuche + Kundenkonto (Next.js, SSR, SEO, de-AT/de-DE)  │
│  • Hotel-Portal (Next.js, mobil, QR-Scan per Kamera)                 │
│  • Admin-Backoffice (Next.js)                                        │
│  • App (React Native/Expo) – später, gleiche API                     │
└─────────────────────────────┬────────────────────────────────────────┘
                              │ REST/JSON (OpenAPI) + Auth
┌─────────────────────────────▼────────────────────────────────────────┐
│ Backend (modularer Monolith, TypeScript/NestJS)                      │
│  Catalog · Orders · Payments · Vouchers · Ledger · Redemption        │
│  Hotels · Settlement · Transfers/Swap · Wallet · Documents           │
│  Notifications · Admin · Audit · Reporting                           │
└──────┬─────────────┬──────────────┬─────────────┬────────────────────┘
   PostgreSQL     Redis/BullMQ   Object Storage   Externe Dienste
                                  (EU)            PSP · Apple/Google Wallet · E-Mail · VIES
```

**Grundprinzipien:**

1. **Doppelte Buchführung im Ledger:** Der Gutscheinwert ergibt sich aus der Summe der Buchungen (append-only).
2. **Idempotenz** aller Zahlungs-Webhooks und Einlösungen.
3. **Nebenläufigkeit:** Einlösung mit Zeilensperre. Wenn zwei Hotels gleichzeitig einlösen wollen, gewinnt genau eines,
   und der Gutschein wird an dieses gebunden.
4. **Beträge in Cent** als Integer.
5. **Länderregeln als Konfiguration** (Gültigkeit, Steuer, Sprache, Zahlarten).
6. **Security by Design:** OWASP ASVS L2, Rate-Limits, PIN-Hashing, 2FA, Audit-Log, EU-Hosting.

---

## 7. Datenmodell (Kern)

| Entität | Wichtige Felder |
|---|---|
| `User` | id, email, name, locale, country (AT/DE), roles[], 2fa |
| `Hotel` | id, name, legalName, vatId, country (AT/DE), region (Bundesland), address, geo, stars, tags[], status, iban, commissionPlanId, memberNo? |
| `HotelUser` | hotelId, userId, role (OWNER, FRONTDESK, ACCOUNTING) |
| `Theme` | id, slug, name, description, image, pdfTemplateId, presets[], hotelRule, salesFrom/To, active |
| `Order` | id, buyerId?, email, buyerCountry, items[], total, paymentStatus, pspReference |
| `Voucher` | id, codeHash, codeLast4, pinHash, initialAmount, balance (materialisiert), status (ACTIVE, BLOCKED, REDEEMED, EXPIRED, REFUNDED, TRANSFERRED), **boundHotelId?**, **boundAt?**, themeId?, ownerId?, buyerCountry, validUntil?, orderId |
| `LedgerEntry` | id, voucherId, type (ISSUE, REDEEM, REDEEM_REVERSAL, HOLD, HOLD_RELEASE, HOLD_CAPTURE, REFUND, EXPIRE, TRANSFER_OUT, TRANSFER_IN, ADJUSTMENT), amount (±), hotelId?, settlementId?, createdBy, idempotencyKey |
| `VoucherBindingEvent` | voucherId, hotelId, action (BOUND, RELEASED), reason (FIRST_REDEMPTION, REVERSAL, HOTEL_PAUSED, HOTEL_TERMINATED, ADMIN), createdAt |
| `Redemption` | id, voucherId, hotelId, amount, status (HELD, CAPTURED, REVERSED), bookingRef, createdBy |
| `CommissionPlan` | id, percent, fixedFee, validFrom/To, scope |
| `Settlement` | id, hotelId, period, grossRedeemed, commission, vatOnCommission, reverseCharge, payoutAmount, status |
| `Transfer` / `SwapOffer` | wie Konzept 4.6 |
| `WalletPass` | voucherId, platform, serial, registrations[], lastPushedAt |
| `AuditLog` | actor, action, entity, before, after, ip, timestamp |

---

## 8. Geschäftsmodell und Kennzahlen (Planungsannahmen, nicht verifiziert)

- Provision: konfigurierbar. Diskussionsbasis z. B. 8–15 %, Verbandsmitglieder günstiger. Per Marktvergleich bzw.
  Mitgliederbefragung zu validieren.
- PSP-Gebühren: laut Angebot des gewählten Anbieters.
- Erträge auf den Float sind **nur zulässig, wenn regulatorisch abgesichert**.
- KPIs: verkauftes Volumen, Einlösequote nach 12/24/36 Monaten, durchschnittlicher Gutscheinwert, Anteil Restwert-Wiederkehrer,
  Anteil Neugäste (Befragung beim Check-in), Zeit bis zur Auszahlung, aktive Hotels je Bundesland.

---

## 9. Roadmap

| Phase | Inhalt | Ergebnis |
|---|---|---|
| **0 – Klärung (4–6 Wochen)** | Rechtsgutachten AT + DE (Zahlungsdienste, AGB inkl. Hotelbindung, USt), PSP-Auswahl, Marke, Betreibermodell, Partnerverband DE | Go/No-Go |
| **1 – MVP AT (ca. 3–4 Monate)** | Shop, Wertgutschein frei/Preset, PDF + E-Mail, Wallet, Kundenkonto, Hotelsuche, Hotel-Portal (Einlösen, Teilbetrag, Bindung, Storno), Admin, monatliche Abrechnung mit Export | Pilot mit 20–50 österreichischen Hotels |
| **2 – Rollout DE + Ausbau** | Deutsche Hotels, DE-Regeln, DATEV, Themengutscheine, Übertragen, Reservierung (Hold), automatisierte Auszahlung, Wallet-Push | Plattform AT + DE |
| **3 – Skalierung** | Tauschbörse, App, PMS-Schnittstellen, Firmengutscheine | Marktposition |

---

## 10. Offene Entscheidungen

1. **Betreibermodell:** ÖHV-Gesellschaft, gegebenenfalls in Kooperation mit einem deutschen Partnerverband oder einem
   bestehenden Anbieter?
2. **Regulatorik:** begrenztes Netz oder lizenzierter Partner? Diese Frage ist für AT **und** DE separat zu prüfen.
3. **Aussteller im steuerlichen Sinn:** Plattform oder Hotels (Vermittlungsmodell)?
4. **Hotelbindung:** Freigabefrist bei Hotelpause (Vorschlag 6 Monate); soll die Bindung bei Übertragung bestehen bleiben?
5. **Provisionsmodell** und Mitgliedsvorteil.
6. **Teilnahmeregeln** für Hotels (nur Mitglieder? Mindestqualität? Blackout-Dates erlaubt und wie kommuniziert?).

---

*Rechtlicher Hinweis: Die rechtlichen und steuerlichen Ausführungen sind eine fachliche Orientierung auf Basis
öffentlich zugänglicher Quellen (Stand Dezember 2026) und ersetzen keine Rechts- oder Steuerberatung.*
