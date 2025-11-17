---
title: "Produktanfrage-Formular"
story_key: "EPIC-010-S07"
epic_key: "EPIC-010"
story_points: 5
priority: "Critical"
assignee: "[TBD]"
labels: ["product-catalog", "forms", "lead-generation"]
---

## User Story

**Als** interessierter Website-Besucher
**möchte ich** direkt auf einer Produktdetailseite eine Anfrage zu diesem Produkt stellen können
**damit** ich schnell und unkompliziert Kontakt zum Vertrieb aufnehmen kann

## Beschreibung

Auf jeder Produktdetailseite soll ein Produktanfrage-Formular verfügbar sein, über das Besucher direkt eine Anfrage zu diesem spezifischen Produkt stellen können.

Das Formular ist ein zentrales Element für die Lead-Generierung und muss DSGVO-konform implementiert werden.

**Aus Anforderungsdokument (6.4):**
- Produktdetailseiten mit Anfrage-Formular

**Aus Anforderungsdokument (6.2):**
- Produktanfrage-Formular
- Spam-Schutz (reCAPTCHA oder vergleichbar)
- E-Mail-Benachrichtigung an definierte Empfänger
- Bestätigungs-E-Mail an Absender
- DSGVO-konforme Datenspeicherung und -verarbeitung

## Akzeptanzkriterien

- [ ] **Given** ich befinde mich auf einer Produktdetailseite **When** ich zur Formular-Sektion scrolle **Then** sehe ich ein Produktanfrage-Formular
- [ ] **Given** ich fülle das Formular aus **When** ich meine Daten eingebe **Then** werden Pflichtfelder validiert (z.B. Name, E-Mail, Nachricht)
- [ ] **Given** ich sende das Formular ab **When** alle Pflichtfelder korrekt ausgefüllt sind **Then** wird das Formular erfolgreich versendet
- [ ] **Given** ich habe das Formular abgesendet **When** die Übermittlung erfolgreich war **Then** erhalte ich eine Bestätigungs-E-Mail an meine angegebene E-Mail-Adresse
- [ ] **Given** ich sende eine Produktanfrage **When** das Formular abgeschickt wird **Then** erhält der definierte Empfänger bei TechnoMech eine E-Mail-Benachrichtigung mit den Anfrage-Details und Produktinformationen
- [ ] **Given** ich fülle das Formular aus **When** ich es absende **Then** ist ein Spam-Schutz aktiv (z.B. reCAPTCHA)
- [ ] **Given** ich nutze das Formular **When** ich meine Daten eingebe **Then** muss ich der DSGVO-konformen Datenverarbeitung explizit zustimmen (Checkbox)
- [ ] **Given** das Formular ist produktspezifisch **When** die Anfrage versendet wird **Then** ist das angefragte Produkt in der E-Mail klar identifiziert

## Abhängigkeiten

- [ ] EPIC-010-S03 - Produktdetailseiten-Grundstruktur muss existieren
- [ ] EPIC-004-S0X - Kontaktformular-Modul im CMS muss verfügbar sein
- [ ] E-Mail-Versand-Infrastruktur muss bereitgestellt sein
- [ ] Empfänger-E-Mail-Adressen müssen von TechnoMech bereitgestellt werden

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Formular-Validierung (Client- und Server-seitig)]
- [ ] [TBD - E-Mail-Versand-Implementierung]
- [ ] [TBD - Spam-Schutz-Lösung (reCAPTCHA v2, v3, hCaptcha)]
- [ ] [TBD - Datenspeicherung und -aufbewahrung (DSGVO)]
- [ ] [TBD - Error-Handling und Retry-Logik bei E-Mail-Versand]
- [ ] [TBD - Rate-Limiting gegen Formular-Spam]

### Design/UI
- [ ] [TBD - Formular-Design und Layout]
- [ ] [TBD - Success/Error-States]
- [ ] [TBD - Inline-Validierung vs. Submit-Validierung]
- [ ] [TBD - Mobile-optimiertes Formular]
- [ ] [TBD - Loading-States während Absenden]

### Formular-Felder
- [ ] Welche Felder sind Pflicht? (vorgeschlagen: Name, E-Mail, Nachricht)
- [ ] Optionale Felder? (Firma, Telefon, Branche, etc.)
- [ ] Soll Produktname/ID automatisch vorausgefüllt sein?
- [ ] Freitext-Nachricht oder strukturierte Felder?

### DSGVO
- [ ] [TBD - DSGVO-Checkbox-Text abstimmen]
- [ ] [TBD - Datenschutzerklärung-Verlinkung]
- [ ] [TBD - Datenaufbewahrungsfristen definieren]
- [ ] [TBD - Datenverarbeitungs-Logging]

### E-Mail-Templates
- [ ] [TBD - Bestätigungs-E-Mail an Absender]
- [ ] [TBD - Benachrichtigungs-E-Mail an TechnoMech]
- [ ] [TBD - E-Mail-Design (HTML vs. Plain Text)]

### Barrierefreiheit
- [ ] [TBD - WCAG 2.1 AA-konforme Formular-Labels]
- [ ] [TBD - Error-Messages für Screen Reader]
- [ ] [TBD - Keyboard-Navigation]

### Abstimmung mit TechnoMech
- [ ] Empfänger-E-Mail-Adressen klären
- [ ] Formular-Felder final abstimmen
- [ ] DSGVO-Anforderungen und Datenschutztext abstimmen
- [ ] Spam-Schutz-Präferenz klären

### Test-Strategie
- [ ] [TBD - Formular-Funktionalität Cross-Browser Testing]
- [ ] [TBD - E-Mail-Versand-Testing (verschiedene E-Mail-Clients)]
- [ ] [TBD - Spam-Schutz-Testing]
- [ ] [TBD - DSGVO-Compliance-Testing]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt

## Notizen

**KRITISCH:**
- Produktanfrage-Formular ist zentral für Lead-Generierung
- DSGVO-Konformität ist Pflicht (Checkbox, Datenschutzerklärung)
- Spam-Schutz ist essentiell (aber nicht zu restriktiv für echte Leads)

**Performance:**
- Formular-Absenden sollte schnell sein (< 2 Sekunden)

**WCAG 2.1 AA Konformität erforderlich:**
- Klare Labels
- Error-Messages
- Keyboard-Navigation

**Lead-Tracking:**
- Conversion-Tracking für Formular-Absendungen (laut 5.2 Analytics)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
