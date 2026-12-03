# Prompt für die Programmierung (KI-Coding-Assistent / Entwicklungsteam)

> Verwendung: Den **Master-Prompt** einmal zu Beginn übergeben. Danach die **Phasen-Prompts** einzeln und nacheinander
> verwenden. Jede Phase wird abgeschlossen (Tests grün, Review), bevor die nächste startet.
> Konzept und Anforderungen liegen im selben Ordner: `KONZEPT.md`, `ANFORDERUNGEN.md`.

---

## Master-Prompt

```text
Du bist Senior-Software-Architekt und Full-Stack-Entwickler. Baue eine produktionsreife Web-Plattform für den
Verkauf und die Einlösung von Hotel-Wertgutscheinen im DACH-Raum. Lies zuerst KONZEPT.md und ANFORDERUNGEN.md in
diesem Ordner vollständig. Sie sind die verbindliche Spezifikation. Wo sie offen sind, triff eine begründete
Annahme und dokumentiere sie als ADR in docs/adr/.

KONTEXT
- Endkunden kaufen online Wertgutscheine (freier Betrag oder Presets) oder Themengutscheine, bezahlen per PSP und
  erhalten ein Print-at-Home-PDF per E-Mail, eine Online-Ansicht und einen Apple/Google-Wallet-Pass.
- Teilnehmende Hotels werden von Admins freigeschaltet, lösen Gutscheine (voll oder teilweise) im Hotel-Portal ein
  und erhalten periodisch den eingelösten Betrag abzüglich Provision ausbezahlt.
- Kunden haben ein Konto mit ihren Gutscheinen, können sie übertragen und (später) wertgleich tauschen.
- Admin-Backoffice für Einstellungen, Hotels, Gutscheine, Themen, Provisionen, Abrechnungen, Reports, Audit.

TECH-STACK (verbindlich, außer du begründest eine Abweichung in einem ADR)
- Monorepo mit pnpm + Turborepo, TypeScript strict überall.
- apps/api: NestJS, REST + OpenAPI (generiert), Zod oder class-validator für Validierung.
- apps/web: Next.js (App Router) für Shop + Kundenkonto, i18n (de-AT, de-DE, de-CH, en).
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
3. Einlösung, Storno, Hold, Übertragung und Tausch laufen in einer DB-Transaktion mit SELECT ... FOR UPDATE auf
   den Gutschein. Ein Restwert < 0 ist unmöglich (zusätzlich CHECK-Constraint).
4. Alle wertverändernden Endpunkte und PSP-Webhooks sind idempotent (Idempotency-Key, Unique-Constraint).
5. Gutscheine werden erst nach bestätigter Zahlung (Webhook) ausgestellt, nie auf Basis des Client-Redirects.
6. Codes: kryptografisch zufällig, ≥ 60 Bit, Alphabet ohne verwechselbare Zeichen, Format XX-XXXX-XXXX-XXXX.
   In der DB nur HMAC-Hash + letzte 4 Zeichen. PIN gehasht (argon2). Rate-Limiting und Sperre nach Fehlversuchen.
7. Das Hotel-Portal zeigt niemals personenbezogene Daten der Käufer.
8. Jede schreibende Admin- und Hotel-Aktion landet im Audit-Log (actor, action, entity, before/after, ip).
9. Manuelle Korrekturbuchungen brauchen das 4-Augen-Prinzip (Antrag + Freigabe durch zweiten Admin).
10. Länderspezifika (Gültigkeit, Steuersatz, Währung, Sprache, Zahlarten) sind Konfiguration, kein Code.
11. Keine Secrets im Repo. .env.example pflegen.
12. Jede Domänenregel hat Unit-Tests. Kauf, Einlösung, Abrechnung haben E2E-Tests (Playwright).
    Nebenläufigkeit der Einlösung hat einen Integrationstest gegen echtes PostgreSQL.

ARBEITSWEISE
- Arbeite in den unten definierten Phasen. Liefere je Phase: Code, Migrationen, Tests, aktualisierte README und
  OpenAPI-Spezifikation, eine kurze CHANGELOG-Notiz und offene Punkte.
- Halte die Domäne (packages/domain) frei von Infrastruktur. Adapter für PSP, E-Mail, Storage, Wallet und Auszahlung
  hinter Interfaces (Ports & Adapters).
- Seed-Skript mit Demo-Daten: 3 Länder, 15 Hotels (fiktiv), 3 Themen, 50 Gutscheine in verschiedenen Zuständen.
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
- Provisionsberechnung (Prozent + Fix, Gültigkeit, Vorrang Hotel > Thema > global, Rundung kaufmännisch auf Cent),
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
- Akzeptanzkriterium AK-1 aus ANFORDERUNGEN.md als E2E-Test.
```

### Phase 3 – Hotel-Portal und Einlösung

```text
Phase 3: Implementiere Hotel-Registrierung, Admin-Freischaltung (Statusmaschine ENTWURF → IN_PRÜFUNG → AKTIV ↔
PAUSIERT → GEKÜNDIGT) und das Hotel-Portal (apps/hotel).
- Hotel-Benutzer mit Rollen, 2FA für Owner/Buchhaltung.
- Gutschein prüfen (QR-Scan per Kamera mit z. B. @zxing/browser, Code-Eingabe), Einlösen voll/teilweise mit PIN und
  Buchungsnummer, Storno im Zeitfenster, Rate-Limits und Fehlversuchssperre.
- Währungsbindung prüfen (EUR-Gutschein nur bei EUR-Hotel).
- E-Mail an Gutscheininhaber:in mit neuem Restwert.
- AK-2 und AK-3 als Tests (AK-3 als Integrationstest mit parallelen Transaktionen).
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
- Dashboard-KPIs (verkauft, eingelöst, offener Float, Breakage, nach Land/Thema/Zeitraum).
- Hotels (Queue, Freischaltung, Provisionsmodell), Gutscheine (Suche, Ledger, Sperren, Verlängern, Korrektur mit
  4-Augen-Prinzip), Bestellungen (Refund, Chargeback), Einstellungen, Benutzer/Rollen, Audit-Log.
- Abrechnungslauf: Vorschau → Freigabe → Belege (Abrechnung + Provisionsrechnung als PDF) → Export SEPA pain.001,
  CSV, BMD/DATEV-kompatibel. Status DRAFT → APPROVED → PAID.
- Reconciliation-Job: Ledger-Summen und materialisierte Salden vergleichen, Abweichungen alarmieren.
- AK-4 als Test.
```

### Phase 6 – Themengutscheine, Übertragung, Tausch

```text
Phase 6: Implementiere
- Themengutscheine: CRUD im Admin, Hotelzuordnung manuell oder regelbasiert (Tags, Region, Sterne), eigene PDF-
  Vorlage, Landingpage im Shop, Einlösung nur in zugeordneten Hotels.
- Übertragung: alter Code wird ungültig, neuer Code wird ausgestellt, Ledger TRANSFER_OUT/TRANSFER_IN, E-Mail an
  Empfänger:in mit Annahme-Link. AK-5 als Test.
- Tauschbörse: SwapOffer (biete/suche), Gegenangebot, beidseitige Bestätigung, atomare Ausführung in einer
  Transaktion, nur wertgleich, kein Geldfluss. AK-6 als Test.
```

### Phase 7 – Härtung und Go-Live-Vorbereitung

```text
Phase 7: Security-Review nach OWASP ASVS L2, Lasttest (k6) für Einlösung und Checkout mit 20× Normallast,
Barrierefreiheitsprüfung (axe + manuelle Checkliste), Observability (strukturierte Logs, Metriken, Alerts,
Fehler-Tracking), Backup/Restore-Test, Betriebshandbuch (Runbook) und Go-Live-Checkliste.
```

---

## Hinweise für die Projektleitung

- **Vor Phase 2** müssen die regulatorische Entscheidung (begrenztes Netz oder lizenzierter Partner) und der PSP
  feststehen. Siehe KONZEPT.md, Abschnitte 2.4 und 10.
- **Vor Go-Live:** AGB/Partnervertrag juristisch prüfen (Gültigkeit je Land, Widerruf, Datenschutz),
  Steuerberatung zur Aussteller- und Vermittlerkonstellation, Pentest durch Dritte.
- Für die App (React Native/Expo) wird dieselbe API genutzt. Sie wird erst nach Phase 6 angegangen, weil Web und
  Wallet den Großteil des Nutzens bereits abdecken.
