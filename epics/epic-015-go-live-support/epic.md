---
title: "Go-Live & Support"
epic_key: "EPIC-015"
priority: "Critical"
labels: ["go-live", "support", "monitoring", "warranty"]
dependencies: ["EPIC-013", "EPIC-014"]
phase: "phase_4_finalization"
stories:
  - key: "EPIC-015-S01"
    title: "Go-Live Tag Support"
    story_points: 3
  - key: "EPIC-015-S02"
    title: "4-Wochen Post-Launch Monitoring"
    story_points: 3
  - key: "EPIC-015-S03"
    title: "12 Monate Gewährleistung"
    story_points: 5
  - key: "EPIC-015-S04"
    title: "Wartungsvertrag Option"
    story_points: 2
estimated_story_points: 13
---

## Übersicht

Dieses Epic umfasst alle Aktivitäten rund um den Go-Live der Website sowie die anschließende Support- und Gewährleistungsphase. Es beinhaltet intensiven Support am Launch-Tag, erweiterte Überwachung in den ersten vier Wochen und eine 12-monatige Gewährleistungsphase mit Bug-Fixing. Optional wird ein kontinuierlicher Wartungsvertrag definiert.

## Geschäftlicher Wert

Ein erfolgreicher Go-Live mit professionellem Support minimiert Ausfallrisiken und sichert die Investition in den Website-Relaunch. Die Gewährleistungsphase gibt TechnoMech die Sicherheit, dass auftretende Fehler zeitnah behoben werden. Der optionale Wartungsvertrag ermöglicht langfristige Performance-Optimierung und Sicherheitsupdates, was die Betriebssicherheit der Website nachhaltig gewährleistet.

## Umfang

### In Scope
- Support am Go-Live Tag (8 Stunden dedizierter Support)
- Monitoring und schnelle Fehlerbehebung in den ersten 4 Wochen nach Go-Live
- 12 Monate Gewährleistung auf alle erbrachten Leistungen
- Bug-Fixing innerhalb der Gewährleistungszeit
- Definition eines optionalen Wartungsvertrags mit monatlicher Wartung, Updates, Security-Patches, Performance-Monitoring und Support-Hotline

### Out of Scope
- Neue Features oder Funktionserweiterungen außerhalb der ursprünglichen Anforderungen
- Support für Drittsysteme (PIM/ERP, externe APIs) außerhalb des Website-Scopes
- Content-Erstellung oder redaktionelle Unterstützung
- Training für neue Mitarbeiter nach Projektabschluss (außerhalb Wartungsvertrag)

## Akzeptanzkriterien (High-Level)

- [ ] Go-Live erfolgt mit dediziertem 8-Stunden Support-Team
- [ ] Alle kritischen Incidents während der ersten 4 Wochen werden innerhalb definierter SLAs behoben
- [ ] Gewährleistungsprozess ist dokumentiert und kommuniziert (Meldewege, Reaktionszeiten, Eskalationspfade)
- [ ] Alle gemeldeten Bugs innerhalb der 12-monatigen Gewährleistung werden behoben
- [ ] Optionaler Wartungsvertrag ist definiert, dokumentiert und mit Preismodell versehen

## Abhängigkeiten

- EPIC-013 (Testing & QA): Muss abgeschlossen sein, bevor Go-Live erfolgt
- EPIC-014 (Schulung & Dokumentation): Redakteure und Administratoren müssen geschult sein vor Go-Live
- Hosting-Infrastruktur muss vollständig eingerichtet und getestet sein
- Finale Abnahme durch TechnoMech muss vorliegen

## Anforderungsreferenz

**Relevante Abschnitte im Anforderungsdokument:**
- Abschnitt 9: Wartung und Support
- Abschnitt 9.1: Go-Live Support
- Abschnitt 9.2: Gewährleistung
- Abschnitt 9.3: Wartungsvertrag (optional)

**Hinweis:** Details für Stories werden direkt aus diesen Abschnitten des Anforderungsdokuments abgeleitet.

## Risikoanalyse

**Risiken:**
- Go-Live Incidents mit hohem Business-Impact während der Produktivsetzung
- Unerwartete Lastspitzen oder Performance-Probleme in den ersten Tagen
- Unklare Verantwortlichkeiten zwischen Agentur und TechnoMech IT-Team
- Fehlende Eskalationspfade für kritische Fehler

**Mitigationsmaßnahmen:**
- Detaillierter Go-Live Runbook mit Rollback-Szenarien
- Monitoring-Dashboards mit Echtzeit-Alerting
- RACI-Matrix für Support-Verantwortlichkeiten
- 24/7 On-Call Bereitschaft in ersten 48 Stunden nach Go-Live

## Schätzung

- **Story Points (gesamt):** 13 SP
- **Anzahl Stories:** 4 Stories

## Stories

- [EPIC-015-S01](./story-01.md) - Go-Live Tag Support (3 SP)
- [EPIC-015-S02](./story-02.md) - 4-Wochen Post-Launch Monitoring (3 SP)
- [EPIC-015-S03](./story-03.md) - 12 Monate Gewährleistung (5 SP)
- [EPIC-015-S04](./story-04.md) - Wartungsvertrag Option (2 SP)

**Gesamt Story Points:** 13
**Anzahl Stories:** 4

## Notizen

- Go-Live Termin muss mindestens 2 Wochen im Voraus finalisiert werden
- Support-Team muss am Go-Live Tag vollständig verfügbar sein (keine Paralleltermine)
- Gewährleistungsbedingungen müssen vertraglich klar definiert sein (was ist Bug vs. Feature Request)
- Wartungsvertrag sollte flexibel gestaltbar sein (verschiedene Service-Level)
- Enge Abstimmung mit TechnoMech IT-Team erforderlich für Incident-Management

---

**WICHTIG:** Dieses Epic ist bewusst High-Level.
Details werden in den User Stories ausgearbeitet, die direkt aus dem Anforderungsdokument erstellt werden.
