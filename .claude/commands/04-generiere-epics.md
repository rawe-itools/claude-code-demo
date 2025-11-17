# Generiere Epic-Dateien mit Frontmatter

## Ziel
Erstelle vollständige Epic-Dateien basierend auf der Epic-Struktur und dem Anforderungsdokument.

## Voraussetzung
- `/02-erstelle-epic-struktur` wurde ausgeführt
- Datei `epics-structure.json` existiert
- Epic-Template: `ticket-templates/epic.template.md`
- Original-Anforderungsdokument ist bekannt

## Kontext-Engineering
**KRITISCH für große Dokumente:**
1. Arbeite Epic-für-Epic (NICHT alle auf einmal)
2. Nutze `epics-structure.json` als Basis
3. Lies NUR die relevanten Abschnitte des Anforderungsdokuments für das aktuelle Epic
4. Nutze die `related_sections` Information aus der Cluster-Analyse

## Aufgabe

1. **Initialisierung**
   - Lies `epics-structure.json`
   - Erstelle Haupt-Ordner `epics/` falls nicht vorhanden
   - Lade Epic-Template: `ticket-templates/epic.template.md`

2. **Iteriere über Epics**
   Für jedes Epic in `epics-structure.json`:

   a) **Erstelle Epic-Ordner**
      - Name: Nutze `sanitized_folder_name` aus der Struktur
      - Pfad: `epics/{sanitized_folder_name}/`

   b) **Lade relevante Anforderungen**
      - Nutze `related_sections` um zu wissen, welche Dokumentabschnitte relevant sind
      - Lies NUR diese Abschnitte aus dem Original-Anforderungsdokument
      - Extrahiere relevante Details, Anforderungen, technische Specs

   c) **Generiere Epic-Beschreibung**
      Fülle das Epic-Template mit:
      - **Frontmatter:**
        - `title`: Epic-Name aus der Struktur
        - `epic_key`: Epic-ID (z.B. "EPIC-001")
        - `priority`: Aus der Struktur
        - `labels`: Aus der Struktur

      - **Übersicht:**
        - Kurze Zusammenfassung (2-3 Sätze) was erreicht werden soll
        - Referenz zu Original-Anforderungen

      - **Geschäftlicher Wert:**
        - Warum ist dieses Epic wichtig?
        - Welches Problem wird gelöst?
        - Welcher Nutzen entsteht?

      - **Umfang:**
        - In Scope: Detaillierte Liste basierend auf `key_requirements`
        - Out of Scope: Explizite Abgrenzung

      - **Akzeptanzkriterien:**
        - Messbare, testbare Kriterien
        - Mindestens 3-5 Kriterien pro Epic

      - **Abhängigkeiten:**
        - Technische Abhängigkeiten aus `dependencies` in der Struktur
        - Externe System-Abhängigkeiten aus Anforderungen

      - **Technische Anforderungen:**
        - Relevante technische Details aus dem Anforderungsdokument
        - Architektur-Entscheidungen
        - Performance-Anforderungen
        - Sicherheits-Anforderungen

      - **Risikoanalyse:**
        - 3-5 relevante Risiken identifizieren
        - Wahrscheinlichkeit und Impact bewerten
        - Mitigation-Strategien vorschlagen

      - **Schätzung:**
        - Komplexität aus Cluster-Analyse übernehmen
        - Story Points aus `estimated_story_points`
        - Geschätzte Dauer in Sprints berechnen (z.B. 20 SP = 2 Sprints)

   d) **Speichere Epic**
      - Datei: `epics/{sanitized_folder_name}/epic.md`
      - Encoding: UTF-8
      - Format: Markdown mit YAML Frontmatter

3. **Batch-Verarbeitung**
   - Verarbeite maximal 3-5 Epics pro Durchlauf
   - Bei mehr Epics: Frage User ob weitermachen oder pausieren
   - Zeige Fortschritt: "Epic 3/10 erstellt..."

4. **Zusammenfassung**
   Nach Fertigstellung aller Epics:
   - Liste alle erstellten Epic-Ordner auf
   - Zeige Pfade zu den epic.md Dateien
   - Erstelle `epics/README.md` mit Übersicht aller Epics

## Epic-Ordner Struktur (Ziel)
```
epics/
├── epic-001-cms-migration-und-setup/
│   └── epic.md
├── epic-002-volltextsuche-implementation/
│   └── epic.md
├── epic-003-api-integration-produktdaten/
│   └── epic.md
└── README.md
```

## Output
- Ordner: `epics/` mit Unterordnern pro Epic
- Pro Epic: `epic.md` mit vollständigem Frontmatter und Beschreibung
- `epics/README.md` mit Gesamtübersicht

## Qualitätskriterien
- Jedes Epic ist vollständig ausgefüllt (keine Platzhalter)
- Akzeptanzkriterien sind spezifisch und messbar
- Technische Details sind aus dem Anforderungsdokument übernommen
- Abhängigkeiten sind korrekt referenziert
- Schätzungen sind konsistent

## Wichtig
- Bei Fehlern oder Unklarheiten: User fragen statt raten
- Wenn Informationen im Anforderungsdokument fehlen: Markiere als "[TBD - mit Stakeholder klären]"
- Halte Epic-Beschreibungen fokussiert (nicht zu lang, nicht zu kurz)
