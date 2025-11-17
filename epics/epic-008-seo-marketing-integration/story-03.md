---
title: "XML-Sitemap und Robots.txt"
story_key: "EPIC-008-S03"
epic_key: "EPIC-008"
story_points: 2
priority: "High"
assignee: "[TBD]"
labels: ["seo", "sitemap", "robots"]
---

## User Story

**Als** Marketing Manager
**möchte ich** eine automatisch generierte XML-Sitemap und eine konfigurierbare robots.txt
**damit** Suchmaschinen alle relevanten Seiten effizient crawlen können und ich die Indexierung steuern kann

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.1) müssen folgende SEO-Elemente implementiert werden:

- **XML-Sitemap**: Automatisch generiert, enthält alle öffentlichen Seiten der Website
- **Robots.txt**: Konfigurationsdatei zur Steuerung des Crawler-Verhaltens

**XML-Sitemap Anforderungen:**
- Automatische Generierung bei Content-Änderungen
- Enthält alle Seiten, News-Artikel, Produktseiten
- Erreichbar unter `/sitemap.xml`
- Informiert Suchmaschinen über Seitenstruktur und Aktualisierungen

**Robots.txt Anforderungen:**
- Steuerung, welche Bereiche gecrawlt werden dürfen
- Verweis auf XML-Sitemap
- Konfigurierbar für verschiedene User-Agents

**Kontext:**
- Website hat ca. 200-250 Seiten, 50-80 Produktseiten, 100-150 News-Artikel (siehe Abschnitt 4.1)
- Staging- und Produktionsumgebung (siehe Abschnitt 3.3) - Staging sollte nicht indexiert werden

## Akzeptanzkriterien

- [ ] **Given** die Website ist live **When** `/sitemap.xml` aufgerufen wird **Then** wird eine valide XML-Sitemap mit allen öffentlichen Seiten angezeigt
- [ ] **Given** ein Redakteur veröffentlicht eine neue Seite **When** die Sitemap abgerufen wird **Then** ist die neue Seite in der Sitemap enthalten
- [ ] **Given** ein Redakteur depubliziert eine Seite **When** die Sitemap abgerufen wird **Then** ist die Seite nicht mehr in der Sitemap enthalten
- [ ] **Given** die XML-Sitemap ist generiert **When** diese mit einem XML-Validator geprüft wird **Then** entspricht sie dem Sitemap-Protokoll (https://www.sitemaps.org/)
- [ ] **Given** die Website ist live **When** `/robots.txt` aufgerufen wird **Then** wird eine korrekt formatierte robots.txt mit Verweis auf Sitemap angezeigt
- [ ] **Given** Staging-Umgebung ist aktiv **When** `/robots.txt` aufgerufen wird **Then** ist "Disallow: /" für alle User-Agents gesetzt

## Abhängigkeiten

- [ ] EPIC-005-S01 - CMS muss Veröffentlichungsstatus von Seiten verwalten
- [ ] EPIC-001-S02 - Staging- und Produktionsumgebung müssen existieren

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Sitemap-Generierung: Statisch generiert oder dynamisch on-the-fly?]
- [ ] [TBD - Update-Mechanismus: Wie wird Sitemap bei Content-Änderungen aktualisiert?]
- [ ] [TBD - Sitemap-Format: Eine große Sitemap oder Sitemap-Index mit mehreren Dateien?]
- [ ] [TBD - Robots.txt Verwaltung: Im CMS editierbar oder als Konfigurationsdatei?]
- [ ] [TBD - Change-Frequency: Wie wird lastmod (letzte Änderung) berechnet?]
- [ ] [TBD - Priority-Attribut: Automatisch basierend auf Content-Typ oder manuell?]

### Umgebungskonfiguration
- [ ] [TBD - Staging vs. Produktion: Wie wird robots.txt umgebungsabhängig ausgeliefert?]
- [ ] [TBD - Sitemap-URL: Absolut oder relativ? Domain-Handling bei Multi-Site]

### Monitoring und Validierung
- [ ] [TBD - Automatisierte Validierung: XML-Schema-Prüfung im Build-Prozess?]
- [ ] [TBD - Search Console Integration: Sitemap automatisch an Google übermitteln?]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.1 On-Page SEO):**
- XML-Sitemap (automatisch generiert)
- Robots.txt

**Sitemap-Protokoll:**
- Standard: https://www.sitemaps.org/protocol.html
- Google-Dokumentation: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap

**Robots.txt Best Practices:**
- User-agent: * (für alle Crawler)
- Sitemap: https://www.technomech.de/sitemap.xml
- Disallow für Admin-Bereiche, Staging, etc.

**Content-Umfang (Abschnitt 4.1):**
- ca. 200-250 Seiten
- ca. 50-80 Produktseiten
- ca. 100-150 News-Artikel
- Gesamt ca. 350-480 URLs in Sitemap

**Umgebungen (Abschnitt 3.3):**
- Staging: Sollte nicht indexiert werden (robots.txt: Disallow: /)
- Produktion: Normale Indexierung erlaubt

**Mehrsprachigkeit (Abschnitt 6.1):**
- Initial nur Deutsch
- Später Englisch, Französisch geplant
- Sitemap muss mehrsprachige URLs unterstützen können (hreflang-Attribut)

**Performance:**
- Sitemap sollte cachebare sein
- Bei großen Websites: Sitemap-Index mit mehreren Teil-Sitemaps erwägen

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
