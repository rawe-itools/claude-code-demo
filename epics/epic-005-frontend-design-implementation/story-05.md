---
title: "Barrierefreiheit WCAG 2.1 Level AA - Semantisches HTML"
story_key: "EPIC-005-S05"
epic_key: "EPIC-005"
story_points: 5
priority: "Critical"
assignee: "[TBD]"
labels: ["frontend", "accessibility", "wcag", "semantic-html"]
---

## User Story

**Als** Website-Besucher mit Sehbehinderung oder anderen Einschränkungen
**möchte ich** dass die Website barrierefrei und mit semantischem HTML strukturiert ist
**damit** ich alle Inhalte und Funktionen mit assistiven Technologien nutzen kann

## Beschreibung

Die Website muss WCAG 2.1 Level AA konform sein und semantisches HTML5 verwenden. Dies ist nicht nur eine rechtliche Anforderung, sondern verbessert auch SEO und Usability für alle Nutzer.

Kernaspekte:
- **Semantisches HTML5**: Verwendung von strukturellen Elementen (header, nav, main, article, section, aside, footer)
- **ARIA-Attribute**: Wo nötig für erweiterte Semantik
- **Farbkontraste**: WCAG 2.1 AA konforme Kontrastverhältnisse (mindestens 4.5:1 für normalen Text, 3:1 für großen Text)
- **Formular-Zugänglichkeit**: Labels, Fehlermeldungen, Validierung
- **Alternative Texte**: Für alle informativen Bilder

## Akzeptanzkriterien

- [ ] **Given** ich analysiere den HTML-Code **When** ich die Struktur prüfe **Then** werden semantische HTML5-Elemente korrekt verwendet (header, nav, main, etc.)
- [ ] **Given** ich führe einen WCAG 2.1 AA Audit durch **When** ich die Farbkontraste prüfe **Then** erreichen alle Text-Hintergrund-Kombinationen mindestens 4.5:1 (normaler Text) bzw. 3:1 (großer Text)
- [ ] **Given** ich inspiziere Bilder auf der Website **When** ich die img-Tags prüfe **Then** haben alle informativen Bilder aussagekräftige Alt-Texte
- [ ] **Given** ich prüfe Formulare **When** ich die Struktur analysiere **Then** sind alle Input-Felder mit korrekten Labels verbunden
- [ ] **Given** ich führe einen automatisierten Accessibility-Test durch (axe, WAVE) **When** ich die Ergebnisse prüfe **Then** gibt es keine WCAG 2.1 Level AA Violations

## Abhängigkeiten

- [ ] EPIC-005-S01 - Responsive Layout muss implementiert sein
- [ ] Design-Vorgaben von externer Agentur müssen WCAG 2.1 AA Kontraste berücksichtigen
- [ ] EPIC-005-S06 - Keyboard-Navigation (ergänzende Story)
- [ ] EPIC-005-S07 - Screen Reader Kompatibilität (ergänzende Story)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Accessibility-Testing-Tools: axe DevTools, WAVE, Lighthouse Accessibility Audit?]
- [ ] [TBD - ARIA-Patterns für komplexe Komponenten: Welche Component Library unterstützt ARIA?]
- [ ] [TBD - Automatisierte Accessibility-Tests im CI/CD?]
- [ ] [TBD - Farbkontrast-Checker-Tool in Design-Handoff-Prozess integrieren?]
- [ ] [TBD - Skip-Navigation Links: Implementierung und Styling?]
- [ ] [TBD - Focus-Management bei dynamischen Inhalten (Modals, Tabs, Accordions)?]

### Design/UI
- [ ] [TBD - Design-Agentur muss Farbkontraste WCAG 2.1 AA konform liefern]
- [ ] [TBD - Focus-Indicator Design: Ausreichend sichtbar für WCAG 2.1 AA?]
- [ ] [TBD - Error-States und Validierungs-Feedback Design]

### Test-Strategie
- [ ] [TBD - Manuelle Accessibility-Audits durch Experten oder intern?]
- [ ] [TBD - Welche assistiven Technologien werden für Tests verwendet? (JAWS, NVDA, VoiceOver)]
- [ ] [TBD - User-Testing mit Menschen mit Behinderungen?]

## Definition of Ready

- [ ] WCAG 2.1 Level AA Anforderungen sind dokumentiert
- [ ] Design-Vorgaben berücksichtigen Accessibility (Kontraste, Focus-States)
- [ ] Accessibility-Testing-Tools sind definiert
- [ ] Story Points sind geschätzt (5 SP)

## Notizen

**Aus Anforderungsdokument (Abschnitt 1.3):**
- WCAG 2.1 Level AA Konformität ist Pflicht
- Semantisches HTML5 erforderlich
- Keyboard-Navigation (siehe EPIC-005-S06)
- Screen Reader Kompatibilität (siehe EPIC-005-S07)

**Wichtige WCAG 2.1 AA Anforderungen:**
1. **Wahrnehmbar**: Textalternativen, Zeitbasierte Medien, Anpassbar, Unterscheidbar
2. **Bedienbar**: Tastaturbedienbar, Ausreichend Zeit, Anfälle vermeiden, Navigierbar
3. **Verständlich**: Lesbar, Vorhersehbar, Hilfe bei Eingaben
4. **Robust**: Kompatibel mit assistiven Technologien

**Rechtliche Hinweise:**
- BITV 2.0 (Deutschland) basiert auf WCAG 2.1 Level AA
- EU Web Accessibility Directive verpflichtet zu WCAG 2.1 Level AA
- Nicht-Konformität kann zu Abmahnungen führen

**Häufige Fehler vermeiden:**
- Fehlende Alt-Texte bei Bildern
- Unzureichende Farbkontraste
- Fehlende Formular-Labels
- Nicht-semantisches Markup (div/span statt header/nav)
- Fehlende ARIA-Labels bei Icons/Buttons

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
