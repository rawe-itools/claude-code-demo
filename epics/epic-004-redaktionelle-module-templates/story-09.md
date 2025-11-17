---
title: "Produkt-Module implementieren (Produktteaser, Produktvergleich, Technische Daten-Tabelle)"
story_key: "EPIC-004-S09"
epic_key: "EPIC-004"
story_points: 8
priority: "Critical"
assignee: "[TBD]"
labels: ["cms", "modules", "products", "comparison"]
---

## User Story

**Als** Redakteur
**möchte ich** spezialisierte Produkt-Module nutzen können
**damit** ich Produkte ansprechend präsentieren, vergleichen und technische Daten strukturiert darstellen kann

## Beschreibung

Implementierung der drei Produkt-Module gemäß Anforderungsdokument Abschnitt 2.3.5:

1. **Produktteaser**: Kompakte Produktdarstellung mit Bild, Kurzbeschreibung und Link
2. **Produktvergleich**: Gegenüberstellung von bis zu 3 Produkten
3. **Technische Daten-Tabelle**: Strukturierte Darstellung technischer Spezifikationen

Diese Module sind speziell für das Maschinenbau-Geschäft von TechnoMech konzipiert und ergänzen die allgemeinen Content-Module um produktspezifische Funktionen.

Typische Anwendungsfälle:
- Produktübersichtsseiten: Produktteaser in Grid-Darstellung
- Produktdetailseiten: Technische Daten-Tabelle für Spezifikationen
- Produktvergleich-Seiten: Kunde kann 2-3 Maschinen direkt vergleichen

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt einen Produktteaser **When** er Produktbild, Name, Kurzbeschreibung und Link konfiguriert **Then** wird der Produktteaser kompakt dargestellt mit allen Informationen
- [ ] **Given** ein Redakteur fügt mehrere Produktteaser hinzu **When** diese auf einer Seite angezeigt werden **Then** sind alle Teaser einheitlich gestaltet und können in Grid-Form dargestellt werden
- [ ] **Given** ein Redakteur erstellt ein Produktvergleich-Modul **When** er 2-3 Produkte auswählt **Then** werden diese nebeneinander mit vergleichbaren Merkmalen (Name, Bild, Spezifikationen, Preis) dargestellt
- [ ] **Given** ein Nutzer sieht einen Produktvergleich auf Desktop **When** die Seite geladen wird **Then** sind alle Produkte nebeneinander sichtbar mit vergleichbaren Attributen untereinander
- [ ] **Given** ein Nutzer sieht einen Produktvergleich auf Mobile **When** die Seite geladen wird **Then** werden die Produkte ggf. nacheinander dargestellt oder horizontal scrollbar gemacht (responsive)
- [ ] **Given** ein Redakteur erstellt eine Technische Daten-Tabelle **When** er Zeilen mit Eigenschaft und Wert hinzufügt **Then** wird eine strukturierte Tabelle dargestellt
- [ ] **Given** ein Nutzer sieht eine Technische Daten-Tabelle auf Mobile **When** die Seite geladen wird **Then** ist die Tabelle responsive (z.B. Card-Layout oder horizontal scrollbar)
- [ ] **Given** ein Screen Reader Nutzer **When** er eine Technische Daten-Tabelle vorliest **Then** werden Tabellenstruktur und Zuordnungen (Header, Cells) korrekt kommuniziert

## Abhängigkeiten

- [ ] EPIC-002 - FirstSpirit CMS Setup & Konfiguration muss abgeschlossen sein
- [ ] Design-Vorgaben für Produkt-Module müssen vorliegen
- [ ] EPIC-006 - API-Integration für Produktdetails (technische Daten aus PIM/ERP) läuft parallel
- [ ] Produktkatalog-Struktur muss in FirstSpirit definiert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Produktteaser: Manuelle Auswahl oder automatische Befüllung aus Produktkatalog]
- [ ] [TBD - Produktvergleich: Attribute für Vergleich fest oder konfigurierbar]
- [ ] [TBD - Produktvergleich: Client-Side Logik (Produkte auswählen, vergleichen) oder Server-Side]
- [ ] [TBD - Technische Daten-Tabelle: Daten manuell eingeben oder aus API abrufen (siehe EPIC-006)]
- [ ] [TBD - Preisanzeige: Falls Preise angezeigt werden, aus API oder manuell]
- [ ] [TBD - Verfügbarkeits-Status: Integration mit ERP für Lagerbestände]
- [ ] [TBD - Einheiten-Handling: Umrechnung zwischen verschiedenen Einheiten (mm/inch, kg/lbs)]

### Design/UI
- [ ] [TBD - Produktteaser Card-Design (Bild-Größe, Padding, Shadow, Hover-Effekt)]
- [ ] [TBD - Produktvergleich Layout: Side-by-Side auf Desktop, Swipe/Scroll auf Mobile]
- [ ] [TBD - Produktvergleich: Hervorhebung von Unterschieden vs. Gemeinsamkeiten]
- [ ] [TBD - Technische Daten-Tabelle Styling (Zebra-Streifen, Border, Responsive-Variante)]
- [ ] [TBD - Icons für Produkt-Features (z.B. Checkmarks für vorhandene Features)]
- [ ] [TBD - Preis-Darstellung Design (Größe, Hervorhebung, "ab"-Preis)]

### Integration mit API (EPIC-006)
- [ ] [TBD - Schnittstelle zwischen CMS-Produktdaten und API-Produktdaten definieren]
- [ ] [TBD - Caching-Strategie für API-Daten in Tabellen]
- [ ] [TBD - Fallback bei API-Ausfall: Welche Daten werden angezeigt]
- [ ] [TBD - Synchronisation: Produktänderungen im PIM/ERP vs. CMS]

### Test-Strategie
- [ ] [TBD - Responsive Tests für alle Produkt-Module]
- [ ] [TBD - Produktvergleich mit 2 vs. 3 Produkten testen]
- [ ] [TBD - Technische Daten-Tabelle mit vielen Zeilen (Performance, Lesbarkeit)]
- [ ] [TBD - API-Integration Tests (Daten korrekt dargestellt)]
- [ ] [TBD - Barrierefreiheits-Tests für Tabellen-Strukturen]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 2.3.5 und 6.4 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten zu EPIC-006 identifiziert
- [ ] Story Points geschätzt (8 SP)

## Notizen

**Aus Anforderungsdokument:**
- Produkt-Module in Abschnitt 2.3.5
- Produktkatalog-Details in Abschnitt 6.4:
  - Hierarchische Produktkategorien (3-4 Ebenen)
  - Produktübersichtsseiten mit Filterfunktionen
  - Produktdetailseiten mit Bildergalerie, Technischen Daten, Redaktionellen Beschreibungen, Downloads, Anfrage-Formular, Ähnliche Produkte
- API-Integration für Produktdaten in Abschnitt 3.2:
  - Technische Daten aus PIM/ERP: Abmessungen, Gewicht, Spezifikationen, Leistungsdaten, Verfügbarkeit, Preisinformationen
  - Redaktionelle Inhalte aus CMS: Beschreibungen, Marketing-Bilder, Videos, Downloads

**Business-Kontext:**
- TechnoMech verkauft Präzisionswerkzeugmaschinen (hochpreisig, komplex)
- Technische Spezifikationen sind kaufentscheidend
- Vergleichbarkeit verschiedener Maschinenmodelle wichtig
- ca. 50-80 Produktseiten müssen migriert werden (Abschnitt 4.1)

**Produktvergleich UX:**
- Maximal 3 Produkte für Übersichtlichkeit
- Wichtigste Unterscheidungsmerkmale oben
- "Jetzt anfragen" Button für jedes Produkt im Vergleich
- Mobile: Horizontal Scroll oder Accordion-Variante

**Technische Daten-Tabelle:**
- Typische Eigenschaften: Abmessungen, Gewicht, Leistung, Geschwindigkeit, Präzision, etc.
- Einheiten immer anzeigen (mm, kg, kW, etc.)
- Gruppierung von Eigenschaften (z.B. "Mechanische Daten", "Elektrische Daten")
- Export-Funktion (PDF) könnte wertvoll sein (nicht im Anforderungsdokument, aber erwägenswert)

**Performance-Überlegungen:**
- Produktbilder müssen optimiert sein (Lazy Loading)
- API-Daten cachen für schnellere Ladezeiten
- Bei vielen Produkten: Pagination oder Lazy Loading

**Barrierefreiheit:**
- Tabellen benötigen korrekte Header-Struktur (th, scope)
- Produktvergleich: Logische Lese-Reihenfolge für Screen Reader
- Alternativ-Texte für Produkt-Icons/Bilder

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
