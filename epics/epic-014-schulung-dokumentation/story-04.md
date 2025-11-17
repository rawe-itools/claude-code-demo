---
title: "Redaktionshandbuch erstellen"
story_key: "EPIC-014-S04"
epic_key: "EPIC-014"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["documentation", "redaktion", "manual"]
---

## User Story

**Als** Redakteur
**möchte ich** ein umfassendes Redaktionshandbuch
**damit** ich alle Funktionen des CMS nachschlagen und Best Practices für die Content-Erstellung befolgen kann

## Beschreibung

Erstellung eines detaillierten Redaktionshandbuchs, das alle Aspekte der Content-Erstellung im FirstSpirit CMS abdeckt. Das Handbuch dient als Nachschlagewerk für den täglichen Redaktionsalltag und ergänzt die Schulungen.

**Inhalte des Redaktionshandbuchs:**
- Übersicht über FirstSpirit CMS (Benutzeroberfläche, grundlegende Bedienung)
- Schritt-für-Schritt-Anleitungen für alle redaktionellen Module (Text-Module, Media-Module, Strukturelle Module, Interaktive Module, Produkt-Module)
- Media-Management (Upload, Optimierung, Verwaltung von Assets)
- Workflow und Freigabeprozesse (Content-Erstellung, Review, Publikation)
- Best Practices für Content-Erstellung
- FAQ und Troubleshooting
- Screenshot-Dokumentation der wichtigsten Funktionen

**Zielgruppe:** Redakteure aus Marketing, Produktmanagement und Unternehmenskommunikation

## Akzeptanzkriterien

- [ ] **Given** alle redaktionellen Module sind implementiert **When** das Redaktionshandbuch erstellt wird **Then** ist jedes Modul mit Schritt-für-Schritt-Anleitung und Screenshots dokumentiert
- [ ] **Given** ein Redakteur hat eine Frage zur Bedienung **When** er das Handbuch konsultiert **Then** findet er innerhalb von 2 Minuten die relevante Information
- [ ] **Given** das Redaktionshandbuch ist verfügbar **When** neue Redakteure eingearbeitet werden **Then** können sie anhand des Handbuchs grundlegende Aufgaben eigenständig durchführen
- [ ] **Given** Workflow-Prozesse sind dokumentiert **When** ein Redakteur Content publizieren möchte **Then** kann er den korrekten Freigabeprozess im Handbuch nachschlagen
- [ ] **Given** das Handbuch ist erstellt **When** Feedback von Redakteuren eingeholt wird **Then** bewerten mindestens 80% das Handbuch als hilfreich und verständlich

## Abhängigkeiten

- [ ] EPIC-002-SXX - Alle redaktionellen Module müssen implementiert sein
- [ ] EPIC-013-SXX - FirstSpirit CMS muss vollständig eingerichtet sein
- [ ] EPIC-014-S06 - Style-Guide sollte integriert oder referenziert werden

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Format des Redaktionshandbuchs definieren (PDF, Online-Wiki, integrierte CMS-Hilfe)]
- [ ] [TBD - Zugriff und Verteilung des Handbuchs festlegen]
- [ ] [TBD - Versionierung bei späteren CMS-Updates klären]

### Design/UI
- [ ] [TBD - Template für Redaktionshandbuch gestalten]
- [ ] [TBD - Screenshots der CMS-Oberfläche erstellen und annotieren]
- [ ] [TBD - Infografiken für komplexe Workflows erstellen]

### Organisatorisch
- [ ] [TBD - Review durch erfahrene Redakteure organisieren]
- [ ] [TBD - Feedback-Runde nach Erstversion durchführen]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 8.3) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt
- [ ] Alle redaktionellen Module sind finalisiert und können dokumentiert werden

## Notizen

**Aus Anforderungsdokument:**
- Teil der Dokumentationsanforderungen (Abschnitt 8.3)
- Ergänzt die Redaktionsschulung (EPIC-014-S01)

**Wichtige Kapitel:**
1. **Einführung in FirstSpirit**
   - Login und Benutzeroberfläche
   - Grundlegende Navigation

2. **Redaktionelle Module** (basierend auf Abschnitt 2.3)
   - Text-Module (Rich Text Editor, Textbild-Kombination, Zitat-Modul)
   - Media-Module (Bildergalerie, Video-Modul, Download-Center)
   - Strukturelle Module (Hero-Banner, CTA, Accordion, Tabs, Spalten-Layout)
   - Interaktive Module (Kontaktformular, Teaser-Grid, Standortkarte)
   - Produkt-Module (Produktteaser, Produktvergleich, Technische Daten-Tabelle)

3. **Workflows**
   - Content-Erstellung
   - Freigabeprozess
   - Publikation
   - Archivierung

4. **Best Practices**
   - SEO-Optimierung (Meta-Tags, Alt-Texte)
   - Bildoptimierung
   - Barrierefreiheit

5. **Troubleshooting**
   - Häufige Probleme und Lösungen
   - Kontakt für Support

**Empfehlungen:**
- Visuelle Gestaltung mit vielen Screenshots
- Schritt-für-Schritt-Anleitungen
- Suchfunktion (bei digitaler Version)
- Quick Reference Guide als Beilage

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
