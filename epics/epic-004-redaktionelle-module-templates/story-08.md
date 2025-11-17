---
title: "Interaktives Modul - Standortkarte implementieren"
story_key: "EPIC-004-S08"
epic_key: "EPIC-004"
story_points: 6
priority: "Medium"
assignee: "[TBD]"
labels: ["cms", "modules", "maps", "location"]
---

## User Story

**Als** Redakteur
**möchte ich** ein Standortkarte-Modul nutzen können
**damit** ich Unternehmensstandorte, Filialen oder Veranstaltungsorte visuell auf einer Karte darstellen kann

## Beschreibung

Implementierung des Standortkarte-Moduls gemäß Anforderungsdokument Abschnitt 2.3.4:

**Standortkarte**: Integration von Google Maps / OpenStreetMap

Das Modul ermöglicht:
- Einbindung einer interaktiven Karte
- Markierung von einem oder mehreren Standorten
- Anzeige von Adressinformationen bei Klick auf Marker
- Zoom- und Pan-Funktionalität
- Responsive Darstellung

Typische Anwendungsfälle:
- Kontaktseite: Hauptstandort des Unternehmens
- Über-uns-Seite: Alle Standorte/Filialen
- Veranstaltungsseite: Event-Locations
- Händlersuche: Vertriebspartner-Standorte

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt ein Standortkarte-Modul **When** er eine Adresse oder Koordinaten eingibt **Then** wird ein Marker an dieser Position auf der Karte angezeigt
- [ ] **Given** ein Redakteur fügt mehrere Standorte hinzu **When** die Karte geladen wird **Then** werden alle Standorte mit Markern dargestellt und die Karte zoomt automatisch so, dass alle Marker sichtbar sind
- [ ] **Given** ein Redakteur konfiguriert einen Marker **When** er zusätzliche Informationen eingibt (Name, Adresse, Telefon) **Then** werden diese bei Klick auf den Marker in einem Info-Fenster angezeigt
- [ ] **Given** ein Nutzer sieht eine Standortkarte **When** er mit der Karte interagiert **Then** kann er zoomen, die Karte verschieben (pan) und zwischen verschiedenen Ansichten wechseln (Karte, Satellit)
- [ ] **Given** ein Nutzer öffnet eine Seite mit Standortkarte auf Mobile **When** die Karte geladen wird **Then** ist die Karte touch-optimiert und responsive dargestellt
- [ ] **Given** ein Nutzer nutzt Keyboard-Navigation **When** er zur Karte navigiert **Then** kann er per Tastatur in die Karte fokussieren und Informationen abrufen
- [ ] **Given** ein Nutzer sieht eine Standortkarte **When** die Karte geladen wird **Then** wird ein DSGVO-konformer Cookie-Hinweis angezeigt (falls externe Karten-API genutzt wird)

## Abhängigkeiten

- [ ] EPIC-002 - FirstSpirit CMS Setup & Konfiguration muss abgeschlossen sein
- [ ] Design-Vorgaben für Karten-Integration müssen vorliegen
- [ ] Entscheidung: Google Maps oder OpenStreetMap (Lizenz, Kosten, DSGVO)
- [ ] Cookie-Consent-Lösung muss implementiert sein (falls Google Maps)
- [ ] API-Key für gewählte Karten-Lösung muss bereitgestellt werden

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Karten-Provider: Google Maps vs. OpenStreetMap/Leaflet (Kosten, DSGVO-Konformität)]
- [ ] [TBD - API-Key Management: Wie werden API-Keys sicher gespeichert und verwaltet]
- [ ] [TBD - Geocoding: Automatische Umwandlung von Adressen in Koordinaten oder manuelle Eingabe]
- [ ] [TBD - Marker-Icons: Standard oder Custom-Icons]
- [ ] [TBD - Clustering: Bei vielen Markern (z.B. Händlersuche) - Marker gruppieren bei Zoom-out]
- [ ] [TBD - Routen-Funktion: "Route planen" zu Standort integrieren]
- [ ] [TBD - Lazy Loading: Karte erst bei Sichtbarkeit laden (Performance)]
- [ ] [TBD - Fallback: Was passiert wenn Karten-API nicht verfügbar ist]

### DSGVO/Datenschutz
- [ ] [TBD - Cookie-Consent: Karte darf erst nach Zustimmung laden (falls Google Maps)]
- [ ] [TBD - Privacy-First: OpenStreetMap als datenschutzfreundlichere Alternative evaluieren]
- [ ] [TBD - IP-Anonymisierung: Falls Google Maps, IP-Anonymisierung aktivieren]
- [ ] [TBD - Opt-In Mechanismus: Karte zunächst als Platzhalter, laden nach Klick]

### Design/UI
- [ ] [TBD - Karten-Höhe: Fest (z.B. 400px) oder Aspect Ratio (z.B. 16:9)]
- [ ] [TBD - Marker-Icon Design (falls Custom-Icons)]
- [ ] [TBD - Info-Fenster Styling (Popup bei Marker-Klick)]
- [ ] [TBD - Map-Controls Position (Zoom-Buttons, etc.)]
- [ ] [TBD - Mobile Karten-Höhe: Anpassung für kleinere Screens]
- [ ] [TBD - Dark Mode: Karten-Styling für Dark Mode]

### Test-Strategie
- [ ] [TBD - Cross-Browser Tests (besonders Safari und Firefox)]
- [ ] [TBD - Mobile Tests: Touch-Gesten, Performance]
- [ ] [TBD - API-Ausfall Tests: Fallback-Verhalten testen]
- [ ] [TBD - Barrierefreiheits-Tests: Keyboard-Zugänglichkeit, Screen Reader]
- [ ] [TBD - Performance-Tests: Ladezeit mit/ohne Lazy Loading]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument Abschnitt 2.3.4 übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt (6 SP)

## Notizen

**Aus Anforderungsdokument:**
- Standortkarte mit Google Maps / OpenStreetMap Integration (Abschnitt 2.3.4)
- DSGVO-konforme Datenverarbeitung erforderlich (Server-Standort EU) - Abschnitt 3.3
- Cookie-Consent-Lösung muss implementiert sein (Abschnitt 5.2)
- Performance-Budget beachten (Page Speed Score)

**Google Maps vs. OpenStreetMap:**
- Google Maps: Umfangreichere Features, bekannte UX, API-Kosten, DSGVO-Herausforderungen
- OpenStreetMap (mit Leaflet): Kostenlos, DSGVO-freundlicher, weniger Features
- Entscheidung muss mit Auftraggeber TechnoMech getroffen werden

**Business-Kontext:**
- TechnoMech hat Hauptstandort in Stuttgart (siehe Projektübersicht)
- Ggf. weitere Standorte oder Vertriebspartner-Netzwerk
- Kontaktseite wird intensiv genutzt (Lead-Generierung)

**Typische Anwendungsfälle:**
- Kontaktseite: 1 Marker für Hauptstandort Stuttgart
- Händlersuche: Viele Marker für Vertriebspartner (falls später gewünscht)
- Veranstaltungen: Event-Locations markieren

**UX Best Practices:**
- Standard-Zoom so wählen, dass Marker gut sichtbar sind
- Info-Fenster nicht zu überladen (nur wichtigste Infos)
- Mobile: Karte nicht zu hoch (Platz sparen)
- Link zu Google Maps/Apple Maps für Navigation auf Mobile

**Performance-Kritisch:**
- Karten-APIs sind oft groß (mehrere MB)
- Lazy Loading essentiell für Performance
- Alternative: Statisches Bild mit Link zu Google Maps als Fallback

**Barrierefreiheit:**
- Interaktive Karten sind schwierig für Screen Reader
- Alternative Text-Darstellung der Adresse immer anbieten
- Keyboard-Navigation soweit möglich ermöglichen

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
