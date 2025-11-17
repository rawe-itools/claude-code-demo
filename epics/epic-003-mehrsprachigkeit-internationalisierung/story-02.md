---
title: "URL-Struktur und Routing für Sprachversionen"
story_key: "EPIC-003-S02"
epic_key: "EPIC-003"
story_points: 2
priority: "High"
assignee: "[TBD]"
labels: ["i18n", "seo", "infrastructure"]
---

## User Story

**Als** Website-Besucher
**möchte ich** URLs verwenden, die klar die Sprachversion kennzeichnen
**damit** ich die gewünschte Sprachversion direkt aufrufen kann und Suchmaschinen die verschiedenen Sprachversionen eindeutig indexieren können

## Beschreibung

Gemäß Anforderungsdokument Abschnitt 5.1 (On-Page SEO) wird eine saubere URL-Struktur mit sprechenden URLs gefordert. Für die mehrsprachige Website muss eine URL-Struktur konzipiert werden, die:

- Sprachen eindeutig kennzeichnet (z.B. /de/, /en/, /fr/)
- SEO-freundlich ist (sprechende URLs, keine Parameter)
- Einfache Navigation zwischen Sprachversionen ermöglicht
- Initial nur /de/ aktiv hat, aber /en/ und /fr/ vorbereitet sind

Beispiel:
- Deutsch: www.technomech.de/de/produkte/werkzeugmaschinen
- Englisch (Phase 2): www.technomech.de/en/products/machine-tools
- Französisch (Phase 2): www.technomech.de/fr/produits/machines-outils

## Akzeptanzkriterien

- [ ] **Given** Website-Besucher ruft eine Seite auf **When** deutsche Sprachversion gewählt ist **Then** enthält die URL das Präfix /de/
- [ ] **Given** URL-Struktur ist definiert **When** Redakteur erstellt neue Seite **Then** wird automatisch ein sprechender URL-Slug in der jeweiligen Sprache generiert
- [ ] **Given** Mehrsprachige URL-Struktur existiert **When** Besucher ändert manuell /de/ zu /en/ in der URL **Then** wird zur entsprechenden englischen Seite navigiert (wenn vorhanden) oder Fallback angezeigt
- [ ] **Given** Alte URLs ohne Sprachpräfix existieren (vor Relaunch) **When** diese aufgerufen werden **Then** erfolgt automatische 301-Weiterleitung zu /de/ Version
- [ ] **Given** Sprachversion ist in URL erkennbar **When** Suchmaschine crawlt die Website **Then** können verschiedene Sprachversionen eindeutig indexiert werden

## Abhängigkeiten

- [ ] EPIC-003-S01 - FirstSpirit Multi-Site-Konfiguration muss abgeschlossen sein
- [ ] EPIC-004-S03 - Redirect-Konzept für alte URLs (wegen Migration von Typo3)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Routing-Logik für Sprachpräfixe muss implementiert werden]
- [ ] [TBD - URL-Generierung in FirstSpirit muss konfiguriert werden]
- [ ] [TBD - Redirect-Mechanismus für alte URLs zu neuer Sprachstruktur muss entwickelt werden]
- [ ] [TBD - Fallback-Logik wenn Seite in Zielsprache nicht existiert]

### Design/UI
- [ ] Keine UI-Anforderungen (betrifft nur URL-Struktur)

### Test-Strategie
- [ ] [TBD - Test-Cases für URL-Routing und Redirects vom Team zu definieren]
- [ ] [TBD - SEO-Validierung der URL-Struktur mit SEO-Experten]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 5.1, 6.1) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- URL-Struktur muss von Anfang an korrekt sein, nachträgliche Änderungen würden SEO-Rankings gefährden
- Frühzeitige Validierung durch SEO-Experten erforderlich
- 301-Redirects von alten Typo3-URLs müssen Sprachpräfix /de/ berücksichtigen
- Fallback-Strategie: Wenn /en/ Version nicht existiert, könnte zur /de/ Version mit Hinweis weitergeleitet werden

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
