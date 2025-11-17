---
title: "Workflow-Management für Content-Freigaben"
story_key: "EPIC-002-S04"
epic_key: "EPIC-002"
story_points: 4
priority: "High"
assignee: "[TBD]"
labels: ["cms", "firstspirit", "workflow", "approval"]
---

## User Story

**Als** Redakteur
**möchte ich** einen strukturierten Workflow für Content-Freigaben nutzen
**damit** nur geprüfte und freigegebene Inhalte auf der Website veröffentlicht werden und die Content-Qualität sichergestellt ist

## Beschreibung

Konfiguration des Workflow-Managements in FirstSpirit für Content-Freigaben. Dies ist eine Kernfunktionalität gemäß Anforderungsdokument (Abschnitt 2.2) und essentiell für die Qualitätssicherung.

Der Workflow soll sicherstellen, dass Inhalte einen definierten Freigabe-Prozess durchlaufen, bevor sie veröffentlicht werden.

Umfang:
- Definition des Freigabe-Workflows (z.B. Autor erstellt → Redakteur prüft → Veröffentlichung)
- Konfiguration des Workflows in FirstSpirit
- Integration mit der Benutzer- und Rechteverwaltung (Story EPIC-002-S03)
- Testing des Workflows mit verschiedenen Rollen
- Dokumentation des Workflow-Prozesses für die Redaktionsschulung

## Akzeptanzkriterien

- [ ] **Given** Benutzer- und Rechteverwaltung ist konfiguriert **When** der Freigabe-Workflow definiert wird **Then** ist ein klarer Workflow-Prozess dokumentiert (z.B. Erstellung → Prüfung → Freigabe → Veröffentlichung)
- [ ] **Given** der definierte Workflow **When** dieser in FirstSpirit konfiguriert wird **Then** können Inhalte nicht ohne Durchlaufen des Workflows veröffentlicht werden
- [ ] **Given** ein Autor erstellt Inhalt **When** dieser zur Freigabe eingereicht wird **Then** erhält der zuständige Redakteur eine Benachrichtigung zur Prüfung
- [ ] **Given** ein Redakteur prüft Inhalt **When** dieser freigegeben oder abgelehnt wird **Then** wird der Status entsprechend aktualisiert und der Autor informiert
- [ ] **Given** der konfigurierte Workflow **When** dieser getestet wird **Then** funktioniert der Workflow für alle definierten Rollen korrekt

## Abhängigkeiten

- [ ] EPIC-002-S02: FirstSpirit Basis-Installation muss abgeschlossen sein
- [ ] EPIC-002-S03: Benutzer- und Rechteverwaltung muss konfiguriert sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - FirstSpirit Workflow-Engine muss konfiguriert werden]
- [ ] [TBD - Benachrichtigungs-Mechanismus (E-Mail, In-App) muss implementiert werden]
- [ ] [TBD - Workflow-Historie und Audit-Trail muss eingerichtet werden]

### Fachliche Klärung erforderlich
- [ ] [TBD - Genaue Workflow-Schritte müssen mit Auftraggeber definiert werden]
- [ ] [TBD - Eskalations-Prozess bei nicht bearbeiteten Freigabe-Anfragen muss geklärt werden]
- [ ] [TBD - Mehrstufige Freigabe-Prozesse (z.B. fachliche + rechtliche Freigabe) müssen geprüft werden]

### Design/UI
- [ ] [TBD - UI für Workflow-Übersicht und -Status muss gestaltet werden]

### Test-Strategie
- [ ] [TBD - Test-Szenarien für alle Workflow-Schritte müssen definiert werden]
- [ ] [TBD - Test mit verschiedenen Rollen-Kombinationen erforderlich]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 2.2, 8.1)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 2.2):**
- Workflow-Management für Content-Freigaben

**Aus Anforderungsdokument (Abschnitt 8.1):**
- Redaktionsschulung wird Workflow und Freigabeprozesse behandeln

**Typische Workflow-Schritte (als Ausgangspunkt):**
1. Autor erstellt/bearbeitet Inhalt
2. Autor reicht zur Freigabe ein
3. Redakteur erhält Benachrichtigung
4. Redakteur prüft Inhalt
5. Redakteur gibt frei oder lehnt ab (mit Kommentar)
6. Bei Freigabe: Inhalt wird veröffentlicht
7. Bei Ablehnung: Autor erhält Feedback und kann überarbeiten

**Hinweis:** Der genaue Workflow muss mit dem Auftraggeber abgestimmt werden, da unterschiedliche Freigabe-Prozesse denkbar sind (z.B. zusätzliche rechtliche/compliance Freigaben).

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
