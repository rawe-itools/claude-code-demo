---
title: "CMS-Evaluierung und Versionsfestlegung"
story_key: "EPIC-002-S01"
epic_key: "EPIC-002"
story_points: 3
priority: "Critical"
assignee: "[TBD]"
labels: ["cms", "evaluation", "typo3"]
---

## User Story

**Als** Projektleiter
**möchte ich** die aktuelle Typo3-Version und den Content-Umfang evaluieren
**damit** ich eine fundierte Migrations-Strategie entwickeln und Risiken identifizieren kann

## Beschreibung

Aus dem Anforderungsdokument ist bekannt, dass aktuell Typo3 im Einsatz ist, jedoch ist die genaue Version nicht dokumentiert. Diese Story umfasst die Evaluierung des bestehenden Systems:

- Ermittlung der Typo3-Version
- Analyse des Content-Umfangs (ca. 200-250 Seiten werden erwartet)
- Identifikation der verwendeten Inhaltstypen
- Dokumentation der aktuellen Struktur
- Festlegung der FirstSpirit Ziel-Version (aktuelle stabile Version)

Diese Evaluierung ist die Grundlage für das spätere Migrations-Konzept.

## Akzeptanzkriterien

- [ ] **Given** Zugriff auf das aktuelle Typo3-System **When** die Evaluierung durchgeführt wird **Then** ist die exakte Typo3-Version dokumentiert
- [ ] **Given** die Typo3-Installation **When** der Content-Umfang analysiert wird **Then** ist die genaue Anzahl der Seiten, Inhaltstypen und Assets dokumentiert (Erwartung: 200-250 Seiten)
- [ ] **Given** die Analyse-Ergebnisse **When** die FirstSpirit-Version festgelegt wird **Then** ist die aktuelle stabile FirstSpirit-Version als Ziel-Version dokumentiert
- [ ] **Given** die Evaluierungs-Ergebnisse **When** diese dokumentiert werden **Then** sind alle kritischen Migrations-Risiken identifiziert und bewertet

## Abhängigkeiten

- [ ] Externe Abhängigkeit: Zugriff auf bestehendes Typo3-System muss vom Auftraggeber bereitgestellt werden
- [ ] Externe Abhängigkeit: Ansprechpartner IT beim Auftraggeber muss für Rückfragen verfügbar sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Technischer Ansatz für Typo3-Datenextraktion muss vom Team definiert werden]
- [ ] [TBD - Tools für Struktur-Analyse müssen evaluiert werden]
- [ ] [TBD - Zugriffsmethode auf Typo3-System muss mit Auftraggeber geklärt werden (SSH, Backend-Zugang, DB-Export)]

### Dokumentation
- [ ] [TBD - Format und Detailtiefe der Evaluierungs-Dokumentation muss definiert werden]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 2.1)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 2.1):**
- Aktuelles CMS: Typo3 (Version wird im Projekt ermittelt)
- Umfang: ca. 200-250 Seiten mit verschiedenen Inhaltstypen
- Ziel-CMS: FirstSpirit CMS, aktuelle stabile Version

**Kritisch für Projekt:**
Diese Story ist der erste Schritt und blockiert die Migrations-Planung. Ohne genaue Kenntnis der Typo3-Version können keine verlässlichen Aussagen über Migrations-Komplexität getroffen werden.

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
