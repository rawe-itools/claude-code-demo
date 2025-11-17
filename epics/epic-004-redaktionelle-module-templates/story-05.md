---
title: "Strukturelle Module - Spalten-Layout implementieren"
story_key: "EPIC-004-S05"
epic_key: "EPIC-004"
story_points: 4
priority: "High"
assignee: "[TBD]"
labels: ["cms", "modules", "layout", "grid"]
---

## User Story

**Als** Redakteur
**möchte ich** ein flexibles Spalten-Layout Modul nutzen können
**damit** ich Inhalte strukturiert in 2-4 Spalten anordnen und übersichtlich präsentieren kann

## Beschreibung

Implementierung des Spalten-Layout Moduls gemäß Anforderungsdokument Abschnitt 2.3.3:

**Spalten-Layout**: Flexibles 2-4 Spalten Layout für strukturierte Inhalte

Das Modul muss folgende Flexibilität bieten:
- Wählbare Spaltenanzahl: 2, 3 oder 4 Spalten
- Responsive Verhalten: Spalten brechen auf kleineren Screens um
- Innerhalb jeder Spalte können andere Content-Module platziert werden
- Gleichmäßige oder individuelle Spaltenbreiten (z.B. 2/3 + 1/3 Layout)

Typische Anwendungsfälle:
- Service-Übersichten (z.B. 3 Dienstleistungen nebeneinander)
- Feature-Listen (z.B. 4 Produkt-Features in Spalten)
- Team-Vorstellung (z.B. 3 Mitarbeiter nebeneinander)
- Zahlen/Fakten präsentieren

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt ein Spalten-Layout **When** er die Spaltenanzahl wählt (2, 3 oder 4) **Then** werden die Spalten gleichmäßig nebeneinander angezeigt
- [ ] **Given** ein Redakteur hat ein Spalten-Layout erstellt **When** er Inhalte in die Spalten einfügt **Then** kann er beliebige andere Content-Module (Text, Bilder, etc.) in jede Spalte platzieren
- [ ] **Given** ein Redakteur möchte ungleiche Spaltenbreiten **When** er ein 2-Spalten-Layout wählt **Then** kann er optional Layout-Varianten wählen (z.B. 50/50, 66/33, 33/66)
- [ ] **Given** ein Nutzer öffnet eine Seite mit Spalten-Layout auf Desktop **When** die Seite geladen wird **Then** werden die Spalten nebeneinander dargestellt gemäß gewählter Konfiguration
- [ ] **Given** ein Nutzer öffnet eine Seite mit Spalten-Layout auf Tablet **When** die Seite geladen wird **Then** brechen 4-Spalten-Layouts auf 2 Spalten um und 3-Spalten-Layouts ggf. auf 2 oder 3 Spalten (responsive)
- [ ] **Given** ein Nutzer öffnet eine Seite mit Spalten-Layout auf Mobile **When** die Seite geladen wird **Then** werden alle Spalten untereinander gestapelt (1 Spalte)
- [ ] **Given** ein Screen Reader Nutzer **When** er eine Seite mit Spalten-Layout vorliest **Then** werden die Inhalte in logischer Reihenfolge vorgelesen (keine Layout-bedingte Verwirrung)

## Abhängigkeiten

- [ ] EPIC-002 - FirstSpirit CMS Setup & Konfiguration muss abgeschlossen sein
- [ ] Design-Vorgaben für Spalten-Layout und Abstände müssen vorliegen
- [ ] Alle anderen Content-Module (Text, Bilder, etc.) müssen implementiert sein für Verschachtelung

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Layout-Technologie: CSS Grid oder Flexbox]
- [ ] [TBD - Spalten-Verschachtelung: Dürfen Spalten-Layouts innerhalb von Spalten erstellt werden]
- [ ] [TBD - Responsive Breakpoints für Spalten-Umbruch exakt definieren]
- [ ] [TBD - Gutter-Größe (Abstand zwischen Spalten) konfigurierbar oder fest]
- [ ] [TBD - Vertikale Ausrichtung der Spalten-Inhalte: Top, Middle, Bottom, Stretch]
- [ ] [TBD - Maximale Verschachtelungstiefe von Modulen innerhalb von Spalten]

### Design/UI
- [ ] [TBD - Gutter-Größen für verschiedene Breakpoints (z.B. 30px Desktop, 20px Tablet, 15px Mobile)]
- [ ] [TBD - Verfügbare Layout-Varianten für 2-Spalten (50/50, 66/33, 33/66, 75/25, 25/75)]
- [ ] [TBD - Verfügbare Layout-Varianten für 3-Spalten (33/33/33, 50/25/25, etc.)]
- [ ] [TBD - Hintergrund-Optionen für Spalten (Farbe, Bild) oder nur Content]
- [ ] [TBD - Padding innerhalb jeder Spalte definieren]

### Test-Strategie
- [ ] [TBD - Responsive Tests auf verschiedenen Breakpoints]
- [ ] [TBD - Verschachtelungs-Tests (Spalten mit verschiedenen Modulen kombinieren)]
- [ ] [TBD - Browser-Kompatibilitätstests (besonders ältere Browser bei CSS Grid)]
- [ ] [TBD - Barrierefreiheits-Tests: Semantische Reihenfolge bei komplexen Layouts]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 2.3.3 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt (4 SP)

## Notizen

**Aus Anforderungsdokument:**
- Flexibles 2-4 Spalten Layout für strukturierte Inhalte (Abschnitt 2.3.3)
- Responsive Design für Breakpoints: Mobile 320-767px, Tablet 768-1023px, Desktop 1024-1920px, Large Desktop ab 1921px (Abschnitt 1.1)
- Semantisches HTML5 erforderlich (Abschnitt 1.3)

**Typische Anwendungsfälle:**
- Service-Seiten: 3 Dienstleistungen mit Icon, Titel, Kurzbeschreibung
- Team-Seite: 4 Mitarbeiter mit Foto, Name, Position, Kontakt
- Feature-Highlights: 4 Produkt-Features in Spalten
- Zahlen/Statistiken: 3-4 Key-Metrics nebeneinander

**UX Best Practices:**
- Auf Mobile immer stapeln für bessere Lesbarkeit
- Gleich hohe Spalten für visuelles Gleichgewicht (oder explizit gewünscht unterschiedlich)
- Ausreichend Gutter zwischen Spalten für Lesbarkeit
- Nicht zu viele Spalten auf einmal (max. 4) für Übersichtlichkeit

**Performance-Überlegungen:**
- CSS Grid bietet bessere Performance als JavaScript-basierte Layouts
- Spalten-Layout sollte keine zusätzlichen HTTP-Requests verursachen
- Lazy Loading von Inhalten innerhalb der Spalten beachten

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
