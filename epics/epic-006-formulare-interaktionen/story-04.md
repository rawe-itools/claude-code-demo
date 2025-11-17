---
title: "Karriere-Bewerbungsformular"
story_key: "EPIC-006-S04"
epic_key: "EPIC-006"
story_points: 5
priority: "High"
assignee: "[TBD]"
labels: ["forms", "careers", "file-upload"]
---

## User Story

**Als** Bewerber
**möchte ich** mich über ein Online-Formular auf offene Stellen bei TechnoMech bewerben
**damit** ich meine Bewerbungsunterlagen einfach und digital einreichen kann

## Beschreibung

Das Karriere-Bewerbungsformular ermöglicht es Bewerbern, sich online auf offene Stellen zu bewerben. Es erfasst persönliche Daten, Motivationsschreiben und ermöglicht den Upload von Bewerbungsdokumenten (Lebenslauf, Anschreiben, Zeugnisse, etc.).

**Erforderliche Felder:**
- Vorname (Pflichtfeld)
- Nachname (Pflichtfeld)
- E-Mail-Adresse (Pflichtfeld)
- Telefonnummer (Pflichtfeld)
- Stellenbezeichnung (Dropdown oder Freitext, Pflichtfeld)
- Motivationsschreiben (Textarea, Pflichtfeld)
- Lebenslauf (Datei-Upload, Pflichtfeld, PDF/DOC/DOCX)
- Anschreiben (Datei-Upload, optional, PDF/DOC/DOCX)
- Zeugnisse/Zertifikate (Datei-Upload, optional, PDF/DOC/DOCX, mehrere Dateien möglich)
- Verfügbarkeit (Datum, optional)
- Gehaltsvorstellung (optional)
- Datenschutz-Einwilligung (Checkbox, Pflichtfeld)

## Akzeptanzkriterien

- [ ] **Given** ein Bewerber füllt das Bewerbungsformular aus **When** er alle Pflichtfelder ausgefüllt und mindestens seinen Lebenslauf hochgeladen hat **Then** kann er die Bewerbung erfolgreich absenden
- [ ] **Given** ein Bewerber möchte Dateien hochladen **When** er eine Datei mit nicht erlaubtem Format (z.B. .exe) hochladen möchte **Then** wird ein Fehler angezeigt und der Upload verhindert
- [ ] **Given** ein Bewerber lädt Dateien hoch **When** die Gesamtgröße aller Dateien ein definiertes Limit überschreitet (z.B. 10 MB) **Then** wird ein Fehler angezeigt
- [ ] **Given** ein Bewerber hat seine Bewerbung erfolgreich abgeschickt **When** die Verarbeitung abgeschlossen ist **Then** erhält er eine Bestätigungs-E-Mail mit Eingangsbestätigung
- [ ] **Given** eine Bewerbung wurde abgeschickt **When** die Verarbeitung erfolgreich war **Then** erhält die HR-Abteilung eine E-Mail-Benachrichtigung mit allen Bewerbungsdaten und angehängten Dokumenten
- [ ] **Given** ein Bewerber wählt eine Stellenbezeichnung aus **When** offene Stellen im System hinterlegt sind **Then** werden diese in einem Dropdown angezeigt

## Abhängigkeiten

- [ ] EPIC-006-S01 - Allgemeines Kontaktformular als Basis-Template
- [ ] EPIC-006-S05 - Spam-Schutz muss implementiert sein
- [ ] EPIC-006-S06 - E-Mail-Benachrichtigungssystem mit Datei-Anhang-Unterstützung
- [ ] EPIC-006-S07 - DSGVO-konforme Datenverarbeitung und besondere Anforderungen für Bewerberdaten

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Datei-Upload Mechanismus implementieren (Drag & Drop, Browse)]
- [ ] [TBD - Dateityp-Validierung (Whitelist: PDF, DOC, DOCX)]
- [ ] [TBD - Dateigrößen-Limit definieren und validieren]
- [ ] [TBD - Virus-Scan für hochgeladene Dateien?]
- [ ] [TBD - Speicherort für Bewerbungsunterlagen (Server, Cloud-Storage)]
- [ ] [TBD - Aufbewahrungsdauer für Bewerbungsdaten gemäß DSGVO]
- [ ] [TBD - E-Mail-Versand mit großen Anhängen (Alternative: Download-Link)]
- [ ] [TBD - Integration mit HR-System geplant?]

### Design/UI
- [ ] [TBD - UI-Design für Bewerbungsformular]
- [ ] [TBD - Design für Datei-Upload-Bereich (Fortschrittsbalken, Vorschau)]
- [ ] [TBD - Design für Multi-File-Upload]
- [ ] [TBD - Responsive Darstellung für alle Breakpoints]

### Test-Strategie
- [ ] [TBD - Tests für Datei-Upload (verschiedene Formate, Größen)]
- [ ] [TBD - Tests für Multi-File-Upload]
- [ ] [TBD - Tests für Validierung (Dateityp, Größe)]
- [ ] [TBD - E2E-Tests für kompletten Bewerbungsprozess]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- Bewerberdaten unterliegen besonderen Datenschutzanforderungen (besondere Kategorie personenbezogener Daten)
- Aufbewahrungsfristen müssen definiert werden (üblich: 6 Monate nach Abschluss des Bewerbungsprozesses)
- Bewerber müssen über Aufbewahrungsdauer informiert werden
- Überlegung: Soll es eine Möglichkeit geben, Bewerbungen auch ohne offene Stelle einzureichen (Initiativbewerbung)?
- HR-Abteilung benötigt Zugang zu allen eingegangenen Bewerbungen (evtl. Admin-Interface erforderlich)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
