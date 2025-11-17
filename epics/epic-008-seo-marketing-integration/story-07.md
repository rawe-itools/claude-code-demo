---
title: "Event-Tracking Setup"
story_key: "EPIC-008-S07"
epic_key: "EPIC-008"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["analytics", "event-tracking", "user-behavior"]
---

## User Story

**Als** Marketing Manager
**möchte ich** Event-Tracking für wichtige Nutzer-Interaktionen (Downloads, Formulare, Video-Views) implementiert haben
**damit** ich das Nutzerverhalten analysieren und die User Journey optimieren kann

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.2) muss Event-Tracking für wichtige Interaktionen implementiert werden. Dies ermöglicht detaillierte Analysen über das Nutzerverhalten jenseits von reinen Seitenaufrufen.

**Zu trackende Events:**

1. **Downloads**:
   - Datenblätter (PDFs)
   - Handbücher
   - Broschüren
   - Download-Name, Dateityp, Downloadseite

2. **Formulare**:
   - Formular-Starts (Nutzer beginnt Eingabe)
   - Formular-Abschlüsse (Submit)
   - Formular-Abbrüche (wo brechen Nutzer ab?)
   - Formular-Name, Seite

3. **Video-Views**:
   - Video-Start
   - Video-Fortschritt (25%, 50%, 75%, 100%)
   - Video-Name, Dauer

**Analytics-Integration:**
- Events werden an Analytics-System gesendet (GA4 oder Matomo, siehe EPIC-008-S05)
- Event-Namen und Parameter müssen standardisiert sein

**DSGVO-Konformität:**
- Event-Tracking nur nach Cookie-Consent (siehe EPIC-008-S06)
- Keine personenbezogenen Daten in Events

## Akzeptanzkriterien

- [ ] **Given** ein Nutzer klickt auf einen Download-Link (PDF, ZIP) **When** der Download startet **Then** wird ein "download" Event mit Dateiname und Dateityp an Analytics gesendet
- [ ] **Given** ein Nutzer beginnt ein Formular auszufüllen **When** das erste Feld fokussiert wird **Then** wird ein "form_start" Event mit Formular-Name gesendet
- [ ] **Given** ein Nutzer sendet ein Formular ab **When** Submit erfolgreich ist **Then** wird ein "form_submit" Event mit Formular-Name gesendet
- [ ] **Given** ein Nutzer startet ein Video **When** Play-Button geklickt wird **Then** wird ein "video_start" Event mit Video-Name gesendet
- [ ] **Given** ein Video wird abgespielt **When** 25%, 50%, 75% und 100% erreicht werden **Then** werden entsprechende "video_progress" Events gesendet
- [ ] **Given** ein Nutzer hat Cookies abgelehnt **When** eine trackbare Aktion durchgeführt wird **Then** wird KEIN Event gesendet (DSGVO-Konformität)
- [ ] **Given** Events werden gesendet **When** das Analytics-Dashboard geprüft wird **Then** sind alle Events mit korrekten Parametern sichtbar

## Abhängigkeiten

- [ ] EPIC-008-S05 - Analytics-Integration muss implementiert sein
- [ ] EPIC-008-S06 - Cookie-Consent muss Event-Tracking steuern
- [ ] EPIC-006-S02 - Formulare müssen implementiert sein (Kontaktformular, etc.)
- [ ] EPIC-005-S03 - Download-Center muss implementiert sein
- [ ] EPIC-005-S03 - Video-Modul muss implementiert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Event-Tracking-Bibliothek: Direkt über Analytics-API oder Tag Manager?]
- [ ] [TBD - Event-Namen: Standardisiertes Naming-Schema definieren (GA4 vs. Matomo)]
- [ ] [TBD - Event-Parameter: Welche zusätzlichen Daten werden gesendet? (URL, Timestamp?)]
- [ ] [TBD - Video-Tracking: YouTube/Vimeo API-Integration oder Custom-Lösung?]
- [ ] [TBD - Form-Tracking: Welche Formular-Felder werden getrackt? (KEINE personenbezogenen Daten!)]

### Event-Definitionen
- [ ] [TBD - Download-Events: event_name, file_name, file_type, file_size?]
- [ ] [TBD - Form-Events: event_name, form_name, form_type, success/error?]
- [ ] [TBD - Video-Events: event_name, video_name, video_provider, progress_percentage?]

### Cookie-Consent-Integration
- [ ] [TBD - Event-Blocking: Wie werden Events vor Consent blockiert?]
- [ ] [TBD - Consent-Update: Was passiert wenn Nutzer Consent nachträglich gibt?]

### Testing und Debugging
- [ ] [TBD - Event-Debugging: Wie können Events während Entwicklung geprüft werden?]
- [ ] [TBD - QA-Prozess: Automatisierte Tests für Event-Tracking?]

### Performance
- [ ] [TBD - Performance-Impact: Messung des Event-Tracking-Impacts]
- [ ] [TBD - Event-Batching: Werden Events einzeln oder gebatcht gesendet?]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.2 Analytics und Tracking):**
- Event-Tracking für wichtige Interaktionen (Downloads, Formulare, Video-Views)

**Relevante Download-Typen (Abschnitt 2.3.2 Download-Center):**
- Broschüren
- Datenblätter
- Handbücher
- Geschätzter Umfang: 20-30 Downloads (Abschnitt 4.1)

**Relevante Formulare (Abschnitt 6.2):**
- Kontaktformular (allgemein)
- Produktanfrage-Formular
- Newsletter-Anmeldung
- Karriere-Bewerbungsformular

**Relevante Video-Quellen (Abschnitt 2.3.2 Video-Modul):**
- YouTube
- Vimeo
- Selbst gehostet

**Google Analytics 4 Event-Tracking:**
- Empfohlene Events: https://support.google.com/analytics/answer/9267735
- Custom Events möglich
- Standard-Event-Namen bevorzugt (download, form_start, video_start)

**Matomo Event-Tracking:**
- API: https://developer.matomo.org/api-reference/tracking-api
- Category, Action, Name, Value

**DSGVO-Hinweis:**
- KEINE personenbezogenen Daten in Events (kein Name, Email, etc.)
- Nur Metadaten (Dateiname, Formulartyp, Video-Name)
- Consent erforderlich (siehe EPIC-008-S06)

**Use Cases für Event-Tracking:**
- **Downloads**: Welche Datenblätter werden am meisten heruntergeladen?
- **Formulare**: Wo brechen Nutzer Formulare ab? (Optimierung)
- **Videos**: Wie lange schauen Nutzer Videos? (Content-Optimierung)

**KPIs aus Event-Tracking:**
- Download-Rate pro Produktseite
- Formular-Conversion-Rate
- Video-Engagement-Rate
- Abbruch-Punkte in Formularen

**Performance-Anforderungen (Abschnitt 1.2):**
- Event-Tracking darf Page Speed Score NICHT negativ beeinflussen
- Asynchrones Tracking bevorzugt

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
