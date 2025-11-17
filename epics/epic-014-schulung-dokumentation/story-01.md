---
title: "Redaktionsschulung für FirstSpirit"
story_key: "EPIC-014-S01"
epic_key: "EPIC-014"
story_points: 5
priority: "High"
assignee: "[TBD]"
labels: ["training", "redaktion", "firstspirit"]
---

## User Story

**Als** Redakteur
**möchte ich** eine umfassende Schulung für die Bedienung von FirstSpirit CMS erhalten
**damit** ich eigenständig und effizient Inhalte erstellen, bearbeiten und publizieren kann

## Beschreibung

Es werden 2 Schulungstermine à 4 Stunden für insgesamt 5-8 Redakteure durchgeführt. Die Schulung vermittelt alle notwendigen Kenntnisse zur Bedienung des FirstSpirit CMS und zur Verwendung der redaktionellen Module.

**Schulungsinhalte laut Anforderungsdokument:**
- FirstSpirit Bedienung (Benutzeroberfläche, Navigation)
- Verwendung der redaktionellen Module (Text-Module, Media-Module, Strukturelle Module, Interaktive Module, Produkt-Module)
- Media-Management (Upload, Verwaltung, Optimierung von Assets)
- Workflow und Freigabeprozesse (Content-Erstellung bis Publikation)

**Zielgruppe:** 5-8 Redakteure aus den Bereichen Marketing, Produktmanagement und Unternehmenskommunikation

## Akzeptanzkriterien

- [ ] **Given** ein Schulungskonzept liegt vor **When** 2 Schulungstermine à 4 Stunden durchgeführt werden **Then** haben alle 5-8 Redakteure an mindestens einem Termin teilgenommen
- [ ] **Given** Redakteure haben die Schulung absolviert **When** praktische Übungen durchgeführt werden **Then** können mindestens 80% der Teilnehmer eigenständig eine Seite mit verschiedenen Modulen erstellen und publizieren
- [ ] **Given** Media-Management Schulung wurde durchgeführt **When** Redakteure Medien hochladen **Then** können sie Assets korrekt kategorisieren, optimieren und in Seiten einbinden
- [ ] **Given** Workflow-Schulung wurde durchgeführt **When** Redakteure Inhalte erstellen **Then** verstehen sie den vollständigen Freigabeprozess und können diesen korrekt durchlaufen
- [ ] **Given** Schulung ist abgeschlossen **When** Feedback-Bögen ausgewertet werden **Then** liegt die durchschnittliche Zufriedenheit bei mindestens 4 von 5 Punkten

## Abhängigkeiten

- [ ] EPIC-013-SXX - FirstSpirit CMS muss vollständig eingerichtet sein
- [ ] EPIC-002-SXX - Alle redaktionellen Module müssen implementiert sein
- [ ] EPIC-014-S04 - Redaktionshandbuch sollte als Referenz verfügbar sein
- [ ] EPIC-014-S06 - Style-Guide sollte zur Schulung bereitstehen

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Schulungsumgebung einrichten (Staging-System mit Testdaten)]
- [ ] [TBD - Teilnehmerzugänge und Berechtigungen für Schulung vorbereiten]
- [ ] [TBD - Backup-Strategie für Schulungsumgebung bei technischen Problemen]

### Design/UI
- [ ] [TBD - Schulungspräsentation und Übungsmaterialien gestalten]

### Organisatorisch
- [ ] [TBD - Schulungstermine mit Teilnehmern abstimmen]
- [ ] [TBD - Schulungsraum mit entsprechender technischer Ausstattung organisieren]
- [ ] [TBD - Vorkenntnisse der Teilnehmer abfragen für Anpassung des Schulungsniveaus]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 8.1) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt
- [ ] FirstSpirit CMS ist auf Schulungsumgebung verfügbar

## Notizen

**Aus Anforderungsdokument:**
- 2 Termine à 4 Stunden für insgesamt 5-8 Redakteure
- Fokus auf praktische Anwendung und Hands-on Training
- Schulungsunterlagen und Video-Tutorials werden separat erstellt (siehe EPIC-014-S07)

**Empfehlungen:**
- Kleinere Gruppen (max. 4 Personen pro Termin) ermöglichen intensivere Betreuung
- Mix aus Theorie und praktischen Übungen im Verhältnis 30:70
- Live-Demonstrationen am System
- Übungsszenarios basierend auf realen Use Cases von TechnoMech

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
