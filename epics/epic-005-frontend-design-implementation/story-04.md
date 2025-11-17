---
title: "Asset-Optimierung (Minifizierung & Komprimierung)"
story_key: "EPIC-005-S04"
epic_key: "EPIC-005"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["frontend", "performance", "optimization"]
---

## User Story

**Als** Website-Besucher
**möchte ich** dass alle Ressourcen (CSS, JavaScript, Bilder) optimal komprimiert sind
**damit** die Website schnell lädt und mein Datenvolumen geschont wird

## Beschreibung

Alle Assets der Website müssen optimiert werden:
- **Code-Optimierung**: Minifizierung von CSS und JavaScript (Entfernung von Whitespace, Kommentaren, kürzere Variablennamen)
- **Komprimierung**: Gzip oder Brotli Komprimierung für Text-Ressourcen
- **Bild-Optimierung**: Komprimierung ohne sichtbaren Qualitätsverlust, moderne Bildformate (WebP, AVIF)
- **Font-Optimierung**: Nur benötigte Font-Weights und -Styles, WOFF2 Format

Dies ist kritisch für die Performance-Ziele (Page Speed Score 90/100 Desktop, 80/100 Mobile).

## Akzeptanzkriterien

- [ ] **Given** ich inspiziere die Website **When** ich die CSS- und JavaScript-Dateien prüfe **Then** sind diese minifiziert (keine Whitespace, keine Kommentare)
- [ ] **Given** ich analysiere die Network-Requests **When** ich die Response-Headers prüfe **Then** werden alle Text-Ressourcen komprimiert ausgeliefert (Gzip oder Brotli)
- [ ] **Given** ich prüfe die Bilder auf der Website **When** ich die Dateigröße und Qualität vergleiche **Then** sind alle Bilder optimal komprimiert ohne sichtbaren Qualitätsverlust
- [ ] **Given** die Website nutzt Webfonts **When** ich die Font-Dateien prüfe **Then** werden nur benötigte Weights/Styles im WOFF2-Format geladen
- [ ] **Given** ich führe einen Lighthouse-Test durch **When** ich die "Optimize Images" und "Minify CSS/JS" Audits prüfe **Then** gibt es keine Warnings

## Abhängigkeiten

- [ ] EPIC-005-S10 - Frontend Build Pipeline muss eingerichtet sein
- [ ] Alle Assets (Bilder, Fonts) müssen von Design-Agentur bereitgestellt sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Build-Tool für Minifizierung: Webpack, Vite, Parcel, esbuild?]
- [ ] [TBD - Bild-Optimierung: Automatisiert im Build-Prozess oder manuell?]
- [ ] [TBD - Bildformate: WebP, AVIF Support + Fallback Strategie?]
- [ ] [TBD - Komprimierung: Gzip vs Brotli? Server-seitig oder Build-Zeit?]
- [ ] [TBD - Font-Loading: Self-Hosted vs Google Fonts? Subset Strategy?]
- [ ] [TBD - SVG-Optimierung: SVGO oder ähnliches Tool?]
- [ ] [TBD - CSS/JS Minification: Terser, cssnano, lightningcss?]

### Design/UI
- [ ] [TBD - Welche Font-Weights werden tatsächlich benötigt? (z.B. nur Regular 400 + Bold 700)]
- [ ] [TBD - Icon-Strategie: SVG Sprites vs Icon Font vs Inline SVG?]

### Test-Strategie
- [ ] [TBD - Automatisierte Tests für Bild-Optimierung im CI/CD?]
- [ ] [TBD - Visual Regression Tests nach Bild-Komprimierung?]
- [ ] [TBD - Performance-Budget für Asset-Größen definieren]

## Definition of Ready

- [ ] Alle Assets (Bilder, Fonts, Icons) sind verfügbar
- [ ] Build Pipeline ist eingerichtet (EPIC-005-S10)
- [ ] Story Points sind geschätzt (3 SP)

## Notizen

**Aus Anforderungsdokument (Abschnitt 1.2):**
- Optimierung von Assets (Minifizierung, Komprimierung) ist explizit gefordert
- Teil der Performance-Anforderungen

**Wichtige Hinweise:**
- Asset-Optimierung sollte automatisiert im Build-Prozess laufen
- Moderne Bildformate (WebP, AVIF) mit Fallback zu JPEG/PNG
- Brotli-Komprimierung ist effizienter als Gzip (ca. 20% besser), wird aber nicht von allen CDNs unterstützt
- Font-Subsetting kann Font-Dateien um 70-80% verkleinern

**Typische Optimierungs-Potentiale:**
- CSS Minification: 30-40% Größenreduktion
- JavaScript Minification: 40-50% Größenreduktion
- Bild-Komprimierung: 50-70% Größenreduktion (WebP vs JPEG)
- Font-Subsetting: 70-80% Größenreduktion
- Gzip/Brotli: 70-80% Größenreduktion für Text-Files

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
