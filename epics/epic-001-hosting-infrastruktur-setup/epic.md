---
title: "Hosting & Infrastruktur Setup"
epic_key: "EPIC-001"
priority: "Critical"
labels: ["infrastructure", "hosting", "security", "devops"]
estimated_story_points: 21
estimated_stories: 7
phase: "phase_1_foundation"
---

## Übersicht

Aufbau einer professionellen, sicheren und DSGVO-konformen Hosting-Infrastruktur mit separaten Staging- und Produktionsumgebungen. Die Infrastruktur muss hohe Verfügbarkeit (99,5% SLA), umfassende Sicherheitsmaßnahmen (SSL, DDoS-Schutz, WAF) und zuverlässige Backup-Strategien gewährleisten.

## Geschäftlicher Wert

Eine stabile und sichere Infrastruktur ist die Grundlage für alle weiteren Website-Funktionalitäten. Sie gewährleistet:
- Kontinuierliche Erreichbarkeit für Kunden und Partner (99,5% Verfügbarkeit)
- Schutz sensibler Unternehmensdaten und Kundendaten durch Verschlüsselung und Sicherheitsmaßnahmen
- Rechtssicherheit durch DSGVO-konforme Datenverarbeitung (Server-Standort EU)
- Minimierung von Ausfallrisiken durch professionelle Backup-Strategie
- Möglichkeit für risikofreie Tests und Deployment durch Staging-Umgebung

## Umfang

### In Scope
- Bereitstellung von Staging- und Produktionsumgebung
- SSL-Zertifikat mit mindestens TLS 1.2
- Tägliche Backups mit 30 Tage Aufbewahrungsfrist
- Verfügbarkeitsgarantie von 99,5% (SLA)
- DDoS-Schutz Implementierung
- Web Application Firewall (WAF) Konfiguration
- DSGVO-konforme Datenverarbeitung mit EU-Serverstandort
- Monitoring und Alerting für Verfügbarkeit und Performance

### Out of Scope
- Content Delivery Network (CDN) - kann in Phase 2 evaluiert werden
- Disaster Recovery über mehrere Rechenzentren hinweg
- Spezifische Anwendungs-Deployments (wird in anderen Epics behandelt)
- Load Balancing für horizontale Skalierung (erst bei Bedarf)

## Akzeptanzkriterien (High-Level)

- [ ] Staging- und Produktionsumgebung sind vollständig getrennt und funktionsfähig
- [ ] SSL-Verschlüsselung ist aktiv mit mindestens TLS 1.2
- [ ] Tägliche Backups laufen automatisiert mit 30 Tage Aufbewahrung, Recovery wurde erfolgreich getestet
- [ ] 99,5% Verfügbarkeit wird durch SLA garantiert und gemessen
- [ ] DDoS-Schutz und WAF sind aktiv und konfiguriert
- [ ] Server-Standort ist in der EU und DSGVO-Konformität ist dokumentiert
- [ ] Monitoring-System ist aktiv und Alerts funktionieren

## Abhängigkeiten

- Keine Abhängigkeiten zu anderen Epics - Foundation Epic (Phase 1)
- Externe Abhängigkeit: Hosting-Provider-Auswahl muss abgeschlossen sein
- Externe Abhängigkeit: Budget für Hosting und Infrastruktur muss freigegeben sein

## Anforderungsreferenz

**Relevante Abschnitte im Anforderungsdokument:**
- Abschnitt 3.3 Hosting und Infrastruktur (vollständig)

**Hinweis:** Alle technischen Details müssen aus diesem Abschnitt entnommen werden. Keine Halluzinationen bei der Story-Erstellung.

## Risikoanalyse

| Risiko | Wahrscheinlichkeit | Impact | Mitigation |
|--------|-------------------|---------|------------|
| Hosting-Provider erfüllt SLA nicht | Mittel | Hoch | Vertraglich garantierte SLA, Monitoring, Backup-Provider evaluieren |
| DSGVO-Anforderungen nicht erfüllbar | Niedrig | Kritisch | Frühzeitige Prüfung der Provider-Compliance, Datenschutzbeauftragten einbeziehen |
| Backup-Recovery schlägt fehl | Niedrig | Hoch | Regelmäßige Recovery-Tests in Test-Umgebung |
| DDoS-Angriff trotz Schutz erfolgreich | Niedrig | Mittel | Multi-Layer-Security, Provider mit DDoS-Erfahrung wählen |

## Schätzung

- Story Points (gesamt): 21
- Anzahl Stories (geschätzt): 7

## Notizen

- Hosting-Provider-Auswahl sollte vor Start des Epics abgeschlossen sein
- TechnoMech IT-Abteilung muss in technische Entscheidungen eingebunden werden
- Compliance-Check mit Datenschutzbeauftragtem vor Produktiv-Schaltung erforderlich
- Dokumentation der Infrastruktur für Administrator-Schulung (EPIC-008) vorbereiten

---

## Stories

- [EPIC-001-S01](./story-01.md) - Staging- und Produktionsumgebungen bereitstellen (3 SP)
- [EPIC-001-S02](./story-02.md) - SSL-Verschlüsselung konfigurieren (2 SP)
- [EPIC-001-S03](./story-03.md) - Backup-Strategie implementieren (3 SP)
- [EPIC-001-S04](./story-04.md) - Verfügbarkeits-SLA einrichten und messen (3 SP)
- [EPIC-001-S05](./story-05.md) - DDoS-Schutz implementieren (3 SP)
- [EPIC-001-S06](./story-06.md) - Web Application Firewall (WAF) konfigurieren (3 SP)
- [EPIC-001-S07](./story-07.md) - DSGVO-konforme Datenverarbeitung sicherstellen (4 SP)

**Gesamt Story Points:** 21
**Anzahl Stories:** 7

---

**WICHTIG:** Dieses Epic ist bewusst High-Level.
Details werden in den User Stories ausgearbeitet, die direkt aus dem Anforderungsdokument erstellt werden.
