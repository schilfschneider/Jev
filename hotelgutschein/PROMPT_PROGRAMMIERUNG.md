# Prompt für die Programmierung (KI-Coding-Assistent / Entwicklungsteam)

> Verwendung: Den **Master-Prompt** einmal zu Beginn übergeben. Danach die **Phasen-Prompts** einzeln und nacheinander
> verwenden. Jede Phase wird abgeschlossen (Tests grün, Review), bevor die nächste startet.
> Konzept und Anforderungen liegen im selben Ordner: `KONZEPT.md`, `ANFORDERUNGEN.md`.

---

## Master-Prompt

```text
Du bist Senior-Software-Architekt und Full-Stack-Entwickler. Baue „MeinHotel Gutschein", eine produktionsreife Web-Plattform für den
Verkauf und die Einlösung von Hotel-Wertgutscheinen in Österreich und Deutschland (nur EUR). Lies zuerst KONZEPT.md und ANFORDERUNGEN.md in
diesem Ordner vollständig. Sie sind die verbindliche Spezifikation. Wo sie offen sind, triff eine begründete
Annahme und dokumentiere sie als ADR in docs/adr/.

KONTEXT
- Grundprinzip: Ein Wertgutschein wird gekauft und in EINEM Hotel eingelöst. Das Hotel wählt der Gast erst bei der
  Einlösung.
- Endkunden kaufen online Wertgutscheine (freier Betrag oder Presets) oder Themengutscheine, bezahlen per PSP und
  erhalten ein Print-at-Home-PDF per E-Mail, eine Online-Ansicht und einen Apple/Google-Wallet-Pass.
- Ein neuer Gutschein ist OFFEN: einlösbar bei allen aktiven Partnerhotels in AT und DE.
- Mit der ersten erfolgreichen Einlösung (voll oder teilweise) wird er an dieses Hotel GEBUNDEN. Der Restwert bleibt
  bestehen, ist aber nur noch in diesem Hotel einlösbar.
- Die Bindung wird automatisch gelöst bei Storno der einzigen Einlösung, bei Kündigung des Hotels und bei einer
  Hotelpause über der konfigurierten Frist (Standard 6 Monate). Ein Admin kann sie mit Begründung manuell lösen.
- Teilnehmende Hotels werden von Admins freigeschaltet, lösen Gutscheine im Hotel-Portal ein und erhalten
  periodisch den eingelösten Betrag abzüglich Provision ausbezahlt.
- Kunden haben ein Konto mit ihren Gutscheinen, können sie übertragen und (später) wertgleich tauschen.
- Betreiberin und Ausstellerin der Gutscheine ist eine eigenständige österreichische GmbH (nicht die ÖHV).
  Hotels sind Akzeptanzpartner: Sie lösen ein und erhalten von der GmbH den Betrag abzüglich Provision.
- Provision: Standard 11 %, ÖHV-Mitglieder 9 % (als Seed-Daten und Default-Konfiguration).
- Regulatorisch ein begrenztes Netz: Kontingent aktiver Partnerhotels je Land (Default AT 500, Warteliste),
  Einlösung nur für Hotelleistungen (Bestätigung je Einlösung), Überwachung des 12-Monats-Volumens gegen 1 Mio. EUR.
- Hotel-Teilnahme: Bewerbung offen für alle → Vorabprüfung (Checkliste) → Partnervereinbarung (digital signiert,
  versioniert) → Freischaltung. Kündigung durch beide Seiten mit Stichtag; danach werden gebundene Restwerte
  freigegeben.
- Einlösung vor Ort (QR/Code + PIN) ODER bei Buchung (Code + PIN per Telefon/E-Mail/Einlöse-Link, Buchungsnummer +
  Anreisedatum). Bei Buchungsstorno bucht das Hotel ganz oder teilweise auf den Gutschein zurück; bereits
  abgerechnete Beträge werden in der nächsten Abrechnung verrechnet.
- Provision: Standard, Provisionsgruppen (z. B. „ÖHV-Mitglied") und hotelindividuelle Konditionen, jeweils mit
  Gültigkeit, optional Fixgebühr und Staffel. Vorrang Hotel > Gruppe > Standard, maßgeblich ist der Einlösetag.
- Käuferrabatte: Bestimmte Käufergruppen kaufen über Rabattcode oder Rabatt-Link günstiger. Die Kampagnen sind
  individuell gestaffelt (nach Bestellwert oder Menge), mit Limits, Budget, Zugangsregeln und Co-Finanzierung.
  Der Gutscheinwert bleibt voll, nur der Kaufpreis sinkt. Der Rabatt hat keinen Einfluss auf die Hotel-Auszahlung.
- Admin-Backoffice für Einstellungen, Hotels, Gutscheine, Themen, Provisionen, Rabattkampagnen, Abrechnungen,
  Reports, Audit.

TECH-STACK (verbindlich, außer du begründest eine Abweichung in einem ADR)
- Monorepo mit pnpm + Turborepo, TypeScript strict überall.
- apps/api: NestJS, REST + OpenAPI (generiert), Zod oder class-validator für Validierung.
- apps/web: Next.js (App Router) für Shop, Hotelsuche und Kundenkonto, i18n (de-AT, de-DE, später en).
- apps/hotel: Next.js Hotel-Portal (mobil-first, QR-Scan per Browser-Kamera).
- apps/admin: Next.js Backoffice.
- packages/domain: reine Domänenlogik (Ledger, Gutschein, Einlösung, Provision, Abrechnung) ohne Framework-
  Abhängigkeit, vollständig unit-getestet.
- packages/ui: gemeinsame Komponenten (barrierefrei, WCAG 2.1 AA), Tailwind.
- PostgreSQL 16 mit Prisma (oder Drizzle), Migrationen versioniert. Redis + BullMQ für Jobs.
- Object Storage S3-kompatibel (EU-Region) für PDFs und Bilder.
- PDF-Erzeugung serverseitig (z. B. Playwright/Chromium HTML→PDF oder pdf-lib), QR mit signiertem Token.
- Wallet: Apple PassKit (.pkpass signieren, Web Service für Updates) und Google Wallet API (JWT "Save"-Link).
- Payment: PSP-Adapter-Interface, erste Implementierung Stripe (Payment Intents, Webhooks). Adyen muss später
  ohne Domänenänderung anbindbar sein.
- Auth: Keycloak, Auth.js oder Lucia: Sessions für Web, 2FA (TOTP) für Hotel-Owner, Finance und Admin, RBAC.
- E-Mail: Adapter (SMTP/Postmark/SES), Vorlagen mehrsprachig (MJML oder React Email).
- Docker Compose für lokale Entwicklung, GitHub Actions CI (Lint, Typecheck, Tests, Build).

NICHT VERHANDELBARE REGELN
1. Geldbeträge nur als Integer in Minor Units (Cent/Rappen) plus ISO-Währung. Niemals Float.
2. Gutscheinwert = Summe der LedgerEntries (append-only). Kein direkt überschreibbares Saldo-Feld. Ein
   materialisierter Saldo ist erlaubt, muss aber in derselben DB-Transaktion wie die Buchung aktualisiert und
   per Reconciliation-Job geprüft werden.
3. Einlösung, Storno, Hold, Übertragung, Bindungsänderung und Tausch laufen in einer DB-Transaktion mit
   SELECT ... FOR UPDATE auf den Gutschein. Ein Restwert < 0 ist unmöglich (zusätzlich CHECK-Constraint). Die
   Bindungsprüfung (boundHotelId IS NULL OR boundHotelId = hotelId) erfolgt innerhalb derselben Transaktion.
4. Alle wertverändernden Endpunkte und PSP-Webhooks sind idempotent (Idempotency-Key, Unique-Constraint).
5. Gutscheine werden erst nach bestätigter Zahlung (Webhook) ausgestellt, nie auf Basis des Client-Redirects.
6. Codes: kryptografisch zufällig, ≥ 60 Bit, Alphabet ohne verwechselbare Zeichen, Format XX-XXXX-XXXX-XXXX.
   In der DB nur HMAC-Hash + letzte 4 Zeichen. PIN gehasht (argon2). Rate-Limiting und Sperre nach Fehlversuchen.
7. Das Hotel-Portal zeigt niemals personenbezogene Daten der Käufer.
8. Jede schreibende Admin- und Hotel-Aktion landet im Audit-Log (actor, action, entity, before/after, ip).
9. Manuelle Korrekturbuchungen brauchen das 4-Augen-Prinzip (Antrag + Freigabe durch zweiten Admin).
10. Länderspezifika AT/DE (Gültigkeit je Käuferland, Steuersätze, Sprache, Zahlarten, Buchhaltungsexport BMD/DATEV)
    sind Konfiguration, kein Code. Die Hotelbindung ist per Einstellung abschaltbar.
13. Jede Einlösung speichert die angewandte Provisionsregel (id + Version) und den Betrag. Spätere
    Konditionsänderungen verändern nie bereits gebuchte oder abgerechnete Provisionen.
14. Jede Bestellung speichert Gutscheinwert, Rabatt und bezahlten Betrag je Position. Der Rabatt wird über die
    Positionen verteilt (Rest-Cent auf die letzte Position), damit Teil-Widerrufe exakt erstattet werden.
    Rabattlimits und Budget-Deckel werden transaktional geprüft (keine Überschreitung durch parallele Bestellungen).
11. Keine Secrets im Repo. .env.example pflegen.
12. Jede Domänenregel hat Unit-Tests. Kauf, Einlösung, Abrechnung haben E2E-Tests (Playwright).
    Nebenläufigkeit der Einlösung hat einen Integrationstest gegen echtes PostgreSQL.

ARBEITSWEISE
- Arbeite in den unten definierten Phasen. Liefere je Phase: Code, Migrationen, Tests, aktualisierte README und
  OpenAPI-Spezifikation, eine kurze CHANGELOG-Notiz und offene Punkte.
- Halte die Domäne (packages/domain) frei von Infrastruktur. Adapter für PSP, E-Mail, Storage, Wallet und Auszahlung
  hinter Interfaces (Ports & Adapters).
- Seed-Skript mit Demo-Daten: 10 fiktive Hotels in AT (davon 6 in der Gruppe „ÖHV-Mitglied", 1 mit individueller
  Kondition), 5 in DE, 3 Rabattkampagnen (offen, Domain-beschränkt, Einzelcodes), 3 Themen, 50 Gutscheine in verschiedenen Zuständen
  (offen, gebunden, eingelöst, abgelaufen, gesperrt).
- Bei Unklarheiten: Annahme treffen, im ADR dokumentieren, weitermachen. Nicht stehen bleiben.
```

---

## Phasen-Prompts

### Phase 1 – Fundament und Domäne

```text
Phase 1: Lege das Monorepo, Docker Compose (Postgres, Redis, MinIO, Mailpit), CI und die Grundstruktur aller Apps an.
Implementiere packages/domain mit:
- Money (Minor Units, Währung, sichere Arithmetik), VoucherCode-Generator, Ledger (Buchungstypen ISSUE, REDEEM,
  REDEEM_REVERSAL, HOLD, HOLD_RELEASE, HOLD_CAPTURE, REFUND, EXPIRE, TRANSFER_OUT, TRANSFER_IN, ADJUSTMENT),
- Voucher-Zustandsmaschine (ACTIVE, BLOCKED, REDEEMED, EXPIRED, REFUNDED, TRANSFERRED) mit erlaubten Übergängen,
- Rückbuchung (REDEEM_REVERSAL) auch nach Abrechnung: erzeugt einen Verrechnungsposten (Betrag und anteilige
  Provision) für die nächste Settlement-Periode; Auszahlung kann negativ werden → Vortrag auf Folgeperiode,
- Hotelbindung als eigene Domänenregel: bind (bei Ersteinlösung), release (Storno der einzigen Einlösung,
  Hotel gekündigt/pausiert > Frist, Admin), Protokoll als VoucherBindingEvent; Rückerstattung nur, wenn nie eingelöst,
- Provisionsauflösung (resolveCommission(hotel, date)): Standard, Gruppen, hotelindividuell, Gültigkeiten,
  Vorrang Hotel > Gruppe > Standard, bei mehreren Gruppen günstigste bzw. Priorität, Staffel nach Jahreseinlösung,
  Fixgebühr; Ergebnis inkl. Begründung (welche Regel, welche Version). Rundung kaufmännisch auf Cent,
- Rabattberechnung (priceOrder(items, campaign, buyer)): Prozent/Fix, Staffel nach Bestellwert oder Menge,
  max. Rabatt je Bestellung, Verteilung auf Positionen, Prüfung von Zeitraum, Themen, Betragsgrenzen, Zugangsregel,
  Limits und Budget (Budget-/Limitprüfung über ein Port-Interface, damit sie transaktional implementiert werden kann),
- Abrechnungsberechnung je Hotel und Periode.
Erstelle das Datenbankschema laut KONZEPT.md Abschnitt 7 inkl. Constraints und Indizes.
Ziel: ≥ 90 % Testabdeckung in packages/domain, Property-based Tests für Ledger-Invarianten (fast-check).
```

### Phase 2 – Kauf und Ausstellung

```text
Phase 2: Implementiere den Shop (apps/web) und die API für Katalog, Warenkorb, Checkout und Bestellungen.
- Betragswahl mit Presets und freiem Betrag (Min/Max/Schrittweite aus Einstellungen), Personalisierung, Gast-Checkout.
- Stripe-Adapter: Payment Intent, Webhook-Endpunkt mit Signaturprüfung, idempotente Verarbeitung.
- Nach Zahlung: Gutschein(e) ausstellen, Ledger ISSUE buchen, Job zur PDF-Erzeugung (A4/A5, QR, Design, Widmung) und
  E-Mail-Versand (Kaufbestätigung, Beleg, Gutschein) anstoßen.
- Online-Ansicht des Gutscheins über signierten Link.
- Rabattcode im Checkout und Rabatt-Links (/r/<slug>, Code bleibt bis Kaufabschluss gesetzt), Anzeige
  Gutscheinwert, Rabatt, Staffel-Hinweis und Zahlbetrag; Zugangsprüfung (E-Mail-Domain mit Bestätigungsmail,
  E-Mail-Liste, Einzelcode); Budget und Limits in derselben Transaktion wie die Bestellanlage reservieren und bei
  Zahlungsabbruch freigeben.
- Refund/Widerruf erstattet den anteilig bezahlten Betrag je Gutschein.
- Akzeptanzkriterien AK-1, AK-8 und AK-9 aus ANFORDERUNGEN.md als Tests (AK-9 mit parallelen Bestellungen).
```

### Phase 3 – Hotel-Portal und Einlösung

```text
Phase 3: Implementiere Hotel-Registrierung, Admin-Freischaltung (Statusmaschine ENTWURF → IN_PRÜFUNG → AKTIV ↔
PAUSIERT → GEKÜNDIGT) und das Hotel-Portal (apps/hotel).
- Hotel-Benutzer mit Rollen, 2FA für Owner/Buchhaltung.
- Gutschein prüfen (QR-Scan per Kamera mit z. B. @zxing/browser, Code-Eingabe), Einlösen voll/teilweise mit PIN und
  Buchungsnummer, Storno im Zeitfenster, Rate-Limits und Fehlversuchssperre.
- Prüfanzeige: Restwert, Gültigkeit, Status, Bindung. Bei Bindung an ein anderes Hotel: „nur in Hotel Y einlösbar",
  Einlösung gesperrt. Bei offenem Gutschein: Bestätigungsdialog „Gutschein wird an Ihr Hotel gebunden".
- E-Mail an Gutscheininhaber:in mit neuem Restwert und Hinweis auf die Hotelbindung.
- Job: bei Hotelkündigung sofort, bei Hotelpause nach Ablauf der Frist alle gebundenen Gutscheine freigeben und
  Inhaber:innen informieren.
- Hotelsuche im Shop („Wo einlösen?": Karte, Filter Land, Bundesland, Sterne, Themen).
- Zwei Einlösewege: vor Ort und bei Buchung (Buchungsnummer + Anreisedatum, optionaler Einlöse-Link des Hotels),
  Rückbuchung bei Buchungsstorno (ganz/teilweise) bis Anreisedatum durch das Hotel.
- Bewerbung, Vorabprüfung, Partnervereinbarung, Kontingent mit Warteliste, Kündigung mit Stichtag und Folgen.
- AK-2, AK-3, AK-3b, AK-10 und AK-11 als Tests (AK-3 als Integrationstest mit parallelen Transaktionen).
```

### Phase 4 – Kundenkonto und Wallet

```text
Phase 4: Implementiere das Kundenkonto (Login, Magic Link, Meine Gutscheine, Gutschein per Code + PIN hinzufügen,
Bestellhistorie, Konto löschen/Export).
Implementiere Wallet:
- Apple: .pkpass erzeugen und signieren (Zertifikate über Konfiguration), PassKit Web Service (Geräte registrieren,
  Updates ausliefern) und APNs-Push bei Restwertänderung.
- Google: Gift-Card- oder Generic-Class/Object anlegen, "Save to Google Wallet"-JWT-Link, Objekt-Update bei Restwertänderung.
Wallet-Adapter hinter Interfaces, im Dev-Modus mit Fake-Implementierung.
```

### Phase 5 – Administration und Abrechnung

```text
Phase 5: Implementiere das Backoffice (apps/admin):
- Dashboard-KPIs (verkauft zu Gutscheinwert und bezahlt, Rabattsumme, eingelöst, Provisionsertrag, Deckungsbeitrag,
  offener Float davon offen/gebunden, Breakage, nach Land, Bundesland, Thema, Provisionsgruppe, Kampagne, Zeitraum).
- Provisionen: Standard, Gruppen (z. B. „ÖHV-Mitglied") mit Mitgliederverwaltung (Mitgliedsnummer, Nachweis,
  geprüft am, gültig bis, jährliche Prüf-Erinnerung, CSV-Abgleich als Vorschlag), hotelindividuelle Konditionen,
  Versionierung, Simulation „Provision für Hotel X am Datum Y", Benachrichtigung der Hotels bei Änderungen.
  Im Hotel-Portal Anzeige der gültigen Provision und ihrer Herkunft. AK-7 als Test.
- Rabattkampagnen: CRUD, Codes/Links/Einzelcodes (CSV), Co-Branding-Landingpage, Margenvorschau mit Warnung bei
  negativem Deckungsbeitrag (Freigabe nur mit Begründung), Auswertung, Co-Finanzierungsabrechnung.
- Hotels (Queue, Freischaltung inkl. VIES-Prüfung, Gruppenzuordnung, Pausieren/Kündigen), Gutscheine (Suche, Ledger,
  Sperren, Verlängern, Bindung lösen, Korrektur mit 4-Augen-Prinzip), Bestellungen (Refund, Chargeback), Einstellungen, Benutzer/Rollen, Audit-Log.
- Abrechnungslauf: Vorschau → Freigabe → Belege (Abrechnung + Provisionsrechnung als PDF) → Export SEPA pain.001,
  CSV, BMD (AT) und DATEV (DE). Provisionsrechnung mit korrekter USt bzw. Reverse-Charge-Vermerk bei grenzüberschreitender
  Abrechnung. Status DRAFT → APPROVED → PAID.
- Reconciliation-Job: Ledger-Summen und materialisierte Salden vergleichen, Abweichungen alarmieren.
- AK-4 als Test.
```

### Phase 6 – Themengutscheine, Übertragung, Tausch

```text
Phase 6: Implementiere
- Themengutscheine: CRUD im Admin, Hotelzuordnung manuell oder regelbasiert (Tags, Region, Sterne), eigene PDF-
  Vorlage, Landingpage im Shop, Einlösung nur in zugeordneten Hotels.
- Übertragung: alter Code wird ungültig, neuer Code wird ausgestellt, Ledger TRANSFER_OUT/TRANSFER_IN, E-Mail an
  Empfänger:in mit Annahme-Link. Die Hotelbindung bleibt erhalten. AK-5 als Test.
- Tauschbörse: SwapOffer (biete z. B. gebundenen Restwert Hotel A, suche Hotel/Region/Thema/Stückelung), Gegenangebot,
  beidseitige Bestätigung, atomare Ausführung in einer Transaktion, Bindungen werden mitgetauscht, nur wertgleich,
  kein Geldfluss. AK-6 als Test.
```

### Phase 7 – Härtung und Go-Live-Vorbereitung

```text
Phase 7: Security-Review nach OWASP ASVS L2, Lasttest (k6) für Einlösung und Checkout mit 20× Normallast,
Barrierefreiheitsprüfung (axe + manuelle Checkliste), Observability (strukturierte Logs, Metriken, Alerts,
Fehler-Tracking), Backup/Restore-Test, Betriebshandbuch (Runbook) und Go-Live-Checkliste.
```

---

## Hinweise für die Projektleitung

- **Vor Phase 2** müssen die regulatorische Entscheidung für AT und DE (begrenztes Netz oder lizenzierter Partner) und
  der PSP feststehen. Siehe KONZEPT.md, Abschnitte 2.3 und 10.
- Pilot zuerst mit österreichischen Hotels, deutsche Hotels ab Phase 2 der Roadmap (KONZEPT.md Abschnitt 9).
- **Vor Go-Live:** AGB/Partnervertrag juristisch prüfen (Gültigkeit je Käuferland, Hotelbindung des Restwerts, Widerruf, Datenschutz),
  Steuerberatung zur Aussteller- und Vermittlerkonstellation, Pentest durch Dritte.
- Für die App (React Native/Expo) wird dieselbe API genutzt. Sie wird erst nach Phase 6 angegangen, weil Web und
  Wallet den Großteil des Nutzens bereits abdecken.
