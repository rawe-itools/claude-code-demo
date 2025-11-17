---
title: "User Acceptance Testing (UAT) Setup und Durchführung"
story_key: "EPIC-013-S07"
epic_key: "EPIC-013"
story_points: 5
priority: "Critical"
assignee: "[TBD]"
labels: ["testing", "uat", "qa", "acceptance"]
---

## User Story

**Als** Product Owner
**möchte ich** ein User Acceptance Testing (UAT) mit dem Auftraggeber TechnoMech GmbH durchführen
**damit** sichergestellt ist, dass die Website alle fachlichen Anforderungen erfüllt und vom Auftraggeber vor Go-Live abgenommen wird

## Beschreibung

User Acceptance Testing (UAT) durch TechnoMech GmbH gemäß Anforderungsdokument Abschnitt 7.2. Die Test-Phase muss mindestens 2 Wochen dauern und vom Auftraggeber durchgeführt werden, um sicherzustellen, dass alle fachlichen Anforderungen erfüllt sind.

**UAT-Anforderungen (Abschnitt 7.2):**
- User Acceptance Testing (UAT) durch TechnoMech
- Test-Phase: mindestens 2 Wochen
- Bug-Fixing und Optimierungen basierend auf UAT-Feedback

**UAT-Setup:**
- UAT-Umgebung auf Staging bereitstellen
- Test-Accounts für TechnoMech Testnutzer erstellen (5-8 Personen)
- UAT-Testplan erstellen (kritische User Journeys, Testszenarien)
- UAT-Dokumentation bereitstellen (Was soll getestet werden?)
- Bug-Reporting-Prozess definieren (wie werden Bugs gemeldet?)
- Kommunikationskanäle etablieren (z.B. Slack, E-Mail, wöchentliche Calls)

**UAT-Durchführung:**
- Kick-off Meeting mit TechnoMech (Einführung, Testplan, Bug-Reporting)
- 2 Wochen UAT-Phase (TechnoMech testet eigenständig)
- Wöchentliche Status-Calls zur Besprechung von Feedback und Bugs
- Priorisierung von Bugs und Änderungswünschen
- Bug-Fixing während UAT-Phase (kritische Bugs sofort, nicht-kritische nach Priorisierung)
- Re-Testing nach Bug-Fixes durch TechnoMech
- UAT-Abnahme und Sign-off nach erfolgreicher Test-Phase

## Akzeptanzkriterien

- [ ] **Given** UAT-Umgebung wird bereitgestellt **When** TechnoMech darauf zugreift **Then** ist die Staging-Umgebung stabil und mit vollständigem Content gefüllt
- [ ] **Given** Test-Accounts werden erstellt **When** TechnoMech Testnutzer sich anmelden **Then** haben 5-8 Testnutzer Zugang zur Staging-Umgebung (verschiedene Rollen: Administrator, Redakteur, Autor)
- [ ] **Given** UAT-Testplan wird erstellt **When** TechnoMech den Testplan erhält **Then** enthält der Testplan alle kritischen User Journeys und Testszenarien
- [ ] **Given** Kick-off Meeting findet statt **When** TechnoMech eingeführt wird **Then** versteht TechnoMech den Testplan, Bug-Reporting-Prozess und Kommunikationskanäle
- [ ] **Given** UAT-Phase läuft (2 Wochen) **When** TechnoMech testet **Then** werden alle fachlichen Anforderungen systematisch getestet und Bugs gemeldet
- [ ] **Given** Bugs werden gemeldet **When** TechnoMech Bugs findet **Then** werden Bugs nach Priorität klassifiziert (Blocker, Critical, Major, Minor) und im Bug-Tracker erfasst
- [ ] **Given** wöchentliche Status-Calls finden statt **When** Bugs und Feedback besprochen werden **Then** werden Prioritäten festgelegt und nächste Schritte definiert
- [ ] **Given** kritische Bugs werden behoben **When** Fixes auf Staging deployed werden **Then** testet TechnoMech die Fixes und bestätigt Behebung
- [ ] **Given** UAT-Phase endet nach 2 Wochen **When** alle kritischen Bugs behoben sind **Then** erteilt TechnoMech die UAT-Abnahme (Sign-off)
- [ ] **Given** UAT-Abnahme erfolgt **When** Sign-off dokumentiert wird **Then** ist die Website bereit für Go-Live

## Abhängigkeiten

- [ ] Alle vorherigen Testing-Stories müssen abgeschlossen sein (Functional, Cross-Browser, Performance, Security, SEO, Accessibility)
- [ ] Staging-Umgebung muss vollständig eingerichtet und stabil sein
- [ ] Content-Migration muss abgeschlossen sein
- [ ] TechnoMech muss 5-8 Testnutzer bereitstellen (verschiedene Fachbereiche: Marketing, IT, Produktmanagement)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - UAT-Umgebung Setup (Staging mit vollständigem Content)]
- [ ] [TBD - Test-Accounts erstellen (CMS-Zugang, verschiedene Rollen)]
- [ ] [TBD - Bug-Tracking-System einrichten (z.B. Jira, GitHub Issues)]
- [ ] [TBD - Kommunikationskanäle definieren (Slack Channel, E-Mail-Liste, wöchentliche Calls)]
- [ ] [TBD - Bug-Fixing-Kapazität während UAT-Phase einplanen]

### Test-Strategie
- [ ] [TBD - UAT-Testplan erstellen (kritische User Journeys, Testszenarien)]
- [ ] [TBD - Bug-Priorisierung definieren (Blocker, Critical, Major, Minor)]
- [ ] [TBD - Re-Testing-Prozess nach Bug-Fixes definieren]
- [ ] [TBD - Sign-off-Kriterien festlegen (wann ist UAT erfolgreich?)]

### Design/UI
- [ ] Keine Design-Anforderungen - UAT fokussiert auf fachliche Abnahme

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 7.2)
- [ ] Akzeptanzkriterien definiert (fachlich testbar)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 7.2 - Abnahme):**
- "User Acceptance Testing (UAT) durch TechnoMech"
- "Test-Phase: mindestens 2 Wochen"
- "Bug-Fixing und Optimierungen basierend auf UAT-Feedback"

**Aus Anforderungsdokument (Abschnitt 10.1 - Ansprechpartner TechnoMech):**
- Projektleiter: [Name einzusetzen]
- Fachverantwortliche: Marketing, IT, Produktmanagement

**Aus Anforderungsdokument (Abschnitt 8.1 - Redaktionsschulung):**
- "Schulung für 5-8 Redakteure"
- Hinweis: UAT-Testnutzer sollten idealerweise aus dieser Gruppe kommen

**UAT-Testplan (kritische User Journeys):**
- Content-Erstellung und -Veröffentlichung im CMS (Redakteure)
- Produktsuche und -filter (End-User Perspektive)
- Formular-Einreichungen (Kontakt, Produktanfrage, Newsletter, Karriere)
- Navigation durch Produktkatalog und Produktdetailseiten
- News-Bereich (Lesen, Filtern, Teilen)
- Mobile User Experience
- CMS-Workflow (Content-Freigaben, Versionierung)

**Bug-Priorisierung:**
- **Blocker:** Verhindert Go-Live (z.B. Formular sendet nicht)
- **Critical:** Wichtige Funktionalität fehlerhaft (z.B. Produktsuche defekt)
- **Major:** Funktionalität eingeschränkt, aber Workaround möglich
- **Minor:** Kleinere Probleme, keine Auswirkung auf Go-Live

**Wichtig:**
- UAT-Phase erfordert enge Zusammenarbeit zwischen Agentur und TechnoMech
- Wöchentliche Status-Calls sind essentiell für effiziente Kommunikation
- Kritische Bugs müssen vor Go-Live behoben werden
- Nicht-kritische Bugs können in Post-Launch-Phase behoben werden
- UAT-Sign-off ist Voraussetzung für Go-Live

**Bug-Fixing:**
- Bugs aus UAT werden in Story EPIC-013-S08 getracked und behoben
- UAT-Dokumentation (Testplan, Bug-Reports, Sign-off) wird in Story EPIC-013-S09 dokumentiert

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
