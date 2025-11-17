---
title: "Verfügbarkeits-SLA einrichten und messen"
story_key: "EPIC-001-S04"
epic_key: "EPIC-001"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["infrastructure", "monitoring", "sla", "availability"]
---

## User Story

**Als** Geschäftsführer der TechnoMech GmbH
**möchte ich** eine garantierte Verfügbarkeit von 99,5% für unsere Website
**damit** unsere Kunden und Partner jederzeit auf Produktinformationen zugreifen können und wir keine Umsatzeinbußen durch Ausfälle erleiden

## Beschreibung

Einrichtung und Messung einer Service Level Agreement (SLA) für Website-Verfügbarkeit:

**Verfügbarkeits-Ziel:**
- 99,5% Uptime (entspricht max. ca. 3,6 Stunden Ausfallzeit pro Monat)

**Was bedeutet Verfügbarkeit:**
- Website ist über das Internet erreichbar
- Alle kritischen Funktionen sind nutzbar (Produktkatalog, Kontaktformulare, etc.)
- Angemessene Response-Zeiten

**Wichtigkeit:**
- TechnoMech ist europaweit tätig - Ausfälle bedeuten Reputationsschaden
- Lead-Generierung über Website - Ausfälle bedeuten Umsatzverlust
- Kunden erwarten 24/7 Verfügbarkeit von Produktinformationen

## Akzeptanzkriterien

- [ ] **Given** ein SLA-Vertrag mit Hosting-Provider existiert **When** ich den Vertrag prüfe **Then** sind 99,5% Verfügbarkeit vertraglich garantiert
- [ ] **Given** die Website ist im Produktivbetrieb **When** ich die monatlichen Verfügbarkeits-Reports prüfe **Then** wird die 99,5% Verfügbarkeit erreicht oder überschritten
- [ ] **Given** ein Ausfall tritt auf **When** dieser länger als [definierte Zeit] dauert **Then** wird automatisch ein Critical-Alert ausgelöst
- [ ] **Given** die Verfügbarkeit wird gemessen **When** ich das Monitoring-Dashboard öffne **Then** sehe ich die aktuelle Verfügbarkeit und historische Daten (mindestens 30 Tage)
- [ ] **Given** die 99,5% SLA wurde unterschritten **When** ich den Hosting-Provider kontaktiere **Then** gibt es vertragliche Kompensationsmechanismen
- [ ] **Given** geplante Wartungsfenster existieren **When** diese stattfinden **Then** werden sie nicht auf die SLA-Berechnung angerechnet (nach vorheriger Ankündigung)

## Abhängigkeiten

- [x] [EPIC-001-S01](./story-01.md) - Umgebungen müssen existieren, um Verfügbarkeit messen zu können
- [ ] Hosting-Provider muss ausgewählt sein und SLA vertraglich zusichern

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Monitoring-Tool auswählen (Uptime-Monitoring)]
- [ ] [TBD - Monitoring-Standorte definieren (idealerweise mehrere geografische Standorte)]
- [ ] [TBD - Monitoring-Frequenz festlegen (z.B. alle 1-5 Minuten)]
- [ ] [TBD - Health-Check-Endpoints definieren (welche URLs/Services werden geprüft)]
- [ ] [TBD - Response-Time-Schwellwerte definieren]

### SLA-Management
- [ ] [TBD - SLA-Reporting-Mechanismus implementieren]
- [ ] [TBD - Wartungsfenster-Prozess definieren und dokumentieren]
- [ ] [TBD - Incident-Response-Plan erstellen]
- [ ] [TBD - Eskalations-Prozess definieren bei SLA-Unterschreitung]

### Monitoring und Alerting
- [ ] [TBD - Alert-Kanäle konfigurieren (E-Mail, SMS, Slack, etc.)]
- [ ] [TBD - Alert-Empfänger definieren (wer wird wann benachrichtigt)]
- [ ] [TBD - Synthetic Monitoring für kritische User Journeys]
- [ ] [TBD - Status-Page für interne/externe Kommunikation]

### Test-Strategie
- [ ] [TBD - Monitoring-Alerts testen]
- [ ] [TBD - Failover-Szenarien testen (falls implementiert)]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (3.3 Hosting und Infrastruktur)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt (3 SP)

## Notizen

**Aus Anforderungsdokument (3.3):**
- "99,5% Verfügbarkeit SLA"

**Wichtig für Team:**
- 99,5% entspricht ca. 3,6 Stunden Ausfallzeit pro Monat oder 43,8 Stunden pro Jahr
- Go-Live Support (Abschnitt 9.1) beinhaltet Monitoring am Go-Live Tag
- Wartungsvertrag (Abschnitt 9.3) könnte erweiterte Monitoring-Features beinhalten

**Kritische Services für Verfügbarkeits-Messung:**
- Website-Frontend (alle öffentlichen Seiten)
- FirstSpirit CMS (für Redakteure)
- Produktkatalog (API-Integration aus EPIC-002)
- Kontaktformulare (aus EPIC-003)
- Volltextsuche (aus EPIC-004)

**SLA-Berechnung:**
- Geplante Wartungsfenster müssen definiert und kommuniziert werden
- Nur ungeplante Ausfälle zählen gegen SLA

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
