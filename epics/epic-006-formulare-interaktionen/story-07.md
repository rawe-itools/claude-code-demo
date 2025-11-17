---
title: "DSGVO-konforme Datenverarbeitung"
story_key: "EPIC-006-S07"
epic_key: "EPIC-006"
story_points: 2
priority: "Critical"
assignee: "[TBD]"
labels: ["forms", "gdpr", "privacy", "compliance"]
---

## User Story

**Als** Website-Betreiber
**möchte ich** dass alle Formulardaten DSGVO-konform verarbeitet und gespeichert werden
**damit** wir rechtlich abgesichert sind und die Privatsphäre der Nutzer respektieren

**Als** Website-Besucher
**möchte ich** transparent informiert werden, wie meine Daten verarbeitet werden
**damit** ich eine informierte Entscheidung über die Datenübermittlung treffen kann

## Beschreibung

Alle Formulare müssen die Anforderungen der DSGVO erfüllen. Dies umfasst Transparenz über die Datenverarbeitung, Einwilligungen, sichere Speicherung und definierte Aufbewahrungsfristen. Laut Anforderungsdokument ist DSGVO-konforme Datenspeicherung und -verarbeitung erforderlich.

**Anforderungen:**
- Datenschutz-Einwilligungen in allen Formularen
- Transparente Information über Datenverarbeitung
- Sichere Datenübertragung (HTTPS/SSL)
- Sichere Datenspeicherung (verschlüsselt, Server-Standort EU)
- Definierte Aufbewahrungsfristen
- Recht auf Auskunft, Löschung und Datenportabilität

## Akzeptanzkriterien

- [ ] **Given** ein Besucher füllt ein Formular aus **When** er die Datenschutz-Checkbox betrachtet **Then** ist ein Link zur vollständigen Datenschutzerklärung verfügbar
- [ ] **Given** ein Besucher versucht ein Formular abzusenden **When** er die Datenschutz-Einwilligung nicht akzeptiert hat **Then** wird die Submission verhindert und ein Hinweis angezeigt
- [ ] **Given** Formulardaten werden übertragen **When** die Übertragung stattfindet **Then** erfolgt diese ausschließlich verschlüsselt über HTTPS
- [ ] **Given** Formulardaten werden gespeichert **When** die Speicherung erfolgt **Then** werden die Daten auf EU-Servern gespeichert (DSGVO-konform)
- [ ] **Given** ein Nutzer fragt seine gespeicherten Daten an **When** er sein Auskunftsrecht gemäß DSGVO geltend macht **Then** können alle zu seiner Person gespeicherten Formulardaten exportiert werden
- [ ] **Given** ein Nutzer fordert Löschung seiner Daten **When** er sein Löschungsrecht geltend macht und keine Aufbewahrungspflicht besteht **Then** werden alle seine Formulardaten vollständig gelöscht
- [ ] **Given** Formulardaten sind gespeichert **When** die definierte Aufbewahrungsfrist abgelaufen ist **Then** werden die Daten automatisch gelöscht

## Abhängigkeiten

- [ ] EPIC-006-S01 bis S04 - Alle Formulare müssen implementiert sein
- [ ] Datenschutzerklärung muss auf der Website verfügbar sein
- [ ] HTTPS/SSL-Zertifikat muss auf dem Server installiert sein
- [ ] Hosting und Infrastruktur müssen DSGVO-konform sein (Server-Standort EU)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Datenbank-Verschlüsselung für gespeicherte Formulardaten]
- [ ] [TBD - Aufbewahrungsfristen pro Formulartyp definieren (Kontakt: X Monate, Bewerbung: Y Monate)]
- [ ] [TBD - Automatische Löschung nach Ablauf der Aufbewahrungsfrist implementieren (Cron-Job, scheduled Task)]
- [ ] [TBD - Admin-Interface für DSGVO-Anfragen (Auskunft, Löschung, Datenportabilität)]
- [ ] [TBD - Logging von Einwilligungen (Zeitstempel, IP-Adresse, Formularversion)]
- [ ] [TBD - Prozess für Löschanfragen definieren (manuell durch Admin oder automatisiert)]

### Design/UI
- [ ] [TBD - Design für Datenschutz-Einwilligungs-Checkbox und zugehörigen Text]
- [ ] [TBD - Formulierung der Einwilligungstexte (in Abstimmung mit Datenschutzbeauftragtem)]
- [ ] [TBD - Design für DSGVO-Hinweise und Informationen in Formularen]

### Test-Strategie
- [ ] [TBD - Tests für Einwilligungs-Validierung]
- [ ] [TBD - Tests für automatische Datenlöschung]
- [ ] [TBD - Tests für Datenexport (Auskunftsrecht)]
- [ ] [TBD - Security-Tests für Datenspeicherung]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aufbewahrungsfristen (typisch, finale Festlegung mit Datenschutzbeauftragtem):**
- Allgemeine Kontaktanfragen: 6-12 Monate
- Produktanfragen: 12-24 Monate (Geschäftsanbahnung)
- Newsletter: Bis zum Widerruf
- Bewerbungen: 6 Monate nach Abschluss des Bewerbungsverfahrens (kann mit Einwilligung verlängert werden)

**Rechtsgrundlagen:**
- Kontaktformular: Berechtigtes Interesse (Art. 6 Abs. 1 lit. f DSGVO)
- Produktanfrage: Vertragsanbahnung (Art. 6 Abs. 1 lit. b DSGVO)
- Newsletter: Einwilligung (Art. 6 Abs. 1 lit. a DSGVO)
- Bewerbung: Vertragsanbahnung (Art. 6 Abs. 1 lit. b DSGVO) + ggf. Einwilligung für Talent-Pool

**Wichtige DSGVO-Anforderungen:**
- Zweckbindung: Daten dürfen nur für den angegebenen Zweck verarbeitet werden
- Datenminimierung: Nur notwendige Daten erheben
- Transparenz: Klare Information über Datenverarbeitung
- Betroffenenrechte: Auskunft, Berichtigung, Löschung, Datenportabilität, Widerspruch
- Rechenschaftspflicht: Nachweis der DSGVO-Konformität

**Empfehlung:**
- Abstimmung mit Datenschutzbeauftragtem von TechnoMech vor Implementierung
- Dokumentation der technischen und organisatorischen Maßnahmen (TOM)
- Verarbeitungsverzeichnis für Formulardaten erstellen

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
