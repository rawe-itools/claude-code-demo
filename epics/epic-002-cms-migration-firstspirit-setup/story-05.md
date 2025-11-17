---
title: "Versionierung und Rollback-Funktionen"
story_key: "EPIC-002-S05"
epic_key: "EPIC-002"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["cms", "firstspirit", "versioning", "rollback"]
---

## User Story

**Als** Redakteur
**möchte ich** Versionierung und Rollback-Funktionen für Inhalte nutzen
**damit** ich Änderungen nachvollziehen kann und bei Fehlern auf frühere Versionen zurückgreifen kann

## Beschreibung

Aktivierung und Konfiguration der Versionierung und Rollback-Funktionen in FirstSpirit. Diese Funktionalität ist gemäß Anforderungsdokument (Abschnitt 2.2) erforderlich und minimiert Risiken bei Content-Änderungen.

Umfang:
- Aktivierung der Versionierung für alle Content-Typen
- Konfiguration der Rollback-Funktionen
- Definition der Aufbewahrungsfristen für Versionen
- Testing der Versionierung und Rollback-Prozesse
- Dokumentation für Redakteure (Vorbereitung für Schulung EPIC-008)

## Akzeptanzkriterien

- [ ] **Given** FirstSpirit ist konfiguriert **When** die Versionierung aktiviert wird **Then** werden für alle Content-Änderungen automatisch Versionen erstellt
- [ ] **Given** ein versionierter Inhalt **When** dieser bearbeitet wird **Then** wird die neue Version mit Zeitstempel, Benutzer und Änderungskommentar gespeichert
- [ ] **Given** mehrere Versionen eines Inhalts **When** ein Redakteur die Versionshistorie aufruft **Then** sind alle Versionen chronologisch aufgelistet mit Zeitstempel, Benutzer und Kommentar
- [ ] **Given** eine frühere Version **When** ein Rollback durchgeführt wird **Then** wird der Inhalt auf diese Version zurückgesetzt und eine neue Version erstellt (Rollback ist nachvollziehbar)
- [ ] **Given** die Versionierung läuft **When** die Aufbewahrungsfrist geprüft wird **Then** ist definiert, wie lange alte Versionen aufbewahrt werden

## Abhängigkeiten

- [ ] EPIC-002-S02: FirstSpirit Basis-Installation muss abgeschlossen sein
- [ ] EPIC-002-S03: Benutzer- und Rechteverwaltung muss konfiguriert sein (für Benutzer-Attribution)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - FirstSpirit Versionierungs-Engine muss konfiguriert werden]
- [ ] [TBD - Storage-Konzept für Versionen muss definiert werden (Speicherplatzbedarf)]
- [ ] [TBD - Aufbewahrungsfristen und automatische Bereinigung alter Versionen müssen implementiert werden]
- [ ] [TBD - Vergleichs-Funktion zwischen Versionen (Diff-View) muss evaluiert werden]

### Fachliche Klärung erforderlich
- [ ] [TBD - Aufbewahrungsfristen für Versionen müssen mit Auftraggeber definiert werden]
- [ ] [TBD - Berechtigungen für Rollback-Funktionen müssen geklärt werden (nur Redakteure? auch Autoren?)]

### Design/UI
- [ ] [TBD - UI für Versions-Historie und Rollback-Funktion muss gestaltet werden]

### Test-Strategie
- [ ] [TBD - Test-Szenarien für Versionierung und Rollback müssen definiert werden]
- [ ] [TBD - Performance-Test mit vielen Versionen erforderlich]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 2.2)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 2.2):**
- Versionierung und Rollback-Funktionen

**Nutzen:**
- Minimierung von Risiken bei Content-Änderungen
- Nachvollziehbarkeit aller Änderungen (Audit-Trail)
- Schnelle Wiederherstellung bei Fehlern
- Compliance und Dokumentation

**Typische Versionierungs-Features:**
- Automatische Versions-Erstellung bei jeder Änderung
- Versions-Historie mit Zeitstempel und Benutzer
- Änderungskommentare (optional oder verpflichtend)
- Vergleich zwischen Versionen (Diff-View)
- Rollback auf beliebige frühere Version
- Aufbewahrungsfristen und automatische Bereinigung

**Hinweis:** Die genauen Aufbewahrungsfristen und Berechtigungen für Rollbacks müssen mit dem Auftraggeber abgestimmt werden.

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
