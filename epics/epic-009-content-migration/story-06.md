---
title: "News-Artikel migrieren"
story_key: "EPIC-009-S06"
epic_key: "EPIC-009"
story_points: 3
priority: "Medium"
assignee: "[TBD]"
labels: ["migration", "content", "news"]
---

## User Story

**Als** Marketing-Manager
**möchte ich** alle 100-150 News-Artikel von Typo3 zu FirstSpirit migriert haben
**damit** die Unternehmenskommunikation und aktuelle Meldungen im neuen CMS verfügbar sind

## Beschreibung

Migration aller News-Artikel von Typo3 zu FirstSpirit. News-Artikel haben eine chronologische Struktur und werden mit Kategorien und Tags versehen. Die Migration muss sicherstellen, dass Veröffentlichungsdaten, Kategorien und die chronologische Reihenfolge korrekt übernommen werden.

Laut Anforderungsdokument werden ca. 100-150 News-Artikel migriert.

## Akzeptanzkriterien

- [ ] **Given** Migrations-Tools und Mapping bereit **When** News-Migration durchgeführt **Then** Alle 100-150 News-Artikel sind in FirstSpirit importiert
- [ ] **Given** News-Artikel migriert **When** Chronologie geprüft **Then** Alle Artikel haben korrektes Veröffentlichungsdatum und chronologische Sortierung funktioniert
- [ ] **Given** News-Artikel in FirstSpirit **When** Kategorisierung geprüft **Then** Alle Artikel sind korrekt kategorisiert und verschlagwortet (gemäß Mapping)
- [ ] **Given** News-Artikel migriert **When** Content-Struktur geprüft **Then** Texte, Bilder, Teaser-Texte sind vollständig übernommen
- [ ] **Given** Migration abgeschlossen **When** News-Übersichtsseite geprüft **Then** Alle Artikel erscheinen korrekt in der chronologischen Übersicht

## Abhängigkeiten

- [ ] EPIC-009-S01 - Migrations-Konzept muss vorliegen
- [ ] EPIC-009-S02 - Migrations-Tools müssen bereit sein
- [ ] EPIC-009-S03 - Content-Mapping inkl. News-Kategorien muss finalisiert sein
- [ ] EPIC-007-SXX - News-Module (Teaser-Grid, News-Detail) müssen in FirstSpirit verfügbar sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Extraktion von News-Metadaten aus Typo3 (Datum, Autor, Kategorien)]
- [ ] [TBD - Mapping von News-Kategorien und Tags (alt → neu)]
- [ ] [TBD - Behandlung von News-Archivierung (alte Artikel)]
- [ ] [TBD - Migration von News-Bildern (oft spezifische Größen/Formate)]
- [ ] [TBD - Validierung der chronologischen Sortierung]

### Design/UI
- [ ] [Nicht relevant - Migrations-Prozess ist Backend-Aktivität]

### Test-Strategie
- [ ] [TBD - Stichproben-Tests für News verschiedener Kategorien und Jahre]
- [ ] [TBD - Test der News-Übersichtsseite und Filter]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 4.1 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument 4.1:**
- "ca. 100-150 News-Artikel"

**Aus Anforderungsdokument 6.3 (News/Blog-Bereich):**
- "Chronologische Auflistung von News-Artikeln"
- "Kategorisierung und Verschlagwortung"
- "Filtermöglichkeiten nach Kategorie, Jahr"

**Wichtig:**
- Veröffentlichungsdatum ist kritisch für Chronologie und Filter
- Kategorien müssen korrekt migriert werden für Filter-Funktionalität
- Teaser-Texte sind oft separat gepflegt und müssen vollständig übernommen werden

**Besonderheiten:**
- News-Artikel sind zeitlich strukturiert (im Gegensatz zu statischen Seiten)
- Archiv-Funktionalität für ältere Artikel beachten
- Social-Media-Teilen-Funktionalität wird später ergänzt (nicht Teil Migration)

**Abgrenzung:**
- RSS-Feed-Generierung ist NICHT Teil dieser Story
- Social-Media-Integration ist NICHT Teil dieser Story
- Content-Optimierung erfolgt in Story-09

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
