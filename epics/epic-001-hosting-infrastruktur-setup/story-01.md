---
title: "Staging- und Produktionsumgebungen bereitstellen"
story_key: "EPIC-001-S01"
epic_key: "EPIC-001"
story_points: 3
priority: "Critical"
assignee: "[TBD]"
labels: ["infrastructure", "hosting", "environment-setup"]
---

## User Story

**Als** IT-Administrator der TechnoMech GmbH
**möchte ich** zwei vollständig getrennte Umgebungen (Staging und Produktion) bereitstellen
**damit** wir neue Features und Updates sicher testen können, bevor sie in die Produktion gehen, und so das Risiko von Ausfällen minimieren

## Beschreibung

Bereitstellung einer professionellen Infrastruktur mit zwei vollständig getrennten Umgebungen:

**Staging-Umgebung:**
- Für Tests, Content-Migration-Tests und User Acceptance Testing (UAT)
- Muss identisch zur Produktion konfiguriert sein, um realistische Tests zu ermöglichen
- Zugriff nur für autorisierte Mitarbeiter und Entwickler

**Produktionsumgebung:**
- Für den Live-Betrieb der Website
- Öffentlich zugänglich
- Hohe Verfügbarkeit und Performance

Beide Umgebungen müssen klar getrennt sein, um zu verhindern, dass Staging-Tests die Produktion beeinflussen.

## Akzeptanzkriterien

- [ ] **Given** ich bin IT-Administrator **When** ich auf die Staging-Umgebung zugreife **Then** ist diese vollständig funktionsfähig und von der Produktion isoliert
- [ ] **Given** ich bin IT-Administrator **When** ich auf die Produktionsumgebung zugreife **Then** ist diese vollständig funktionsfähig und öffentlich erreichbar
- [ ] **Given** beide Umgebungen sind bereitgestellt **When** ich die Konfigurationen vergleiche **Then** sind diese identisch (außer environment-spezifische Parameter wie Domain, Datenbank-Namen)
- [ ] **Given** beide Umgebungen existieren **When** ich einen Test in Staging durchführe **Then** hat dieser keinerlei Auswirkungen auf die Produktionsumgebung
- [ ] **Given** die Umgebungen sind bereitgestellt **When** das Entwicklerteam Zugriff benötigt **Then** sind Zugriffsrechte dokumentiert und können gewährt werden

## Abhängigkeiten

- [ ] Keine - Foundation Story (erste Story des Epics)
- [ ] Hosting-Provider muss ausgewählt und beauftragt sein
- [ ] Basis-Netzwerk-Infrastruktur muss verfügbar sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Hosting-Provider-Auswahl (Cloud vs. On-Premise)]
- [ ] [TBD - Server-Spezifikationen (CPU, RAM, Storage) basierend auf erwarteter Last]
- [ ] [TBD - Betriebssystem-Wahl]
- [ ] [TBD - Netzwerk-Architektur und Segmentierung]
- [ ] [TBD - Deployment-Mechanismus für Code-Releases]
- [ ] [TBD - Environment-spezifische Konfigurationsverwaltung]

### Security
- [ ] [TBD - Zugriffskontrolle für Staging-Umgebung (VPN, IP-Whitelist, etc.)]
- [ ] [TBD - Credential-Management für beide Umgebungen]
- [ ] [TBD - Firewall-Regeln definieren]

### Test-Strategie
- [ ] [TBD - Testplan für Umgebungs-Validierung erstellen]
- [ ] [TBD - Dokumentation der Umgebungskonfiguration]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (3.3 Hosting und Infrastruktur)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt (3 SP)

## Notizen

**Aus Anforderungsdokument (3.3):**
- "Staging- und Produktionsumgebung"
- Server-Standort muss EU sein (DSGVO-Anforderung wird in separater Story behandelt)

**Wichtig für Team:**
- Staging sollte für Test-Migration der ca. 200-250 Seiten aus Typo3 bereit sein (siehe EPIC-005)
- UAT durch TechnoMech benötigt Staging-Zugang (mindestens 2 Wochen Test-Phase laut Abschnitt 7.2)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
