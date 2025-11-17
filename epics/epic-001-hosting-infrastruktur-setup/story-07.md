---
title: "DSGVO-konforme Datenverarbeitung sicherstellen"
story_key: "EPIC-001-S07"
epic_key: "EPIC-001"
story_points: 4
priority: "Critical"
assignee: "[TBD]"
labels: ["compliance", "dsgvo", "gdpr", "security", "infrastructure"]
---

## User Story

**Als** Datenschutzbeauftragter der TechnoMech GmbH
**möchte ich** dass die Hosting-Infrastruktur DSGVO-konform ist
**damit** wir personenbezogene Daten unserer Kunden rechtssicher verarbeiten können und keine Bußgelder riskieren

## Beschreibung

Sicherstellung der DSGVO-Konformität (Datenschutz-Grundverordnung) für die Hosting-Infrastruktur gemäß Anforderungsdokument:

**Kernforderung aus Anforderungsdokument:**
- "DSGVO-konforme Datenverarbeitung (Server-Standort EU)"

**Was bedeutet DSGVO-Konformität in diesem Kontext:**

1. **Server-Standort:**
   - Alle Server (Staging, Produktion, Backup) müssen in der EU stehen
   - Verhindert Datentransfer in Drittstaaten ohne Angemessenheitsbeschluss

2. **Datenverarbeitung:**
   - TechnoMech verarbeitet über die Website personenbezogene Daten (Formulare, Newsletter, Bewerbungen)
   - Hosting-Provider ist Auftragsverarbeiter gemäß Art. 28 DSGVO
   - Auftragsverarbeitungsvertrag (AVV) ist erforderlich

3. **Technische und organisatorische Maßnahmen (TOMs):**
   - Verschlüsselung (SSL - EPIC-001-S02)
   - Zugriffskontrolle
   - Backup und Wiederherstellung (EPIC-001-S03)
   - Sicherheitsmaßnahmen (DDoS, WAF - EPIC-001-S05, S06)

4. **Betroffenenrechte:**
   - Auskunftsrecht
   - Recht auf Löschung
   - Recht auf Datenportabilität
   - Infrastruktur muss diese Rechte technisch ermöglichen

## Akzeptanzkriterien

- [ ] **Given** der Hosting-Provider ist ausgewählt **When** ich die Rechenzentren prüfe **Then** befinden sich alle Server (Produktion, Staging, Backup) in der EU
- [ ] **Given** die Infrastruktur ist eingerichtet **When** ich die Verträge prüfe **Then** existiert ein gültiger Auftragsverarbeitungsvertrag (AVV) gemäß Art. 28 DSGVO
- [ ] **Given** der Hosting-Provider verarbeitet Daten **When** ich die TOMs prüfe **Then** sind diese dokumentiert und entsprechen DSGVO-Anforderungen (Art. 32 DSGVO)
- [ ] **Given** die Infrastruktur ist produktiv **When** ich eine Datenschutz-Folgenabschätzung durchführe **Then** sind keine kritischen Risiken identifiziert
- [ ] **Given** ein Betroffener macht seine Rechte geltend **When** ich die technischen Möglichkeiten prüfe **Then** können Auskunft, Löschung und Datenportabilität technisch umgesetzt werden
- [ ] **Given** ein Datenleck (Data Breach) tritt auf **When** das Incident-Response-System greift **Then** kann die 72-Stunden-Meldepflicht (Art. 33 DSGVO) eingehalten werden
- [ ] **Given** Log-Daten werden gespeichert **When** ich die Aufbewahrungsfristen prüfe **Then** sind diese DSGVO-konform definiert und werden automatisch eingehalten

## Abhängigkeiten

- [x] [EPIC-001-S01](./story-01.md) - Umgebungen müssen in EU stehen
- [x] [EPIC-001-S02](./story-02.md) - SSL ist technische Maßnahme für DSGVO
- [x] [EPIC-001-S03](./story-03.md) - Backups müssen DSGVO-konform sein
- [x] [EPIC-001-S05](./story-05.md) - DDoS-Schutz ist Sicherheitsmaßnahme
- [x] [EPIC-001-S06](./story-06.md) - WAF ist Sicherheitsmaßnahme
- [ ] EPIC-006 (Formulare) - Verarbeitet personenbezogene Daten
- [ ] Cookie-Consent-Lösung (siehe Abschnitt 5.2) - nicht in diesem Epic
- [ ] Datenschutzbeauftragter von TechnoMech muss eingebunden werden

## Offene Punkte für Development Team

### Compliance-Prüfung
- [ ] [TBD - Hosting-Provider-Compliance-Status prüfen]
- [ ] [TBD - Auftragsverarbeitungsvertrag (AVV) verhandeln und abschließen]
- [ ] [TBD - Subunternehmer des Providers prüfen (Hosting, Backup, CDN, etc.)]
- [ ] [TBD - Datenschutz-Folgenabschätzung (DSFA) durchführen]
- [ ] [TBD - TechnoMech Datenschutzbeauftragten einbinden]

### Technische Maßnahmen
- [ ] [TBD - Verschlüsselung at Rest implementieren (Datenbank, Dateien)]
- [ ] [TBD - Verschlüsselung in Transit sicherstellen (bereits durch SSL)]
- [ ] [TBD - Zugriffskontrolle und Authentifizierung für Admin-Zugriffe]
- [ ] [TBD - Logging und Audit-Trails konfigurieren]
- [ ] [TBD - Pseudonymisierung/Anonymisierung wo möglich]

### Organisatorische Maßnahmen
- [ ] [TBD - Berechtigungskonzept erstellen (wer darf auf personenbezogene Daten zugreifen)]
- [ ] [TBD - Incident-Response-Plan für Data Breaches]
- [ ] [TBD - Prozess für Betroffenenrechte (Auskunft, Löschung, etc.)]
- [ ] [TBD - Verzeichnis von Verarbeitungstätigkeiten (VVT) aktualisieren]
- [ ] [TBD - Datenschutz-Schulung für Administratoren]

### Dokumentation
- [ ] [TBD - Technische und organisatorische Maßnahmen (TOMs) dokumentieren]
- [ ] [TBD - Datenfluss-Diagramme erstellen]
- [ ] [TBD - Aufbewahrungsfristen für alle Datentypen definieren]
- [ ] [TBD - Löschkonzept erstellen und implementieren]

### Test-Strategie
- [ ] [TBD - DSGVO-Compliance-Audit durchführen]
- [ ] [TBD - Betroffenenrechte-Prozesse testen]
- [ ] [TBD - Data Breach Simulation]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (3.3 Hosting und Infrastruktur)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt (4 SP - höchste Komplexität wegen rechtlicher Anforderungen)

## Notizen

**Aus Anforderungsdokument (3.3):**
- "DSGVO-konforme Datenverarbeitung (Server-Standort EU)"

**Aus Anforderungsdokument (5.2 Analytics und Tracking):**
- "Integration Google Analytics 4 oder Matomo"
- "DSGVO-konforme Cookie-Consent-Lösung"
- Cookie-Consent wird in separatem Epic behandelt

**Aus Anforderungsdokument (6.2 Formulare):**
- "DSGVO-konforme Datenspeicherung und -verarbeitung"
- Formulare verarbeiten personenbezogene Daten

**Wichtig für Team:**
- Dies ist eine rechtliche Anforderung - rechtliche Beratung einholen!
- Datenschutzbeauftragter von TechnoMech MUSS eingebunden werden
- Nicht-Einhaltung kann zu hohen Bußgeldern führen (bis zu 4% des Jahresumsatzes oder 20 Mio. EUR)

**Personenbezogene Daten auf der Website:**
1. Kontaktformulare (Name, E-Mail, Telefon, Nachricht)
2. Newsletter-Anmeldung (E-Mail)
3. Bewerbungsformular (Name, E-Mail, Lebenslauf, etc.)
4. Log-Daten (IP-Adressen, Timestamps, User-Agent)
5. Analytics-Daten (falls personenbezogen)

**DSGVO-Artikel-Referenzen:**
- Art. 28: Auftragsverarbeiter
- Art. 32: Sicherheit der Verarbeitung
- Art. 33: Meldung von Verletzungen des Schutzes personenbezogener Daten
- Art. 35: Datenschutz-Folgenabschätzung

**Server-Standort EU:**
- Deutschland bevorzugt (gleiche Jurisdiktion wie TechnoMech)
- Andere EU-Länder akzeptabel
- NICHT akzeptabel: USA, UK (post-Brexit), Schweiz (ohne Angemessenheitsbeschluss prüfen)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Rechtliche und technische Details werden vom Development Team in Abstimmung mit Rechts-/Datenschutzabteilung während Sprint Planning/Refinement ergänzt.
