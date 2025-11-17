---
title: "Redirect-Konzept implementieren"
story_key: "EPIC-009-S10"
epic_key: "EPIC-009"
story_points: 5
priority: "Critical"
assignee: "[TBD]"
labels: ["migration", "redirects", "seo"]
---

## User Story

**Als** SEO-Manager
**möchte ich** 301-Weiterleitungen für alle alten Typo3-URLs zur neuen FirstSpirit-Struktur implementiert haben
**damit** bestehende SEO-Rankings bewahrt werden und Besucher auf korrekte neue URLs weitergeleitet werden

## Beschreibung

Erstellung und Implementierung eines vollständigen Redirect-Konzepts mit 301-Weiterleitungen für alle alten URLs. Dies ist kritisch zur Bewahrung der SEO-Rankings und zur Vermeidung von 404-Fehlern für Besucher, die alte URLs verwenden (z.B. aus Bookmarks, externen Links, Suchmaschinen).

Laut Anforderungsdokument müssen 301-Weiterleitungen für ALLE alten URLs implementiert werden. Das URL-Mapping aus Story-03 ist die Grundlage.

## Akzeptanzkriterien

- [ ] **Given** URL-Mapping aus Story-03 **When** Redirect-Liste erstellt **Then** Jede alte Typo3-URL hat eine definierte 301-Weiterleitung zur neuen FirstSpirit-URL
- [ ] **Given** Redirect-Liste erstellt **When** Implementierung durchgeführt **Then** Alle Redirects sind im Webserver konfiguriert (z.B. .htaccess, nginx.conf)
- [ ] **Given** Redirects implementiert **When** Test durchgeführt **Then** Alle alten URLs leiten korrekt mit HTTP 301 Status zur neuen URL weiter
- [ ] **Given** Redirects aktiv **When** SEO-Parameter geprüft **Then** 301-Redirects übertragen SEO-Wert (kein Ranking-Verlust erkennbar)
- [ ] **Given** Redirects getestet **When** Vollständigkeitsprüfung **Then** Keine alten URLs führen zu 404-Fehlern (100% Redirect-Abdeckung)

## Abhängigkeiten

- [ ] EPIC-009-S03 - URL-Mapping muss finalisiert sein
- [ ] EPIC-009-S04/S05/S06 - Ziel-URLs müssen in FirstSpirit existieren
- [ ] Webserver-Konfiguration muss zugänglich sein für Redirect-Implementierung

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Webserver-Typ festlegen (Apache, nginx, etc.)]
- [ ] [TBD - Redirect-Implementierungsmethode definieren (.htaccess, Server-Config, Code-basiert)]
- [ ] [TBD - Handling von URL-Parametern in Redirects]
- [ ] [TBD - Performance-Auswirkungen großer Redirect-Listen]
- [ ] [TBD - Monitoring und Logging von Redirects]
- [ ] [TBD - Redirect-Testing-Tools und Automatisierung]

### Design/UI
- [ ] [Nicht relevant - Redirects sind serverseitig]

### Test-Strategie
- [ ] [TBD - Automatisierter Redirect-Test für alle URLs]
- [ ] [TBD - SEO-Audit vor und nach Go-Live (Ranking-Überwachung)]
- [ ] [TBD - 404-Monitoring nach Go-Live]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 4.2 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument 4.2:**
- "Redirect-Konzept (301-Weiterleitungen) für alle alten URLs zur Bewahrung der SEO-Rankings"

**Aus Anforderungsdokument 5.1 (On-Page SEO):**
- "Saubere URL-Struktur (sprechende URLs)"

**Wichtig:**
- 301-Redirects (Permanent Redirect) sind kritisch für SEO-Wert-Übertragung
- ALLE alten URLs müssen abgedeckt sein (auch alte News-Artikel, Produktseiten)
- Redirect-Liste kann sehr groß sein (200-250 Seiten + Produkte + News)

**SEO-Kritisch:**
- 301 (nicht 302) für permanente Weiterleitungen verwenden
- Redirect-Ketten vermeiden (A → B → C, sondern direkt A → C)
- Externe Links (Backlinks) führen zu alten URLs → Redirects essentiell

**Testing:**
- Vor Go-Live vollständig testen
- Nach Go-Live Monitoring für 404-Fehler
- Google Search Console für SEO-Impact-Überwachung

**Abgrenzung:**
- Allgemeines SEO (Meta-Tags, etc.) ist Teil von EPIC-011
- Diese Story fokussiert ausschließlich auf URL-Redirects

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
