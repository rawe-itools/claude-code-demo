---
title: "Screen Reader Kompatibilität"
story_key: "EPIC-005-S07"
epic_key: "EPIC-005"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["frontend", "accessibility", "screen-reader"]
---

## User Story

**Als** blinder oder sehbehinderter Website-Besucher
**möchte ich** die Website mit einem Screen Reader vollständig nutzen können
**damit** ich Zugang zu allen Inhalten und Funktionen habe

## Beschreibung

Screen Reader Kompatibilität ist essentiell für blinde und sehbehinderte Nutzer und ein Kernbestandteil von WCAG 2.1 Level AA. Die Website muss mit gängigen Screen Readern vollständig nutzbar sein.

Wichtige Aspekte:
- **Semantisches HTML**: Korrekte Verwendung von Heading-Hierarchie (h1-h6), Landmarks (header, nav, main, footer)
- **ARIA-Attribute**: Ergänzung wo HTML-Semantik nicht ausreicht (aria-label, aria-describedby, aria-live, etc.)
- **Alternative Texte**: Für alle informativen Bilder, Icons, Grafiken
- **Formular-Beschriftung**: Korrekte Labels und Fehlermeldungen
- **Dynamische Inhalte**: Screen Reader Announcements bei Content-Updates

## Akzeptanzkriterien

- [ ] **Given** ich nutze einen Screen Reader (JAWS, NVDA oder VoiceOver) **When** ich die Website öffne **Then** wird die Seitenstruktur korrekt vorgelesen (Überschriften, Landmarks, Navigation)
- [ ] **Given** ich navigiere mit einem Screen Reader durch die Website **When** ich durch Überschriften springe (h1-h6) **Then** ist die Heading-Hierarchie logisch und vollständig
- [ ] **Given** ich fokussiere Bilder mit dem Screen Reader **When** der Screen Reader das Bild ansagt **Then** wird ein aussagekräftiger Alt-Text vorgelesen
- [ ] **Given** ich fülle ein Formular mit Screen Reader aus **When** ich durch die Felder navigiere **Then** werden Labels, Platzhalter und Fehlermeldungen korrekt vorgelesen
- [ ] **Given** dynamische Inhalte werden geladen (z.B. Suchergebnisse, Notifications) **When** der Content erscheint **Then** wird dies vom Screen Reader angekündigt (aria-live)

## Abhängigkeiten

- [ ] EPIC-005-S05 - Semantisches HTML muss implementiert sein
- [ ] EPIC-005-S06 - Keyboard-Navigation muss implementiert sein
- [ ] Content-Module müssen definiert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - ARIA-Patterns für komplexe Komponenten: Tabs, Accordions, Modals, Carousels]
- [ ] [TBD - ARIA-Live Regions: Welche Bereiche brauchen aria-live="polite" vs "assertive"?]
- [ ] [TBD - Screen Reader Testing Setup: Welche Screen Reader? (JAWS, NVDA, VoiceOver, TalkBack)]
- [ ] [TBD - Visually Hidden Text: Utility-Class für Screen-Reader-Only Content]
- [ ] [TBD - Icon-Beschriftung: aria-label, aria-hidden, oder versteckter Text?]
- [ ] [TBD - SVG Accessibility: Wie werden SVG-Grafiken für Screen Reader zugänglich?]

### Design/UI
- [ ] [TBD - Welche Bilder sind dekorativ (alt="") vs informativ (alt="...")?]
- [ ] [TBD - Icon-Only Buttons: Brauchen aria-label oder visuelle Text-Labels?]
- [ ] [TBD - Loading-States und Skeleton Screens: Screen Reader Announcements?]

### Test-Strategie
- [ ] [TBD - Screen Reader Testing Matrix: Welche Kombinationen (Browser + Screen Reader + OS)?]
- [ ] [TBD - Automatisierte Tests: axe-core, pa11y oder ähnlich?]
- [ ] [TBD - User-Testing mit blinden/sehbehinderten Personen?]
- [ ] [TBD - Testing-Häufigkeit: Nur finale Abnahme oder kontinuierlich?]

## Definition of Ready

- [ ] WCAG 2.1 Screen Reader Anforderungen sind dokumentiert
- [ ] Screen Reader Testing-Tools/Setup sind definiert
- [ ] Semantisches HTML ist implementiert (EPIC-005-S05)
- [ ] Story Points sind geschätzt (3 SP)

## Notizen

**Aus Anforderungsdokument (Abschnitt 1.3):**
- Screen Reader Kompatibilität ist explizit gefordert als Teil der WCAG 2.1 Level AA Konformität

**Wichtige Screen Reader:**
- **JAWS** (Job Access With Speech) - Windows, kommerziell, am weitesten verbreitet
- **NVDA** (NonVisual Desktop Access) - Windows, kostenlos
- **VoiceOver** - macOS/iOS, integriert
- **TalkBack** - Android, integriert
- **Narrator** - Windows, integriert

**Wichtige ARIA-Attribute:**
- **aria-label**: Beschriftung für Elemente ohne sichtbaren Text
- **aria-labelledby**: Verweis auf beschreibendes Element
- **aria-describedby**: Zusätzliche Beschreibung
- **aria-live**: Ankündigung dynamischer Inhalte (polite, assertive, off)
- **aria-hidden**: Element vor Screen Reader verstecken
- **role**: Semantische Rolle (button, navigation, dialog, etc.)

**Häufige Fehler vermeiden:**
- Fehlende Alt-Texte bei Bildern
- Falsche Heading-Hierarchie (h1 → h3 ohne h2)
- Icon-Buttons ohne aria-label
- Formular-Inputs ohne Labels
- Dynamische Inhalte ohne aria-live Announcements
- Zu viele/falsche ARIA-Attribute (schlechter als keine)

**Testing-Empfehlung:**
- JAWS + Chrome/Firefox (Windows)
- NVDA + Firefox (Windows)
- VoiceOver + Safari (macOS)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
