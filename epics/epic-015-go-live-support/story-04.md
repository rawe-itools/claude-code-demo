---
title: "Wartungsvertrag Option"
story_key: "EPIC-015-S04"
epic_key: "EPIC-015"
story_points: 2
priority: "Medium"
assignee: "[TBD]"
labels: ["maintenance", "optional", "contract", "ongoing-support"]
---

## User Story

**Als** TechnoMech Entscheider
**möchte ich** einen optionalen Wartungsvertrag mit definierten Leistungen und Preismodell angeboten bekommen
**damit** ich nach der Gewährleistungsphase kontinuierliche Unterstützung, Updates und Optimierungen erhalten kann

## Beschreibung

TechnoMech benötigt die Option, nach Ablauf der 12-monatigen Gewährleistungsphase einen kontinuierlichen Wartungsvertrag abzuschließen. Dieser Vertrag geht über die reine Gewährleistung hinaus und umfasst proaktive Wartung, Security-Updates, Performance-Optimierung und Support.

**Aus Anforderungsdokument (Abschnitt 9.3):**
- Wartungsvertrag (optional)
- Monatliche Wartung und Updates
- Security-Patches
- Performance-Monitoring
- Support-Hotline

Der Wartungsvertrag soll folgende Leistungen umfassen:
- Monatliche technische Wartung (CMS-Updates, Plugin-Updates, Dependency-Updates)
- Security-Patches (sofortige Implementierung bei kritischen Sicherheitslücken)
- Performance-Monitoring und kontinuierliche Optimierung
- Support-Hotline mit definierten Reaktionszeiten
- Optionale Stundenkontingente für kleinere Anpassungen oder Feature-Erweiterungen
- Quartalsweise Performance-Reports und Optimierungsempfehlungen

## Akzeptanzkriterien

- [ ] **Given** Projektabschluss steht bevor **When** während der Abschlussphase **Then** liegt ein detailliertes Wartungsvertrags-Angebot vor
- [ ] **Given** Wartungsvertrag-Angebot **When** präsentiert **Then** enthält es verschiedene Service-Level-Optionen (z.B. Basic, Standard, Premium)
- [ ] **Given** jedes Service-Level **When** dokumentiert **Then** sind enthalten: Leistungsumfang, Reaktionszeiten, Inklusiv-Stunden, Preismodell (monatlich/jährlich)
- [ ] **Given** Wartungsvertrag **When** definiert **Then** sind Security-Patch-Prozesse und Reaktionszeiten klar spezifiziert
- [ ] **Given** Wartungsvertrag **When** definiert **Then** ist der Support-Kanal spezifiziert (Hotline, E-Mail, Portal) mit Erreichbarkeitszeiten
- [ ] **Given** TechnoMech entscheidet sich für Wartungsvertrag **When** nach Gewährleistungsphase **Then** ist ein seamless Übergang ohne Service-Unterbrechung gewährleistet

## Abhängigkeiten

- [ ] EPIC-015-S03 - Gewährleistungsbedingungen müssen definiert sein (zur Abgrenzung)
- [ ] Kostenmodell für verschiedene Leistungspakete muss kalkuliert werden
- [ ] Service-Level-Definitionen basierend auf TechnoMech Bedürfnissen

## Offene Punkte für Development Team

### Service-Level definieren
- [ ] [TBD - Basic/Standard/Premium Pakete mit unterschiedlichen Leistungsumfängen]
- [ ] [TBD - Reaktionszeiten pro Service-Level (z.B. Basic: 2 Werktage, Premium: 4 Stunden)]
- [ ] [TBD - Inklusiv-Stundenkontingente pro Monat/Jahr definieren]
- [ ] [TBD - Support-Verfügbarkeit (z.B. Basic: Mo-Fr 9-17 Uhr, Premium: 24/7)]

### Leistungskatalog
- [ ] [TBD - CMS-Update-Strategie: monatlich, quartalsweise, oder bei kritischen Updates]
- [ ] [TBD - Security-Patch-Reaktionszeit: kritisch (24h), high (1 Woche), medium (1 Monat)]
- [ ] [TBD - Performance-Monitoring-Umfang: welche Metriken, wie oft Reports]
- [ ] [TBD - Backup-Strategie und -Aufbewahrung als Teil des Vertrags]

### Preismodell
- [ ] [TBD - Monatliche vs. jährliche Zahlungsoptionen mit Rabattierung]
- [ ] [TBD - Zusatzstunden-Preise bei Überschreitung des Kontingents]
- [ ] [TBD - Indexierung oder Preisanpassungsklauseln]
- [ ] [TBD - Mindestlaufzeit und Kündigungsfristen]

### Prozesse
- [ ] [TBD - Change-Management-Prozess für Updates (Test, Approval, Deployment)]
- [ ] [TBD - Incident-Ticketing-System für Support-Anfragen]
- [ ] [TBD - Reporting-Rhythmus und -Format (monatlich, quartalsweise)]
- [ ] [TBD - SLA-Definitionen und Penalty/Bonus-Regelungen]

## Definition of Ready

- [ ] Service-Level-Optionen sind definiert
- [ ] Preismodell ist kalkuliert
- [ ] Leistungskatalog ist dokumentiert
- [ ] SLAs sind spezifiziert
- [ ] Vertragsentwurf ist vorbereitet

## Notizen

**Mögliche Service-Level-Struktur (Beispiel):**

**Basic:**
- Quartalsweise CMS und Security Updates
- Reaktionszeit: 2 Werktage (Mo-Fr 9-17 Uhr)
- 5 Inklusiv-Stunden/Monat für Anpassungen
- Monatliche Performance-Reports
- E-Mail-Support

**Standard:**
- Monatliche CMS und sofortige Security Updates (Critical: 24h, High: 1 Woche)
- Reaktionszeit: 1 Werktag (Mo-Fr 8-18 Uhr)
- 10 Inklusiv-Stunden/Monat
- Wöchentliche Performance-Monitoring + monatliche Reports
- E-Mail und Telefon-Support

**Premium:**
- Wöchentliche Wartung und sofortige Security Updates (Critical: 4h, High: 24h)
- Reaktionszeit: 4 Stunden (24/7)
- 20 Inklusiv-Stunden/Monat
- Kontinuierliches Performance-Monitoring mit Echtzeit-Alerts
- Dedicated Support-Manager
- Quartalsweise Strategy-Calls für Optimierungen und Roadmap

**Typische Wartungsarbeiten:**
- FirstSpirit CMS Updates (Minor/Major Versions)
- Security-Patches für CMS, Server, Dependencies
- SSL-Zertifikat-Renewals
- Database-Optimierung
- Cache-Optimierung
- Performance-Tuning basierend auf Traffic-Analysen
- Backup-Testing (Restore-Tests)
- Log-File-Analysen
- Search-Index-Optimierung

**Zusatzleistungen (außerhalb Inklusiv-Stunden):**
- Feature-Entwicklungen
- Neue CMS-Module
- Design-Anpassungen
- Integration neuer Drittsysteme
- Umfangreiche Content-Migrationen
- Neue Sprachen/Länderseiten

**Reporting-Inhalte (monatlich/quartalsweise):**
- Durchgeführte Wartungsarbeiten
- Implementierte Updates und Patches
- Performance-Metriken (Trends)
- Verbrauchte vs. verfügbare Inklusiv-Stunden
- Support-Tickets (Anzahl, Art, Lösung)
- Empfehlungen für Optimierungen
- Roadmap-Vorschläge

**Übergang von Gewährleistung zu Wartungsvertrag:**
- Frühzeitige Kommunikation (3 Monate vor Ablauf der Gewährleistung)
- Angebot für Wartungsvertrag mit verschiedenen Optionen
- Vertragsverhandlung und -abschluss
- Seamless Übergang ohne Unterbrechung
- Optional: Rabatt bei Abschluss vor Ende der Gewährleistungsphase

**Vorteile für TechnoMech:**
- Planbare monatliche Kosten
- Proaktive Wartung statt reaktiver Bug-Fixing
- Kontinuierliche Performance-Optimierung
- Sicherheit durch regelmäßige Security-Updates
- Priorisierter Support
- Langfristige Partnerschaft mit Agentur

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
