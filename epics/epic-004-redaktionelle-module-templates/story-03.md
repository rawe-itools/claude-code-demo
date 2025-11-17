---
title: "Strukturelle Module - Hero & CTA implementieren"
story_key: "EPIC-004-S03"
epic_key: "EPIC-004"
story_points: 5
priority: "Critical"
assignee: "[TBD]"
labels: ["cms", "modules", "hero", "cta"]
---

## User Story

**Als** Redakteur
**möchte ich** Hero-Banner und Call-to-Action Module nutzen können
**damit** ich visuell ansprechende Einstiege und klare Handlungsaufforderungen auf Seiten platzieren kann

## Beschreibung

Implementierung von zwei zentralen strukturellen Modulen gemäß Anforderungsdokument Abschnitt 2.3.3:

1. **Hero-Banner**: Großflächiger visueller Einstieg mit Headline, Text und CTA-Buttons
2. **Call-to-Action**: Aufforderung zur Handlung mit Button

Diese Module sind besonders wichtig für:
- Landing Pages und Homepage
- Lead-Generierung
- Conversion-Optimierung
- Aufmerksamkeitslenkung

Beide Module müssen responsive sein und auf allen Breakpoints visuell überzeugend wirken.

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt ein Hero-Banner **When** er Headline, Text, Hintergrundbild und bis zu 2 CTA-Buttons konfiguriert **Then** wird das Hero-Banner großflächig und visuell prominent dargestellt
- [ ] **Given** ein Redakteur nutzt ein Hero-Banner **When** er kein Hintergrundbild hochlädt **Then** kann er alternativ eine Hintergrundfarbe wählen oder ein Video als Hintergrund einbetten
- [ ] **Given** ein Redakteur fügt ein Call-to-Action Modul ein **When** er Button-Text, Button-Link und optionalen Beschreibungstext eingibt **Then** wird die CTA visuell hervorgehoben dargestellt
- [ ] **Given** ein Nutzer öffnet eine Seite mit Hero-Banner auf Mobile **When** die Seite geladen wird **Then** wird das Hero-Banner responsive angepasst (z.B. kleinere Headline, gestapelte Buttons)
- [ ] **Given** ein Nutzer nutzt Keyboard-Navigation **When** er zu einem Hero-Banner oder CTA navigiert **Then** sind alle Buttons fokussierbar und per Enter aktivierbar
- [ ] **Given** ein Redakteur erstellt mehrere CTAs auf einer Seite **When** er die Seite speichert **Then** können verschiedene CTA-Stile gewählt werden (primär, sekundär) gemäß Design-Vorgaben

## Abhängigkeiten

- [ ] EPIC-002 - FirstSpirit CMS Setup & Konfiguration muss abgeschlossen sein
- [ ] Design-Vorgaben für Hero-Banner und CTA-Buttons müssen vorliegen
- [ ] Button-Styles und Farben müssen im Design-System definiert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Hero-Banner Höhen-Konfiguration: Feste Höhen oder Aspect Ratio]
- [ ] [TBD - Video-Background Implementierung für Hero-Banner]
- [ ] [TBD - Parallax-Effekt für Hero-Banner evaluieren (falls gewünscht)]
- [ ] [TBD - CTA-Button Tracking-Integration für Analytics vorbereiten]
- [ ] [TBD - Lazy Loading für Hero-Background-Images implementieren]
- [ ] [TBD - Text-Overlay Kontrast-Prüfung für Barrierefreiheit]

### Design/UI
- [ ] [TBD - Hero-Banner Typography Größen für verschiedene Breakpoints]
- [ ] [TBD - CTA-Button Varianten (primär, sekundär, tertiär) Design]
- [ ] [TBD - Hero-Banner Text-Positionierung (linksbündig, zentriert, rechtsbündig)]
- [ ] [TBD - Animations-Effekte für Hero-Banner (Fade-in, Slide-in) falls gewünscht]
- [ ] [TBD - Mobile Hero-Banner Höhe und Text-Größenanpassung]

### Test-Strategie
- [ ] [TBD - Kontrast-Tests für Text auf Bildern (WCAG AA mindestens 4.5:1)]
- [ ] [TBD - Performance-Tests mit großen Hero-Background-Images]
- [ ] [TBD - A/B-Testing Setup für CTA-Button Varianten vorbereiten]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 2.3.3 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt (5 SP)

## Notizen

**Aus Anforderungsdokument:**
- Hero-Banner sind typischerweise das erste Element auf Landing Pages
- Lead-Generierung ist ein wichtiges Projektziel (Abschnitt 1.2)
- Performance-Anforderungen: Page Speed Score mind. 90/100 Desktop, 80/100 Mobile
- WCAG 2.1 Level AA: Kontrast zwischen Text und Hintergrund muss ausreichend sein

**Business-Kontext:**
- Hero-Banner und CTAs sind entscheidend für Conversion-Optimierung
- Werden intensiv im Marketing für Kampagnen-Landing-Pages genutzt
- Analytics-Tracking für CTA-Klicks ist wichtig für ROI-Messung (siehe Abschnitt 5.2)

**Best Practices:**
- Hero-Banner sollten schnell laden (above the fold)
- CTA-Buttons sollten klare, aktionsorientierte Texte haben
- Mobile-First Design wichtig, da viele Nutzer mobil zugreifen

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
