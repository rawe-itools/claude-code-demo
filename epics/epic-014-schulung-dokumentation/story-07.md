---
title: "Schulungsunterlagen und Video-Tutorials erstellen"
story_key: "EPIC-014-S07"
epic_key: "EPIC-014"
story_points: 2
priority: "High"
assignee: "[TBD]"
labels: ["training", "documentation", "video-tutorials"]
---

## User Story

**Als** Redakteur oder Administrator
**möchte ich** Schulungsunterlagen und Video-Tutorials zur Verfügung haben
**damit** ich Schulungsinhalte wiederholen, neue Funktionen erlernen und als Referenz für spezifische Aufgaben nutzen kann

## Beschreibung

Erstellung von Schulungsunterlagen und Video-Tutorials, die die Präsenzschulungen ergänzen und als dauerhafte Lernressource dienen. Die Materialien ermöglichen On-Demand-Learning und erleichtern die Einarbeitung neuer Mitarbeiter.

**Umfang laut Anforderungsdokument:**
- Schulungsunterlagen für Redaktionsschulung (siehe Abschnitt 8.1)
- Schulungsunterlagen für Administrator-Schulung (siehe Abschnitt 8.2)
- Video-Tutorials für häufige Aufgaben und Workflows

**Zielgruppe:** Redakteure, Administratoren, neue Mitarbeiter

## Akzeptanzkriterien

- [ ] **Given** Redaktionsschulung wurde durchgeführt **When** Schulungsunterlagen erstellt werden **Then** decken diese alle Schulungsinhalte ab (FirstSpirit Bedienung, Module, Media-Management, Workflows)
- [ ] **Given** Administrator-Schulung wurde durchgeführt **When** Schulungsunterlagen erstellt werden **Then** decken diese alle Admin-Themen ab (System-Verwaltung, Benutzer-Rechteverwaltung, Backup, Monitoring)
- [ ] **Given** Video-Tutorials sind erstellt **When** ein Redakteur eine spezifische Aufgabe durchführen möchte **Then** findet er ein passendes Tutorial (max. 5-10 Minuten Länge)
- [ ] **Given** Schulungsmaterialien sind verfügbar **When** ein neuer Mitarbeiter eingearbeitet wird **Then** kann er sich anhand der Unterlagen und Videos selbstständig einarbeiten
- [ ] **Given** alle Materialien sind erstellt **When** diese von Nutzern bewertet werden **Then** liegt die Zufriedenheit bei mindestens 4 von 5 Punkten

## Abhängigkeiten

- [ ] EPIC-014-S01 - Redaktionsschulung muss konzipiert sein
- [ ] EPIC-014-S02 - Administrator-Schulung muss konzipiert sein
- [ ] EPIC-014-S04 - Redaktionshandbuch sollte als Basis dienen
- [ ] EPIC-014-S05 - Administrator-Handbuch sollte als Basis dienen

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Hosting-Plattform für Videos definieren (YouTube, Vimeo, internes System)]
- [ ] [TBD - Zugriffsverwaltung für Schulungsmaterialien klären]
- [ ] [TBD - Video-Aufnahme-Software und -Equipment bestimmen]
- [ ] [TBD - Screen-Recording-Tool für Tutorials festlegen]

### Design/UI
- [ ] [TBD - Template für Schulungsunterlagen erstellen (PowerPoint, PDF)]
- [ ] [TBD - Video-Intro und -Outro gestalten]
- [ ] [TBD - Untertitel für Videos erstellen (Barrierefreiheit)]

### Organisatorisch
- [ ] [TBD - Sprecher für Video-Tutorials festlegen]
- [ ] [TBD - Drehplan für Video-Tutorials erstellen]
- [ ] [TBD - Review-Prozess für Schulungsmaterialien etablieren]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 8.1, 8.2) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt
- [ ] Schulungskonzepte sind finalisiert

## Notizen

**Aus Anforderungsdokument:**
- Teil der Schulungsanforderungen (Abschnitt 8.1 und 8.2)
- Ergänzung zu Präsenzschulungen

**Schulungsunterlagen sollten enthalten:**

1. **Redaktionsschulung-Unterlagen:**
   - Präsentationsfolien (PowerPoint/PDF)
   - Übungsaufgaben mit Lösungen
   - Checklisten für häufige Aufgaben
   - Quick Reference Guides

2. **Administrator-Schulung-Unterlagen:**
   - Präsentationsfolien (PowerPoint/PDF)
   - Step-by-Step-Anleitungen für kritische Aufgaben
   - Command-Line Referenz
   - Troubleshooting-Flowcharts

**Video-Tutorials (Vorschläge):**

Redaktion:
- Erste Schritte in FirstSpirit (5 Min.)
- Neue Seite erstellen und publizieren (7 Min.)
- Bilder hochladen und optimieren (5 Min.)
- Rich Text Editor verwenden (6 Min.)
- Produktseite erstellen mit API-Daten (8 Min.)
- Workflow und Freigabeprozess (7 Min.)

Administration:
- Neuen Benutzer anlegen und Rechte vergeben (5 Min.)
- Backup durchführen und wiederherstellen (10 Min.)
- System-Monitoring und Log-Analyse (8 Min.)
- Performance-Probleme diagnostizieren (7 Min.)

**Best Practices für Videos:**
- Kurze Videos (max. 10 Minuten)
- Klare Lernziele pro Video
- Screen-Recording mit Voice-Over
- Untertitel für Barrierefreiheit
- Kapitelmarken für lange Videos
- Download-Links zu verwendeten Materialien

**Empfehlungen:**
- Zentrale Plattform für alle Lernmaterialien
- Suchfunktion für schnelles Auffinden
- Feedback-Möglichkeit für Verbesserungen
- Regelmäßige Updates bei System-Änderungen

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
