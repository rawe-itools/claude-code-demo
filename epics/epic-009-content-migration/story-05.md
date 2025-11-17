---
title: "Produktseiten migrieren"
story_key: "EPIC-009-S05"
epic_key: "EPIC-009"
story_points: 5
priority: "Critical"
assignee: "[TBD]"
labels: ["migration", "content", "products"]
---

## User Story

**Als** Produktmanager
**möchte ich** alle 50-80 Produktseiten von Typo3 zu FirstSpirit migriert haben
**damit** die Produkt-Informationen im neuen CMS verfügbar sind und mit der API-Integration (aus EPIC-008) kombiniert werden können

## Beschreibung

Migration aller Produktseiten von Typo3 zu FirstSpirit. Produktseiten haben besondere Bedeutung, da sie kritisch für die Lead-Generierung sind und später mit der API-Integration für technische Produktdaten erweitert werden.

Laut Anforderungsdokument werden ca. 50-80 Produktseiten migriert. Die redaktionellen Inhalte (Beschreibungen, Marketing-Texte, Bilder) werden migriert, während technische Daten später per API eingebunden werden (nicht Teil dieser Story).

## Akzeptanzkriterien

- [ ] **Given** Migrations-Tools und Mapping bereit **When** Produktseiten-Migration durchgeführt **Then** Alle 50-80 Produktseiten sind in FirstSpirit importiert
- [ ] **Given** Produktseiten migriert **When** Produkt-Kategorisierung geprüft **Then** Alle Produkte sind in korrekter Kategorie-Hierarchie eingeordnet (gemäß Mapping)
- [ ] **Given** Produktseiten in FirstSpirit **When** Redaktionelle Inhalte geprüft **Then** Marketing-Texte, Beschreibungen und Bilder sind vollständig übernommen
- [ ] **Given** Produktseiten migriert **When** Produktverweise geprüft **Then** Cross-References zu "Ähnlichen Produkten" sind korrekt migriert
- [ ] **Given** Migration abgeschlossen **When** Vollständigkeitsprüfung **Then** Alle Top-Produkte (vom Kunden priorisiert) sind fehlerfrei migriert

## Abhängigkeiten

- [ ] EPIC-009-S01 - Migrations-Konzept muss vorliegen
- [ ] EPIC-009-S02 - Migrations-Tools müssen bereit sein
- [ ] EPIC-009-S03 - Content-Mapping inkl. Produkt-Kategorien muss finalisiert sein
- [ ] EPIC-007-SXX - Produkt-Module müssen in FirstSpirit verfügbar sein
- [ ] Abstimmung mit TechnoMech zur Priorisierung von Top-Produkten

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Extraktion von Produkt-Metadaten aus Typo3]
- [ ] [TBD - Mapping von Produkt-Kategorien (alt → neu)]
- [ ] [TBD - Behandlung von Produkt-Beziehungen (ähnliche Produkte, Zubehör)]
- [ ] [TBD - Placeholder für zukünftige API-Integration vorsehen]
- [ ] [TBD - Validierung der Produkt-Kategorisierung]

### Design/UI
- [ ] [Nicht relevant - Migrations-Prozess ist Backend-Aktivität]

### Test-Strategie
- [ ] [TBD - Produktspezifische Validierungskriterien]
- [ ] [TBD - Test-Produktseiten mit TechnoMech definieren]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 4.1 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument 4.1:**
- "ca. 50-80 Produktseiten"

**Aus Anforderungsdokument 3.2 (API-Integration):**
- "Redaktionelle Inhalte (aus CMS): Beschreibungstexte, Marketing-Bilder, Anwendungsbeispiele, Videos, Downloads"
- "Technische Daten (aus API): Abmessungen, Gewicht, technische Spezifikationen, Leistungsdaten, Verfügbarkeit, Preisinformationen"

**Wichtig:**
- Nur redaktionelle Inhalte werden migriert
- Technische Produktdaten kommen später per API (EPIC-008)
- Produktseiten sind kritisch für Lead-Generierung → hohe Priorität
- Kategorisierung muss korrekt sein für Navigation und Filter

**Abgrenzung:**
- API-Integration ist NICHT Teil dieser Story
- Content-Optimierung erfolgt in Story-09
- Produkt-Downloads werden in Story-08 migriert

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
