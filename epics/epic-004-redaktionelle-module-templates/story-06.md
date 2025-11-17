---
title: "Interaktives Modul - Kontaktformular implementieren"
story_key: "EPIC-004-S06"
epic_key: "EPIC-004"
story_points: 7
priority: "Critical"
assignee: "[TBD]"
labels: ["cms", "modules", "forms", "contact"]
---

## User Story

**Als** Redakteur
**möchte ich** ein konfigurierbares Kontaktformular-Modul nutzen können
**damit** ich Formulare für verschiedene Zwecke (Kontakt, Anfragen, etc.) auf Seiten einbinden kann

## Beschreibung

Implementierung des Kontaktformular-Moduls gemäß Anforderungsdokument Abschnitt 2.3.4:

**Kontaktformular**: Konfigurierbares Formular mit Validierung und Spam-Schutz

Das Formular-Modul muss:
- Verschiedene Feldtypen unterstützen (Text, Textarea, E-Mail, Telefon, Checkbox, Radio, Select)
- Validierung für Pflichtfelder und Format-Prüfungen bieten
- Spam-Schutz integrieren (z.B. reCAPTCHA)
- Fehlermeldungen benutzerfreundlich anzeigen
- Erfolgsmeldung nach Absenden zeigen

Typische Formular-Typen (siehe Abschnitt 6.2):
- Kontaktformular (allgemein)
- Produktanfrage-Formular
- Newsletter-Anmeldung
- Karriere-Bewerbungsformular

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt ein Kontaktformular **When** er Felder konfiguriert (Name, E-Mail, Nachricht, etc.) **Then** werden diese Felder im Frontend angezeigt und sind nutzbar
- [ ] **Given** ein Redakteur konfiguriert Pflichtfelder **When** ein Nutzer das Formular ohne Pflichtfelder absendet **Then** werden Fehlermeldungen angezeigt und das Formular wird nicht abgesendet
- [ ] **Given** ein Nutzer füllt ein Formular aus **When** er eine ungültige E-Mail-Adresse eingibt **Then** wird eine Fehlermeldung angezeigt (Format-Validierung)
- [ ] **Given** ein Nutzer sendet ein Formular ab **When** das Formular valide ist **Then** wird Spam-Schutz (z.B. reCAPTCHA) aktiviert vor dem Absenden
- [ ] **Given** ein Nutzer sendet ein valides Formular ab **When** die Absendung erfolgreich war **Then** wird eine Erfolgsmeldung angezeigt
- [ ] **Given** ein Redakteur konfiguriert ein Formular **When** er Empfänger-E-Mail-Adressen definiert **Then** werden Formular-Einreichungen an diese Adressen gesendet (Backend-Verarbeitung)
- [ ] **Given** ein Nutzer sendet ein Formular ab **When** die Absendung erfolgreich war **Then** erhält er eine Bestätigungs-E-Mail (konfigurierbar)
- [ ] **Given** ein Nutzer nutzt Keyboard-Navigation **When** er durch das Formular navigiert **Then** sind alle Felder fokussierbar und Labels korrekt zugeordnet
- [ ] **Given** ein Screen Reader Nutzer **When** er ein Formular nutzt **Then** werden Feldbezeichnungen, Pflichtfelder und Fehlermeldungen korrekt vorgelesen

## Abhängigkeiten

- [ ] EPIC-002 - FirstSpirit CMS Setup & Konfiguration muss abgeschlossen sein
- [ ] Design-Vorgaben für Formular-Felder, Buttons und Fehlermeldungen müssen vorliegen
- [ ] EPIC-007 - Formular-Backend (E-Mail-Versand, Datenverarbeitung) muss parallel entwickelt werden
- [ ] Spam-Schutz-Lösung (reCAPTCHA oder Alternative) muss evaluiert sein
- [ ] DSGVO-konforme Datenspeicherung muss geklärt sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Formular-Verarbeitung: Server-Side (PHP, Node.js) oder Client-Side mit API]
- [ ] [TBD - Spam-Schutz Implementierung: Google reCAPTCHA v2, v3 oder Alternative (hCaptcha)]
- [ ] [TBD - Validierung: Client-Side (JavaScript) und Server-Side (Pflicht)]
- [ ] [TBD - E-Mail-Versand Technologie: SMTP, SendGrid, AWS SES, etc.]
- [ ] [TBD - Datenspeicherung: Werden Formular-Einreichungen in Datenbank gespeichert oder nur per E-Mail]
- [ ] [TBD - File-Upload in Formularen: Unterstützt für Bewerbungsformular (Lebenslauf, Anschreiben)]
- [ ] [TBD - Multi-Step-Formulare: Wird benötigt oder nur Single-Page-Formulare]
- [ ] [TBD - Formular-Tracking: Integration mit Analytics für Conversion-Tracking]

### Design/UI
- [ ] [TBD - Formular-Feld Styling (Borders, Focus-States, Padding)]
- [ ] [TBD - Fehlermeldung Design (Inline vs. oben im Formular, Farbe, Icon)]
- [ ] [TBD - Erfolgsmeldung Design (Modal, Inline, eigene Seite)]
- [ ] [TBD - Loading-Indikator beim Absenden (Spinner, disabled Button)]
- [ ] [TBD - Pflichtfeld-Markierung (Sternchen, "erforderlich" Text, Farbe)]
- [ ] [TBD - Responsive Formular-Layout (1 Spalte Mobile, 2 Spalten Desktop möglich)]

### DSGVO/Datenschutz
- [ ] [TBD - DSGVO-Checkbox: Pflichtfeld für Datenschutzeinwilligung]
- [ ] [TBD - Datenspeicherung: Aufbewahrungsfrist und Löschkonzept]
- [ ] [TBD - Datenschutzerklärung: Link im Formular integrieren]
- [ ] [TBD - Double-Opt-In für Newsletter-Anmeldung implementieren]

### Test-Strategie
- [ ] [TBD - Formular-Validierung Tests für alle Feldtypen]
- [ ] [TBD - Spam-Schutz Tests (Bot-Erkennung)]
- [ ] [TBD - E-Mail-Zustellung Tests]
- [ ] [TBD - Barrierefreiheits-Tests mit Screen Readern]
- [ ] [TBD - Cross-Browser Tests für Formular-Funktionalität]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 2.3.4 und 6.2 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten zu EPIC-007 identifiziert
- [ ] Story Points geschätzt (7 SP)

## Notizen

**Aus Anforderungsdokument:**
- Kontaktformular ist Teil der redaktionellen Module (Abschnitt 2.3.4)
- Detaillierte Formular-Anforderungen in Abschnitt 6.2:
  - Kontaktformular (allgemein)
  - Produktanfrage-Formular
  - Newsletter-Anmeldung
  - Karriere-Bewerbungsformular
  - Spam-Schutz (reCAPTCHA oder vergleichbar)
  - E-Mail-Benachrichtigung an definierte Empfänger
  - Bestätigungs-E-Mail an Absender
  - DSGVO-konforme Datenspeicherung und -verarbeitung

**DSGVO-Kritisch:**
- Einwilligungserklärung für Datenverarbeitung muss klar sein
- Datenschutzerklärung muss verlinkt sein
- Double-Opt-In für Newsletter-Anmeldung (Best Practice)
- Datenspeicherung nur so lange wie nötig

**Business-Kontext:**
- Formulare sind zentral für Lead-Generierung (Projektziel)
- Conversion-Tracking wichtig (siehe Abschnitt 5.2)
- Produktanfrage-Formular direkt auf Produktdetailseiten (siehe Abschnitt 6.4)

**Barrierefreiheit-Kritisch:**
- Labels müssen mit for-Attribut korrekt zugeordnet sein
- Fehlermeldungen müssen screen reader-freundlich sein (aria-describedby)
- Pflichtfelder mit aria-required markieren
- Focus-Management beim Absenden

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
