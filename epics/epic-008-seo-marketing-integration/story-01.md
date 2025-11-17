---
title: "Meta-Tags und URL-Struktur"
story_key: "EPIC-008-S01"
epic_key: "EPIC-008"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["seo", "cms", "meta-tags"]
---

## User Story

**Als** Marketing Manager
**möchte ich** für jede Seite individuelle Meta-Tags (Title, Description) pflegen und eine saubere URL-Struktur haben
**damit** die Website in Suchmaschinen optimal gefunden wird und relevante Informationen in den Suchergebnissen angezeigt werden

## Beschreibung

Laut Anforderungsdokument (Abschnitt 5.1) müssen Meta-Tags (Title, Description) pro Seite editierbar sein. Dies umfasst die Implementierung von Eingabefeldern im CMS für:

- **Title-Tag**: Seitentitel für Suchmaschinen (optimal 50-60 Zeichen)
- **Meta-Description**: Kurzbeschreibung für Suchergebnisse (optimal 150-160 Zeichen)
- **Saubere URL-Struktur**: Sprechende URLs (z.B. `/produkte/praezisionswerkzeugmaschinen/cnc-fraesmaschine` statt `/page?id=123`)

Die Redakteure müssen diese Felder selbstständig im CMS pflegen können.

## Akzeptanzkriterien

- [ ] **Given** ein Redakteur erstellt eine neue Seite im CMS **When** er die Seite bearbeitet **Then** sind Eingabefelder für Meta-Title und Meta-Description sichtbar
- [ ] **Given** ein Redakteur gibt Meta-Tags ein **When** die Seite veröffentlicht wird **Then** werden die Meta-Tags korrekt im HTML-Head ausgegeben
- [ ] **Given** keine Meta-Tags wurden eingegeben **When** die Seite veröffentlicht wird **Then** werden Fallback-Werte aus Seitentitel und Inhalt generiert
- [ ] **Given** eine Seite wird erstellt **When** der Redakteur einen Seitentitel eingibt **Then** wird automatisch eine sprechende URL generiert (z.B. "CNC Fräsmaschine" → "/cnc-fraesmaschine")
- [ ] **Given** URLs werden generiert **When** Sonderzeichen oder Umlaute im Titel sind **Then** werden diese korrekt konvertiert (ä→ae, ö→oe, Leerzeichen→Bindestrich)

## Abhängigkeiten

- [ ] EPIC-005-S01 - CMS-Setup muss Meta-Tag-Felder in Content-Typen unterstützen
- [ ] EPIC-005-S02 - Redaktionelle Module müssen Meta-Tag-Verwaltung enthalten

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - FirstSpirit Meta-Tag-Verwaltung: Best Practices und Template-Struktur]
- [ ] [TBD - URL-Generierung: Automatismus und manuelle Override-Möglichkeit]
- [ ] [TBD - Zeichenlimit-Validierung: Client-seitig oder Server-seitig?]
- [ ] [TBD - Fallback-Logik: Wie werden automatische Descriptions generiert?]

### Design/UI
- [ ] [TBD - UI-Design für Meta-Tag-Felder im CMS erforderlich]
- [ ] [TBD - Character-Counter für Title/Description (visuelles Feedback)]
- [ ] [TBD - Preview-Ansicht: Wie sieht Suchergebnis aus?]

### Test-Strategie
- [ ] [TBD - SEO-Validierung: Welche Tools werden verwendet? (z.B. Google Search Console)]
- [ ] [TBD - URL-Struktur Testing: Automatisierte Tests für URL-Generierung]

## Definition of Ready

- [ ] Anforderungen aus Anforderungsdokument übernommen
- [ ] Akzeptanzkriterien definiert (fachlich)
- [ ] Abhängigkeiten identifiziert
- [ ] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (5.1 On-Page SEO):**
- Saubere URL-Struktur (sprechende URLs)
- Meta-Tags (Title, Description) pro Seite editierbar

**Schulung erforderlich:**
Laut Abschnitt 8.1 müssen Redakteure (5-8 Personen) in der Verwendung der Meta-Tag-Verwaltung geschult werden. Dies sollte Teil der FirstSpirit-Schulung sein.

**SEO Best Practices (zur Information):**
- Title: 50-60 Zeichen optimal
- Description: 150-160 Zeichen optimal
- URLs: Kleinbuchstaben, Bindestriche statt Unterstriche, keine Sonderzeichen

**Performance-Hinweis:**
Meta-Tags haben keinen direkten Performance-Impact, aber URL-Struktur sollte auch für Performance optimiert sein (kurze, eindeutige URLs).

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
