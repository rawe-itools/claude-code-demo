---
title: "Conversion-Tracking für Lead-Generierung"
story_key: "EPIC-008-S08"
epic_key: "EPIC-008"
story_points: 2
priority: "High"
assignee: "[TBD]"
labels: ["analytics", "conversion-tracking", "lead-generation"]
---

## User Story

**Als** Marketing Manager
**möchte ich** Conversion-Tracking für Lead-Generierung implementiert haben
**damit** ich messen kann, wie viele Leads über die Website generiert werden und welche Marketing-Kanäle am effektivsten sind

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.2) muss Conversion-Tracking für Lead-Generierung implementiert werden. Eine Conversion ist eine erfolgreiche Lead-Generierung über ein Formular (z.B. Kontaktanfrage, Produktanfrage).

**Lead-Generierung-Formulare (aus Abschnitt 6.2):**
1. Kontaktformular (allgemein)
2. Produktanfrage-Formular
3. Newsletter-Anmeldung
4. Karriere-Bewerbungsformular

**Was wird getrackt:**
- **Conversion-Event**: Formular erfolgreich abgesendet
- **Conversion-Quelle**: Woher kam der Nutzer? (Organic Search, Direct, Referral, Social Media)
- **Conversion-Pfad**: Welche Seiten hat der Nutzer vor der Conversion besucht?
- **Conversion-Wert**: Optional - kann pro Formulartyp unterschiedlich sein

**Business-Ziel:**
- Messung der Marketing-Effizienz
- ROI-Berechnung für Marketing-Kanäle
- Optimierung der User Journey
- Identifikation der wertvollsten Traffic-Quellen

**Analytics-Integration:**
- Conversion-Events werden an Analytics-System gesendet (GA4 oder Matomo)
- Conversion-Goals werden im Analytics-Dashboard konfiguriert

## Akzeptanzkriterien

- [ ] **Given** ein Nutzer füllt das Kontaktformular aus und sendet es ab **When** die Danke-Seite angezeigt wird **Then** wird ein "lead_contact" Conversion-Event gesendet
- [ ] **Given** ein Nutzer füllt ein Produktanfrage-Formular aus und sendet es ab **When** die Danke-Seite angezeigt wird **Then** wird ein "lead_product_inquiry" Conversion-Event gesendet
- [ ] **Given** ein Nutzer meldet sich für den Newsletter an **When** die Anmeldung erfolgreich ist **Then** wird ein "lead_newsletter" Conversion-Event gesendet
- [ ] **Given** ein Nutzer sendet ein Bewerbungsformular ab **When** die Danke-Seite angezeigt wird **Then** wird ein "lead_application" Conversion-Event gesendet
- [ ] **Given** Conversion-Events werden gesendet **When** das Analytics-Dashboard geprüft wird **Then** sind Conversions nach Quelle (Organic, Direct, Social) aufgeschlüsselt
- [ ] **Given** ein Nutzer hat Cookies abgelehnt **When** ein Formular abgesendet wird **Then** wird KEIN Conversion-Tracking durchgeführt (DSGVO-Konformität)

## Abhängigkeiten

- [ ] EPIC-008-S05 - Analytics-Integration muss implementiert sein
- [ ] EPIC-008-S06 - Cookie-Consent muss Conversion-Tracking steuern
- [ ] EPIC-008-S07 - Event-Tracking Setup (Formular-Events)
- [ ] EPIC-006-S02 - Formulare müssen implementiert sein
- [ ] Danke-Seiten für alle Formulare müssen existieren

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Conversion-Tracking-Methode: Event-basiert oder Goal-basiert?]
- [ ] [TBD - Danke-Seiten: Separate URLs oder Modal-Overlays?]
- [ ] [TBD - Conversion-Event-Namen: Standardisierung (GA4 recommended events?)]
- [ ] [TBD - Conversion-Wert: Sollte ein Wert pro Formulartyp definiert werden?]
- [ ] [TBD - UTM-Parameter: Wie werden Marketing-Kampagnen-Parameter erfasst?]

### Analytics-Konfiguration
- [ ] [TBD - GA4 Goals: Welche Conversion-Goals werden im GA4-Dashboard konfiguriert?]
- [ ] [TBD - Matomo Goals: Konfiguration von Conversion-Goals in Matomo]
- [ ] [TBD - Funnel-Tracking: Sollte Multi-Step-Funnel getrackt werden?]

### Formular-Integration
- [ ] [TBD - Formular-Success-Event: Wie wird erfolgreicher Submit erkannt?]
- [ ] [TBD - Danke-Seite-URL: Struktur und Naming (z.B. /danke/kontakt, /thank-you/contact)]
- [ ] [TBD - AJAX-Formulare: Conversion-Tracking ohne Page-Reload?]

### Daten-Layer
- [ ] [TBD - Data-Layer: Sollte ein Data-Layer für strukturierte Event-Daten verwendet werden?]
- [ ] [TBD - Tag Manager: Google Tag Manager für Conversion-Tracking nutzen?]

### Cookie-Consent-Integration
- [ ] [TBD - Consent-Handling: Wie wird Conversion-Tracking bei Consent-Änderung behandelt?]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.2 Analytics und Tracking):**
- Conversion-Tracking für Lead-Generierung

**Lead-Formulare (Abschnitt 6.2):**
1. **Kontaktformular**: Allgemeine Anfragen
2. **Produktanfrage-Formular**: Spezifische Produktinteresse
3. **Newsletter-Anmeldung**: E-Mail-Marketing-Lead
4. **Karriere-Bewerbungsformular**: Recruiting-Lead

**Projektziel (Abschnitt 1):**
"Erweiterte Funktionalitäten zur Verbesserung der User Experience und **Lead-Generierung**"
→ Conversion-Tracking ist essentiell für Projekterfolg!

**Conversion-Event-Vorschläge:**
- `lead_contact` - Kontaktformular
- `lead_product_inquiry` - Produktanfrage
- `lead_newsletter` - Newsletter-Anmeldung
- `lead_application` - Bewerbung

**Conversion-Wert:**
Optionaler monetärer Wert pro Lead-Typ (zur ROI-Berechnung):
- Produktanfrage: höchster Wert (qualifizierter Lead)
- Kontaktformular: mittlerer Wert
- Newsletter: niedriger Wert
- Bewerbung: Recruiting-spezifischer Wert

**Marketing-Kanäle (Traffic-Quellen):**
- **Organic Search**: Google, Bing (SEO)
- **Direct**: Direkte Eingabe der URL
- **Referral**: Externe Websites
- **Social Media**: LinkedIn, Facebook, Twitter/X
- **Paid**: SEA (falls später aktiviert)

**GA4 Recommended Events:**
- `generate_lead` - Standard-Event für Lead-Generierung
- Dokumentation: https://support.google.com/analytics/answer/9267735

**Matomo Goals:**
- Goal-Type: "Form Submit"
- Goal-Name: z.B. "Contact Form Submission"
- Dokumentation: https://matomo.org/docs/tracking-goals-web-analytics/

**KPIs aus Conversion-Tracking:**
- **Conversion-Rate**: Besucher → Leads
- **Cost per Lead**: Marketing-Ausgaben / Anzahl Leads
- **Lead-Quelle-Verteilung**: Welcher Kanal generiert die meisten Leads?
- **Lead-Qualität**: Welche Quelle generiert qualifizierte Leads?

**DSGVO-Hinweis:**
- Conversion-Tracking erfordert Cookie-Consent (siehe EPIC-008-S06)
- KEINE personenbezogenen Daten aus Formularen in Analytics senden
- Nur Metadaten: Formulartyp, Erfolg/Fehler, Quelle

**Business-Impact:**
Diese Story ist kritisch für die Bewertung des Website-Relaunch-Erfolgs. Ohne Conversion-Tracking kann der ROI der neuen Website nicht gemessen werden.

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
