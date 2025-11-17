---
title: "Analytics-Integration (GA4/Matomo)"
story_key: "EPIC-008-S05"
epic_key: "EPIC-008"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["analytics", "tracking", "ga4", "matomo"]
---

## User Story

**Als** Marketing Manager
**möchte ich** eine Analytics-Lösung (Google Analytics 4 oder Matomo) auf der Website integriert haben
**damit** ich Seitenaufrufe, Nutzerverhalten und Traffic-Quellen messen und analysieren kann

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.2) muss eine der folgenden Analytics-Lösungen integriert werden:

- **Google Analytics 4 (GA4)**: Cloud-basierte Analytics von Google
- **Matomo**: Open-Source Analytics, selbst gehostet oder Cloud

**Entscheidungskriterien:**
- Datenschutz-Anforderungen (DSGVO)
- Hosting-Präferenz (Cloud vs. Self-Hosted)
- Feature-Umfang
- Kosten

**Funktionsumfang:**
- Erfassung von Seitenaufrufen (Page Views)
- Tracking von Nutzer-Sessions
- Traffic-Quellen Analyse (Organic, Direct, Referral, Social)
- Geräte- und Browser-Statistiken
- Geografische Daten (Land, Stadt)

**DSGVO-Konformität:**
- Server-Standort EU (laut Abschnitt 3.3)
- Integration mit Cookie-Consent-Lösung (siehe EPIC-008-S06)
- IP-Anonymisierung

## Akzeptanzkriterien

- [ ] **Given** die Analytics-Lösung ist ausgewählt (GA4 oder Matomo) **When** die Website aufgerufen wird **Then** wird der Analytics-Tracking-Code geladen
- [ ] **Given** ein Nutzer besucht eine Seite **When** die Seite vollständig geladen ist **Then** wird ein Page View Event an Analytics gesendet
- [ ] **Given** Analytics ist aktiv **When** das Analytics-Dashboard aufgerufen wird **Then** werden Echtzeit-Daten (aktive Nutzer, aktuelle Seiten) angezeigt
- [ ] **Given** ein Nutzer lehnt Cookies ab (siehe Cookie-Consent) **When** die Seite geladen wird **Then** wird KEIN Analytics-Tracking-Code geladen
- [ ] **Given** ein Nutzer akzeptiert Cookies **When** die Seite geladen wird **Then** wird Analytics-Tracking aktiviert und Page Views werden erfasst
- [ ] **Given** Matomo als Lösung gewählt **When** Tracking aktiv ist **Then** werden Daten auf EU-Servern gespeichert (DSGVO-konform)

## Abhängigkeiten

- [ ] EPIC-008-S06 - Cookie-Consent-Lösung muss implementiert sein (Integration erforderlich)
- [ ] Entscheidung: Google Analytics 4 oder Matomo muss getroffen werden
- [ ] Bei Matomo: Hosting-Infrastruktur muss bereitgestellt werden

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Analytics-Tool-Wahl: GA4 oder Matomo? (Business-Entscheidung ausstehend)]
- [ ] [TBD - Tracking-Code Integration: Inline im HTML oder externes Script?]
- [ ] [TBD - Cookie-Consent Integration: Wie wird Analytics aktiviert/deaktiviert?]
- [ ] [TBD - IP-Anonymisierung: Wie wird dies konfiguriert (GA4: automatisch, Matomo: Config)?]
- [ ] [TBD - Tag Manager: Google Tag Manager verwenden oder direktes Tracking?]

### Matomo-spezifisch (falls gewählt)
- [ ] [TBD - Matomo Hosting: Self-Hosted oder Matomo Cloud?]
- [ ] [TBD - Server-Ressourcen: Anforderungen für Matomo-Installation]
- [ ] [TBD - Matomo-Version: Welche Version wird installiert?]
- [ ] [TBD - Backup-Strategie: Wie werden Analytics-Daten gesichert?]

### GA4-spezifisch (falls gewählt)
- [ ] [TBD - GA4 Property: Wer erstellt/verwaltet die GA4 Property?]
- [ ] [TBD - Measurement ID: Wie wird diese in System konfiguriert?]
- [ ] [TBD - Data Streams: Web-Stream Konfiguration]

### Performance
- [ ] [TBD - Script-Loading: Async/Defer für Performance-Optimierung?]
- [ ] [TBD - Performance-Impact: Messung des Tracking-Code-Impacts auf Page Speed]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.2 Analytics und Tracking):**
- Integration Google Analytics 4 oder Matomo
- DSGVO-konforme Cookie-Consent-Lösung (siehe EPIC-008-S06)

**DSGVO-Anforderungen (Abschnitt 3.3):**
- Server-Standort EU
- DSGVO-konforme Datenverarbeitung

**Performance-Anforderungen (Abschnitt 1.2):**
- Page Speed Score: mindestens 90/100 (Desktop), 80/100 (Mobile)
- Time to Interactive: maximal 3,5 Sekunden
- Analytics-Tracking darf Performance NICHT negativ beeinflussen

**Google Analytics 4:**
- Vorteile: Umfangreiche Features, Integration mit Google-Ecosystem, kostenlos
- Nachteile: Datenschutz-Bedenken, Daten werden in USA verarbeitet (Privacy Shield ungültig)
- DSGVO: Erfordert explizite Einwilligung

**Matomo:**
- Vorteile: DSGVO-konform (EU-Hosting), volle Datenkontrolle, keine Drittanbieter
- Nachteile: Hosting-Aufwand, Lizenzkosten (Matomo Cloud), weniger Features als GA4
- DSGVO: Kann ohne Einwilligung genutzt werden (mit IP-Anonymisierung, No-Cookies-Mode)

**Entscheidungshilfe:**
Die Wahl zwischen GA4 und Matomo sollte basieren auf:
1. Datenschutz-Priorität (Matomo bevorzugt)
2. Feature-Anforderungen (GA4 umfangreicher)
3. Hosting-Präferenz (GA4: Cloud, Matomo: flexibel)
4. Budget (GA4 kostenlos, Matomo: Hosting-Kosten)

**Schulung:**
Marketing-Team muss in Analytics-Tool geschult werden (separate Story oder Schulungsplanung)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
