---
title: "CMS Migration & FirstSpirit Setup"
epic_key: "EPIC-002"
priority: "Critical"
labels: ["cms", "migration", "firstspirit", "setup"]
---

## Übersicht

Migration des bestehenden Content Management Systems von Typo3 zu FirstSpirit CMS inklusive Basis-Konfiguration, Benutzer- und Rechteverwaltung sowie Vorbereitung für zukünftige Mehrsprachigkeit. Dieses Epic umfasst die komplette technische und organisatorische Vorbereitung für die Content-Migration von ca. 200-250 Seiten.

## Geschäftlicher Wert

Die Migration zu FirstSpirit ermöglicht:
- Professionelles Workflow-Management für Content-Freigaben, was die Content-Qualität sichert
- Multi-Site-Fähigkeit für geplante internationale Expansion (Phase 2: Englisch, Französisch)
- Modernes Media-Management für effizientere Arbeit der Redakteure
- Versionierung und Rollback-Funktionen zur Minimierung von Risiken bei Content-Änderungen
- Skalierbare Benutzer- und Rechteverwaltung für wachsende Redaktionsteams

## Umfang

### In Scope
- Evaluierung der aktuellen Typo3-Version und Erstellung des Migrations-Konzepts
- FirstSpirit Installation und Basis-Konfiguration (aktuelle stabile Version)
- Einrichtung von Benutzer- und Rechteverwaltung (mindestens 3 Rollen: Administrator, Redakteur, Autor)
- Konfiguration von Workflow-Management für Content-Freigaben
- Aktivierung von Versionierung und Rollback-Funktionen
- Setup von Media-Management mit Asset-Bibliothek
- Vorbereitung der Multi-Site-Fähigkeit für zukünftige Länderseiten
- Erstellung eines Migrations-Konzepts (Mapping Typo3 zu FirstSpirit)
- Einrichtung von Staging- und Produktionsumgebung
- Basis-Dokumentation für Administratoren

### Out of Scope
- Migration der Inhalte (erfolgt in EPIC-004)
- Entwicklung redaktioneller Module (erfolgt in EPIC-003)
- Redaktionsschulung (erfolgt in EPIC-008)
- Design-Integration (erfolgt in EPIC-001)
- Hosting-Infrastruktur (Abhängigkeit zu EPIC-001)

## Akzeptanzkriterien (High-Level)

- [ ] FirstSpirit CMS ist installiert und in Staging- sowie Produktionsumgebung verfügbar
- [ ] Benutzer- und Rechteverwaltung ist konfiguriert mit mindestens 3 Rollen (Administrator, Redakteur, Autor)
- [ ] Workflow-Management für Content-Freigaben ist funktionsfähig
- [ ] Versionierung und Rollback-Funktionen sind aktiviert und getestet
- [ ] Media-Management mit Asset-Bibliothek ist einsatzbereit
- [ ] Multi-Site-Fähigkeit ist vorbereitet (Infrastruktur für zukünftige Spracherweiterungen)
- [ ] Migrations-Konzept ist dokumentiert mit Mapping von Typo3 zu FirstSpirit
- [ ] Test-Migration ist auf Staging-Umgebung erfolgreich durchgeführt
- [ ] Administrator-Dokumentation ist erstellt

## Abhängigkeiten

- EPIC-001 (Technische Foundation): Hosting-Infrastruktur muss vor FirstSpirit Installation bereitstehen
- Externe Abhängigkeit: FirstSpirit Lizenz muss vom Auftraggeber beschafft werden
- Externe Abhängigkeit: Zugriff auf aktuelles Typo3-System für Evaluierung

## Anforderungsreferenz

**Relevante Abschnitte im Anforderungsdokument:**
- 2. Content Management System
- 2.1 CMS-Migration (Zeilen 54-63)
- 2.2 FirstSpirit Anforderungen (Zeilen 64-70)
- 3.3 Hosting und Infrastruktur (Zeilen 144-153)

**Hinweis:** Details für Stories müssen aus diesen Abschnitten gelesen werden.

## Risikoanalyse

- **Hohes Risiko:** Kompatibilität zwischen Typo3-Datenstrukturen und FirstSpirit - erfordert sorgfältige Analyse
- **Mittleres Risiko:** FirstSpirit Lizenzierung und -beschaffung könnte Projektverzögerung verursachen
- **Mittleres Risiko:** Unbekannte Typo3-Version könnte Migrations-Komplexität erhöhen
- **Niedriges Risiko:** FirstSpirit Lernkurve für Administratoren - durch Schulung mitigierbar

## Schätzung

- Story Points (gesamt): 34
- Anzahl Stories (geschätzt): 10 Stories

## Notizen

- Typo3-Version wird im Projekt ermittelt (nicht im Anforderungsdokument spezifiziert)
- Hosting-Entscheidung (On-Premise vs. Cloud) muss mit Auftraggeber abgestimmt werden
- Für Test-Migration ist Staging-Umgebung zwingend erforderlich
- FirstSpirit Lizenz muss vor Projektstart verfügbar sein

---

**WICHTIG:** Dieses Epic ist bewusst High-Level.
Details werden in den User Stories ausgearbeitet, die direkt aus dem Anforderungsdokument erstellt werden.

## Stories

- [EPIC-002-S01](./story-01.md) - CMS-Evaluierung und Versionsfestlegung (3 SP)
- [EPIC-002-S02](./story-02.md) - FirstSpirit Basis-Installation und Konfiguration (5 SP)
- [EPIC-002-S03](./story-03.md) - Benutzer- und Rechteverwaltung (3 SP)
- [EPIC-002-S04](./story-04.md) - Workflow-Management für Content-Freigaben (4 SP)
- [EPIC-002-S05](./story-05.md) - Versionierung und Rollback-Funktionen (3 SP)
- [EPIC-002-S06](./story-06.md) - Media-Management und Asset-Bibliothek (4 SP)
- [EPIC-002-S07](./story-07.md) - Multi-Site-Fähigkeit Vorbereitung (3 SP)
- [EPIC-002-S08](./story-08.md) - Migrationsstrategie und -konzept (4 SP)
- [EPIC-002-S09](./story-09.md) - Migrations-Tooling und Testumgebung (3 SP)
- [EPIC-002-S10](./story-10.md) - CMS-Dokumentation und Betriebskonzept (2 SP)

**Gesamt Story Points:** 34
**Anzahl Stories:** 10
