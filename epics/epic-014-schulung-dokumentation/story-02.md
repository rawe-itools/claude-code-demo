---
title: "Administrator-Schulung für System-Verwaltung"
story_key: "EPIC-014-S02"
epic_key: "EPIC-014"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["training", "administration", "system-management"]
---

## User Story

**Als** System-Administrator
**möchte ich** eine umfassende Schulung für die Verwaltung und Wartung des FirstSpirit CMS erhalten
**damit** ich das System eigenständig administrieren, überwachen und warten kann

## Beschreibung

Es wird 1 Schulungstermin à 4 Stunden für 2 Administratoren durchgeführt. Die Schulung vermittelt alle notwendigen Kenntnisse zur System-Verwaltung, Wartung und Monitoring des FirstSpirit CMS.

**Schulungsinhalte laut Anforderungsdokument:**
- System-Verwaltung (Konfiguration, Einstellungen, Updates)
- Benutzer- und Rechteverwaltung (Rollen, Berechtigungen, Zugriffssteuerung)
- Backup und Recovery (Durchführung, Wiederherstellung, Testläufe)
- Monitoring und Wartung (Performance-Überwachung, Log-Analyse, Problembehandlung)

**Zielgruppe:** 2 Administratoren aus der IT-Abteilung

## Akzeptanzkriterien

- [ ] **Given** ein Administrator-Schulungskonzept liegt vor **When** 1 Schulungstermin à 4 Stunden durchgeführt wird **Then** haben beide Administratoren vollständig teilgenommen
- [ ] **Given** System-Verwaltung wurde geschult **When** Administratoren Konfigurationsänderungen vornehmen **Then** können sie diese eigenständig und korrekt durchführen
- [ ] **Given** Benutzer- und Rechteverwaltung wurde geschult **When** neue Benutzer angelegt werden **Then** können Administratoren Rollen korrekt zuweisen und Berechtigungen setzen
- [ ] **Given** Backup-Schulung wurde durchgeführt **When** ein Backup-Test durchgeführt wird **Then** können Administratoren eigenständig Backups erstellen und wiederherstellen
- [ ] **Given** Monitoring-Schulung erfolgt ist **When** Performance-Probleme auftreten **Then** können Administratoren diese identifizieren und erste Maßnahmen ergreifen

## Abhängigkeiten

- [ ] EPIC-013-SXX - FirstSpirit CMS muss vollständig eingerichtet sein
- [ ] EPIC-003-SXX - Hosting und Infrastruktur müssen produktiv sein
- [ ] EPIC-014-S05 - Administrator-Handbuch sollte als Referenz verfügbar sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Admin-Zugänge mit vollen Berechtigungen für Schulung vorbereiten]
- [ ] [TBD - Monitoring-Tools und Dashboards müssen für Schulung zugänglich sein]
- [ ] [TBD - Test-Backup-Umgebung für praktische Übungen einrichten]
- [ ] [TBD - Dokumentation der System-Architektur für tieferes Verständnis bereitstellen]

### Organisatorisch
- [ ] [TBD - Schulungstermin mit beiden Administratoren abstimmen]
- [ ] [TBD - Sicherstellen, dass Produktivsystem für Übungszwecke nicht beeinträchtigt wird]

### Test-Strategie
- [ ] [TBD - Testszenarien für Backup/Recovery-Übungen definieren]
- [ ] [TBD - Fehlersimulationen für Monitoring-Training vorbereiten]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 8.2) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt
- [ ] System ist in produktivem oder produktionsnahem Zustand

## Notizen

**Aus Anforderungsdokument:**
- 1 Termin à 4 Stunden für 2 Administratoren
- Fokus auf technische Administration und Wartungsaufgaben
- Praktische Übungen mit realen Systemkomponenten

**Empfehlungen:**
- Hands-on Training an Live-Systemen (Staging-Umgebung)
- Durchführung eines kompletten Backup/Recovery-Zyklus
- Simulation von typischen Problemfällen (Log-Analyse, Performance-Issues)
- Review der wichtigsten Admin-Workflows

**Abgrenzung:**
- Diese Schulung fokussiert auf CMS-Administration
- Server- und Infrastruktur-Administration (falls extern gehostet) wird separat vom Hosting-Provider geschult

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
