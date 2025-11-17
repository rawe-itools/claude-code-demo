---
title: "Strukturierte Daten (Schema.org)"
story_key: "EPIC-008-S02"
epic_key: "EPIC-008"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["seo", "schema-org", "structured-data"]
---

## User Story

**Als** Marketing Manager
**möchte ich** strukturierte Daten (Schema.org) für Produkte und die Organisation auf der Website haben
**damit** Suchmaschinen die Inhalte besser verstehen und Rich Snippets in Suchergebnissen anzeigen können

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.1) müssen strukturierte Daten (Schema.org) für folgende Entitäten implementiert werden:

- **Organisation**: Unternehmensdetails (TechnoMech GmbH, Adresse, Kontaktdaten)
- **Produkte**: Produktinformationen (Name, Beschreibung, technische Daten, Verfügbarkeit)

Strukturierte Daten werden im JSON-LD Format im HTML-Code eingebettet und helfen Suchmaschinen, die Inhalte semantisch zu verstehen. Dies kann zu Rich Snippets in Suchergebnissen führen (z.B. Produktbewertungen, Preisinformationen, Verfügbarkeit).

**Kontext:**
- TechnoMech ist ein Maschinenbauunternehmen mit Produktkatalog
- Produktdaten kommen teilweise aus externem PIM/ERP-System (API-Integration, siehe EPIC-004)
- Organisation: Industriestraße 42, 70565 Stuttgart

## Akzeptanzkriterien

- [ ] **Given** die Homepage wird aufgerufen **When** der HTML-Code geprüft wird **Then** ist ein Schema.org Organization Markup mit Firmendaten vorhanden (Name, Adresse, Logo, Kontakt)
- [ ] **Given** eine Produktdetailseite wird aufgerufen **When** der HTML-Code geprüft wird **Then** ist ein Schema.org Product Markup vorhanden (Name, Beschreibung, SKU, Bild)
- [ ] **Given** Produktdaten aus API verfügbar sind (Preis, Verfügbarkeit) **When** diese in Schema.org Markup eingebunden werden **Then** sind offers und availability korrekt ausgegeben
- [ ] **Given** Schema.org Markup ist implementiert **When** die Seite mit Google Rich Results Test geprüft wird **Then** werden keine Fehler angezeigt und Markup ist valide
- [ ] **Given** ein Redakteur ändert Produktdaten im CMS **When** die Seite neu generiert wird **Then** wird das Schema.org Markup automatisch aktualisiert

## Abhängigkeiten

- [ ] EPIC-004-S02 - API-Integration für Produktdaten (Preis, Verfügbarkeit müssen verfügbar sein)
- [ ] EPIC-005-S04 - Produktdetailseiten müssen im CMS existieren
- [ ] EPIC-008-S01 - Meta-Tags müssen verfügbar sein (für Fallback-Descriptions)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Schema.org Implementierung: JSON-LD im Template oder dynamisch generiert?]
- [ ] [TBD - Datenquellen-Mapping: CMS-Felder → Schema.org Properties]
- [ ] [TBD - API-Daten-Integration: Wie werden Preis/Verfügbarkeit aus API in Schema.org eingebunden?]
- [ ] [TBD - Logo-URL: Wo wird Logo gehostet und wie wird URL generiert?]
- [ ] [TBD - Produktbilder: Welches Bild wird als primäres image verwendet?]

### Validierung und Testing
- [ ] [TBD - Automatisierte Validierung: Google Rich Results Test API integrieren?]
- [ ] [TBD - Testing-Strategie: Wie werden Schema.org Updates getestet?]
- [ ] [TBD - Monitoring: Fehlerhafte Markups in Produktions-Umgebung erkennen]

### Datenmodell
- [ ] [TBD - Organisation-Daten: Wo werden Firmendaten gepflegt (CMS oder Konfiguration)?]
- [ ] [TBD - Produkt-SKU: Kommt aus API oder CMS?]
- [ ] [TBD - Produktkategorien: Schema.org category Mapping]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.1 On-Page SEO):**
- Strukturierte Daten (Schema.org) für Produkte und Organisation

**Relevante Schema.org Types:**
- **Organization**: https://schema.org/Organization
- **Product**: https://schema.org/Product
- **Offer**: https://schema.org/Offer (für Preis/Verfügbarkeit)

**TechnoMech Firmendaten (aus Abschnitt 1):**
- Name: TechnoMech GmbH
- Adresse: Industriestraße 42, 70565 Stuttgart
- Branche: Maschinenbau, Präzisionswerkzeugmaschinen
- Gegründet: 1985
- Mitarbeiter: über 150

**Produktdaten-Quellen:**
- Redaktionelle Inhalte: CMS (Beschreibungen, Marketing-Bilder)
- Technische Daten: Externe API (Abmessungen, Gewicht, Spezifikationen, Verfügbarkeit, Preis) - siehe Abschnitt 3.2

**Validierungs-Tools:**
- Google Rich Results Test: https://search.google.com/test/rich-results
- Schema.org Validator: https://validator.schema.org/

**SEO-Nutzen:**
- Rich Snippets in Google-Suche (Produktbilder, Preise, Verfügbarkeit)
- Besseres Verständnis der Seiteninhalte durch Suchmaschinen
- Knowledge Graph Integration möglich

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
