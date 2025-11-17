---
title: "Sprachumschalter-Funktionalität"
story_key: "EPIC-003-S03"
epic_key: "EPIC-003"
story_points: 2
priority: "High"
assignee: "[TBD]"
labels: ["i18n", "frontend", "ux"]
---

## User Story

**Als** Website-Besucher
**möchte ich** einfach zwischen verfügbaren Sprachversionen wechseln können
**damit** ich Inhalte in meiner bevorzugten Sprache lesen kann

## Beschreibung

Ein Sprachumschalter ermöglicht Besuchern das Wechseln zwischen verfügbaren Sprachversionen der Website. Initial ist nur Deutsch verfügbar, aber der Sprachumschalter muss so konzipiert sein, dass in Phase 2 Englisch und Französisch hinzugefügt werden können.

Anforderungen an den Sprachumschalter:
- Sichtbare Position im Header oder Footer (Design von externer Designagentur)
- Anzeige der aktuell aktiven Sprache
- Liste der verfügbaren Sprachen
- Automatische Weiterleitung zur äquivalenten Seite in der gewählten Sprache
- Fallback-Mechanismus, wenn Seite in Zielsprache nicht existiert
- Persistierung der Sprachwahl (z.B. über Cookie oder Browser-Einstellung)

Initial:
- Nur "Deutsch" sichtbar
- Vorbereitung für "English" und "Français" in Phase 2

## Akzeptanzkriterien

- [ ] **Given** Besucher ist auf einer deutschen Seite **When** Sprachumschalter wird angezeigt **Then** ist "Deutsch" als aktive Sprache markiert
- [ ] **Given** Mehrere Sprachen sind verfügbar (Phase 2) **When** Besucher klickt auf andere Sprache **Then** wird zur äquivalenten Seite in der gewählten Sprache navigiert
- [ ] **Given** Besucher wählt eine Sprache **When** zur äquivalenten Seite in Zielsprache navigiert wird **Then** bleibt die Sprachwahl für weitere Seitenbesuche erhalten (Cookie/Browser-Präferenz)
- [ ] **Given** Zielseite existiert nicht in gewählter Sprache **When** Sprachumschalter betätigt wird **Then** erfolgt Weiterleitung zur Startseite der Zielsprache mit Hinweis
- [ ] **Given** Initial ist nur Deutsch verfügbar **When** Sprachumschalter wird angezeigt **Then** sind Englisch/Französisch ausgegraut oder nicht anklickbar

## Abhängigkeiten

- [ ] EPIC-003-S02 - URL-Struktur muss definiert sein (für Navigation zwischen Sprachen)
- [ ] EPIC-001-S02 - Header/Footer Design (Sprachumschalter ist Teil des Designs)
- [ ] Design-Agentur muss Sprachumschalter-Design bereitstellen

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Technische Umsetzung der Sprachumschalter-Logik]
- [ ] [TBD - Cookie/Session-Management für Sprachwahl-Persistierung]
- [ ] [TBD - Mapping-Logik für äquivalente Seiten zwischen Sprachen]
- [ ] [TBD - Fallback-Strategie wenn Zielseite nicht existiert]

### Design/UI
- [ ] [TBD - Design-Agentur muss Sprachumschalter-Design bereitstellen (Flag, Dropdown, Text?)]
- [ ] [TBD - Mobile-Darstellung des Sprachumschalters]
- [ ] [TBD - Visuelles Feedback für aktive Sprache]

### Test-Strategie
- [ ] [TBD - Test-Cases für Sprachwechsel und Fallback-Szenarien]
- [ ] [TBD - UX-Testing mit mehrsprachigen Nutzern (Phase 2)]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 6.1) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- Design-Agentur muss Sprachumschalter-Design für Header/Footer bereitstellen
- Initial nur "Deutsch" sichtbar, aber Code muss erweiterbar sein
- Browser-Sprachpräferenz könnte als Default-Sprache verwendet werden (wenn verfügbar)
- Accessibility beachten: Sprachumschalter muss WCAG 2.1 AA konform sein

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
