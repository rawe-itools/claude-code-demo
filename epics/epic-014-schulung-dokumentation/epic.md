---
title: "Schulung & Dokumentation"
epic_key: "EPIC-014"
priority: "High"
labels: ["training", "documentation", "knowledge-transfer"]
estimated_story_points: 21
phase: "phase_4_finalization"
dependencies: ["EPIC-013"]
---

## Übersicht

Dieses Epic umfasst die Schulung aller relevanten Benutzergruppen (Redakteure und Administratoren) sowie die Erstellung sämtlicher technischer und redaktioneller Dokumentation für den sicheren Betrieb und die effiziente Nutzung der neuen Website-Plattform.

## Geschäftlicher Wert

Die Schulungen und umfassende Dokumentation stellen sicher, dass:
- Redakteure das neue FirstSpirit CMS eigenständig und effizient nutzen können
- Administratoren das System sicher verwalten und warten können
- Langfristiger Wissenstransfer gewährleistet ist und das System auch nach Projektabschluss professionell betrieben werden kann
- Die Abhängigkeit von externen Dienstleistern minimiert wird
- Best Practices für Content-Erstellung und System-Wartung etabliert werden

## Umfang

### In Scope
- Redaktionsschulung für 5-8 Redakteure (2 Termine à 4 Stunden)
- Administrator-Schulung für 2 Administratoren (1 Termin à 4 Stunden)
- Technische Dokumentation (Systemarchitektur, API-Schnittstellen, Deployment)
- Redaktionshandbuch
- Administrator-Handbuch
- Style-Guide für Content-Erstellung
- Schulungsunterlagen und Video-Tutorials

### Out of Scope
- Individuelle Nachschulungen (außerhalb der definierten Termine)
- Erstellung von Marketing-Content für Schulungszwecke
- Schulungen für End-User (Website-Besucher)
- Externe Zertifizierungen
- Übersetzungen der Dokumentation in andere Sprachen

## Akzeptanzkriterien (High-Level)

- [ ] Alle definierten Schulungstermine wurden durchgeführt und dokumentiert
- [ ] Mindestens 80% der geschulten Redakteure können eigenständig Inhalte erstellen und publizieren
- [ ] Administratoren können System-Verwaltungsaufgaben eigenständig durchführen
- [ ] Alle Dokumentationen sind vollständig, aktuell und über zentrales Repository verfügbar
- [ ] Schulungsunterlagen und Video-Tutorials sind allen relevanten Mitarbeitern zugänglich
- [ ] Style-Guide ist etabliert und wird von Redakteuren angewendet
- [ ] Technische Dokumentation ermöglicht Entwicklern die Wartung und Weiterentwicklung

## Abhängigkeiten

- **EPIC-013**: CMS-Migration muss abgeschlossen sein, damit Schulungen auf produktivem System durchgeführt werden können
- Alle redaktionellen Module müssen finalisiert sein
- System-Verwaltungsfunktionen müssen implementiert sein
- API-Integrationen müssen dokumentierbar sein

## Anforderungsreferenz

**Relevante Abschnitte im Anforderungsdokument:**
- Abschnitt 8: Schulung und Dokumentation
- Abschnitt 8.1: Redaktionsschulung
- Abschnitt 8.2: Administrator-Schulung
- Abschnitt 8.3: Dokumentation

**Hinweis:** Details für Stories müssen aus diesen Abschnitten gelesen werden.

## Risikoanalyse

**Mittlere Risiken:**
- Zeitliche Verfügbarkeit der Schulungsteilnehmer (Mitigation: Frühzeitige Terminabstimmung)
- Heterogene Vorkenntnisse der Teilnehmer (Mitigation: Einstiegstest und angepasste Schulungsinhalte)
- Dokumentation veraltet bei späteren System-Änderungen (Mitigation: Versionierung und Update-Prozess)

**Niedrige Risiken:**
- Technische Probleme während Schulungen (Mitigation: Backup-System vorbereiten)

## Schätzung

- Story Points (gesamt): 21
- Anzahl Stories (geschätzt): 7 Stories

## Notizen

- Schulungen sollten nach Abschluss der CMS-Migration, aber vor Go-Live durchgeführt werden
- Video-Tutorials ermöglichen On-Demand-Learning für neue Mitarbeiter
- Dokumentation muss in versioniertem Repository gepflegt werden
- Feedback-Runde nach Schulungen für kontinuierliche Verbesserung

---

## Stories

- [EPIC-014-S01](./story-01.md) - Redaktionsschulung für FirstSpirit (5 SP)
- [EPIC-014-S02](./story-02.md) - Administrator-Schulung für System-Verwaltung (3 SP)
- [EPIC-014-S03](./story-03.md) - Technische Dokumentation erstellen (3 SP)
- [EPIC-014-S04](./story-04.md) - Redaktionshandbuch erstellen (3 SP)
- [EPIC-014-S05](./story-05.md) - Administrator-Handbuch erstellen (3 SP)
- [EPIC-014-S06](./story-06.md) - Style-Guide für Content-Erstellung (2 SP)
- [EPIC-014-S07](./story-07.md) - Schulungsunterlagen und Video-Tutorials erstellen (2 SP)

**Gesamt Story Points:** 21
**Anzahl Stories:** 7

---

**WICHTIG:** Dieses Epic ist bewusst High-Level.
Details werden in den User Stories ausgearbeitet, die direkt aus dem Anforderungsdokument erstellt werden.
