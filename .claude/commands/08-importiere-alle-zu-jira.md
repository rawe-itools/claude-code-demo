# Importiere alle Epics zu Jira (Parallel)

## Ziel
Importiert ALLE Epics mit ihren Stories zu Jira - parallel mit Subagents für maximale Performance.

## Voraussetzung
- `/05-generiere-stories` wurde für alle Epics ausgeführt
- Alle Epic-Ordner mit epic.md und story-XX.md existieren
- Jira MCP Tool ist konfiguriert und verfügbar
- Optional: `/06-validiere-epics-und-stories` wurde ausgeführt (empfohlen)
- `.jira-config.json` existiert (wird bei Bedarf erstellt)

## Warum parallel?

### Performance-Gewinn
- **Sequenziell:** 10 Epics × 2 min = 20 Minuten
- **Parallel:** 10 Epics gleichzeitig = 3 Minuten
- **Zeitersparnis: ~85%**

### Sicher durch Epic-Isolation
- Jeder Subagent importiert EIN Epic
- Epics sind unabhängig voneinander
- Epic → Stories Hierarchie bleibt intakt
- Bei Fehler in Epic A: Epic B-Z nicht betroffen

## Aufgabe

### 1. Initialisierung und Übersicht

a) **Scanne alle Epics**
   ```
   📊 JIRA-IMPORT: ALLE EPICS
   ===========================

   Gefundene Epics: {total_count}
   ```

b) **Kategorisiere Epics**
   ```
   ✅ Bereit zum Import ({ready_count}):
      - EPIC-001: CMS Migration (8 Stories, 40 SP)
      - EPIC-003: API Integration (6 Stories, 28 SP)
      - EPIC-005: Deployment Setup (4 Stories, 13 SP)

   ⏭️  Bereits importiert ({imported_count}):
      - EPIC-002: Volltextsuche (PROJ-123)
      - EPIC-004: Content Migration (PROJ-145)

   ⚠️  Validierungs-Warnings ({warning_count}):
      - EPIC-006: Testing Strategy (2 Warnings)

   ❌ Validierungs-Failures ({failed_count}):
      - EPIC-007: Performance Optimization (3 Critical Issues)
   ```

c) **User-Entscheidung**
   ```
   Was möchten Sie importieren?

   1. Alle bereiten Epics ({ready_count}) - EMPFOHLEN
   2. Alle inkl. Warnings ({ready_count + warning_count})
   3. Alle inkl. Failures ({ready_count + warning_count + failed_count}) - NICHT EMPFOHLEN
   4. Spezifische Epics auswählen
   5. Abbrechen

   Ihre Wahl: (1/2/3/4/5)
   ```

### 2. Jira-Konfiguration validieren

```
🔧 Jira-Konfiguration:

Project Key: {project_key}
Jira Instance: {base_url}
Epic Issue Type: {epic_type}
Story Issue Type: {story_type}

Verbindung testen... ✅ Erfolgreich

Berechtigungen prüfen...
   ✅ Create Issues
   ✅ Link Issues
   ✅ Edit Issues

Konfiguration bestätigen? (ja/bearbeiten)
```

Falls "bearbeiten": Siehe `/07-importiere-epic-zu-jira`

### 3. Import-Planung erstellen

a) **Erstelle Import-Plan**
   ```
   📋 Import-Plan erstellen...

   Zu importieren:
   - Epics: {epic_count}
   - Stories (gesamt): {story_count}
   - Story Points (gesamt): {total_sp}
   - Abhängigkeiten: {dependency_count}

   Batch-Größe: {batch_size} Epics parallel
   Geschätzte Dauer: ~{estimated_duration} Minuten

   Plan bestätigen? (ja/nein)
   ```

b) **Bestimme Batch-Größe**
   - **Klein (1-5 Epics):** Wenige Epics → Alle parallel
   - **Mittel (6-15 Epics):** Batches von 5-8 Epics
   - **Groß (16+ Epics):** Batches von 10 Epics

   Grund: Rate Limiting, Übersichtlichkeit

c) **Sortierung beachten**
   Sortiere Epics nach:
   1. Abhängigkeiten (Epics ohne Dependencies zuerst)
   2. Phase (Phase 1 vor Phase 2)
   3. Priorität (Critical vor Low)

### 4. Paralleler Import mit Subagents

**WICHTIG:** Starte ALLE jira-importer Subagents eines Batches PARALLEL

a) **Bereite Inputs vor**
   Für jedes Epic, erstelle: `epics/{epic_folder}/.jira-import-config.json`

b) **Starte alle Subagents parallel**
   ```
   🚀 Starte parallelen Jira-Import

   Batch 1 ({batch_size} Epics):
   ⏳ EPIC-001: CMS Migration
   ⏳ EPIC-003: API Integration
   ⏳ EPIC-005: Deployment Setup
   ⏳ EPIC-008: Documentation
   ⏳ EPIC-009: Training

   Bitte warten...
   ```

   **EINE Message mit ALLEN Task-Tool Aufrufen:**
   ```
   Task 1: Jira-Import für EPIC-001
   Subagent: jira-importer

   Task 2: Jira-Import für EPIC-003
   Subagent: jira-importer

   Task 3: Jira-Import für EPIC-005
   Subagent: jira-importer

   ...
   ```

c) **Live-Progress (während Import läuft)**
   ```
   📊 Import-Fortschritt: Batch 1/2

   ✅ EPIC-001: CMS Migration → PROJ-123 (8 Stories importiert)
   🔄 EPIC-003: API Integration (3/6 Stories...)
   ⏳ EPIC-005: Deployment Setup (wartet)
   ⏳ EPIC-008: Documentation (wartet)
   ⏳ EPIC-009: Training (wartet)

   Fortschritt: 1/5 Epics abgeschlossen
   ```

### 5. Ergebnisse sammeln und aggregieren

a) **Sammle alle Subagent-Ergebnisse**
   - Warte bis alle Subagents eines Batches fertig sind
   - Lies alle `jira-mapping.json` Dateien
   - Aggregiere Erfolge und Fehler

b) **Erstelle Batch-Zusammenfassung**
   ```
   ✅ BATCH 1 ABGESCHLOSSEN (5/5 Epics)

   ✅ Erfolgreich ({success_count}):
      EPIC-001 → PROJ-123 (8 Stories, 40 SP)
      EPIC-003 → PROJ-125 (6 Stories, 28 SP)
      EPIC-005 → PROJ-131 (4 Stories, 13 SP)
      EPIC-008 → PROJ-135 (3 Stories, 8 SP)
      EPIC-009 → PROJ-138 (5 Stories, 20 SP)

   Gesamt: 26 Stories, 109 SP importiert
   Dauer: 2 Min 34 Sek

   {Falls weitere Batches:}
   Weiter mit Batch 2? (ja/nein/pausieren)
   ```

c) **Bei Fehlern**
   ```
   ⚠️  BATCH 1 MIT PROBLEMEN (3/5 Epics erfolgreich)

   ✅ Erfolgreich (3):
      {Liste}

   ❌ Fehlgeschlagen (2):
      EPIC-006 → Fehler: {error_message}
      EPIC-007 → Fehler: {error_message}

   Optionen für fehlgeschlagene Epics:
   1. Wiederholen (nur fehlgeschlagene)
   2. Überspringen
   3. Abbrechen (verbleibende Batches nicht ausführen)

   Ihre Wahl: (1/2/3)
   ```

### 6. Finale Zusammenfassung

Nach allen Batches:

```
🎉 JIRA-IMPORT ABGESCHLOSSEN
=============================

📊 Statistik:
   Epics importiert: {success_count}/{total_count}
   Stories importiert: {total_stories}
   Story Points: {total_sp}
   Abhängigkeiten verknüpft: {total_dependencies}

✅ Erfolgreiche Epics ({success_count}):
   {Epic-ID} → {Jira-Key} - {Name} ({Stories} Stories, {SP} SP)
   ...

{Falls Fehler:}
❌ Fehlgeschlagene Epics ({failed_count}):
   {Epic-ID} - {Error-Message}
   ...

⏱️  Performance:
   Gesamt-Dauer: {total_duration}
   Durchschnitt pro Epic: {avg_duration}
   Zeitersparnis durch Parallelität: ~{savings}%

📁 Jira-Mappings: epics/*/jira-mapping.json
📄 Import-Report: jira-import-summary.json
```

### 7. Import-Report erstellen

Erstelle: `jira-import-summary.json`
```json
{
  "import_date": "2025-11-17T19:30:00Z",
  "total_epics": 10,
  "successful_epics": 9,
  "failed_epics": 1,
  "total_stories": 58,
  "total_story_points": 320,
  "total_dependencies": 15,
  "duration_seconds": 185,
  "jira_config": {
    "project_key": "WEB",
    "base_url": "https://acme.atlassian.net"
  },
  "epics": [
    {
      "epic_id": "EPIC-001",
      "epic_name": "CMS Migration und Setup",
      "local_folder": "epic-001-cms-migration-und-setup",
      "jira_key": "WEB-123",
      "jira_url": "https://acme.atlassian.net/browse/WEB-123",
      "stories_imported": 8,
      "story_points": 40,
      "status": "success",
      "imported_at": "2025-11-17T19:25:12Z"
    },
    {
      "epic_id": "EPIC-002",
      "epic_name": "Volltextsuche",
      "status": "skipped",
      "reason": "Already imported"
    },
    {
      "epic_id": "EPIC-007",
      "epic_name": "Performance Optimization",
      "status": "failed",
      "error": "Validation failures - critical issues detected",
      "imported_at": null
    }
  ],
  "next_steps": [
    "Review imported Epics in Jira",
    "Assign Stories to Sprints",
    "Configure Board views",
    "Retry failed Epic: EPIC-007"
  ]
}
```

### 8. Post-Import Aktionen

a) **Jira Board Setup (optional)**
   ```
   🎯 Möchten Sie Jira Board-Setup durchführen?

   Dies umfasst:
   - Stories dem aktuellen Sprint zuweisen
   - Board-Filter konfigurieren
   - Quick Filters erstellen
   - Swimlanes nach Epic organisieren

   (ja/nein/später)
   ```

b) **Team-Benachrichtigung (optional)**
   ```
   📧 Team über Import benachrichtigen?

   Erstellt:
   - Kommentar in jedem Epic mit Import-Info
   - Zusammenfassung für Slack/Teams
   - Email-Template für Stakeholder

   (ja/nein)
   ```

c) **Cleanup**
   ```
   🧹 Aufräumen...

   Entferne temporäre Dateien:
   - .jira-import-config.json (alle Epics)

   Behalte permanente Dateien:
   - jira-mapping.json (alle Epics)
   - jira-import-summary.json

   ✅ Cleanup abgeschlossen
   ```

## Batch-Strategien

### Strategie 1: Konservativ (empfohlen)
```
Batch-Größe: 5 Epics
Pausen: 10 Sekunden zwischen Batches
Geeignet für: Erste Nutzung, große Projekte
```

### Strategie 2: Aggressiv
```
Batch-Größe: 10 Epics
Pausen: Keine
Geeignet für: Kleine Projekte, gute Jira-Performance
```

### Strategie 3: Single-Threaded
```
Batch-Größe: 1 Epic (sequenziell)
Geeignet für: Debugging, Rate-Limit Probleme
```

User kann Strategie wählen:
```
⚙️  Batch-Strategie wählen:

1. Konservativ - 5 Epics parallel (empfohlen)
2. Aggressiv - 10 Epics parallel (schneller, mehr Last)
3. Sequenziell - 1 Epic nach dem anderen (langsam, sicher)

Ihre Wahl: (1/2/3)
```

## Fehlerbehandlung

### Rate Limiting
```
⚠️  Jira Rate Limit erreicht!

Warte 60 Sekunden...
[Fortschrittsbalken]

Automatische Wiederaufnahme in 5... 4... 3... 2... 1...
```

### Netzwerk-Fehler
```
❌ Netzwerk-Fehler während Import

Betroffener Batch: Batch 2 (Epics 6-10)
Erfolgreich in diesem Batch: 2/5

Optionen:
1. Batch wiederholen (nur fehlgeschlagene Epics)
2. Nächsten Batch versuchen
3. Abbrechen und Status speichern (Resume später möglich)

Ihre Wahl: (1/2/3)
```

### Unvollständiger Import
```
⚠️  Import wurde unterbrochen!

Status gespeichert in: .jira-import-state.json

Beim nächsten Aufruf von /08-importiere-alle-zu-jira
können Sie an dieser Stelle fortfahren.

Bereits importiert: {count} Epics
Verbleibend: {remaining} Epics
```

## Import-Resume

Falls unterbrochen, beim nächsten Aufruf:
```
🔄 IMPORT FORTSETZEN?
=====================

Letzter Import: {date}
Status: Unterbrochen nach Batch {batch_number}

Bereits importiert ({count}):
   {Liste der Epics}

Verbleibend ({count}):
   {Liste der Epics}

Möchten Sie:
1. An dieser Stelle fortfahren
2. Von vorne beginnen (überschreibt bisherige Imports!)
3. Abbrechen

Empfehlung: Option 1 (Fortfahren)

Ihre Wahl: (1/2/3)
```

## Performance-Optimierungen

### 1. Batch-Parallelität
```
Batch 1 (5 Epics) → Parallel
   ↓ (warten bis alle fertig)
Batch 2 (5 Epics) → Parallel
   ↓
Batch 3 (5 Epics) → Parallel
```

### 2. Pre-Validation Caching
```
🚀 Performance-Boost: Pre-Validation

Prüfe alle Epics vorab:
- Validierungs-Status
- Story-Counts
- Jira-Duplikate

Cached Daten werden genutzt für schnelleren Import.
```

### 3. Connection Pooling
```
Jira-Verbindungen werden wiederverwendet
anstatt für jedes Epic neu aufzubauen.

Geschätzte Zeitersparnis: 15-20%
```

## Vergleich: Einzeln vs. Batch

```
📊 PERFORMANCE-VERGLEICH
========================

Szenario: 10 Epics, 58 Stories

Sequenziell (/07 für jedes Epic):
   10 × 2 Min = 20 Minuten
   + User-Interaktion: ~5 Minuten
   = 25 Minuten Gesamt

Parallel (/08 alle auf einmal):
   2 Batches × 2 Min = 4 Minuten
   + Setup: ~1 Minute
   = 5 Minuten Gesamt

Zeitersparnis: 80%
```

## Output

- Dateien: `epics/*/jira-mapping.json` - Pro Epic
- Datei: `jira-import-summary.json` - Gesamt-Report
- Optional: `.jira-import-state.json` - Resume-State
- Konsolenausgabe: Detaillierte Batch-Zusammenfassungen

## Qualitätskriterien

Ein erfolgreicher Massen-Import bedeutet:
- ✅ Mindestens 90% der Epics erfolgreich importiert
- ✅ Alle Epic-Story Hierarchien korrekt
- ✅ Story-Abhängigkeiten als Links erstellt
- ✅ Mapping-Dateien für alle erfolgreichen Epics
- ✅ Import-Summary vollständig
- ✅ Bei Fehlern: Klare Dokumentation und Recovery-Optionen

## Wichtig

### Nicht unterbrechen während eines Batches!
- Warte bis Batch komplett ist
- Dann kann sicher pausiert werden
- Resume-State wird gespeichert

### User-Review empfohlen
Nach jedem Batch kurz in Jira kontrollieren:
- Epics korrekt angelegt?
- Stories dem Epic zugeordnet?
- Alles sieht gut aus?

Dann nächsten Batch starten.

---

**Version:** 1.0
**Letzte Aktualisierung:** November 2025
