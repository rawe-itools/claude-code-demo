---
title: "Go-Live Tag Support"
story_key: "EPIC-015-S01"
epic_key: "EPIC-015"
story_points: 3
priority: "Critical"
assignee: "[TBD]"
labels: ["go-live", "support", "launch-day"]
---

## User Story

**Als** Projektverantwortlicher bei TechnoMech
**möchte ich** am Go-Live Tag dedizierte Support-Ressourcen der Agentur verfügbar haben
**damit** auftretende Probleme während der Produktivsetzung sofort behoben werden und die Website erfolgreich live geht

## Beschreibung

Am Tag der Produktivsetzung (Go-Live) der neuen Website muss ein dediziertes Support-Team der Agentur für 8 Stunden verfügbar sein. Dieses Team überwacht die Produktivsetzung, reagiert auf auftretende Incidents und stellt sicher, dass die Website stabil und performant läuft.

**Aus Anforderungsdokument (Abschnitt 9.1):**
- Support am Go-Live Tag (8 Stunden)
- Monitoring und schnelle Fehlerbehebung

Der Support umfasst:
- Überwachung aller Systeme während der Produktivsetzung
- Sofortige Reaktion auf technische Probleme oder Fehler
- Unterstützung bei der DNS-Umstellung und SSL-Aktivierung
- Performance-Monitoring und Optimierung bei Bedarf
- Kommunikation mit TechnoMech IT-Team und Stakeholdern
- Dokumentation aller Incidents und durchgeführten Maßnahmen

## Akzeptanzkriterien

- [ ] **Given** der Go-Live Termin ist festgelegt **When** am Go-Live Tag **Then** ist ein dediziertes Support-Team für 8 Stunden durchgehend erreichbar
- [ ] **Given** ein technisches Problem tritt auf **When** es wird gemeldet **Then** reagiert das Team innerhalb von 15 Minuten
- [ ] **Given** die Website ist live geschaltet **When** während der 8-Stunden-Phase **Then** werden alle kritischen Metriken (Performance, Verfügbarkeit, Fehlerrate) kontinuierlich überwacht
- [ ] **Given** Incidents treten auf **When** während des Go-Live Tages **Then** werden alle Vorfälle dokumentiert mit Zeitstempel, Beschreibung, Lösung
- [ ] **Given** Go-Live Tag ist abgeschlossen **When** nach 8 Stunden **Then** liegt ein Go-Live Report mit allen Incidents, Metriken und Status vor

## Abhängigkeiten

- [ ] EPIC-013-S01 - Gesamte QA und Testing muss abgeschlossen sein
- [ ] EPIC-014-S01 - Administrator-Schulung muss erfolgt sein
- [ ] Hosting-Setup ist vollständig und Production-Environment bereit
- [ ] DNS-Konfiguration ist vorbereitet (TTL reduziert)
- [ ] Backup der alten Website ist erstellt
- [ ] Rollback-Plan ist dokumentiert und getestet

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Monitoring-Tools und Dashboards müssen eingerichtet werden (z.B. Application Performance Monitoring, Log-Aggregation)]
- [ ] [TBD - Alerting-Regeln für kritische Metriken definieren (Schwellwerte, Benachrichtigungskanäle)]
- [ ] [TBD - Kommunikationskanal für Go-Live Tag festlegen (Slack, Teams, Telefon-Hotline)]
- [ ] [TBD - Rollback-Prozedur technisch implementieren und testen]
- [ ] [TBD - Checkliste für DNS-Umstellung und SSL-Aktivierung erstellen]

### Prozesse
- [ ] [TBD - Go-Live Runbook erstellen mit Schritt-für-Schritt Ablaufplan]
- [ ] [TBD - Eskalationspfade definieren (Level 1/2/3 Support)]
- [ ] [TBD - RACI-Matrix für Go-Live Verantwortlichkeiten zwischen Agentur und TechnoMech]
- [ ] [TBD - Incident-Template für strukturierte Dokumentation]

### Test-Strategie
- [ ] [TBD - Pre-Flight Check am Vortag durchführen (Smoke Tests auf Production)]
- [ ] [TBD - Load-Testing unmittelbar vor Go-Live wiederholen]

## Definition of Ready

- [ ] Go-Live Termin ist mindestens 2 Wochen im Voraus finalisiert
- [ ] Support-Team ist namentlich benannt und verfügbar
- [ ] Kommunikationskanäle sind eingerichtet und getestet
- [ ] Monitoring-Dashboards sind aufgesetzt
- [ ] Rollback-Plan ist dokumentiert

## Notizen

**Zeitfenster:** Go-Live sollte idealerweise an einem Dienstag oder Mittwoch stattfinden (nicht Montag wegen Wochenend-Nachwirkungen, nicht Freitag wegen fehlendem Puffer). Empfohlene Uhrzeit: 09:00-17:00 Uhr.

**Team-Zusammensetzung:** Support-Team sollte mindestens umfassen:
- Projektmanager (Kommunikation, Koordination)
- Senior Developer (technische Problembehebung)
- DevOps Engineer (Infrastruktur, Monitoring)
- Optional: FirstSpirit CMS Spezialist

**Kritische Metriken für Überwachung:**
- Server Response Time (< 500ms)
- Error Rate (< 0.1%)
- Verfügbarkeit (100%)
- SSL-Zertifikat Status
- API-Konnektivität zu PIM/ERP System
- Suchfunktionalität

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
