---
title: "Downloads migrieren"
story_key: "EPIC-009-S08"
epic_key: "EPIC-009"
story_points: 2
priority: "Medium"
assignee: "[TBD]"
labels: ["migration", "downloads", "documents"]
---

## User Story

**Als** Produktmanager
**möchte ich** alle 20-30 Downloads (Broschüren, Datenblätter) von Typo3 zu FirstSpirit migriert haben
**damit** wichtige Dokumente im neuen CMS verfügbar sind und von Kunden heruntergeladen werden können

## Beschreibung

Migration aller Download-Dokumente von Typo3 zu FirstSpirit. Dies umfasst Produktbroschüren, technische Datenblätter, Handbücher und weitere Marketing-Materialien. Downloads werden im Download-Center bereitgestellt und sind oft mit Produktseiten verknüpft.

Laut Anforderungsdokument werden ca. 20-30 Downloads migriert.

## Akzeptanzkriterien

- [ ] **Given** Migrations-Tools bereit **When** Download-Migration durchgeführt **Then** Alle 20-30 Download-Dokumente sind in FirstSpirit importiert
- [ ] **Given** Downloads migriert **When** Dokumentmetadaten geprüft **Then** Titel, Beschreibung und Dateigröße sind korrekt übernommen
- [ ] **Given** Downloads in FirstSpirit **When** Verknüpfungen geprüft **Then** Alle Links von Produktseiten zu Downloads sind intakt
- [ ] **Given** Downloads migriert **When** Download-Center geprüft **Then** Alle Dokumente erscheinen im Download-Center mit Icon, Titel, Beschreibung und Dateigröße
- [ ] **Given** Migration abgeschlossen **When** Funktionstest durchgeführt **Then** Alle Downloads sind über Website abrufbar (keine 404-Fehler)

## Abhängigkeiten

- [ ] EPIC-009-S01 - Migrations-Konzept muss vorliegen
- [ ] EPIC-009-S02 - Migrations-Tools müssen bereit sein
- [ ] EPIC-009-S03 - Download-Mapping muss definiert sein
- [ ] EPIC-009-S05 - Produktseiten sollten migriert sein (Downloads werden dort verknüpft)
- [ ] EPIC-007-SXX - Download-Center-Modul muss in FirstSpirit verfügbar sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Export von Downloads aus Typo3 inkl. Metadaten]
- [ ] [TBD - Import-Struktur in FirstSpirit für Downloads]
- [ ] [TBD - Update von Download-Links in migriertem Content]
- [ ] [TBD - Kategorisierung von Downloads (Produktgruppe, Dokumenttyp)]
- [ ] [TBD - Handling von Versionierung (z.B. Datenblatt V1, V2)]

### Design/UI
- [ ] [Nicht relevant - Migrations-Prozess ist Backend-Aktivität]

### Test-Strategie
- [ ] [TBD - Funktionstest für alle Download-Links]
- [ ] [TBD - Validierung von Datei-Integrität (Checksums)]
- [ ] [TBD - Test des Download-Centers mit migrierten Dokumenten]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 4.1 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument 4.1:**
- "ca. 20-30 Downloads (Broschüren, Datenblätter)"

**Aus Anforderungsdokument 2.3.2 (Media-Module):**
- "Download-Center: Liste von Downloads mit Icon, Titel, Beschreibung, Dateigröße"

**Aus Anforderungsdokument 6.4 (Produktkatalog):**
- "Downloads (Datenblätter, Handbücher)" auf Produktdetailseiten

**Wichtig:**
- Downloads sind kritisch für Lead-Generierung (oft als Conversion-Ziel)
- Verknüpfung zu Produktseiten muss korrekt sein
- Metadaten (Titel, Beschreibung) sind wichtig für Auffindbarkeit

**Besonderheiten:**
- Kleinere Anzahl (20-30) im Vergleich zu anderen Assets
- Oft mehrfache Verwendung (Download im Download-Center UND auf Produktseite)
- Versionierung beachten (neueste Version muss ersichtlich sein)

**Abgrenzung:**
- Download-Tracking (Analytics) ist NICHT Teil dieser Story
- DSGVO-Konformität (z.B. Zustimmung vor Download) wird separat behandelt

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
