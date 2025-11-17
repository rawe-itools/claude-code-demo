---
title: "Open Graph und Social Media Tags"
story_key: "EPIC-008-S04"
epic_key: "EPIC-008"
story_points: 2
priority: "Medium"
assignee: "[TBD]"
labels: ["seo", "social-media", "open-graph"]
---

## User Story

**Als** Marketing Manager
**möchte ich** Open Graph und Twitter Card Meta-Tags auf allen relevanten Seiten haben
**damit** geteilte Links auf Social Media Plattformen (Facebook, LinkedIn, Twitter/X) ansprechend mit Bild, Titel und Beschreibung dargestellt werden

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.1) müssen Open Graph und Twitter Card Meta-Tags implementiert werden. Diese Tags steuern, wie Links aussehen, wenn sie auf Social Media Plattformen geteilt werden.

**Open Graph (Facebook, LinkedIn):**
- og:title - Titel des Inhalts
- og:description - Beschreibung des Inhalts
- og:image - Vorschaubild
- og:url - Kanonische URL
- og:type - Content-Typ (website, article, product)

**Twitter Cards:**
- twitter:card - Card-Typ (summary, summary_large_image)
- twitter:title - Titel
- twitter:description - Beschreibung
- twitter:image - Vorschaubild

**Anwendungsfälle:**
- News-Artikel werden auf LinkedIn geteilt
- Produktseiten werden auf Facebook geteilt
- Marketing-Kampagnen auf Twitter/X

## Akzeptanzkriterien

- [ ] **Given** eine Seite wird erstellt **When** der HTML-Code geprüft wird **Then** sind Open Graph Meta-Tags (og:title, og:description, og:image, og:url, og:type) vorhanden
- [ ] **Given** eine Seite wird erstellt **When** der HTML-Code geprüft wird **Then** sind Twitter Card Meta-Tags (twitter:card, twitter:title, twitter:description, twitter:image) vorhanden
- [ ] **Given** ein Redakteur pflegt Meta-Title und Meta-Description **When** die Seite generiert wird **Then** werden diese Werte auch für og:title und twitter:title verwendet (Fallback)
- [ ] **Given** eine Produktseite mit Produktbild **When** Open Graph Tags generiert werden **Then** wird das Produktbild als og:image verwendet
- [ ] **Given** ein Link wird auf Facebook/LinkedIn geteilt **When** die Preview angefordert wird **Then** werden Titel, Beschreibung und Bild korrekt angezeigt
- [ ] **Given** Open Graph Tags sind implementiert **When** die Seite mit Facebook Sharing Debugger geprüft wird **Then** werden keine Fehler angezeigt

## Abhängigkeiten

- [ ] EPIC-008-S01 - Meta-Tags müssen verfügbar sein (für Fallback-Werte)
- [ ] EPIC-005-S03 - Bilder-Verwaltung muss implementiert sein (für og:image)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Bild-Auswahl-Logik: Welches Bild wird als og:image verwendet (Featured Image, erstes Bild)?]
- [ ] [TBD - Bild-Dimensionen: Optimale Größe für Social Media (1200x630px für Facebook)?]
- [ ] [TBD - Fallback-Bild: Default-Bild wenn kein spezifisches Bild verfügbar?]
- [ ] [TBD - Image-URL: Absolute URLs erforderlich - wie wird Domain ermittelt?]
- [ ] [TBD - og:type Mapping: Wie wird Content-Typ ermittelt (article, product, website)?]

### CMS-Integration
- [ ] [TBD - Separate Felder im CMS: Eigene og:image Auswahl oder automatisch?]
- [ ] [TBD - Custom Description für Social Media: Unterschiedlich zu Meta-Description?]
- [ ] [TBD - Preview-Funktion: Live-Vorschau im CMS wie Social Post aussieht?]

### Validierung und Testing
- [ ] [TBD - Testing-Tools: Facebook Sharing Debugger, Twitter Card Validator automatisiert nutzen?]
- [ ] [TBD - Cache-Invalidierung: Wie werden Social Media Caches aktualisiert?]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.1 On-Page SEO):**
- Open Graph und Twitter Card Meta-Tags

**Open Graph Dokumentation:**
- Protokoll: https://ogp.me/
- Facebook Sharing Debugger: https://developers.facebook.com/tools/debug/

**Twitter Cards Dokumentation:**
- Cards Dokumentation: https://developer.twitter.com/en/docs/twitter-for-websites/cards/overview/abouts-cards
- Card Validator: https://cards-dev.twitter.com/validator

**Empfohlene Bildgrößen:**
- Open Graph (Facebook): 1200x630px (Ratio 1.91:1)
- Twitter Summary Card: 120x120px (Square)
- Twitter Summary Large Image: 1200x600px (Ratio 2:1)

**Social Media Kontext (Abschnitt 6.3 News/Blog):**
- Teilen-Funktionen (Social Media) sind für News-Bereich gefordert
- Open Graph Tags sind essentiell für gute Darstellung

**Fallback-Logik:**
- og:title → Meta-Title → Seitentitel
- og:description → Meta-Description → Erste Absätze
- og:image → Featured Image → Erstes Bild → Default-Bild

**Testing:**
- Facebook Sharing Debugger: https://developers.facebook.com/tools/debug/
- LinkedIn Post Inspector: https://www.linkedin.com/post-inspector/
- Twitter Card Validator: https://cards-dev.twitter.com/validator

**Performance-Hinweis:**
- Meta-Tags haben minimalen Performance-Impact
- Bilder sollten optimiert sein (siehe Abschnitt 1.2 Performance-Anforderungen)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
