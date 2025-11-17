---
title: "Barrierefreiheits-Test (WCAG 2.1 AA)"
story_key: "EPIC-013-S06"
epic_key: "EPIC-013"
story_points: 4
priority: "High"
assignee: "[TBD]"
labels: ["testing", "accessibility", "wcag", "qa"]
---

## User Story

**Als** Accessibility-Verantwortlicher
**möchte ich** die Website auf WCAG 2.1 Level AA Konformität testen
**damit** sichergestellt ist, dass die Website für alle Nutzer barrierefrei zugänglich ist, einschließlich Menschen mit Behinderungen

## Beschreibung

Systematischer Barrierefreiheits-Test gemäß Anforderungsdokument Abschnitt 1.3 und 7.1. Die Website muss WCAG 2.1 Level AA konform sein, um allen Nutzern gleichberechtigten Zugang zu ermöglichen.

**Barrierefreiheits-Anforderungen (Abschnitt 1.3):**
- WCAG 2.1 Level AA Konformität
- Semantisches HTML5
- Keyboard-Navigation
- Screen Reader Kompatibilität

**Test-Umfang:**
- Überprüfung der WCAG 2.1 Level AA Konformität (alle 4 Prinzipien: Wahrnehmbar, Bedienbar, Verständlich, Robust)
- Semantisches HTML5 Audit (korrekte HTML-Elemente, ARIA-Attribute)
- Keyboard-Navigation Testing (alle interaktiven Elemente per Tastatur bedienbar)
- Screen Reader Testing (NVDA, JAWS, VoiceOver)
- Farbkontrast-Prüfung (Text-zu-Hintergrund Kontrast mindestens 4.5:1)
- Fokus-Management (sichtbare Fokus-Indikatoren)
- Alternative Texte für Bilder und Medien
- Formular-Labels und Fehlermeldungen (Screen Reader kompatibel)
- Video/Audio-Untertitel und Transkripte (falls Videos vorhanden)

## Akzeptanzkriterien

- [ ] **Given** die Website wird mit automatisierten Accessibility-Tools getestet **When** alle Seiten analysiert werden **Then** werden keine kritischen WCAG 2.1 Level AA Verstöße gefunden
- [ ] **Given** die HTML-Struktur wird geprüft **When** semantisches HTML analysiert wird **Then** sind alle Elemente semantisch korrekt (nav, main, header, footer, article, section, h1-h6)
- [ ] **Given** die Website wird nur mit Tastatur bedient **When** durch alle Seiten navigiert wird **Then** sind alle interaktiven Elemente (Links, Buttons, Formulare, Dropdown-Menüs) per Tastatur erreichbar und bedienbar
- [ ] **Given** die Website wird mit Screen Reader getestet **When** NVDA, JAWS oder VoiceOver verwendet wird **Then** werden alle Inhalte korrekt vorgelesen und strukturiert präsentiert
- [ ] **Given** Farbkontraste werden geprüft **When** Text-zu-Hintergrund Kontraste gemessen werden **Then** beträgt das Kontrastverhältnis mindestens 4.5:1 (Normal-Text) bzw. 3:1 (Großtext)
- [ ] **Given** Fokus-Indikatoren werden geprüft **When** mit Tastatur durch die Seite navigiert wird **Then** sind alle fokussierten Elemente visuell deutlich erkennbar
- [ ] **Given** Bilder werden geprüft **When** alle Bilder analysiert werden **Then** haben alle inhaltlich relevanten Bilder aussagekräftige Alt-Texte (dekorative Bilder: alt="")
- [ ] **Given** Formulare werden geprüft **When** Formular-Elemente analysiert werden **Then** haben alle Eingabefelder Labels (label-Element oder aria-label) und Fehlermeldungen sind Screen Reader zugänglich
- [ ] **Given** ARIA-Attribute werden geprüft **When** dynamische Inhalte analysiert werden **Then** sind ARIA-Attribute korrekt verwendet (aria-label, aria-describedby, aria-live für dynamische Updates)
- [ ] **Given** Videos werden geprüft **When** Video-Inhalte vorhanden sind **Then** sind Untertitel oder Transkripte verfügbar (falls Videos vorhanden)

## Abhängigkeiten

- [ ] Alle Seiten und Module müssen implementiert und auf Staging deployed sein
- [ ] Design muss Farbkontraste berücksichtigen (wird von Designagentur geliefert)
- [ ] Screen Reader Software muss für Testing verfügbar sein (NVDA, JAWS, VoiceOver)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Accessibility-Testing-Tools definieren (axe DevTools, WAVE, Lighthouse Accessibility)]
- [ ] [TBD - Screen Reader Software organisieren (NVDA kostenlos, JAWS Lizenz, VoiceOver auf Mac)]
- [ ] [TBD - Manuelle vs. automatisierte Accessibility-Tests (automatisiert deckt nur 30-40% ab)]
- [ ] [TBD - ARIA-Patterns für interaktive Komponenten definieren (Tabs, Accordions, Modals)]
- [ ] [TBD - Accessibility-Schulung für Team (WCAG 2.1 Grundlagen)]

### Test-Strategie
- [ ] [TBD - WCAG 2.1 Checklist als Basis nutzen]
- [ ] [TBD - Priorisierung kritischer vs. nicht-kritischer Verstöße]
- [ ] [TBD - Re-Testing nach Accessibility-Fixes planen]
- [ ] [TBD - Externes Accessibility-Audit erwägen (spezialisierte Partner)]

### Design/UI
- [ ] Farbkontraste müssen bereits im Design berücksichtigt sein (Designagentur)
- [ ] Fokus-Indikatoren müssen visuell gestaltet sein

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 1.3, 7.1)
- [ ] Akzeptanzkriterien definiert (fachlich testbar)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 1.3 - Barrierefreiheit):**
- "WCAG 2.1 Level AA Konformität"
- "Semantisches HTML5"
- "Keyboard-Navigation"
- "Screen Reader Kompatibilität"

**Aus Anforderungsdokument (Abschnitt 7.1):**
- "Barrierefreiheits-Test (WCAG 2.1 AA)"

**WCAG 2.1 Level AA - 4 Prinzipien:**
1. **Wahrnehmbar:** Informationen und UI-Komponenten müssen so dargestellt werden, dass Nutzer sie wahrnehmen können
   - Alternative Texte für Bilder
   - Untertitel für Videos
   - Ausreichende Farbkontraste
   - Inhalte in verschiedenen Formaten verfügbar

2. **Bedienbar:** UI-Komponenten und Navigation müssen bedienbar sein
   - Tastatur-Zugänglichkeit
   - Ausreichend Zeit zum Lesen/Nutzen von Inhalten
   - Keine blinkenden Inhalte (Epilepsie-Risiko)
   - Klare Navigation

3. **Verständlich:** Informationen und Bedienung der UI müssen verständlich sein
   - Lesbare Texte
   - Vorhersehbare Funktionen
   - Hilfe bei Eingabefehlern

4. **Robust:** Inhalte müssen robust genug sein, um von verschiedenen User Agents interpretiert werden zu können
   - Valides HTML
   - Kompatibel mit assistiven Technologien (Screen Reader)

**Wichtige Accessibility-Tools:**
- axe DevTools (Browser-Extension, automatisierte Tests)
- WAVE Web Accessibility Evaluation Tool
- Lighthouse Accessibility Audit (Chrome DevTools)
- NVDA (kostenloser Screen Reader, Windows)
- JAWS (kommerzieller Screen Reader, Windows)
- VoiceOver (Screen Reader, macOS/iOS)
- Color Contrast Analyzer

**Kritische Bereiche für Accessibility-Testing:**
- Formulare (Labels, Fehlermeldungen, Validierung)
- Navigation (Hauptmenü, Breadcrumbs)
- Interaktive Module (Tabs, Accordions, Modals)
- Bilder und Videos (Alt-Texte, Untertitel)
- Tabellen (korrekte Table-Markup mit th, scope)

**Hinweis:**
- Automatisierte Tools decken nur 30-40% der WCAG-Kriterien ab
- Manuelle Tests mit Screen Reader und Tastatur-Navigation sind essentiell
- Externes Accessibility-Audit durch spezialisierte Partner empfohlen

**Accessibility-Fixing:**
- Gefundene Accessibility-Probleme werden dokumentiert und priorisiert
- Bug-Tracking in Story EPIC-013-S08
- Dokumentation in Story EPIC-013-S09

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
