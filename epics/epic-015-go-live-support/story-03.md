---
title: "12 Monate Gewährleistung"
story_key: "EPIC-015-S03"
epic_key: "EPIC-015"
story_points: 5
priority: "High"
assignee: "[TBD]"
labels: ["warranty", "bug-fixing", "maintenance"]
---

## User Story

**Als** TechnoMech als Auftraggeber
**möchte ich** eine 12-monatige Gewährleistung auf alle erbrachten Leistungen
**damit** auftretende Fehler und Mängel ohne zusätzliche Kosten behoben werden und die Investition geschützt ist

## Beschreibung

Nach Projektabschluss und Go-Live gilt eine 12-monatige Gewährleistungsphase für alle im Projekt erbrachten Leistungen. Während dieser Zeit werden alle gemeldeten Bugs und Mängel, die auf Fehler in der Implementierung zurückzuführen sind, kostenfrei behoben.

**Aus Anforderungsdokument (Abschnitt 9.2):**
- 12 Monate Gewährleistung auf alle erbrachten Leistungen
- Bug-Fixing innerhalb der Gewährleistungszeit inklusive

Die Gewährleistung umfasst:
- Behebung von Fehlern in der Website-Funktionalität
- Korrekturen in der CMS-Implementierung
- Fixes für Performance-Probleme, die auf Implementierungsfehler zurückzuführen sind
- Behebung von Browser-Kompatibilitätsproblemen (gemäß ursprünglicher Anforderungen)
- Korrekturen an der API-Integration
- Fixes für Responsive-Design-Fehler
- Behebung von Accessibility-Issues (WCAG 2.1 AA Konformität)

**Abgrenzung - NICHT Teil der Gewährleistung:**
- Neue Features oder funktionale Erweiterungen
- Änderungen an Anforderungen oder Designs
- Probleme durch Änderungen von TechnoMech oder Drittanbietern
- Updates von Drittsystemen (PIM/ERP) die API-Anpassungen erfordern
- Content-Probleme oder redaktionelle Fehler
- Performance-Probleme durch übermäßige Content-Mengen
- Browser-Updates, die nach Projektabschluss erscheinen (außer Critical Security Issues)

## Akzeptanzkriterien

- [ ] **Given** ein Bug wird gemeldet **When** während der 12-monatigen Gewährleistungsphase **Then** erfolgt eine Einschätzung innerhalb von 3 Werktagen, ob es sich um einen Gewährleistungsfall handelt
- [ ] **Given** ein Bug ist als Gewährleistungsfall eingestuft **When** er ist als "Critical" kategorisiert **Then** beginnt die Behebung innerhalb von 2 Werktagen
- [ ] **Given** ein Bug ist als Gewährleistungsfall eingestuft **When** er ist als "High" kategorisiert **Then** beginnt die Behebung innerhalb von 5 Werktagen
- [ ] **Given** ein Bug ist als Gewährleistungsfall eingestuft **When** er ist als "Medium/Low" kategorisiert **Then** wird er im nächsten Wartungsfenster (max. 30 Tage) behoben
- [ ] **Given** Gewährleistungsphase läuft **When** TechnoMech meldet ein Problem **Then** existiert ein dokumentierter Prozess mit klaren Meldewegen und Response-Zeiten
- [ ] **Given** die 12 Monate sind abgelaufen **When** am Ende der Gewährleistungsphase **Then** liegt ein Abschlussbericht mit allen gemeldeten und behobenen Issues vor

## Abhängigkeiten

- [ ] EPIC-015-S02 - 4-Wochen Post-Launch Monitoring muss abgeschlossen sein
- [ ] Vertraglich klare Definition von "Bug" vs. "Feature Request"
- [ ] Incident-Management-System muss weiterlaufen (aus S02)
- [ ] Support-Kontakt muss bei TechnoMech bekannt sein

## Offene Punkte für Development Team

### Prozess-Definition erforderlich
- [ ] [TBD - Bug-Meldeprozess definieren: Portal, E-Mail, oder Ticket-System]
- [ ] [TBD - Bug-Klassifizierung-Kriterien festlegen (Critical/High/Medium/Low)]
- [ ] [TBD - Response-Zeit-SLAs nach Severity-Level definieren]
- [ ] [TBD - Eskalationspfad bei Uneinigkeit über Gewährleistungsfall]
- [ ] [TBD - Deployment-Prozess für Bug-Fixes (Testing, Staging, Production)]

### Dokumentation
- [ ] [TBD - Gewährleistungsbedingungen dokumentieren und mit TechnoMech abstimmen]
- [ ] [TBD - FAQ erstellen: "Was ist Gewährleistung vs. Was ist Wartung"]
- [ ] [TBD - Support-Kontakte und Erreichbarkeiten dokumentieren]
- [ ] [TBD - Template für Bug-Reports erstellen (Beschreibung, Screenshots, Steps to Reproduce)]

### Technische Klärung erforderlich
- [ ] [TBD - Monitoring fortführen mit reduziertem Umfang (automatische Error-Detection)]
- [ ] [TBD - Backup-Strategie für Hotfixes (Rollback-Möglichkeit)]
- [ ] [TBD - Test-Environment für Bug-Reproduktion bereithalten]

### Tracking
- [ ] [TBD - Bug-Tracking-System einrichten oder fortführen]
- [ ] [TBD - Quartalsweise Reports über gemeldete/behobene Bugs an TechnoMech]

## Definition of Ready

- [ ] Gewährleistungsbedingungen sind vertraglich vereinbart
- [ ] Bug-Meldeprozess ist dokumentiert und TechnoMech bekannt
- [ ] Support-Kontakt ist benannt (On-Call Rotation oder Primary Contact)
- [ ] SLAs für Response-Zeiten sind definiert
- [ ] Bug-Klassifizierung-Kriterien sind dokumentiert

## Notizen

**Typische Gewährleistungsfälle:**
- Formular sendet keine E-Mails
- CMS-Modul funktioniert nicht wie spezifiziert
- API-Integration bricht ab
- Seite lädt nicht auf bestimmtem Browser (innerhalb ursprünglicher Anforderungen)
- Performance unter definiertem Schwellwert (90/100 Desktop, 80/100 Mobile)
- WCAG 2.1 AA Konformität nicht gegeben
- Responsive Design bricht auf bestimmtem Breakpoint
- Search-Funktionalität liefert keine Ergebnisse

**KEINE Gewährleistungsfälle:**
- "Wir möchten ein zusätzliches CMS-Modul" (Feature Request)
- "Das Design soll anders aussehen" (Change Request)
- "Die API liefert andere Daten" (Drittsystem-Problem)
- "Wir haben versehentlich alle Inhalte gelöscht" (User Error)
- "Ein neuer Browser ist erschienen und zeigt die Seite falsch" (außer Critical Security Issue)

**Bug-Severity-Definitionen (Beispiel):**
- **Critical:** Website komplett down, kritische Funktionen nicht nutzbar (z.B. Kontaktformular)
- **High:** Wichtige Funktionen beeinträchtigt, aber Workarounds möglich
- **Medium:** Kleinere funktionale Probleme, keine Business-Impact
- **Low:** Kosmetische Fehler, Edge Cases

**Kommunikation:**
- Monatliche Status-E-Mails an TechnoMech mit Übersicht offener/behobener Tickets
- Bei kritischen Bugs: Sofortige Kommunikation und regelmäßige Updates
- Quartalsweise Review-Calls zur Besprechung von Trends und Optimierungspotenzial

**Übergang zu Wartungsvertrag:**
Nach Ablauf der 12-monatigen Gewährleistung kann optional ein Wartungsvertrag abgeschlossen werden (siehe EPIC-015-S04), der über Gewährleistung hinausgeht (Updates, neue Features, kontinuierliche Optimierung).

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
