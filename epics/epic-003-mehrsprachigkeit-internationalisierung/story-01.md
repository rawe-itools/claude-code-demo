---
title: "FirstSpirit Multi-Site-Konfiguration für Mehrsprachigkeit"
story_key: "EPIC-003-S01"
epic_key: "EPIC-003"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["i18n", "cms", "infrastructure"]
---

## User Story

**Als** Website-Administrator
**möchte ich** FirstSpirit so konfigurieren, dass es mehrere Sprachversionen verwalten kann
**damit** die Website zunächst auf Deutsch bereitgestellt wird und später ohne Architekturänderungen um Englisch und Französisch erweitert werden kann

## Beschreibung

Gemäß Anforderungsdokument Abschnitt 2.2 muss FirstSpirit Multi-Site-Fähigkeit für mögliche zukünftige Länderseiten bereitstellen. Initial wird nur die deutsche Sprachversion aktiviert, aber die Infrastruktur muss so vorbereitet sein, dass in Phase 2 (6-12 Monate nach Go-Live) Englisch und Französisch hinzugefügt werden können.

Die Konfiguration umfasst:
- Einrichtung der Multi-Site-Struktur in FirstSpirit
- Definition von Sprachknoten (DE als Basis, EN/FR vorbereitet)
- Workflow-Management für mehrsprachige Content-Freigaben
- Versionierung und Rollback-Funktionen pro Sprachversion
- Benutzer- und Rechteverwaltung mit Sprachzuordnung

## Akzeptanzkriterien

- [ ] **Given** FirstSpirit ist installiert **When** Multi-Site-Konfiguration wird aktiviert **Then** können mindestens 3 Sprachknoten (DE, EN, FR) angelegt werden
- [ ] **Given** Deutsche Sprachversion ist aktiviert **When** Redakteur erstellt Inhalt **Then** wird dieser automatisch der deutschen Sprachversion zugeordnet
- [ ] **Given** Englisch/Französisch sind als Sprachknoten vorbereitet (aber inaktiv) **When** Phase 2 startet **Then** können diese Sprachen ohne Struktur-Migration aktiviert werden
- [ ] **Given** Mehrsprachige Struktur ist aktiv **When** Content-Freigabe-Workflow wird gestartet **Then** können Freigaben pro Sprachversion separat erfolgen
- [ ] **Given** Multi-Site ist konfiguriert **When** Administrator verwaltet Rechte **Then** können Redakteure sprachspezifisch zugeordnet werden

## Abhängigkeiten

- [ ] EPIC-002-S01 - FirstSpirit Installation und Basis-Konfiguration
- [ ] EPIC-002-S02 - Benutzer- und Rechteverwaltung

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Technische Umsetzung der Multi-Site-Struktur in FirstSpirit muss vom Team definiert werden]
- [ ] [TBD - Datenbankschema für mehrsprachige Inhalte muss entworfen werden]
- [ ] [TBD - Deployment-Strategie für Sprachversionen muss spezifiziert werden]
- [ ] [TBD - Performance-Optimierung bei mehrsprachigen Sites muss evaluiert werden]

### Design/UI
- [ ] [TBD - Backend-UI für Sprachauswahl im CMS muss gestaltet werden]

### Test-Strategie
- [ ] [TBD - Test-Approach für Multi-Site-Funktionalität vom Team zu definieren]
- [ ] [TBD - Proof-of-Concept für Multi-Site-Setup durchführen]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 2.2, 6.1) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- FirstSpirit Lizenz muss Multi-Site-Funktionalität unterstützen (Klärung mit Lizenzgeber)
- Initial nur DE aktiv, EN/FR vorbereitet aber deaktiviert
- Phase 2 (Spracherweiterung) ist für 6-12 Monate nach Go-Live geplant
- Redakteure benötigen Schulung für mehrsprachige Content-Verwaltung (Schulungskonzept anpassen)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
