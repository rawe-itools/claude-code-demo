---
title: "Kategorisierung und Verschlagwortung"
story_key: "EPIC-007-S02"
epic_key: "EPIC-007"
story_points: 2
priority: "High"
assignee: "[TBD]"
labels: ["news", "taxonomy", "cms"]
---

## User Story

**Als** Redakteur
**mochte ich** News-Artikel mit Kategorien und Tags versehen konnen
**damit** Inhalte thematisch strukturiert und fur Besucher leichter auffindbar sind

## Beschreibung

Diese Story erweitert die News-Artikel-Verwaltung um ein Taxonomie-System mit zwei Ebenen:

1. **Kategorien**: Hauptthemenbereiche zur groben Einordnung (z.B. "Produktneuheiten", "Unternehmensnews", "Fachartikel", "Veranstaltungen")
   - Ein Artikel kann einer oder mehreren Kategorien zugeordnet werden
   - Kategorien werden von Administratoren vordefiniert
   - Anzeige der Kategorie(n) auf Teaser-Karten und Detailseiten

2. **Tags/Schlagworter**: Flexible Verschlagwortung fur feinere thematische Zuordnung (z.B. "CNC-Technologie", "Automatisierung", "Industrie 4.0")
   - Redakteure konnen Tags frei vergeben oder aus bestehenden wahlen
   - Tags werden auf Detailseiten angezeigt
   - Klick auf Tag zeigt alle Artikel mit diesem Tag

Die Kategorisierung und Verschlagwortung dient als Basis fur die Filterfunktionen (Story EPIC-007-S03) und verbessert die inhaltliche Navigation.

## Akzeptanzkriterien

- [ ] **Given** ein Administrator ist im CMS eingeloggt **When** er Kategorien verwaltet **Then** kann er neue Kategorien anlegen, bearbeiten und loschen
- [ ] **Given** ein Redakteur erstellt einen News-Artikel **When** er den Artikel kategorisiert **Then** kann er eine oder mehrere vordefinierte Kategorien auswahlen
- [ ] **Given** ein Redakteur erstellt einen News-Artikel **When** er Tags hinzufugt **Then** kann er existierende Tags auswahlen oder neue Tags eingeben
- [ ] **Given** ein News-Artikel hat Kategorien zugewiesen **When** er auf der Ubersichtsseite angezeigt wird **Then** sind die Kategorien sichtbar (z.B. als Badges/Labels)
- [ ] **Given** ein News-Artikel hat Tags zugewiesen **When** die Detailseite angezeigt wird **Then** werden alle Tags unterhalb des Artikels angezeigt
- [ ] **Given** ein Besucher klickt auf einen Tag **When** die Tag-Seite geladen wird **Then** werden alle News-Artikel mit diesem Tag chronologisch aufgelistet

## Abhangigkeiten

- [ ] EPIC-007-S01 (News-Artikel Verwaltung) muss abgeschlossen sein
- [ ] FirstSpirit Taxonomie-Funktionen mussen verfugbar sein

## Offene Punkte fur Development Team

### Technische Klarung erforderlich
- [ ] [TBD - Datenmodell fur Kategorien und Tags entwerfen]
- [ ] [TBD - FirstSpirit Taxonomie-Komponenten konfigurieren]
- [ ] [TBD - Beziehung zwischen Artikeln und Kategorien/Tags modellieren (n:m)]
- [ ] [TBD - URL-Struktur fur Kategorie- und Tag-Seiten definieren]
- [ ] [TBD - Autocomplete-Funktion fur Tag-Eingabe implementieren]

### Design/UI
- [ ] [TBD - UI-Design fur Kategorie-Badges auf Teaser-Karten]
- [ ] [TBD - UI-Design fur Tag-Anzeige auf Detailseiten]
- [ ] [TBD - UI-Design fur Kategorie-/Tag-Ubersichtsseiten]

### CMS-Integration
- [ ] [TBD - Admin-Interface fur Kategorie-Verwaltung im CMS]
- [ ] [TBD - Tag-Eingabe-Komponente im CMS (Freitext oder Autocomplete)]
- [ ] [TBD - Validierung: Mindestens eine Kategorie erforderlich?]

### SEO
- [ ] [TBD - Meta-Tags fur Kategorie- und Tag-Seiten]
- [ ] [TBD - Canonical URLs bei mehrfachen Zuordnungen]
- [ ] [TBD - Strukturierte Daten fur Kategorien]

### Performance
- [ ] [TBD - Caching-Strategie fur Tag-/Kategorie-Seiten]
- [ ] [TBD - Lazy Loading bei vielen Tags pro Artikel]

### Test-Strategie
- [ ] [TBD - Test-Approach fur Taxonomie-Funktionen vom Team zu definieren]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument (6.3) ubernommen
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhangigkeiten identifiziert
- [x] Story Points geschatzt (2 SP)

## Notizen

**Aus Anforderungsdokument:**
- "Kategorisierung und Verschlagwortung" ist explizit gefordert (Abschnitt 6.3)
- Basis fur Filterfunktionen (siehe Story EPIC-007-S03)

**Zusatzliche Uberlegungen:**
- Kategorien als geschlossenes System (nur Admin kann anlegen)
- Tags als offenes System (Redakteure konnen frei vergeben)
- Vermeidung von Tag-Chaos: Empfehlung fur Tag-Namenskonventionen
- Mogliche Kategorien (Beispiele aus Maschinenbau-Kontext):
  - "Produktneuheiten"
  - "Unternehmensnews"
  - "Fachartikel"
  - "Veranstaltungen/Messen"
  - "Referenzprojekte"

**Integration mit Volltextsuche:**
- Kategorien und Tags sollten in Suchindex aufgenommen werden (EPIC-004)
- Facettierte Suche nach Kategorien/Tags

---

**WICHTIG:** Diese Story enthalt NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team wahrend Sprint Planning/Refinement erganzt.
