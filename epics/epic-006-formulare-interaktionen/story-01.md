---
title: "Kontaktformular (allgemein)"
story_key: "EPIC-006-S01"
epic_key: "EPIC-006"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["forms", "contact"]
---

## User Story

**Als** Website-Besucher
**möchte ich** über ein allgemeines Kontaktformular Anfragen an TechnoMech senden
**damit** ich einfach und schnell Kontakt zum Unternehmen aufnehmen kann

## Beschreibung

Das allgemeine Kontaktformular ist die primäre Kontaktmöglichkeit für Website-Besucher, die keine spezifische Produktanfrage oder andere spezialisierte Anfrage haben. Das Formular muss grundlegende Kontaktdaten erfassen und die Nachricht an definierte Empfänger weiterleiten.

**Erforderliche Felder (aus Anforderungsdokument):**
- Name (Pflichtfeld)
- E-Mail-Adresse (Pflichtfeld)
- Betreff (Pflichtfeld)
- Nachricht (Pflichtfeld, Textarea)
- Datenschutz-Einwilligung (Checkbox, Pflichtfeld)

## Akzeptanzkriterien

- [ ] **Given** ein Besucher öffnet die Kontaktseite **When** er alle Pflichtfelder korrekt ausfüllt und absendet **Then** wird die Anfrage erfolgreich übermittelt und eine Erfolgsmeldung angezeigt
- [ ] **Given** ein Besucher füllt das Formular aus **When** er Pflichtfelder leer lässt oder ungültige Daten eingibt **Then** werden Fehlermeldungen bei den betroffenen Feldern angezeigt
- [ ] **Given** ein Besucher hat eine ungültige E-Mail-Adresse eingegeben **When** er das Formular absendet **Then** wird ein Validierungsfehler angezeigt
- [ ] **Given** das Formular wurde erfolgreich abgesendet **When** die Verarbeitung abgeschlossen ist **Then** werden alle Formularfelder geleert
- [ ] **Given** ein Besucher nutzt nur die Tastatur **When** er durch das Formular navigiert **Then** sind alle Felder und der Absenden-Button erreichbar (Barrierefreiheit)

## Abhängigkeiten

- [ ] EPIC-006-S05 - Spam-Schutz muss implementiert sein
- [ ] EPIC-006-S06 - E-Mail-Benachrichtigungssystem muss verfügbar sein
- [ ] EPIC-006-S07 - DSGVO-konforme Datenverarbeitung muss gewährleistet sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Formular-Framework/Library auswählen]
- [ ] [TBD - Client- und serverseitige Validierung implementieren]
- [ ] [TBD - API-Endpoint für Formular-Submission definieren]
- [ ] [TBD - Fehlerbehandlung und Logging-Strategie festlegen]

### Design/UI
- [ ] [TBD - UI-Design für Formular vom Designer bereitgestellt]
- [ ] [TBD - Design für Erfolgsmeldung und Fehlermeldungen]
- [ ] [TBD - Responsive Darstellung für alle Breakpoints]

### Test-Strategie
- [ ] [TBD - E2E-Tests für Formular-Submission]
- [ ] [TBD - Validierungs-Tests (positive/negative Cases)]
- [ ] [TBD - Barrierefreiheits-Tests (Keyboard, Screen Reader)]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- Das Kontaktformular kann als Basis-Template für andere Formulare dienen
- Die Konfiguration der E-Mail-Empfänger sollte im CMS erfolgen (nicht hardcodiert)
- Erfolgsmeldung sollte auch die ungefähre Bearbeitungszeit kommunizieren

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
