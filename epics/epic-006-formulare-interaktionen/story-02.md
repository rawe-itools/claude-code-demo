---
title: "Produktanfrage-Formular"
story_key: "EPIC-006-S02"
epic_key: "EPIC-006"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["forms", "products", "lead-generation"]
---

## User Story

**Als** interessierter Kunde
**möchte ich** über ein Produktanfrage-Formular Informationen zu spezifischen Produkten anfordern
**damit** ich detaillierte Informationen oder ein Angebot für ein Produkt erhalte

## Beschreibung

Das Produktanfrage-Formular ermöglicht Kunden, gezielte Anfragen zu spezifischen Produkten zu stellen. Es wird auf Produktdetailseiten eingebunden und erfasst sowohl die Kontaktdaten des Interessenten als auch den Kontext der Anfrage (welches Produkt).

**Erforderliche Felder:**
- Name (Pflichtfeld)
- E-Mail-Adresse (Pflichtfeld)
- Firma (optional)
- Telefonnummer (optional)
- Produkt (automatisch vorausgefüllt basierend auf aktueller Produktdetailseite)
- Nachricht/Anfrage (Pflichtfeld, Textarea)
- Gewünschte Kontaktart (Radio Buttons: E-Mail, Telefon)
- Datenschutz-Einwilligung (Checkbox, Pflichtfeld)

## Akzeptanzkriterien

- [ ] **Given** ein Besucher befindet sich auf einer Produktdetailseite **When** er das Produktanfrage-Formular öffnet **Then** ist das Feld "Produkt" automatisch mit dem aktuellen Produkt vorausgefüllt
- [ ] **Given** ein Kunde füllt das Produktanfrage-Formular aus **When** er alle Pflichtfelder korrekt ausgefüllt hat und absendet **Then** wird die Anfrage erfolgreich übermittelt und eine Bestätigung angezeigt
- [ ] **Given** ein Kunde wählt "Telefon" als gewünschte Kontaktart **When** das Feld Telefonnummer leer ist **Then** wird ein Validierungsfehler angezeigt
- [ ] **Given** ein Kunde sendet eine Produktanfrage **When** die Verarbeitung erfolgreich ist **Then** erhält die zuständige Abteilung eine E-Mail mit allen relevanten Informationen (inkl. Produktname, Kundendaten, Anfrage)
- [ ] **Given** das Formular wird auf einer Produktseite angezeigt **When** das Produkt über die API geladen wurde **Then** werden sowohl Produktname als auch Produkt-ID in der Anfrage mitgesendet

## Abhängigkeiten

- [ ] EPIC-006-S01 - Allgemeines Kontaktformular als Basis-Template
- [ ] EPIC-006-S05 - Spam-Schutz muss implementiert sein
- [ ] EPIC-006-S06 - E-Mail-Benachrichtigungssystem muss verfügbar sein
- [ ] EPIC-006-S07 - DSGVO-konforme Datenverarbeitung muss gewährleistet sein
- [ ] Produktdetailseiten mit API-Integration müssen verfügbar sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Integration mit Produktdetailseite (Produkt-ID übergeben)]
- [ ] [TBD - Konditionale Validierung für Telefonnummer basierend auf gewählter Kontaktart]
- [ ] [TBD - E-Mail-Routing: Anfragen an produktspezifische Ansprechpartner oder allgemeine Sales-Adresse?]
- [ ] [TBD - CRM-Integration geplant? Falls ja, Datenformat klären]

### Design/UI
- [ ] [TBD - UI-Design für Produktanfrage-Formular]
- [ ] [TBD - Positionierung auf Produktdetailseite (Modal, Inline, Sidebar?)]
- [ ] [TBD - Design für vorausgefüllte Felder]

### Test-Strategie
- [ ] [TBD - Tests für automatische Produktauswahl]
- [ ] [TBD - Tests für konditionale Validierung (Telefonnummer bei Auswahl "Telefon")]
- [ ] [TBD - Integration Tests mit Produktdetailseite]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- Produktanfragen sind wichtig für Lead-Generierung - schnelle Reaktionszeiten des Sales-Teams sind erforderlich
- E-Mail-Benachrichtigungen sollten priorisiert behandelt werden (evtl. zusätzliche Notification an Sales-Team)
- Überlegung: Soll das Formular auch Mengenangaben oder Budget-Rahmen abfragen? (ggf. spätere Erweiterung)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
