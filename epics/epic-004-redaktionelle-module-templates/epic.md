---
title: "Redaktionelle Module & Templates"
epic_key: "EPIC-004"
priority: "Critical"
labels: ["cms", "templates", "modules", "content"]
---

## Übersicht

Entwicklung aller redaktionellen Content-Module für das FirstSpirit CMS, die Redakteure zur flexiblen Gestaltung von Website-Inhalten benötigen. Dies umfasst Text-Module, Media-Module, strukturelle Module, interaktive Module und Produkt-Module, die als wiederverwendbare Bausteine im CMS zur Verfügung stehen.

## Geschäftlicher Wert

Die redaktionellen Module sind das Herzstück des Content Management Systems und ermöglichen:
- Redakteuren die eigenständige Erstellung und Pflege vielfältiger Inhalte ohne technische Unterstützung
- Konsistente Darstellung aller Inhalte gemäß Corporate Design
- Flexible Content-Gestaltung für unterschiedliche Anforderungen (Marketing, Produkte, News, FAQ)
- Reduktion der Time-to-Market für neue Inhalte durch vorgefertigte, getestete Module
- Wiederverwendbarkeit von Content-Bausteinen über verschiedene Seiten hinweg

## Umfang

### In Scope
- Text-Module: Rich Text Editor, Textbild-Kombination, Zitat-Modul
- Media-Module: Bildergalerie, Video-Modul, Download-Center
- Strukturelle Module: Hero-Banner, Call-to-Action, Accordion, Tabs, Spalten-Layout
- Interaktive Module: Kontaktformular, Teaser-Grid, Standortkarte
- Produkt-Module: Produktteaser, Produktvergleich, Technische Daten-Tabelle
- Responsive Darstellung für alle Breakpoints (Mobile, Tablet, Desktop, Large Desktop)
- Integration in FirstSpirit CMS als wiederverwendbare Komponenten

### Out of Scope
- Design-Erstellung (wird von externer Designagentur bereitgestellt)
- Backend-Logik für Produktdaten-API (siehe EPIC-006)
- Formular-Verarbeitung und E-Mail-Versand (siehe EPIC-007)
- Suchfunktionalität (siehe EPIC-005)
- Content-Migration (siehe EPIC-008)

## Akzeptanzkriterien (High-Level)

- [ ] Alle 15 definierten Module sind in FirstSpirit als wiederverwendbare Komponenten verfügbar
- [ ] Jedes Modul ist responsive und funktioniert auf allen definierten Breakpoints
- [ ] Redakteure können alle Module ohne technische Unterstützung verwenden
- [ ] Module entsprechen den Design-Vorgaben der Designagentur
- [ ] Alle Module sind barrierefrei gemäß WCAG 2.1 Level AA
- [ ] Module sind in der Redaktionsschulung dokumentiert und getestet

## Abhängigkeiten

- EPIC-002: FirstSpirit CMS Setup & Konfiguration (muss abgeschlossen sein)
- Design-Vorgaben von externer Designagentur müssen vorliegen
- Externe Abhängigkeiten:
  - Für Video-Modul: YouTube/Vimeo Embedding-Spezifikationen
  - Für Standortkarte: Google Maps oder OpenStreetMap API-Dokumentation
  - Für Formulare: Spam-Schutz-Lösung (reCAPTCHA oder vergleichbar)

## Anforderungsreferenz

**Relevante Abschnitte im Anforderungsdokument:**
- Abschnitt 2.3: Redaktionelle Module (Hauptabschnitt)
- Abschnitt 2.3.1: Text-Module (Rich Text Editor, Textbild-Kombination, Zitat-Modul)
- Abschnitt 2.3.2: Media-Module (Bildergalerie, Video-Modul, Download-Center)
- Abschnitt 2.3.3: Strukturelle Module (Hero-Banner, Call-to-Action, Accordion, Tabs, Spalten-Layout)
- Abschnitt 2.3.4: Interaktive Module (Kontaktformular, Teaser-Grid, Standortkarte)
- Abschnitt 2.3.5: Produkt-Module (Produktteaser, Produktvergleich, Technische Daten-Tabelle)
- Abschnitt 1.1: Design-Vorgaben (Breakpoints, Browser-Kompatibilität)
- Abschnitt 1.3: Barrierefreiheit (WCAG 2.1 Level AA)

**Hinweis:** Details für Stories müssen aus diesen Abschnitten gelesen werden.

## Schätzung

- Story Points (gesamt): 55
- Anzahl Stories (geschätzt): 9 Stories

## Risikoanalyse

**Technische Risiken:**
- FirstSpirit-Komplexität bei benutzerdefinierten Modulen könnte Entwicklungszeit erhöhen
- Integration externer Dienste (Google Maps, reCAPTCHA) könnte API-Limitierungen haben
- Performance-Risiko bei komplexen Modulen (z.B. Produktvergleich mit vielen Daten)

**Fachliche Risiken:**
- Design-Vorgaben könnten zu spät oder unvollständig geliefert werden
- Anforderungen an Module könnten sich während Redaktionsschulungen ändern
- Barrierefreiheits-Anforderungen könnten komplexer als erwartet sein

**Mitigationsstrategien:**
- Early Prototyping mit Redakteuren für wichtigste Module
- Enge Abstimmung mit Designagentur für Design-Tokens und Komponenten-Spezifikationen
- Barrierefreiheits-Tests von Anfang an einplanen

## Notizen

- Module sollten so generisch wie möglich sein für Wiederverwendbarkeit
- Redakteure müssen ohne HTML-Kenntnisse arbeiten können
- Performance-Budget pro Modul muss definiert werden (Page Speed Score beachten)
- Alle Module müssen in Redaktionsschulung (siehe Abschnitt 8.1) demonstriert werden

## Stories

- [EPIC-004-S01](./story-01.md) - Text-Module implementieren (Rich Text Editor, Textbild-Kombination, Zitat) (8 SP)
- [EPIC-004-S02](./story-02.md) - Media-Module implementieren (Bildergalerie, Video, Download-Center) (8 SP)
- [EPIC-004-S03](./story-03.md) - Strukturelle Module - Hero & CTA implementieren (5 SP)
- [EPIC-004-S04](./story-04.md) - Strukturelle Module - Navigation implementieren (Accordion, Tabs) (6 SP)
- [EPIC-004-S05](./story-05.md) - Strukturelle Module - Spalten-Layout implementieren (4 SP)
- [EPIC-004-S06](./story-06.md) - Interaktives Modul - Kontaktformular implementieren (7 SP)
- [EPIC-004-S07](./story-07.md) - Interaktives Modul - Teaser-Grid implementieren (5 SP)
- [EPIC-004-S08](./story-08.md) - Interaktives Modul - Standortkarte implementieren (6 SP)
- [EPIC-004-S09](./story-09.md) - Produkt-Module implementieren (Produktteaser, Produktvergleich, Technische Daten-Tabelle) (8 SP)

**Gesamt Story Points:** 57 SP
**Anzahl Stories:** 9

---

**WICHTIG:** Dieses Epic ist bewusst High-Level.
Details werden in den User Stories ausgearbeitet, die direkt aus dem Anforderungsdokument erstellt werden.
