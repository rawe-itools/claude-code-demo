---
title: "Content-Struktur für mehrsprachige Inhalte"
story_key: "EPIC-003-S04"
epic_key: "EPIC-003"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["i18n", "cms", "content"]
---

## User Story

**Als** Redakteur
**möchte ich** Inhalte so strukturiert pflegen können, dass sie später einfach in andere Sprachen übersetzt werden können
**damit** in Phase 2 Übersetzungen ohne große Strukturänderungen hinzugefügt werden können

## Beschreibung

Die Content-Struktur in FirstSpirit muss so aufgebaut sein, dass Inhalte mehrsprachig verwaltet werden können. Initial werden alle Inhalte auf Deutsch erstellt, aber die Struktur muss bereits so vorbereitet sein, dass:

- Jedes Content-Element sprachspezifisch sein kann
- Übersetzungen parallel zur deutschen Version existieren können
- Gemeinsame Assets (Bilder, Videos) sprachübergreifend genutzt werden können
- Sprachspezifische Metadaten (SEO-Title, Description) pro Sprache gepflegt werden können
- Workflow für Übersetzungsfreigaben vorbereitet ist

Gemäß Anforderungsdokument (Abschnitt 2.3 Redaktionelle Module) müssen alle Content-Module mehrsprachigfähig sein.

## Akzeptanzkriterien

- [ ] **Given** Redakteur erstellt deutschen Inhalt **When** Content-Element wird angelegt **Then** ist klar erkennbar, dass es sich um die deutsche Version handelt
- [ ] **Given** Content-Struktur ist mehrsprachig vorbereitet **When** Phase 2 startet und Übersetzungen hinzugefügt werden **Then** können englische/französische Versionen parallel zur deutschen existieren ohne Strukturänderungen
- [ ] **Given** Redakteur pflegt Inhalte **When** Assets (Bilder, PDFs) hochgeladen werden **Then** können diese sprachübergreifend verwendet werden (einmal hochladen, in allen Sprachen nutzbar)
- [ ] **Given** Mehrsprachige Content-Struktur existiert **When** SEO-Metadaten (Title, Description) gepflegt werden **Then** können diese pro Sprache individuell definiert werden
- [ ] **Given** Inhalte werden in mehreren Sprachen gepflegt **When** Redakteur navigiert im CMS **Then** ist die Sprachversion jedes Contents eindeutig gekennzeichnet

## Abhängigkeiten

- [ ] EPIC-003-S01 - FirstSpirit Multi-Site-Konfiguration
- [ ] EPIC-002-S03 - Redaktionelle Module müssen mehrsprachigfähig sein
- [ ] EPIC-002-S05 - Media-Management (für sprachübergreifende Assets)

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - Datenmodell für mehrsprachige Content-Elemente in FirstSpirit]
- [ ] [TBD - Referenzierung von sprachübergreifenden Assets]
- [ ] [TBD - Template-Struktur für mehrsprachige Seiten]
- [ ] [TBD - Migration bestehender deutscher Inhalte in mehrsprachige Struktur]

### Design/UI
- [ ] [TBD - CMS-Backend UI für Sprachauswahl bei Content-Erstellung]
- [ ] [TBD - Visuelle Kennzeichnung der Sprachversion im CMS]
- [ ] [TBD - Übersetzungs-Workflow UI (für Phase 2)]

### Test-Strategie
- [ ] [TBD - Test-Cases für mehrsprachige Content-Verwaltung]
- [ ] [TBD - Validierung dass deutsche Inhalte korrekt in neuer Struktur funktionieren]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument (Abschnitt 2.3, 6.1) übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

- Alle redaktionellen Module (Text, Media, Strukturell, Interaktiv, Produkt) müssen mehrsprachigfähig sein
- Assets sollten nur einmal gespeichert werden, aber sprachspezifische Alt-Texte ermöglichen
- Bei API-Integration (Produktdaten): Klärung erforderlich, ob PIM/ERP-System mehrsprachige Daten liefern kann
- Redaktionsschulung muss mehrsprachige Content-Verwaltung abdecken (siehe EPIC-007)
- Übersetzungs-Workflow muss in Phase 2 definiert werden (z.B. Freigabeprozess für Übersetzungen)

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
