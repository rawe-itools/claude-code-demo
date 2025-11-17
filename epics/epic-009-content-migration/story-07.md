---
title: "Media-Assets migrieren"
story_key: "EPIC-009-S07"
epic_key: "EPIC-009"
story_points: 5
priority: "High"
assignee: "[TBD]"
labels: ["migration", "media", "assets"]
---

## User Story

**Als** Content-Manager
**möchte ich** alle 500-800 Medien-Assets (Bilder, PDFs, Videos) von Typo3 zu FirstSpirit migriert haben
**damit** alle visuellen und multimedialen Inhalte im neuen CMS verfügbar sind und in Seiten eingebunden werden können

## Beschreibung

Migration aller Medien-Assets von Typo3 zu FirstSpirit. Dies umfasst Bilder, PDFs und Videos, die in Seiten, Produktseiten und News-Artikeln verwendet werden. Die Assets müssen in die FirstSpirit Media-Bibliothek importiert und korrekt mit den Inhalten verknüpft werden.

Laut Anforderungsdokument werden ca. 500-800 Medien-Assets migriert. Die große Anzahl erfordert automatisierte Migration mit sorgfältiger Fehlerbehandlung.

## Akzeptanzkriterien

- [ ] **Given** Migrations-Tools bereit **When** Asset-Migration durchgeführt **Then** Alle 500-800 Medien-Assets sind in FirstSpirit Media-Bibliothek importiert
- [ ] **Given** Assets migriert **When** Asset-Typen geprüft **Then** Alle Formate (JPG, PNG, GIF, PDF, MP4, etc.) sind korrekt übernommen
- [ ] **Given** Assets in FirstSpirit **When** Asset-Referenzen geprüft **Then** Alle Verknüpfungen zwischen Assets und Content (Seiten, Produkte, News) sind intakt
- [ ] **Given** Bilder migriert **When** Bildmetadaten geprüft **Then** Alt-Texte, Titel und Beschreibungen sind übernommen (soweit in Typo3 vorhanden)
- [ ] **Given** Migration abgeschlossen **When** Vollständigkeitsprüfung **Then** Keine fehlenden Assets (broken Images) auf migrierten Seiten

## Abhängigkeiten

- [ ] EPIC-009-S01 - Migrations-Konzept muss vorliegen
- [ ] EPIC-009-S02 - Migrations-Tools müssen bereit sein
- [ ] EPIC-009-S03 - Asset-Mapping (Pfade alt → neu) muss definiert sein
- [ ] EPIC-004-SXX - FirstSpirit Media-Management muss konfiguriert sein
- [ ] EPIC-009-S04/S05/S06 - Seiten-Migration sollte parallel laufen (Assets werden dort referenziert)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Asset-Export aus Typo3 (Dateien + Metadaten)]
- [ ] [TBD - Import-Struktur in FirstSpirit Media-Bibliothek]
- [ ] [TBD - Handling großer Video-Dateien]
- [ ] [TBD - Deduplizierung von Assets (gleiche Datei mehrfach verwendet)]
- [ ] [TBD - Validierung der Asset-Integrität (Checksums)]
- [ ] [TBD - Update von Asset-Referenzen in migriertem Content]

### Design/UI
- [ ] [Nicht relevant - Migrations-Prozess ist Backend-Aktivität]

### Test-Strategie
- [ ] [TBD - Stichproben-Tests für verschiedene Asset-Typen]
- [ ] [TBD - Automatisierter Link-Checker für Asset-Referenzen]
- [ ] [TBD - Validierung von Bildqualität nach Migration]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 4.1 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument 4.1:**
- "ca. 500-800 Medien-Assets (Bilder, PDFs, Videos)"

**Aus Anforderungsdokument 4.3 (Content-Aufbereitung):**
- "Optimierung von Bildern (Format, Größe, Alt-Texte)"
- → Hinweis: Optimierung erfolgt in Story-09, diese Story fokussiert auf reine Migration

**Wichtig:**
- Große Anzahl (500-800 Assets) erhöht Fehlerrisiko
- Asset-Referenzen müssen nach Migration funktionieren (keine broken Images)
- Metadaten (Alt-Texte) sind kritisch für Barrierefreiheit
- Videos können sehr groß sein → spezielle Behandlung notwendig

**Besonderheiten:**
- Assets werden oft mehrfach verwendet (z.B. Logo auf vielen Seiten)
- Deduplizierung wichtig für Speicherplatz-Effizienz
- Pfad-Updates in bereits migrierten Seiten notwendig

**Abgrenzung:**
- Bildoptimierung (Größe, Format) erfolgt in Story-09
- Downloads (Broschüren, Datenblätter) werden in Story-08 behandelt

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
