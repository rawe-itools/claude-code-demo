# Generiere Epic-Dateien mit Frontmatter

## Ziel
Erstelle vollständige Epic-Dateien basierend auf der Epic-Struktur und dem Anforderungsdokument.

## Voraussetzung
- `/02-erstelle-epic-struktur` wurde ausgeführt
- Datei `epics-structure.json` existiert
- Epic-Template: `ticket-templates/epic.template.md`
- Original-Anforderungsdokument ist bekannt

## Kontext-Engineering
**PARALLELE VERARBEITUNG mit Subagents:**
- Nutze den `epic-generator` Subagent für JEDES Epic
- Starte ALLE Subagents PARALLEL (Fork + Gather Pattern)
- Jeder Subagent arbeitet unabhängig mit eigenem Context
- Maximale Performance durch Parallelität

## Aufgabe

### 1. Initialisierung

a) **Lade Epic-Struktur**
   - Lies `epics-structure.json`
   - Lies `epics-clusters.json` (für related_sections)
   - Validiere dass beide Dateien existieren

b) **Vorbereitung**
   - Erstelle Haupt-Ordner `epics/` falls nicht vorhanden
   - Zähle Anzahl der zu erstellenden Epics
   - Zeige User Übersicht:
     ```
     Gefundene Epics zur Generierung: {count}
     1. EPIC-001 - CMS Migration und Setup
     2. EPIC-002 - Volltextsuche Implementation
     ...
     ```

c) **User-Bestätigung**
   - Frage: "Alle {count} Epics parallel generieren?"
   - Optional: User kann spezifische Epics auswählen

### 2. Parallele Epic-Generierung mit Subagents

**WICHTIG: Starte ALLE epic-generator Subagents PARALLEL**

Für jedes Epic in `epics-structure.json`:

a) **Erstelle Epic-Ordner**
   - Pfad: `epics/{sanitized_folder_name}/`
   - Erstelle Ordner BEVOR Subagent startet

b) **Bereite Subagent-Input vor**

   Erstelle eine JSON-Datei pro Epic: `epics/{epic_folder}/.epic-input.json`
   ```json
   {
     "epic_id": "EPIC-001",
     "epic_name": "CMS Migration und Setup",
     "sanitized_folder_name": "epic-001-cms-migration-und-setup",
     "priority": "Critical",
     "estimated_story_points": 40,
     "labels": ["cms", "migration", "backend"],
     "related_sections": ["2. Content Management System", "2.1 CMS-Migration"],
     "dependencies": ["EPIC-002"],
     "key_requirements": ["FirstSpirit Installation", "Redaktionelle Module", "Workflow-Management"],
     "requirements_document_path": "Anforderungen/Website-Relaunch.md",
     "epic_template_path": "ticket-templates/epic.template.md",
     "output_path": "epics/epic-001-cms-migration-und-setup/epic.md"
   }
   ```

c) **Starte epic-generator Subagent**

   Nutze das Task-Tool um den Subagent zu starten:
   ```
   Task: epic-generator Subagent für {epic_name}

   Prompt:
   "Generiere ein vollständiges Epic basierend auf der Konfiguration in: epics/{epic_folder}/.epic-input.json

   Lies die Input-Datei und generiere das Epic gemäß deiner Instruktionen.

   Stelle sicher dass:
   - Alle Informationen aus dem Anforderungsdokument kommen (keine Halluzinationen)
   - Das Template vollständig ausgefüllt ist
   - Die Datei als epic.md im Epic-Ordner gespeichert wird

   Gib am Ende eine kurze Zusammenfassung zurück."

   Subagent: epic-generator
   ```

d) **Parallele Ausführung**
   - Starte ALLE Subagents in EINER Nachricht (parallel)
   - Nicht sequenziell - maximale Parallelität
   - Beispiel: Bei 10 Epics → 10 parallele Task-Aufrufe in einer Message

### 3. Sammle Ergebnisse

Nachdem alle Subagents fertig sind:

a) **Validiere Epic-Dateien**
   - Prüfe dass jeder Subagent seine epic.md erstellt hat
   - Liste erfolgreiche und fehlgeschlagene Generierungen

b) **Erstelle epics/README.md**
   ```markdown
   # Generated Epics

   **Generiert am:** {date}
   **Anzahl Epics:** {count}

   ## Epic-Übersicht

   | Epic ID | Epic Name | Priority | Story Points | Status |
   |---------|-----------|----------|--------------|--------|
   | EPIC-001 | [CMS Migration](./epic-001-cms-migration-und-setup/epic.md) | Critical | 40 | ✅ |
   | EPIC-002 | [Volltextsuche](./epic-002-volltextsuche/epic.md) | High | 25 | ✅ |
   ...

   ## Phasen-Übersicht

   ### Phase 1: Foundation
   - EPIC-001 - CMS Migration (40 SP)
   - EPIC-002 - Infrastruktur Setup (20 SP)

   ### Phase 2: Core Features
   - EPIC-003 - Volltextsuche (25 SP)
   ...

   **Gesamt Story Points:** {total}
   ```

c) **Cleanup**
   - Lösche `.epic-input.json` Dateien (optional, oder behalten für Dokumentation)

### 4. Zusammenfassung für User

Zeige Ergebnis:
```
✅ EPIC-GENERIERUNG ABGESCHLOSSEN

📊 Übersicht:
   Epics erstellt: {success_count}/{total_count}
   Gesamt Story Points: {total_sp}

📁 Epics-Verzeichnis: epics/
📄 Übersicht: epics/README.md

{Liste der erstellten Epics mit Links}

{Falls Fehler aufgetreten:}
⚠️  Fehlgeschlagen: {failed_count}
   - {epic_name}: {error_message}

Nächster Schritt: /05-generiere-stories
```

### 5. Performance-Metriken

Zeige Performance-Gewinn durch Parallelität:
```
⚡ Parallelität genutzt:
   {count} Epics parallel generiert
   Geschätzte Zeit sequenziell: ~{seq_time} Minuten
   Tatsächliche Zeit parallel: ~{parallel_time} Minuten
   Zeitersparnis: ~{savings}%
```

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
