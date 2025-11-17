---
title: "Cookie-Consent-Lösung (DSGVO)"
story_key: "EPIC-008-S06"
epic_key: "EPIC-008"
story_points: 3
priority: "Critical"
assignee: "[TBD]"
labels: ["gdpr", "cookie-consent", "privacy", "legal"]
---

## User Story

**Als** Website-Betreiber (TechnoMech GmbH)
**möchte ich** eine DSGVO-konforme Cookie-Consent-Lösung implementiert haben
**damit** Nutzer der Verwendung von Cookies zustimmen können und ich rechtlich abgesichert bin

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.2) muss eine DSGVO-konforme Cookie-Consent-Lösung implementiert werden. Diese ist Voraussetzung für das Tracking mit Analytics (siehe EPIC-008-S05) und Event-Tracking (siehe EPIC-008-S07).

**Rechtliche Grundlage:**
- DSGVO (EU-Datenschutz-Grundverordnung)
- ePrivacy-Richtlinie (Cookie-Richtlinie)
- Deutsches Telemediengesetz (TMG)
- Opt-In erforderlich für nicht-essentielle Cookies

**Funktionale Anforderungen:**
- **Cookie-Banner**: Prominente Anzeige beim ersten Besuch
- **Kategorien**: Mindestens "Essentiell" und "Statistik/Marketing" (Granularität)
- **Opt-In/Opt-Out**: Nutzer kann Kategorien einzeln akzeptieren/ablehnen
- **Cookie-Verwaltung**: Jederzeit über Link zugänglich (z.B. Footer)
- **Dokumentation**: Datenschutzerklärung mit Cookie-Liste

**DSGVO-Konformität:**
- Keine Cookies vor Einwilligung (außer essentielle)
- Ablehnung muss genauso einfach sein wie Zustimmung
- Einwilligung muss dokumentiert werden
- Widerruf muss jederzeit möglich sein

**Integration mit anderen Systemen:**
- Analytics-Tracking (EPIC-008-S05)
- Event-Tracking (EPIC-008-S07)
- Conversion-Tracking (EPIC-008-S08)

## Akzeptanzkriterien

- [ ] **Given** ein Nutzer besucht die Website zum ersten Mal **When** die Seite geladen wird **Then** wird ein Cookie-Banner angezeigt
- [ ] **Given** der Cookie-Banner wird angezeigt **When** der Nutzer die Optionen prüft **Then** sind mindestens zwei Kategorien sichtbar: "Essentiell" und "Statistik/Marketing"
- [ ] **Given** der Nutzer lehnt Statistik-Cookies ab **When** er die Auswahl speichert **Then** werden KEINE Analytics- oder Tracking-Cookies gesetzt
- [ ] **Given** der Nutzer akzeptiert Statistik-Cookies **When** er die Auswahl speichert **Then** werden Analytics- und Tracking-Cookies aktiviert
- [ ] **Given** der Nutzer hat eine Auswahl getroffen **When** er die Cookie-Einstellungen im Footer öffnet **Then** kann er seine Einwilligung ändern oder widerrufen
- [ ] **Given** ein Nutzer besucht die Website erneut **When** er bereits eine Einwilligung gegeben hat **Then** wird KEIN Cookie-Banner angezeigt (Einstellung wird gespeichert)
- [ ] **Given** Cookie-Consent ist implementiert **When** ein Rechtsanwalt die Lösung prüft **Then** erfüllt sie DSGVO-Anforderungen (Opt-In, Granularität, Widerruf)

## Abhängigkeiten

- [ ] Rechtliche Prüfung durch Datenschutzbeauftragten oder Rechtsanwalt erforderlich
- [ ] Datenschutzerklärung muss aktualisiert werden (Cookie-Liste)
- [ ] Entscheidung: Fertiglösung (z.B. Cookiebot, Usercentrics) oder Custom-Entwicklung

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Cookie-Consent-Tool: Fertiglösung oder Custom-Entwicklung?]
- [ ] [TBD - Cookie-Speicherung: Wie/wo wird Einwilligung gespeichert (Cookie, LocalStorage)?]
- [ ] [TBD - Script-Blocking: Wie werden Drittanbieter-Scripts blockiert bis zur Einwilligung?]
- [ ] [TBD - GTM-Integration: Google Tag Manager für Cookie-Verwaltung nutzen?]
- [ ] [TBD - Analytics-Integration: Wie wird Consent an GA4/Matomo übermittelt?]

### UI/UX Design
- [ ] [TBD - Banner-Design: Layout, Positionierung (Bottom, Modal)?]
- [ ] [TBD - Cookie-Settings-Page: Detailansicht für alle Cookies]
- [ ] [TBD - Mobile-Optimierung: Banner auf kleinen Bildschirmen]
- [ ] [TBD - Barrierefreiheit: WCAG 2.1 AA konform (siehe Abschnitt 1.3)]

### Rechtliche Klärung
- [ ] [TBD - Rechtliche Prüfung: Datenschutzbeauftragter konsultieren]
- [ ] [TBD - Cookie-Kategorien: Welche Kategorien sind erforderlich? (Essentiell, Marketing, Präferenzen?)]
- [ ] [TBD - Consent-Dauer: Wie lange ist Einwilligung gültig? (6 Monate empfohlen)]
- [ ] [TBD - Logging: Muss Einwilligung dokumentiert/geloggt werden?]

### Drittanbieter-Tools
- [ ] [TBD - Cookiebot/Usercentrics: Lizenzkosten und Features vergleichen]
- [ ] [TBD - Custom-Lösung: Entwicklungsaufwand vs. Lizenzkosten]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.2 Analytics und Tracking):**
- DSGVO-konforme Cookie-Consent-Lösung

**DSGVO-Anforderungen (Abschnitt 3.3):**
- DSGVO-konforme Datenverarbeitung
- Server-Standort EU

**Rechtliche Grundlagen:**
- DSGVO Art. 6, 7 (Einwilligung)
- ePrivacy-Richtlinie (Cookie-Richtlinie)
- EuGH "Planet49" Urteil: Opt-In erforderlich, kein Pre-Checked-Consent

**Cookie-Kategorien:**
1. **Essentiell**: Session-Management, Security - KEINE Einwilligung erforderlich
2. **Funktional**: User-Präferenzen - Einwilligung erforderlich
3. **Statistik**: Analytics (GA4, Matomo) - Einwilligung erforderlich
4. **Marketing**: Conversion-Tracking, Remarketing - Einwilligung erforderlich

**Fertiglösungen (Beispiele):**
- **Cookiebot**: ca. 9€/Monat, DSGVO-konform, einfache Integration
- **Usercentrics**: Enterprise-Lösung, umfangreiche Features
- **Borlabs Cookie**: WordPress-Plugin (nicht relevant bei FirstSpirit)
- **OneTrust**: Enterprise-Lösung, sehr umfangreich

**Performance-Hinweis:**
Cookie-Banner sollte Performance NICHT negativ beeinflussen (siehe Abschnitt 1.2: Page Speed Score 90/100).

**Integration mit Analytics (EPIC-008-S05):**
- Analytics-Tracking wird erst nach Consent aktiviert
- Opt-Out-Mechanismus für Analytics erforderlich

**Barrierefreiheit (Abschnitt 1.3):**
- Cookie-Banner muss WCAG 2.1 Level AA konform sein
- Keyboard-Navigation erforderlich
- Screen Reader kompatibel

**KRITISCH:**
Diese Story hat CRITICAL Priority, da ohne Cookie-Consent die Website rechtlich nicht live gehen kann!

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
RECHTLICHE PRÜFUNG durch Datenschutzbeauftragten ERFORDERLICH!
