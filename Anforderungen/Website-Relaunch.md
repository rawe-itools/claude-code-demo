# Anforderungsdokument Website-Relaunch

## Projektübersicht

### Auftraggeber
**TechnoMech GmbH**
Industriestraße 42
70565 Stuttgart

Die TechnoMech GmbH ist ein mittelständisches Maschinenbauunternehmen mit über 150 Mitarbeitern, spezialisiert auf Präzisionswerkzeugmaschinen und automatisierte Fertigungslösungen für die Automobil- und Zulieferindustrie. Das Unternehmen wurde 1985 gegründet und vertreibt seine Produkte europaweit.

### Projektziel
Kompletter Relaunch der bestehenden Unternehmenswebsite mit modernem Design, neuem Content Management System und erweiterten Funktionalitäten zur Verbesserung der User Experience und Lead-Generierung.

### Projektumfang
- Neugestaltung und technische Neuimplementierung der gesamten Website
- Migration von bestehendem Typo3 auf FirstSpirit CMS
- Integration moderner Funktionalitäten
- Migration aller bestehenden Marketinginhalte

---

## 1. Design und Frontend

### 1.1 Design-Vorgaben
- Modernes, responsives Design wird von einer externen Designagentur bereitgestellt
- Umsetzung für folgende Breakpoints:
  - Mobile: 320px - 767px
  - Tablet: 768px - 1023px
  - Desktop: 1024px - 1920px
  - Large Desktop: ab 1921px
- Browser-Kompatibilität:
  - Chrome (aktuelle und letzte 2 Versionen)
  - Firefox (aktuelle und letzte 2 Versionen)
  - Safari (aktuelle und letzte 2 Versionen)
  - Edge (aktuelle und letzte 2 Versionen)

### 1.2 Performance-Anforderungen
- Page Speed Score: mindestens 90/100 (Desktop), 80/100 (Mobile)
- Time to Interactive (TTI): maximal 3,5 Sekunden
- Lazy Loading für Bilder und Videos
- Optimierung von Assets (Minifizierung, Komprimierung)

### 1.3 Barrierefreiheit
- WCAG 2.1 Level AA Konformität
- Semantisches HTML5
- Keyboard-Navigation
- Screen Reader Kompatibilität

---

## 2. Content Management System

### 2.1 CMS-Migration
**Ausgangssituation:**
- Aktuelles CMS: Typo3 (Version wird im Projekt ermittelt)
- Umfang: ca. 200-250 Seiten mit verschiedenen Inhaltstypen

**Ziel-CMS:**
- FirstSpirit CMS
- Aktuelle stabile Version
- On-Premise oder Cloud-Hosting (nach Absprache)

### 2.2 FirstSpirit Anforderungen
- Multi-Site-Fähigkeit für mögliche zukünftige Länderseiten
- Workflow-Management für Content-Freigaben
- Versionierung und Rollback-Funktionen
- Media-Management mit Asset-Bibliothek
- Benutzer- und Rechteverwaltung (mindestens 3 Rollen: Administrator, Redakteur, Autor)

### 2.3 Redaktionelle Module

Die Website benötigt folgende redaktionelle Content-Module:

#### 2.3.1 Text-Module
- **Rich Text Editor**: Formatierte Texte mit Headlines (H2-H6), Listen, Links, Hervorhebungen
- **Textbild-Kombination**: Text mit Bild (wahlweise links/rechts/oben/unten)
- **Zitat-Modul**: Hervorgehobene Zitate mit Quellenangabe

#### 2.3.2 Media-Module
- **Bildergalerie**: Mehrere Bilder in Grid- oder Slider-Darstellung
- **Video-Modul**: Einbettung von Videos (YouTube, Vimeo, selbst gehostet)
- **Download-Center**: Liste von Downloads mit Icon, Titel, Beschreibung, Dateigröße

#### 2.3.3 Strukturelle Module
- **Hero-Banner**: Großflächiger visueller Einstieg mit Headline, Text, CTA-Buttons
- **Call-to-Action**: Aufforderung zur Handlung mit Button
- **Accordion**: Ausklappbare Content-Bereiche für FAQ, technische Details
- **Tabs**: Gegliederte Inhalte in Tab-Navigation
- **Spalten-Layout**: Flexibles 2-4 Spalten Layout für strukturierte Inhalte

#### 2.3.4 Interaktive Module
- **Kontaktformular**: Konfigurierbares Formular mit Validierung und Spam-Schutz
- **Teaser-Grid**: Kacheln für News, Referenzen oder Produkte
- **Standortkarte**: Integration von Google Maps / OpenStreetMap

#### 2.3.5 Produkt-Module
- **Produktteaser**: Kompakte Produktdarstellung mit Bild, Kurzbeschreibung, Link
- **Produktvergleich**: Gegenüberstellung von bis zu 3 Produkten
- **Technische Daten-Tabelle**: Strukturierte Darstellung technischer Spezifikationen

---

## 3. Technische Anforderungen

### 3.1 Volltextsuche

**Funktionsumfang:**
- Durchsuchung aller Website-Inhalte (Seiten, News, Produkte, Downloads)
- Intelligente Suchvorschläge (Auto-Suggest)
- Facettierte Suche mit Filtern nach:
  - Inhaltstyp (Seite, Produkt, News, Download)
  - Produktkategorie
  - Datum (bei News)
- Relevanz-basiertes Ranking der Suchergebnisse
- Hervorhebung von Suchbegriffen in den Ergebnissen (Highlighting)
- "Meinten Sie..."-Funktion bei Tippfehlern

**Technische Spezifikation:**
- Such-Engine: Elasticsearch oder Solr (nach Empfehlung der Agentur)
- Suchindex-Update: Automatisch bei Content-Änderungen
- Performance: Suchanfragen < 200ms Antwortzeit
- Statistik-Dashboard für häufigste Suchbegriffe

### 3.2 API-Integration für Produktdetailseiten

**Ausgangssituation:**
- Technische Produktdaten werden in einem externen PIM/ERP-System (SAP oder vergleichbar) verwaltet
- Redaktionelle Inhalte werden im CMS gepflegt

**Anforderungen:**
- REST-API Integration zum Abruf technischer Produktdaten
- Echtzeit oder Near-Realtime Datenabruf (max. 1 Stunde Cache)
- Zusammenführung von:
  - Technischen Daten (aus API): Abmessungen, Gewicht, technische Spezifikationen, Leistungsdaten, Verfügbarkeit, Preisinformationen
  - Redaktionellen Inhalten (aus CMS): Beschreibungstexte, Marketing-Bilder, Anwendungsbeispiele, Videos, Downloads (Datenblätter, Handbücher)

**Technische Spezifikation:**
- Fehlerbehandlung bei API-Ausfall (Anzeige gecachter Daten oder Hinweis)
- API-Authentifizierung (OAuth 2.0 oder API-Key)
- Logging von API-Aufrufen für Monitoring
- Admin-Interface zur Überwachung der API-Verbindung

### 3.3 Hosting und Infrastruktur

**Anforderungen:**
- Staging- und Produktionsumgebung
- SSL-Zertifikat (mindestens TLS 1.2)
- Tägliche Backups mit 30 Tage Aufbewahrung
- 99,5% Verfügbarkeit SLA
- DDoS-Schutz und Web Application Firewall
- DSGVO-konforme Datenverarbeitung (Server-Standort EU)

---

## 4. Content-Migration

### 4.1 Umfang
- Migration aller bestehenden Marketinginhalte von Typo3 zu FirstSpirit
- Geschätzter Umfang:
  - ca. 200-250 Seiten
  - ca. 50-80 Produktseiten
  - ca. 100-150 News-Artikel
  - ca. 500-800 Medien-Assets (Bilder, PDFs, Videos)
  - ca. 20-30 Downloads (Broschüren, Datenblätter)

### 4.2 Migrations-Prozess
- Erstellung eines Migrations-Konzepts mit Mapping alter zu neuer Struktur
- Automatisierte Migration wo möglich
- Manuelle Nachbearbeitung und Qualitätssicherung
- Redirect-Konzept (301-Weiterleitungen) für alle alten URLs zur Bewahrung der SEO-Rankings
- Test-Migration auf Staging-Umgebung vor finaler Migration

### 4.3 Content-Aufbereitung
- Anpassung der Inhalte an die neuen redaktionellen Module
- Optimierung von Bildern (Format, Größe, Alt-Texte)
- Überprüfung und Aktualisierung veralteter Inhalte in Abstimmung mit TechnoMech
- Konsolidierung doppelter oder ähnlicher Inhalte

---

## 5. SEO und Marketing

### 5.1 On-Page SEO
- Saubere URL-Struktur (sprechende URLs)
- Meta-Tags (Title, Description) pro Seite editierbar
- Strukturierte Daten (Schema.org) für Produkte und Organisation
- XML-Sitemap (automatisch generiert)
- Robots.txt
- Open Graph und Twitter Card Meta-Tags

### 5.2 Analytics und Tracking
- Integration Google Analytics 4 oder Matomo
- DSGVO-konforme Cookie-Consent-Lösung
- Event-Tracking für wichtige Interaktionen (Downloads, Formulare, Video-Views)
- Conversion-Tracking für Lead-Generierung

---

## 6. Funktionale Anforderungen

### 6.1 Mehrsprachigkeit
- Vorbereitung der Infrastruktur für zukünftige Spracherweiterungen
- Initial: Deutsch
- Geplant (Phase 2): Englisch, Französisch

### 6.2 Formulare
- Kontaktformular (allgemein)
- Produktanfrage-Formular
- Newsletter-Anmeldung
- Karriere-Bewerbungsformular
- Spam-Schutz (reCAPTCHA oder vergleichbar)
- E-Mail-Benachrichtigung an definierte Empfänger
- Bestätigungs-E-Mail an Absender
- DSGVO-konforme Datenspeicherung und -verarbeitung

### 6.3 News/Blog-Bereich
- Chronologische Auflistung von News-Artikeln
- Kategorisierung und Verschlagwortung
- Filtermöglichkeiten nach Kategorie, Jahr
- Teilen-Funktionen (Social Media)
- RSS-Feed

### 6.4 Produktkatalog
- Hierarchische Produktkategorien (3-4 Ebenen)
- Produktübersichtsseiten mit Filterfunktionen
- Produktdetailseiten mit:
  - Bildergalerie
  - Technische Daten (API-gestützt)
  - Redaktionelle Beschreibungen
  - Downloads (Datenblätter, Handbücher)
  - Anfrage-Formular
  - Ähnliche Produkte

---

## 7. Qualitätssicherung und Testing

### 7.1 Test-Umfang
- Funktionales Testing aller Module und Formulare
- Cross-Browser Testing (siehe 1.1)
- Responsive Testing auf verschiedenen Geräten
- Performance Testing (Ladezeiten, Stress-Tests)
- Security Testing (Penetration Testing)
- SEO-Audit
- Barrierefreiheits-Test (WCAG 2.1 AA)

### 7.2 Abnahme
- User Acceptance Testing (UAT) durch TechnoMech
- Test-Phase: mindestens 2 Wochen
- Bug-Fixing und Optimierungen basierend auf UAT-Feedback

---

## 8. Schulung und Dokumentation

### 8.1 Redaktionsschulung
- Schulung für 5-8 Redakteure (2 Termine à 4 Stunden)
- Inhalte:
  - FirstSpirit Bedienung
  - Verwendung der redaktionellen Module
  - Media-Management
  - Workflow und Freigabeprozesse
- Schulungsunterlagen und Video-Tutorials

### 8.2 Administrator-Schulung
- Schulung für 2 Administratoren (1 Termin à 4 Stunden)
- Inhalte:
  - System-Verwaltung
  - Benutzer- und Rechteverwaltung
  - Backup und Recovery
  - Monitoring und Wartung

### 8.3 Dokumentation
- Technische Dokumentation (Systemarchitektur, API-Schnittstellen, Deployment)
- Redaktionshandbuch
- Administrator-Handbuch
- Style-Guide für Content-Erstellung

---

## 9. Wartung und Support

### 9.1 Go-Live Support
- Support am Go-Live Tag (8 Stunden)
- Monitoring und schnelle Fehlerbehebung in den ersten 4 Wochen nach Go-Live

### 9.2 Gewährleistung
- 12 Monate Gewährleistung auf alle erbrachten Leistungen
- Bug-Fixing innerhalb der Gewährleistungszeit inklusive

### 9.3 Wartungsvertrag (optional)
- Monatliche Wartung und Updates
- Security-Patches
- Performance-Monitoring
- Support-Hotline

---

## 10. Projektorganisation

### 10.1 Ansprechpartner TechnoMech
- Projektleiter: [Name einzusetzen]
- Fachverantwortliche:
  - Marketing: [Name einzusetzen]
  - IT: [Name einzusetzen]
  - Produktmanagement: [Name einzusetzen]

### 10.2 Erwartungen an die Agentur
- Dedicated Projektmanager als Single Point of Contact
- Regelmäßige Status-Meetings (wöchentlich oder bi-weekly)
- Agiles Vorgehen mit Sprint-Planung
- Transparente Kommunikation und Reporting
- Proaktive Lösungsvorschläge bei Herausforderungen

### 10.3 Zeitplan (grob)
- Konzeption und Design-Finalisierung: 4-6 Wochen
- Entwicklung und CMS-Setup: 10-12 Wochen
- Content-Migration: 4-6 Wochen (parallel zur Entwicklung möglich)
- Testing und QA: 2-3 Wochen
- Schulungen: 1 Woche
- Go-Live Vorbereitung: 1 Woche

**Gesamt-Projektlaufzeit:** ca. 5-6 Monate

---

## 11. Ausschlusskriterien / Nicht im Scope

Folgende Punkte sind explizit **nicht** Teil dieses Projekts:
- Erstellung des Designs (wird von externer Designagentur geliefert)
- Neuerstellung von Produkt-Content (Texte, Bilder)
- Entwicklung des externen PIM/ERP-Systems
- SEA/SEM Kampagnen
- Social Media Marketing
- Print-Materialien

---

## 12. Angebotserstellung

Bitte strukturieren Sie Ihr Angebot wie folgt:

### 12.1 Leistungspakete
- Basis-Leistungen (Pflicht)
- Optionale Zusatzleistungen
- Wartung und Support (separates Angebot)

### 12.2 Kostenaufstellung
- Detaillierte Aufschlüsselung nach Leistungsbereichen
- Stundensätze und geschätzte Aufwände
- Lizenzkosten (FirstSpirit, Suchmaschine, etc.)
- Hosting-Kosten (monatlich)

### 12.3 Timeline
- Meilensteinplan mit Abhängigkeiten
- Ressourcenplanung

### 12.4 Referenzen
- Vergleichbare Projekte (insbesondere FirstSpirit und CMS-Migrationen)
- Technologie-Stack und Methodik

---

## Kontakt

Bei Rückfragen zu diesem Anforderungsdokument wenden Sie sich bitte an:

**TechnoMech GmbH**
Projektleitung Website-Relaunch
E-Mail: [email protected]
Telefon: +49 711 / XXX-XXX

**Angebotsfrist:** [Datum einzusetzen]
**Gewünschter Projekt-Start:** [Datum einzusetzen]

---

*Dokument-Version: 1.0*
*Stand: November 2025*
