---
title: "Spam-Schutz Integration"
story_key: "EPIC-006-S05"
epic_key: "EPIC-006"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["forms", "spam-protection", "security"]
---

## User Story

**Als** Website-Betreiber
**möchte ich** dass alle Formulare gegen Spam und automatisierte Bot-Submissions geschützt sind
**damit** nur legitime Anfragen verarbeitet werden und die Qualität der Leads erhalten bleibt

## Beschreibung

Alle interaktiven Formulare (Kontaktformular, Produktanfrage, Newsletter, Bewerbungsformular) müssen gegen Spam-Bots und automatisierte Submissions geschützt werden. Laut Anforderungsdokument soll reCAPTCHA oder ein vergleichbarer Dienst verwendet werden. Die Lösung muss DSGVO-konform sein und die Benutzerfreundlichkeit nicht negativ beeinflussen.

**Anforderungen:**
- Spam-Schutz für alle vier Formulartypen
- DSGVO-konform (Server-Standort EU oder Privacy Shield zertifiziert)
- Benutzerfreundlich (z.B. reCAPTCHA v3 mit unsichtbarer Challenge oder reCAPTCHA v2 mit Checkbox)
- Konfigurierbar im CMS (Ein-/Ausschalten pro Formular)

## Akzeptanzkriterien

- [ ] **Given** ein Formular wird abgesendet **When** der Spam-Schutz aktiviert ist **Then** wird die Submission validiert, bevor sie verarbeitet wird
- [ ] **Given** ein Bot versucht ein Formular automatisiert abzusenden **When** der Spam-Schutz aktiv ist **Then** wird die Submission blockiert oder eine zusätzliche Challenge angezeigt
- [ ] **Given** ein legitimer Benutzer füllt ein Formular aus **When** der Spam-Schutz aktiv ist **Then** wird die User Experience nicht signifikant beeinträchtigt (z.B. unsichtbare Challenge oder einfache Checkbox)
- [ ] **Given** reCAPTCHA oder vergleichbarer Dienst wird verwendet **When** der Nutzer das Formular lädt **Then** wird er in der Cookie-Consent-Lösung über die Verwendung informiert und kann zustimmen/ablehnen
- [ ] **Given** ein Administrator möchte Spam-Schutz konfigurieren **When** er das CMS nutzt **Then** kann er den Spam-Schutz pro Formular aktivieren/deaktivieren

## Abhängigkeiten

- [ ] Cookie-Consent-Lösung muss implementiert sein (für reCAPTCHA oder ähnliche Dienste)
- [ ] Alle Formulare müssen implementiert sein (Story 01-04)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Spam-Schutz-Lösung auswählen: reCAPTCHA v2, reCAPTCHA v3, hCaptcha, oder alternative Lösung?]
- [ ] [TBD - DSGVO-Konformität prüfen: Datenübertragung, Privacy Policy, Server-Standort]
- [ ] [TBD - API-Integration mit gewählter Lösung]
- [ ] [TBD - Score-Threshold bei reCAPTCHA v3 definieren]
- [ ] [TBD - Fallback-Mechanismus bei Service-Ausfall]
- [ ] [TBD - Integration mit Cookie-Consent-Tool]

### Design/UI
- [ ] [TBD - Platzierung des Spam-Schutzes in Formularen (reCAPTCHA Badge, Checkbox)]
- [ ] [TBD - Design-Anpassung falls erforderlich (z.B. hCaptcha Theme)]
- [ ] [TBD - Fehler-/Hinweismeldungen wenn Spam-Schutz fehlschlägt]

### Test-Strategie
- [ ] [TBD - Tests für erfolgreiche Validierung (legitime Submissions)]
- [ ] [TBD - Tests für blockierte Submissions (simulierte Bot-Anfragen)]
- [ ] [TBD - Tests für Cookie-Consent-Integration]
- [ ] [TBD - Performance-Tests (Impact auf Formular-Ladezeit)]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Empfehlung Spam-Schutz-Lösungen:**
- **reCAPTCHA v3**: Unsichtbar, Score-basiert, beste UX, aber Datenschutzbedenken (Google)
- **reCAPTCHA v2**: Checkbox, gute Balance zwischen UX und Schutz, Datenschutzbedenken (Google)
- **hCaptcha**: DSGVO-freundlicher als reCAPTCHA, ähnliche Funktionalität
- **Honeypot**: Einfach, keine externe Abhängigkeit, weniger effektiv gegen fortgeschrittene Bots
- **Custom Challenge**: DSGVO-konform, erfordert eigene Entwicklung

**DSGVO-Überlegungen:**
- reCAPTCHA überträgt Daten an Google (USA) - Privacy Shield ungültig, Standard Contractual Clauses erforderlich
- hCaptcha als DSGVO-freundlichere Alternative
- Bei Verwendung von reCAPTCHA: Explizite Einwilligung über Cookie-Consent erforderlich

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
