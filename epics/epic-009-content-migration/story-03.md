---
title: "Content-Struktur Mapping durchführen"
story_key: "EPIC-009-S03"
epic_key: "EPIC-009"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["migration", "mapping", "content-struktur"]
---

## User Story

**Als** Content-Manager
**möchte ich** eine detaillierte Mapping-Tabelle, die jede Typo3-Seite und jeden Content-Typ einer neuen FirstSpirit-Struktur zuordnet
**damit** während der Migration klar ist, wo jeder Inhalt hin migriert wird und welches Modul verwendet werden soll

## Beschreibung

Erstellung einer vollständigen Mapping-Tabelle für alle zu migrierenden Inhalte. Basierend auf dem Migrations-Konzept (Story-01) wird für jede Typo3-Seite, jeden Content-Typ und jedes Asset die Ziel-Struktur in FirstSpirit definiert. Dies umfasst URL-Mapping, Content-Typ-Mapping und Modul-Zuordnung.

Das Mapping ist die operative Grundlage für die automatisierten Migrations-Tools (Story-02) und die manuelle Nachbearbeitung (Story-09).

## Akzeptanzkriterien

- [ ] **Given** Vollständiges Typo3-Inventar (aus Story-01) **When** Mapping-Tabelle erstellt **Then** Jede der 200-250 Seiten hat eine Ziel-URL in der neuen FirstSpirit-Struktur zugewiesen
- [ ] **Given** Content-Typ-Analyse durchgeführt **When** Modul-Zuordnung definiert **Then** Jeder Typo3-Content-Typ (Textbild, Akkordeon, etc.) ist einem FirstSpirit-Modul zugeordnet
- [ ] **Given** Produktseiten analysiert **When** Mapping erstellt **Then** Alle 50-80 Produktseiten haben definierte Ziel-Struktur inkl. Kategoriezuordnung
- [ ] **Given** News-Artikel inventarisiert **When** Mapping erstellt **Then** Alle 100-150 News-Artikel haben Ziel-URLs und Kategoriezuordnung
- [ ] **Given** Sonderfälle identifiziert **When** Lösung definiert **Then** Für Typo3-Inhalte ohne direktes FirstSpirit-Äquivalent liegt Lösungsstrategie vor (z.B. manuell, alternatives Modul)

## Abhängigkeiten

- [ ] EPIC-009-S01 - Migrations-Konzept muss vorliegen
- [ ] EPIC-007-SXX - Finale Liste redaktioneller Module muss verfügbar sein
- [ ] Abstimmung mit TechnoMech erforderlich für neue URL-Struktur und Kategorisierung

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Format der Mapping-Tabelle festlegen (Excel, CSV, Datenbank)]
- [ ] [TBD - Versionierung des Mappings während Projekt (Änderungen erwartbar)]
- [ ] [TBD - Import-Mechanismus für Mapping in Migrations-Tools]

### Design/UI
- [ ] [Nicht relevant für diese Story]

### Test-Strategie
- [ ] [TBD - Validierung der Mapping-Vollständigkeit]
- [ ] [TBD - Review-Prozess für Mapping-Korrektheit]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 4.2 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument 4.2:**
- "Erstellung eines Migrations-Konzepts mit Mapping alter zu neuer Struktur"
- "Redirect-Konzept (301-Weiterleitungen) für alle alten URLs zur Bewahrung der SEO-Rankings"

**Mapping-Dimensionen:**
1. **URL-Mapping**: Alt-URL → Neu-URL (Basis für Redirects in Story-10)
2. **Content-Typ-Mapping**: Typo3-Element → FirstSpirit-Modul
3. **Kategorisierung**: Alte Kategorien → Neue Kategorien (Produkte, News)
4. **Asset-Mapping**: Asset-Pfade alt → Asset-Pfade neu

**Wichtig:**
- Mapping muss vor Start der eigentlichen Migration (Story-04 bis Story-08) finalisiert sein
- Enge Abstimmung mit TechnoMech für neue URL-Struktur und SEO-Optimierung
- Mapping ist "Living Document" - kann während Test-Migration angepasst werden

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
