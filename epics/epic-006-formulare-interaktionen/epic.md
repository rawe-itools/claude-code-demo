---
title: "Formulare & Interaktionen"
epic_key: "EPIC-006"
priority: "High"
labels: ["forms", "interaction", "gdpr", "spam-protection"]
---

## Übersicht

Implementierung aller interaktiven Formulare für die Website mit Spam-Schutz und DSGVO-konformer Verarbeitung. Die Formulare ermöglichen den Kontakt mit interessierten Kunden, Newsletter-Anmeldungen, Produktanfragen, Bewerbungen und bieten konsistente Funktionen wie E-Mail-Benachrichtigungen und Bestätigungsmails.

## Geschäftlicher Wert

Die Formulare sind ein zentraler Kanal für die Lead-Generierung und Kundenkommunikation von TechnoMech. Durch benutzerfreundliche, rechtssichere und funktionale Formulare können potenzielle Kunden einfach Kontakt aufnehmen, Produktinformationen anfordern oder sich für den Newsletter registrieren. Dies trägt direkt zum Geschäftserfolg bei, da es die primäre Kontaktmöglichkeit zwischen Website-Besuchern und dem Unternehmen darstellt.

## Umfang

### In Scope
- Kontaktformular (allgemein)
- Produktanfrage-Formular
- Newsletter-Anmeldung
- Karriere-Bewerbungsformular
- Spam-Schutz (reCAPTCHA oder vergleichbar)
- E-Mail-Benachrichtigung an definierte Empfänger
- Bestätigungs-E-Mail an Absender
- DSGVO-konforme Datenspeicherung und -verarbeitung
- Formularvalidierung (Client- und Serverseitig)
- Fehler- und Erfolgsmeldungen
- Barrierefreie Formulargestaltung (WCAG 2.1 AA)

### Out of Scope
- CRM-Integration (nicht Teil dieser Phase)
- Automatisierte Lead-Scoring-Funktionen
- A/B-Testing von Formular-Varianten
- Multi-Step-Formulare (können in späteren Phasen ergänzt werden)
- Integration mit externen Marketing-Automation-Tools

## Akzeptanzkriterien (High-Level)

- [ ] Alle vier Formulartypen sind funktional und können von Besuchern genutzt werden
- [ ] Spam-Schutz ist aktiv und funktioniert ohne Benutzerfreundlichkeit zu beeinträchtigen
- [ ] E-Mail-Benachrichtigungen werden zuverlässig an definierte Empfänger versendet
- [ ] Absender erhalten eine Bestätigungs-E-Mail nach erfolgreicher Formularübermittlung
- [ ] Alle Formulare sind DSGVO-konform (Datenschutz-Hinweise, Einwilligungen, sichere Datenverarbeitung)
- [ ] Formulare sind barrierefrei (Keyboard-Navigation, Screen Reader kompatibel)
- [ ] Validierung erfolgt sowohl clientseitig als auch serverseitig
- [ ] Fehlerhafte Eingaben werden dem Nutzer klar kommuniziert
- [ ] Erfolgsmeldungen werden nach Absenden angezeigt

## Abhängigkeiten

- **EPIC-005**: CMS & Redaktionelle Module - Die Formulare müssen als redaktionelle Module im CMS verfügbar sein
- Cookie-Consent-Lösung muss implementiert sein (für reCAPTCHA)
- SMTP-Server oder E-Mail-Service für den Versand von Benachrichtigungen

## Anforderungsreferenz

**Relevante Abschnitte im Anforderungsdokument:**
- 6.2 Formulare (Seite 207-216)
- 1.3 Barrierefreiheit (für barrierefreie Formulargestaltung)
- 3.3 Hosting und Infrastruktur (DSGVO-konforme Datenverarbeitung)

**Hinweis:** Details für Stories wurden direkt aus diesen Abschnitten entnommen.

## Schätzung

- Story Points (gesamt): 21
- Anzahl Stories (geschätzt): 7 Stories

## Notizen

- Die Wahl des Spam-Schutzes (reCAPTCHA oder Alternative) sollte unter Berücksichtigung von Benutzerfreundlichkeit und DSGVO-Konformität getroffen werden
- E-Mail-Empfänger müssen im CMS konfigurierbar sein (unterschiedliche Empfänger für verschiedene Formulare)
- Bewerbungsformular muss Datei-Uploads unterstützen (CV, Anschreiben, Zeugnisse)
- Datenspeicherung und Aufbewahrungsfristen müssen DSGVO-konform definiert werden

---

## Stories

- [EPIC-006-S01](./story-01.md) - Kontaktformular (allgemein) (3 SP)
- [EPIC-006-S02](./story-02.md) - Produktanfrage-Formular (3 SP)
- [EPIC-006-S03](./story-03.md) - Newsletter-Anmeldung (2 SP)
- [EPIC-006-S04](./story-04.md) - Karriere-Bewerbungsformular (5 SP)
- [EPIC-006-S05](./story-05.md) - Spam-Schutz Integration (3 SP)
- [EPIC-006-S06](./story-06.md) - E-Mail-Benachrichtigungen und Bestätigungen (3 SP)
- [EPIC-006-S07](./story-07.md) - DSGVO-konforme Datenverarbeitung (2 SP)

**Gesamt Story Points:** 21
**Anzahl Stories:** 7

---

**WICHTIG:** Dieses Epic ist bewusst High-Level.
Details werden in den User Stories ausgearbeitet, die direkt aus dem Anforderungsdokument erstellt wurden.
