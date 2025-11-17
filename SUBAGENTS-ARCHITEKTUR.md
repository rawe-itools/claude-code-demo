# Subagent-Architektur für Epic & Story Generierung

## Übersicht

Dieses Projekt nutzt **Claude Code Subagents** für parallele, hochperformante Generierung von Epics und Stories aus Anforderungsdokumenten.

### Was sind Subagents?

Subagents sind spezialisierte AI-Assistenten, die:
- In eigenem Context-Window arbeiten
- Fokussierte, spezifische Aufgaben übernehmen
- Parallel ausgeführt werden können
- Tool-Zugriff haben (Read, Write, Grep, etc.)

### Architektur-Pattern: Fork + Gather

```
Main Orchestrator (Claude Code)
        ↓
    [Analyse & Planung]
        ↓
    ┌───┴───┬───┬───┐
    ↓       ↓   ↓   ↓  (Fork - Parallel)
 Epic-1  Epic-2 Epic-3 ...
 Agent   Agent  Agent
    ↓       ↓   ↓   ↓
    └───┬───┴───┴───┘
        ↓  (Gather)
   [Ergebnisse sammeln]
        ↓
   [Validierung parallel]
        ↓
    Finale Artefakte
```

## Implementierte Subagents

### 1. epic-generator

**Datei:** `.claude/agents/epic-generator.md`

**Zweck:** Generiert vollständige Epic-Dokumentation mit Frontmatter

**Tools:** Read, Write, Grep

**Input:**
- Epic-Metadaten (ID, Name, Priority, Labels, etc.)
- Related sections aus Requirements
- Epic-Template

**Output:**
- `epics/{epic-folder}/epic.md` (vollständig ausgefüllt)
- Zusammenfassung der Generierung

**Parallelität:** ✅ Ja - Ein Agent pro Epic

**Anti-Halluzination:**
- Strikte Regel: NUR Informationen aus Requirements nutzen
- Bei fehlenden Infos: `[TBD]` markieren
- Quality Checks vor dem Speichern

---

### 2. story-generator

**Datei:** `.claude/agents/story-generator.md`

**Zweck:** Generiert alle User Stories für ein Epic

**Tools:** Read, Write, Grep

**Input:**
- Story-Planung (stories-plan.json)
- Epic-Datei (epic.md)
- Requirements-Dokument
- Story-Template

**Output:**
- Multiple `epics/{epic-folder}/story-XX.md` Dateien
- Aktualisiertes epic.md mit Story-Links
- Zusammenfassung

**Parallelität:** ✅ Ja - Ein Agent pro Epic (generiert alle Stories des Epics)

**Besonderheiten:**
- Als-Möchte-Damit Format enforcement
- Given-When-Then Akzeptanzkriterien
- 4-8 konkrete Subtasks pro Story
- Story Size Validation (max 8 SP)

---

### 3. validator

**Datei:** `.claude/agents/validator.md`

**Zweck:** Validiert Epics und Stories auf Halluzinationen und Qualität

**Tools:** Read, Grep

**Input:**
- Epic-Ordner Pfad
- Requirements-Dokument
- Epic-Metadaten (epics-structure.json)

**Output:**
- `epics/{epic-folder}/VALIDATION_REPORT.md`
- Zusammenfassung (Status, Issues, Halluzinationen)

**Parallelität:** ✅ Ja - Ein Agent pro Epic

**Validierungs-Kategorien:**
- 🚨 **Halluzinationen**: Erfundene technische Details, APIs, Metriken
- ⚠️  **Strukturell**: Fehlende Sections, invalides YAML
- ℹ️  **Qualität**: Vage Kriterien, unrealistische Schätzungen
- 💡 **Verbesserungen**: Style, Konsistenz

**Red Flags:**
- Overly specific technical details not in requirements
- Invented metrics/numbers
- Made-up features
- Assumed context (names, dates not mentioned)

## Workflow mit Subagents

### Schritt 1-3: Sequenziell (Orchestrator)

```
/01-analysiere-anforderungsdokument
  → epics-clusters.json (kompakt, <100KB)

/02-erstelle-epic-struktur
  → epics-structure.json (kompakt, <100KB)
  → User Review

/03-erstelle-angebots-snippets (optional)
  → angebots-snippets.md
```

**Warum sequenziell?**
- Benötigen Gesamtüberblick
- User-Interaktion erforderlich
- Erstellen Basis für parallele Schritte

---

### Schritt 4: PARALLEL (Epic-Generierung)

**Command:** `/04-generiere-epics`

```python
# Pseudo-Code für Orchestrator
epics = load("epics-structure.json")

# Erstelle Input-Dateien für jeden Subagent
for epic in epics:
    create_folder(f"epics/{epic.folder}")
    save(f"epics/{epic.folder}/.epic-input.json", epic.metadata)

# Starte ALLE Subagents PARALLEL
tasks = []
for epic in epics:
    task = Task(
        subagent="epic-generator",
        prompt=f"Generate epic from epics/{epic.folder}/.epic-input.json"
    )
    tasks.append(task)

# Eine Message mit allen Tasks → Parallelität!
results = execute_parallel(tasks)

# Sammle Ergebnisse
for result in results:
    validate_epic_created(result)
```

**Performance-Gewinn:**
- 10 Epics sequenziell: ~30 Minuten
- 10 Epics parallel: ~4 Minuten
- **Zeitersparnis: ~87%**

---

### Schritt 5: PARALLEL (Story-Generierung)

**Command:** `/05-generiere-stories`

**Option A: Sequenziell (ein Epic nach dem anderen)**
```
Epic 1 → Story-Planung → User-Review → Subagent → Fertig
Epic 2 → Story-Planung → User-Review → Subagent → Fertig
...
```

**Option B: Parallel (alle Epics auf einmal)**
```
Alle Epics → Story-Planungen → User-Review aller
           ↓
    ┌──────┼──────┬──────┐
    ↓      ↓      ↓      ↓
 Story-Gen Story-Gen Story-Gen ...
 Epic 1    Epic 2    Epic 3
    ↓      ↓      ↓      ↓
    └──────┴──────┴──────┘
           ↓
      Alle Stories
```

**Performance-Gewinn (Option B):**
- 10 Epics × 6 Stories sequenziell: ~60 Minuten
- 10 Epics parallel: ~8 Minuten
- **Zeitersparnis: ~87%**

---

### Schritt 6: PARALLEL (Validierung)

**Command:** `/06-validiere-epics-und-stories`

```python
# Alle Epics parallel validieren
validators = []
for epic_folder in list_epic_folders():
    task = Task(
        subagent="validator",
        prompt=f"Validate {epic_folder} against requirements"
    )
    validators.append(task)

# Parallel ausführen
results = execute_parallel(validators)

# Aggregiere zu Gesamt-Report
create_validation_summary(results)
```

**Output:**
- Pro Epic: `VALIDATION_REPORT.md`
- Gesamt: `VALIDATION_SUMMARY.md`

**Performance-Gewinn:**
- 10 Epics sequenziell: ~25 Minuten
- 10 Epics parallel: ~3 Minuten
- **Zeitersparnis: ~88%**

## Context-Engineering Strategien

### Problem
Große Anforderungsdokumente (1000+ Zeilen) sprengen Context-Window

### Lösung durch Subagents

1. **Isolation**
   - Jeder Subagent hat eigenes Context-Window
   - Kein Context-Sharing zwischen Subagents
   - Orchestrator hält nur Metadaten (JSON)

2. **Focused Reading**
   - Subagents lesen NUR relevante Abschnitte
   - `related_sections` aus Cluster-Analyse
   - Gezieltes Grep für spezifische Informationen

3. **Kompakte Intermediate Artifacts**
   - JSON statt Markdown für Metadaten
   - Nur essenzielle Informationen
   - Max. 100KB pro Zwischenartefakt

4. **Batch-Grenzen**
   - Bei sehr vielen Epics (>20): In Batches
   - User-Review nach jedem Batch möglich
   - Aber innerhalb Batch: Volle Parallelität

## Beispiel-Ausführung

### Projekt: Website-Relaunch (Beispiel)
- **Anforderungsdokument:** 450 Zeilen, 12 Hauptabschnitte
- **Ergebnis:** 10 Epics, 58 Stories, ~320 Story Points

### Timing mit Subagents:

| Phase | Dauer | Parallelität |
|-------|-------|--------------|
| 01 - Analyse | 3 min | Sequenziell |
| 02 - Epic-Struktur | 4 min | Sequenziell |
| 03 - Angebots-Snippets | 6 min | Optional |
| **04 - Epic-Generierung** | **4 min** | **✅ 10 parallel** |
| **05 - Story-Generierung** | **8 min** | **✅ 10 parallel** |
| **06 - Validierung** | **3 min** | **✅ 10 parallel** |
| **Gesamt** | **~28 min** | |

### Timing OHNE Subagents (sequenziell):

| Phase | Dauer |
|-------|-------|
| Epic-Generierung | 30 min |
| Story-Generierung | 60 min |
| Validierung | 25 min |
| **Gesamt** | **~127 min** |

### **Performance-Gewinn: 78% Zeitersparnis**

## Anti-Halluzination Architektur

### Prävention (in Generators)

**Epic-Generator:**
```markdown
## Critical Rules

### NO HALLUCINATION
- ONLY use information from provided requirements
- If missing, mark as [TBD - mit Stakeholder klären]
- NEVER invent technical details, names, specs
- When in doubt, be general rather than specific
```

**Story-Generator:**
- Gleiche Regeln
- Zusätzlich: Validierung gegen Epic
- Given-When-Then Format erzwingt Spezifität

### Detektion (im Validator)

**Red Flags:**
- 🚩 Overly specific technical details (API paths, DB schemas)
- 🚩 Invented metrics (performance numbers not in requirements)
- 🚩 Made-up features (functionality not described)
- 🚩 Assumed context (names, dates not mentioned)

**Validation Report:**
```markdown
### 🚨 Hallucinations Found: 3

1. **Epic - Technische Anforderungen**
   - **Invented:** "PostgreSQL 15.2 with TimescaleDB"
   - **Requirements Say:** "Database system (TBD)"
   - **Severity:** Medium
   - **Action:** Use generic description
```

### Iterativer Verbesserungsprozess

```
Generate → Validate → Fix → Re-Validate → ✅
```

User kann:
1. Validierungs-Report reviewen
2. Betroffene Epics/Stories neu generieren (mit Subagents)
3. Erneut validieren
4. Bei Status PASSED → Jira Import

## Subagent-Konfiguration

### Anatomy eines Subagents

```markdown
---
name: epic-generator
description: Short description of when to use this agent
tools: Read, Write, Grep  # Only needed tools
model: sonnet  # haiku for simple tasks, sonnet for complex
---

# Detailed System Prompt

You are a specialized agent for...

## Your Role
...

## Process
1. Step by step instructions
2. Quality checks
3. Output format

## Critical Rules
- Anti-hallucination rules
- Quality criteria
- Error handling

## Success Criteria
Clear, measurable criteria
```

### Best Practices

1. **Focused Scope**
   - One clear responsibility
   - Not "do everything"

2. **Minimal Tools**
   - Only grant necessary tools
   - epic-generator: Read, Write, Grep (no Bash!)

3. **Explicit Instructions**
   - Step-by-step process
   - Quality checks
   - Output format

4. **Anti-Hallucination**
   - Explicit rules
   - Examples of what NOT to do
   - Validation steps

5. **Testable Success Criteria**
   - Checkbox-style criteria
   - Measurable outcomes

## Vorteile dieser Architektur

### ✅ Performance
- 75-90% Zeitersparnis durch Parallelität
- Skaliert linear mit Anzahl Epics

### ✅ Context-Effizienz
- Jeder Subagent arbeitet mit <10% des Gesamt-Contexts
- Keine Context-Window Probleme bei großen Dokumenten

### ✅ Qualität
- Spezialisierte Agents für spezifische Aufgaben
- Fokussierte Quality Checks
- Dedizierter Validierungs-Agent

### ✅ Fehler-Isolation
- Fehler in einem Epic beeinflussen andere nicht
- Granulare Retry-Möglichkeit

### ✅ Transparenz
- Jeder Subagent gibt Zusammenfassung zurück
- Detaillierte Validierungs-Reports
- Nachvollziehbare Entscheidungen

### ✅ Wartbarkeit
- Subagent-Definitionen in .claude/agents/
- Versionierbar mit Git
- Team kann Agents erweitern/anpassen

## Erweitbarkeit

### Weitere potenzielle Subagents:

1. **test-generator**
   - Generiert E2E-Tests aus Stories
   - Input: story.md
   - Output: test-specs.md

2. **documentation-generator**
   - Erstellt Tech-Docs aus Epics
   - Input: epic.md, stories
   - Output: technical-documentation.md

3. **jira-importer**
   - Importiert Epics/Stories in Jira
   - Input: epic.md, stories
   - Output: Jira Ticket IDs

4. **dependency-analyzer**
   - Analysiert und visualisiert Dependencies
   - Input: Alle Epics
   - Output: Dependency-Graph

5. **estimation-validator**
   - Validiert Story Point Schätzungen
   - Input: Stories mit SP
   - Output: Validierungs-Report

## Fazit

Die Subagent-Architektur transformiert einen linearen, zeitintensiven Prozess in einen hochparallelen, skalierbaren Workflow.

**Schlüssel zum Erfolg:**
1. Fork + Gather Pattern für Parallelität
2. Context-Engineering durch Isolation
3. Strikte Anti-Halluzination Rules
4. Dedizierte Validierung

**Ergebnis:**
- 75-90% Zeitersparnis
- Höhere Qualität durch Spezialisierung
- Skalierbar für beliebige Dokumentgrößen
- Validierte, halluzinationsfreie Artefakte

---

**Version:** 1.0
**Letzte Aktualisierung:** November 2025
