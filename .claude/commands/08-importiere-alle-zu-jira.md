# Importiere alle Epics zu Jira

## Ziel
Importiert ALLE Epics parallel zu Jira.

## Voraussetzung
- `/04-generiere-epics` wurde ausgeführt
- Jira MCP Tool ist konfiguriert
- IMPORTANT: User hat das Jira Projekt bestätigt

## Aufgabe

1. **Scanne Epics**
   - Liste alle Epics
   - Kategorisiere: Bereit | Bereits importiert | Validierungs-Warnings

2. **User-Auswahl**
   ```
   Was importieren?
   1. Alle bereiten Epics ({count})
   2. Spezifische Epics
   3. Abbrechen
   ```

3. **Starte jira-importer Subagents**
   - PARALLEL: Ein Subagent pro Epic
   - Batch-Größe: 5-10 Epics
   - Nutze Task-Tool für jeden Epic

4. **Sammle Ergebnisse**
   - Erstelle `jira-import-summary.json`
   - Zeige Zusammenfassung:
   ```
   ✅ {count} Epics importiert
   📊 {total_stories} Stories, {total_sp} SP
   ⏱️ Zeitersparnis: ~{savings}%
   ```

## Output
- `epics/*/jira-mapping.json`
- `jira-import-summary.json`
