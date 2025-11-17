# Importiere alle Epics zu Jira

## Ziel
Importiert ALLE Epics parallel zu Jira.

## Voraussetzung
- `/04-generiere-epics` wurde ausgeführt
- Jira MCP Tool ist konfiguriert
- **WICHTIG: User hat das Jira Projekt bestätigt**

## Aufgabe

1. **Scanne Epics**
   - Liste alle Epics
   - Kategorisiere: Bereit | Bereits importiert | Validierungs-Warnings

2. **User-Approval erforderlich**
   ```
   ⚠️  JIRA-IMPORT VORBEREITEN

   Folgende Epics werden importiert:
   - EPIC-001: CMS Migration (8 Stories, 40 SP)
   - EPIC-002: Volltextsuche (5 Stories, 25 SP)
   ...

   Jira Projekt: {project_key}
   Jira URL: {base_url}

   Gesamt: {epic_count} Epics, {story_count} Stories

   WICHTIG: Dieser Vorgang erstellt {story_count} Tickets in Jira!

   Fortfahren? (ja/nein)
   ```

   **Ohne User-Bestätigung NICHT fortfahren!**

3. **Nach Approval: User-Auswahl**
   ```
   Was importieren?
   1. Alle bereiten Epics ({count})
   2. Spezifische Epics auswählen
   3. Abbrechen
   ```

4. **Starte jira-importer Subagents**
   - PARALLEL: Ein Subagent pro Epic
   - **Batch-Größe: Maximal 4 Epics**
   - Nutze Task-Tool für jeden Epic
   - Bei mehr Epics: In Batches aufteilen

5. **Sammle Ergebnisse**
   - Erstelle `jira-import-summary.json`
   - Zeige Zusammenfassung:
   ```
   ✅ {count} Epics importiert
   📊 {total_stories} Stories, {total_sp} SP
   ⏱️ Batches: {batch_count}
   ```

## Output
- `epics/*/jira-mapping.json`
- `jira-import-summary.json`
