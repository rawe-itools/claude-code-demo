---
title: "Media-Management und Asset-Bibliothek"
story_key: "EPIC-002-S06"
epic_key: "EPIC-002"
story_points: 4
priority: "High"
assignee: "[TBD]"
labels: ["cms", "firstspirit", "media", "assets"]
---

## User Story

**Als** Redakteur
**möchte ich** ein professionelles Media-Management mit Asset-Bibliothek nutzen
**damit** ich Medien (Bilder, PDFs, Videos) effizient verwalten, wiederverwenden und in Inhalten einbinden kann

## Beschreibung

Einrichtung des Media-Managements mit Asset-Bibliothek in FirstSpirit. Diese Funktionalität ist gemäß Anforderungsdokument (Abschnitt 2.2) erforderlich und essentiell für die effiziente Arbeit der Redakteure.

Die Content-Migration (EPIC-004) umfasst ca. 500-800 Medien-Assets (Bilder, PDFs, Videos), daher ist ein leistungsfähiges Media-Management kritisch.

Umfang:
- Konfiguration der Asset-Bibliothek in FirstSpirit
- Einrichtung von Asset-Kategorien und -Strukturen
- Konfiguration von Asset-Metadaten (Titel, Alt-Text, Copyright, etc.)
- Upload-Funktionalität und Format-Validierung
- Suchfunktionen in der Asset-Bibliothek
- Vorschau-Funktionen für verschiedene Asset-Typen
- Dokumentation für Redakteure

## Akzeptanzkriterien

- [ ] **Given** FirstSpirit ist konfiguriert **When** die Asset-Bibliothek eingerichtet wird **Then** können Redakteure Medien (Bilder, PDFs, Videos) hochladen und verwalten
- [ ] **Given** ein hochgeladenes Asset **When** Metadaten hinzugefügt werden **Then** sind mindestens folgende Felder erfassbar: Titel, Beschreibung, Alt-Text (für Bilder), Copyright/Quelle, Kategorien/Tags
- [ ] **Given** mehrere Assets in der Bibliothek **When** ein Redakteur nach Assets sucht **Then** können Assets nach Titel, Tags, Kategorien und Dateiname gefiltert und gefunden werden
- [ ] **Given** ein Asset in der Bibliothek **When** dieses in Inhalten verwendet wird **Then** kann das Asset an mehreren Stellen wiederverwendet werden (Single Source of Truth)
- [ ] **Given** verschiedene Asset-Typen **When** diese in der Bibliothek aufgerufen werden **Then** ist eine Vorschau verfügbar (Thumbnail für Bilder, Icon für PDFs, Vorschau für Videos)

## Abhängigkeiten

- [ ] EPIC-002-S02: FirstSpirit Basis-Installation muss abgeschlossen sein
- [ ] EPIC-002-S03: Benutzer- und Rechteverwaltung muss konfiguriert sein (für Berechtigungen auf Assets)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - FirstSpirit Media-Management muss konfiguriert werden]
- [ ] [TBD - Storage-Konzept für Medien muss definiert werden (File System, Cloud Storage)]
- [ ] [TBD - Automatische Bildoptimierung und -konvertierung muss evaluiert werden]
- [ ] [TBD - Thumbnail-Generierung für Vorschauen muss implementiert werden]
- [ ] [TBD - Unterstützte Dateiformate und Größenlimits müssen definiert werden]
- [ ] [TBD - DAM-Integration (Digital Asset Management) für große Asset-Mengen muss geprüft werden]

### Fachliche Klärung erforderlich
- [ ] [TBD - Asset-Kategoriestruktur muss mit Auftraggeber definiert werden]
- [ ] [TBD - Metadaten-Schema muss mit Auftraggeber abgestimmt werden]
- [ ] [TBD - Workflow für Asset-Freigaben muss geklärt werden (optional)]

### Design/UI
- [ ] [TBD - UI für Asset-Bibliothek und Asset-Auswahl muss gestaltet werden]
- [ ] [TBD - Vorschau-Ansichten für verschiedene Asset-Typen müssen designt werden]

### Test-Strategie
- [ ] [TBD - Test mit großen Dateimengen erforderlich (Performance)]
- [ ] [TBD - Test mit verschiedenen Dateiformaten erforderlich]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 2.2, 4.1)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 2.2):**
- Media-Management mit Asset-Bibliothek

**Aus Anforderungsdokument (Abschnitt 4.1):**
- ca. 500-800 Medien-Assets (Bilder, PDFs, Videos) werden migriert

**Nutzen:**
- Effiziente Verwaltung großer Medienmengen
- Wiederverwendbarkeit von Assets (Single Source of Truth)
- Konsistente Metadaten für SEO und Barrierefreiheit
- Schnelles Auffinden von Assets durch Suche und Filterung

**Typische Media-Management Features:**
- Upload mit Drag & Drop
- Bulk-Upload mehrerer Dateien
- Automatische Thumbnail-Generierung
- Metadaten-Erfassung (Titel, Alt-Text, Copyright, Tags)
- Kategorisierung und Verschlagwortung
- Such- und Filterfunktionen
- Asset-Verwendungsnachweis (wo wird Asset verwendet?)
- Format-Validierung und Größenlimits
- Bildbearbeitung (Crop, Resize - optional)

**Hinweis:** Die Asset-Kategoriestruktur sollte die Content-Struktur und die Anforderungen der Redakteure widerspiegeln.

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
