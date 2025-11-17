---
title: "Text-Module implementieren (Rich Text Editor, Textbild-Kombination, Zitat)"
story_key: "EPIC-004-S01"
epic_key: "EPIC-004"
story_points: 8
priority: "Critical"
assignee: "[TBD]"
labels: ["cms", "modules", "text", "content"]
---

## User Story

**Als** Redakteur
**möchte ich** verschiedene Text-Module zur Gestaltung von Inhalten nutzen können
**damit** ich flexible und ansprechende Textinhalte auf der Website erstellen kann, ohne HTML-Kenntnisse zu benötigen

## Beschreibung

Implementierung der drei Text-Module gemäß Anforderungsdokument Abschnitt 2.3.1:

1. **Rich Text Editor**: Ermöglicht formatierte Texte mit Headlines (H2-H6), Listen, Links und Hervorhebungen
2. **Textbild-Kombination**: Kombiniert Text mit Bild, wobei das Bild wahlweise links, rechts, oben oder unten platziert werden kann
3. **Zitat-Modul**: Stellt Zitate hervorgehoben dar mit optionaler Quellenangabe

Alle Module müssen:
- Responsive sein (Mobile 320px-767px, Tablet 768px-1023px, Desktop 1024px-1920px, Large Desktop ab 1921px)
- WCAG 2.1 Level AA konform sein
- In FirstSpirit als wiederverwendbare Komponenten verfügbar sein
- Ohne technische Kenntnisse von Redakteuren bedienbar sein

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt eine neue Seite **When** er ein Rich Text Editor Modul hinzufügt **Then** kann er Texte mit Headlines (H2-H6), Listen (geordnet/ungeordnet), Links und Hervorhebungen (fett, kursiv) formatieren
- [ ] **Given** ein Redakteur nutzt das Textbild-Kombination Modul **When** er ein Bild hochlädt **Then** kann er die Position des Bildes wählen (links, rechts, oben, unten) und der Text fließt entsprechend um das Bild
- [ ] **Given** ein Redakteur fügt ein Zitat-Modul ein **When** er Zitattext und optionale Quellenangabe eingibt **Then** wird das Zitat visuell hervorgehoben dargestellt gemäß Design-Vorgaben
- [ ] **Given** ein Nutzer öffnet eine Seite mit Text-Modulen auf verschiedenen Geräten **When** die Seite geladen wird **Then** werden alle Text-Module responsive korrekt auf allen Breakpoints dargestellt
- [ ] **Given** ein Screen Reader Nutzer besucht eine Seite mit Text-Modulen **When** er die Seite vorliest **Then** sind alle Texte, Bilder (Alt-Texte) und Zitate barrierefrei zugänglich und semantisch korrekt strukturiert
- [ ] **Given** ein Redakteur ohne HTML-Kenntnisse **When** er die Text-Module nutzt **Then** kann er alle Funktionen intuitiv ohne technische Unterstützung verwenden

## Abhängigkeiten

- [ ] EPIC-002 - FirstSpirit CMS Setup & Konfiguration muss abgeschlossen sein
- [ ] Design-Vorgaben für Text-Module müssen von Designagentur geliefert sein
- [ ] Typografie-Spezifikationen (Schriftarten, Größen, Abstände) müssen definiert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Rich Text Editor Library auswählen (z.B. TinyMCE, CKEditor) oder FirstSpirit Standard-Editor nutzen]
- [ ] [TBD - Image Upload und Asset Management in FirstSpirit konfigurieren]
- [ ] [TBD - Technische Umsetzung der Bildpositionierung (CSS Grid, Flexbox)]
- [ ] [TBD - Lazy Loading für Bilder in Textbild-Kombination implementieren]
- [ ] [TBD - Alt-Text Pflichtfeld oder optional - Barrierefreiheits-Strategie definieren]

### Design/UI
- [ ] [TBD - Exakte Design-Spezifikationen für Zitat-Styling (Anführungszeichen, Hintergrund, Rahmen)]
- [ ] [TBD - Responsive Breakpoints für Bildgrößen definieren]
- [ ] [TBD - Typografie-Hierarchie für Headlines H2-H6 festlegen]

### Test-Strategie
- [ ] [TBD - Browser-Kompatibilitätstests für alle Text-Module planen]
- [ ] [TBD - Barrierefreiheits-Tests mit Screen Readern durchführen]
- [ ] [TBD - Performance-Tests bei vielen Rich Text Modulen auf einer Seite]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 2.3.1 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten zu EPIC-002 und Design identifiziert
- [ ] Story Points geschätzt (8 SP)

## Notizen

**Aus Anforderungsdokument:**
- Browser-Kompatibilität: Chrome, Firefox, Safari, Edge (jeweils aktuelle und letzte 2 Versionen)
- Performance-Anforderungen: Page Speed Score mind. 90/100 Desktop, 80/100 Mobile
- Lazy Loading für Bilder erforderlich (Abschnitt 1.2)
- Semantisches HTML5 für Barrierefreiheit (Abschnitt 1.3)

**Wichtig für Redaktionsschulung:**
- Diese Module sind Grundbausteine und werden in der Redaktionsschulung (Abschnitt 8.1) intensiv geschult
- Schulungsunterlagen und Video-Tutorials müssen für diese Module erstellt werden

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
