---
title: "News-Artikel Verwaltung und Darstellung"
story_key: "EPIC-007-S01"
epic_key: "EPIC-007"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["news", "cms", "content"]
---

## User Story

**Als** Redakteur
**mochte ich** News-Artikel im CMS erstellen, bearbeiten und publizieren konnen
**damit** ich aktuelle Unternehmensnachrichten und Fachartikel auf der Website veroffentlichen kann

## Beschreibung

Diese Story umfasst die Kernfunktionalitat des News-/Blog-Systems. Redakteure mussen in der Lage sein, News-Artikel im FirstSpirit CMS zu erstellen und zu verwalten. Die Artikel werden chronologisch auf einer Ubersichtsseite dargestellt.

Ein News-Artikel besteht aus:
- Headline/Titel
- Teaser-Text (Kurzbeschreibung)
- Haupttext (formatiert mit Rich Text Editor)
- Hauptbild (Featured Image)
- Publikationsdatum
- Autor
- Kategorien (siehe Story EPIC-007-S02)
- Tags/Schlagworter (siehe Story EPIC-007-S02)

Die Darstellung erfolgt auf zwei Ebenen:
1. **News-Ubersichtsseite**: Chronologische Liste aller publizierten Artikel mit Teaser-Ansicht
2. **News-Detailseite**: Vollstandige Darstellung eines einzelnen Artikels

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur ist im CMS eingeloggt **When** er einen neuen News-Artikel erstellt **Then** kann er alle erforderlichen Felder (Titel, Teaser, Haupttext, Bild, Datum, Autor) ausfullen
- [ ] **Given** ein News-Artikel ist vorbereitet **When** der Redakteur ihn publiziert **Then** erscheint der Artikel auf der News-Ubersichtsseite in chronologischer Reihenfolge (neueste zuerst)
- [ ] **Given** mehrere News-Artikel sind publiziert **When** ein Besucher die News-Ubersichtsseite aufruft **Then** werden die Artikel als Teaser-Karten mit Bild, Titel, Datum und Teaser-Text angezeigt
- [ ] **Given** ein Besucher klickt auf einen News-Artikel **When** die Detailseite geladen wird **Then** werden alle Inhalte (Titel, Hauptbild, Datum, Autor, vollstandiger Text) korrekt dargestellt
- [ ] **Given** ein News-Artikel ist publiziert **When** ein Redakteur ihn bearbeitet **Then** konnen alle Felder geandert werden und die Anderungen werden nach erneuter Publikation sichtbar
- [ ] **Given** die News-Ubersichtsseite enthalt mehr als 10 Artikel **When** ein Besucher die Seite aufruft **Then** wird eine Paginierung angezeigt (z.B. 10 Artikel pro Seite)

## Abhangigkeiten

- [ ] FirstSpirit CMS Setup abgeschlossen
- [ ] Design-Vorgaben fur News-Ubersicht und Detailseite vorhanden
- [ ] Rich Text Editor Modul im CMS konfiguriert
- [ ] Media-Management fur Bilder verfugbar

## Offene Punkte fur Development Team

### Technische Klarung erforderlich
- [ ] [TBD - CMS-Template-Struktur fur News-Artikel muss vom Team definiert werden]
- [ ] [TBD - Datenbankmodell fur News-Artikel entwerfen]
- [ ] [TBD - Paginierungs-Logik implementieren (Client-side oder Server-side)]
- [ ] [TBD - Caching-Strategie fur News-Ubersichtsseite definieren]
- [ ] [TBD - URL-Struktur fur News-Artikel festlegen (z.B. /news/2025/artikel-titel)]

### Design/UI
- [ ] [TBD - UI-Design fur News-Teaser-Karten erforderlich]
- [ ] [TBD - UI-Design fur News-Detailseite erforderlich]
- [ ] [TBD - Responsive Breakpoints fur News-Darstellung definieren]

### CMS-Integration
- [ ] [TBD - FirstSpirit Input-Komponenten fur News-Artikel konfigurieren]
- [ ] [TBD - Workflow fur News-Freigabe definieren (optional)]
- [ ] [TBD - Versionierung fur News-Artikel aktivieren]

### SEO
- [ ] [TBD - Meta-Tags (Title, Description) pro Artikel editierbar machen]
- [ ] [TBD - Strukturierte Daten (Schema.org Article) implementieren]
- [ ] [TBD - Open Graph Tags fur Social Media Shares konfigurieren]

### Test-Strategie
- [ ] [TBD - Test-Approach fur CMS-Integration vom Team zu definieren]
- [ ] [TBD - Performance-Tests fur News-Ubersichtsseite mit vielen Artikeln]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument (6.3) ubernommen
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhangigkeiten identifiziert
- [x] Story Points geschatzt (3 SP)

## Notizen

**Aus Anforderungsdokument:**
- Chronologische Auflistung ist Kernfunktion (Abschnitt 6.3)
- News-Artikel mussen uber Volltextsuche auffindbar sein (Integration mit EPIC-004)
- Teaser-Grid Modul (2.3.4) kann fur News-Ubersicht wiederverwendet werden

**Zusatzliche Uberlegungen:**
- Entwurfsmodus vs. Publikationsmodus fur Artikel
- Automatisches Speichern von Entwurfen
- Archivierung alter News-Artikel (ab wann?)
- Thumbnail-Generierung fur News-Bilder

---

**WICHTIG:** Diese Story enthalt NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team wahrend Sprint Planning/Refinement erganzt.
