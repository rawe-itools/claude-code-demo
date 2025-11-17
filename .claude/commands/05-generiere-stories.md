# Generiere User Stories für ein Epic

## Ziel
Erstelle detaillierte User Stories basierend auf einem spezifischen Epic und speichere sie im entsprechenden Epic-Ordner.

## Voraussetzung
- `/04-generiere-epics` wurde ausgeführt
- Epic-Ordner existieren unter `epics/`
- Story-Template: `ticket-templates/story.template.md`
- Original-Anforderungsdokument ist verfügbar

## Kontext-Engineering
**PARALLELE VERARBEITUNG mit Subagents:**
- Nutze den `story-generator` Subagent für JEDES Epic
- Kann parallel für MEHRERE Epics ausgeführt werden
- Jeder Subagent generiert ALLE Stories für sein Epic
- Maximale Performance durch Parallelität

## Workflow-Optionen

**Option A: Sequenziell (Epic für Epic)**
- User wählt ein Epic aus
- Story-Planung wird erstellt und reviewed
- Subagent generiert alle Stories für dieses Epic
- Wiederholen für nächstes Epic

**Option B: Parallel (Alle Epics)**
- Story-Planung für ALLE Epics erstellen
- User-Review aller Planungen
- ALLE story-generator Subagents PARALLEL starten
- Alle Stories für alle Epics in einem Durchgang

## Aufgabe

### 1. Epic-Auswahl

a) **Liste verfügbare Epics**
   - Scanne `epics/` Verzeichnis
   - Zeige alle Epics mit Status:
     ```
     Verfügbare Epics:
     1. ✅ EPIC-001 - CMS Migration (epic.md vorhanden)
     2. ✅ EPIC-002 - Volltextsuche (epic.md vorhanden)
     3. ✅ EPIC-003 - API Integration (epic.md vorhanden)
     ```

b) **User-Auswahl**
   Frage:
   ```
   Wie möchten Sie vorgehen?
   1. Ein spezifisches Epic auswählen (sequenziell)
   2. Alle Epics auf einmal (parallel - schneller!)
   3. Mehrere ausgewählte Epics (parallel)
   ```

### 2. Story-Planungserstellung

**Für jedes gewählte Epic:**

a) **Epic analysieren**
   - Lies `epic.md`
   - Extrahiere:
     - Umfang (In Scope Items)
     - Akzeptanzkriterien
     - Technische Anforderungen
     - Geschätzte Story Points aus `epics-structure.json`

b) **Story-Planung erstellen**

   Erstelle: `epics/{epic-folder}/stories-plan.json`
   ```json
   {
     "epic_key": "EPIC-001",
     "epic_name": "CMS Migration und Setup",
     "epic_folder": "epic-001-cms-migration-und-setup",
     "total_stories": 8,
     "total_story_points": 40,
     "stories": [
       {
         "story_id": "story-01",
         "title": "FirstSpirit CMS Installation und Basis-Konfiguration",
         "story_type": "technical",
         "priority": "Critical",
         "estimated_story_points": 5,
         "dependencies": []
       },
       {
         "story_id": "story-02",
         "title": "Benutzer- und Rechteverwaltung implementieren",
         "story_type": "feature",
         "priority": "High",
         "estimated_story_points": 3,
         "dependencies": ["story-01"]
       }
     ]
   }
   ```

c) **Story-Identifikations-Richtlinien**
   - **Funktionale Anforderungen**: Jede größere Funktionalität = Story
   - **Technische Tasks**: Setup, Konfiguration, Migration = technische Story
   - **Nicht-funktionale Anforderungen**: Performance, Security = Story
   - **Story-Größe**: 1-3 Tage Arbeit, max 8 SP
   - **Unabhängigkeit**: Stories sollten möglichst unabhängig sein

### 3. User-Review der Story-Planung(en)

a) **Zeige Story-Planungen**
   Für jedes Epic, zeige Tabelle:
   ```
   EPIC-001: CMS Migration und Setup
   Gesamt: 8 Stories, 40 Story Points

   | Story ID | Titel | Typ | SP | Dependencies |
   |----------|-------|-----|----|--------------|
   | story-01 | FirstSpirit Installation | technical | 5 | - |
   | story-02 | Benutzer-Verwaltung | feature | 3 | story-01 |
   ...
   ```

b) **User-Feedback**
   - Frage: "Story-Planungen akzeptieren oder anpassen?"
   - Bei Anpassungen: User kann Stories ändern, splitten, mergen
   - Aktualisiere stories-plan.json entsprechend

### 4. Parallele Story-Generierung mit Subagents

**WICHTIG: Starte story-generator Subagents PARALLEL (bei Option B/C)**

Für jedes Epic:

a) **Bereite Subagent-Input vor**

   Der Subagent liest direkt die `stories-plan.json` und braucht zusätzlich:
   - Pfad zum epic.md
   - Pfad zum Anforderungsdokument
   - Pfad zum Story-Template

b) **Starte story-generator Subagent**

   Nutze Task-Tool:
   ```
   Task: story-generator Subagent für {epic_name}

   Prompt:
   "Generiere alle User Stories für Epic {epic_key} basierend auf:
   - Story-Planung: epics/{epic_folder}/stories-plan.json
   - Epic: epics/{epic_folder}/epic.md
   - Requirements: Anforderungen/Website-Relaunch.md
   - Template: ticket-templates/story.template.md

   Erstelle alle {story_count} Stories gemäß deiner Instruktionen.

   Stelle sicher dass:
   - Alle Stories dem Story-Template folgen
   - Als-Möchte-Damit Format verwendet wird
   - Akzeptanzkriterien Given-When-Then Format haben
   - Keine Halluzinationen vorkommen
   - epic.md am Ende mit Story-Liste aktualisiert wird

   Gib am Ende eine Zusammenfassung zurück."

   Subagent: story-generator
   ```

c) **Parallele Ausführung (bei mehreren Epics)**
   - Starte ALLE story-generator Subagents in EINER Nachricht
   - Beispiel: 5 Epics → 5 parallele Task-Aufrufe
   - Jeder Subagent arbeitet unabhängig an seinem Epic

### 5. Sammle Ergebnisse

Nachdem alle story-generator Subagents fertig sind:

a) **Validiere Story-Dateien**
   - Prüfe dass alle stories-plan.json umgesetzt wurden
   - Für jedes Epic:
     - Zähle erstellte story-XX.md Dateien
     - Vergleiche mit geplanter Anzahl
     - Liste fehlende oder fehlgeschlagene Stories

b) **Erstelle Übersicht**
   Zeige Zusammenfassung pro Epic:
   ```
   ✅ EPIC-001: CMS Migration
      Stories: 8/8 erstellt (40 SP)
      ✓ story-01.md bis story-08.md

   ✅ EPIC-002: Volltextsuche
      Stories: 5/5 erstellt (25 SP)
      ✓ story-01.md bis story-05.md

   ⚠️  EPIC-003: API Integration
      Stories: 5/6 erstellt (22/28 SP)
      ✗ story-04.md fehlt
   ```

c) **Prüfe Epic-Updates**
   - Validiere dass jedes epic.md mit Story-Liste aktualisiert wurde
   - Format sollte sein:
     ```markdown
     ## Stories

     - [EPIC-001-S01](./story-01.md) - FirstSpirit Installation (5 SP)
     - [EPIC-001-S02](./story-02.md) - Benutzer-Verwaltung (3 SP)
     ...

     **Gesamt Story Points:** 40
     **Anzahl Stories:** 8
     ```

### 6. Zusammenfassung für User

Zeige Gesamt-Ergebnis:
```
✅ STORY-GENERIERUNG ABGESCHLOSSEN

📊 Übersicht:
   Epics verarbeitet: {count}
   Stories erstellt: {total_count}
   Gesamt Story Points: {total_sp}

📁 Epic-Details:
   {Liste aller Epics mit Story-Counts}

{Falls Fehler aufgetreten:}
⚠️  Probleme: {problem_count}
   {Liste der Probleme}

Nächster Schritt: /06-validiere-epics-und-stories
```

### 7. Performance-Metriken

Bei paralleler Ausführung, zeige Performance-Gewinn:
```
⚡ Parallelität genutzt:
   {count} Epics parallel verarbeitet
   Gesamt Stories: {total_stories}
   Geschätzte Zeit sequenziell: ~{seq_time} Minuten
   Tatsächliche Zeit parallel: ~{parallel_time} Minuten
   Zeitersparnis: ~{savings}%
```

## Story-Größenrichtlinien
- **Small (1-3 SP)**: Einfache Features, Konfiguration, kleinere Änderungen
- **Medium (5-8 SP)**: Standard Features, moderate Komplexität
- **Large (13+ SP)**: Komplex → MUSS gesplittet werden in kleinere Stories

## Story-Typen
- **Feature**: Neue Funktionalität für Endbenutzer
- **Technical**: Technische Aufgaben ohne direkten User-Wert (Setup, Refactoring)
- **Bug**: Fehlerbehebung
- **Spike**: Recherche/Proof-of-Concept (timeboxed)

## Output
- Pro Story: `epics/{epic-folder}/story-{XX}.md`
- `epics/{epic-folder}/stories-plan.json`
- Aktualisierte `epics/{epic-folder}/epic.md` mit Story-Liste

## Qualitätskriterien
- User Stories folgen dem "Als-Möchte-Damit" Format
- Akzeptanzkriterien sind testbar und spezifisch
- Jede Story hat 3-8 sinnvolle Subtasks
- Story Points sind konsistent über das Epic hinweg
- Abhängigkeiten sind korrekt referenziert
- Technische Details sind konkret genug für Entwickler
- Test-Strategie deckt alle wichtigen Szenarien ab

## Wichtig
- Stories müssen unabhängig verständlich sein (ohne Epic lesen zu müssen)
- Vermeide zu große Stories (max 8 SP, sonst splitten)
- Priorisiere Stories innerhalb des Epics (dependencies beachten)
- Bei Unklarheiten: "[TBD]" markieren und User informieren
