---
title: "SEO-Audit"
story_key: "EPIC-013-S05"
epic_key: "EPIC-013"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["testing", "seo", "qa"]
---

## User Story

**Als** SEO-Verantwortlicher
**möchte ich** ein umfassendes SEO-Audit der Website durchführen
**damit** sichergestellt ist, dass alle On-Page SEO Anforderungen erfüllt sind und die Website optimal von Suchmaschinen gefunden wird

## Beschreibung

Systematisches SEO-Audit gemäß Anforderungsdokument Abschnitt 5.1 und 7.1. Die Website muss alle definierten On-Page SEO Anforderungen erfüllen, um optimale Suchmaschinen-Rankings zu erreichen.

**On-Page SEO Anforderungen (Abschnitt 5.1):**
- Saubere URL-Struktur (sprechende URLs)
- Meta-Tags (Title, Description) pro Seite editierbar
- Strukturierte Daten (Schema.org) für Produkte und Organisation
- XML-Sitemap (automatisch generiert)
- Robots.txt
- Open Graph und Twitter Card Meta-Tags

**Test-Umfang:**
- Überprüfung der URL-Struktur (sprechende, SEO-freundliche URLs)
- Meta-Tags Audit (Title, Description auf allen Seiten)
- Strukturierte Daten Validierung (Schema.org für Produkte, Organisation)
- XML-Sitemap Überprüfung (automatische Generierung, Vollständigkeit)
- Robots.txt Überprüfung (korrekte Konfiguration)
- Open Graph und Twitter Card Meta-Tags Validierung
- Redirect-Konzept (301-Weiterleitungen für alte URLs zur Bewahrung der SEO-Rankings)
- Mobile-Friendliness (Google Mobile-Friendly Test)
- Interne Verlinkung und Anchor-Texte

## Akzeptanzkriterien

- [ ] **Given** die URL-Struktur wird geprüft **When** verschiedene Seiten analysiert werden **Then** sind alle URLs sprechend und SEO-freundlich (keine IDs, keine Sonderzeichen)
- [ ] **Given** Meta-Tags werden überprüft **When** alle Seiten analysiert werden **Then** haben alle Seiten unique Title und Description Meta-Tags (editierbar im CMS)
- [ ] **Given** strukturierte Daten werden validiert **When** Produktseiten analysiert werden **Then** sind Schema.org Markup für Produkte korrekt implementiert (Product Schema)
- [ ] **Given** strukturierte Daten werden validiert **When** die Startseite analysiert wird **Then** ist Schema.org Markup für Organisation korrekt implementiert (Organization Schema)
- [ ] **Given** die XML-Sitemap wird geprüft **When** die Sitemap aufgerufen wird **Then** wird die Sitemap automatisch generiert und enthält alle relevanten Seiten
- [ ] **Given** die Robots.txt wird geprüft **When** die Datei aufgerufen wird **Then** ist die Robots.txt korrekt konfiguriert (erlaubt/blockiert korrekte Bereiche)
- [ ] **Given** Open Graph Meta-Tags werden überprüft **When** Seiten geteilt werden (Social Media Simulator) **Then** werden alle relevanten Open Graph Tags korrekt angezeigt
- [ ] **Given** Twitter Card Meta-Tags werden überprüft **When** Seiten geteilt werden (Twitter Card Validator) **Then** werden alle relevanten Twitter Card Tags korrekt angezeigt
- [ ] **Given** das Redirect-Konzept wird geprüft **When** alte URLs aufgerufen werden **Then** werden alle alten URLs korrekt per 301-Redirect auf neue URLs weitergeleitet
- [ ] **Given** Mobile-Friendliness wird geprüft **When** Google Mobile-Friendly Test durchgeführt wird **Then** ist die Website als mobile-friendly validiert

## Abhängigkeiten

- [ ] EPIC-010 - SEO und Analytics Features müssen vollständig implementiert sein
- [ ] Content-Migration muss abgeschlossen sein (realistische Meta-Tags, strukturierte Daten)
- [ ] Redirect-Konzept (301-Weiterleitungen) muss implementiert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - SEO-Audit-Tools definieren (Google Search Console, Screaming Frog, SEMrush, Ahrefs)]
- [ ] [TBD - Schema.org Markup validieren (Google Rich Results Test, Schema Markup Validator)]
- [ ] [TBD - Liste alter URLs für Redirect-Testing erstellen]
- [ ] [TBD - SEO-Monitoring-Setup nach Go-Live (Google Search Console, Analytics)]

### Test-Strategie
- [ ] [TBD - SEO-Baseline vor Migration erfassen (alte Rankings, alte URLs)]
- [ ] [TBD - Priorisierung SEO-Fixes (kritisch vs. nice-to-have)]
- [ ] [TBD - Re-Crawl nach SEO-Fixes planen]

### Design/UI
- [ ] Keine Design-Anforderungen - Testing fokussiert auf SEO-Kriterien

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 5.1, 7.1)
- [ ] Akzeptanzkriterien definiert (fachlich testbar)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 5.1 - On-Page SEO):**
- "Saubere URL-Struktur (sprechende URLs)"
- "Meta-Tags (Title, Description) pro Seite editierbar"
- "Strukturierte Daten (Schema.org) für Produkte und Organisation"
- "XML-Sitemap (automatisch generiert)"
- "Robots.txt"
- "Open Graph und Twitter Card Meta-Tags"

**Aus Anforderungsdokument (Abschnitt 4.2 - Migrations-Prozess):**
- "Redirect-Konzept (301-Weiterleitungen) für alle alten URLs zur Bewahrung der SEO-Rankings"

**Aus Anforderungsdokument (Abschnitt 7.1):**
- "SEO-Audit"

**Wichtige SEO-Tools:**
- Google Search Console (Indexierung, Sitemaps, Fehler)
- Google Rich Results Test (strukturierte Daten)
- Google Mobile-Friendly Test
- Screaming Frog SEO Spider (Crawling, URL-Struktur)
- Schema Markup Validator
- Open Graph Debugger (Facebook)
- Twitter Card Validator

**Kritische SEO-Elemente:**
- Title Tags (unique, max. 60 Zeichen)
- Meta Descriptions (unique, max. 160 Zeichen)
- H1-H6 Struktur (semantische Überschriften-Hierarchie)
- Alt-Texte für Bilder
- Interne Verlinkung
- Canonical Tags (Vermeidung Duplicate Content)

**301-Redirects:**
- Alle alten URLs (Typo3) müssen per 301-Redirect auf neue URLs (FirstSpirit) weitergeleitet werden
- Redirect-Mapping muss dokumentiert sein
- Testing aller wichtigen alten URLs (insbesondere Top-Traffic-Seiten)

**SEO-Fixing:**
- Gefundene SEO-Probleme werden dokumentiert und priorisiert
- Bug-Tracking in Story EPIC-013-S08
- Dokumentation in Story EPIC-013-S09

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
