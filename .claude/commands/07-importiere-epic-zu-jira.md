# Importiere Epic zu Jira

## Ziel
Importiert EIN Epic mit allen Stories zu Jira.

## Voraussetzung
- Epic-Ordner mit `epic.md` und `story-XX.md` existiert
- Jira MCP Tool ist konfiguriert

## Aufgabe

1. **Epic-Auswahl**
   - Liste verfügbare Epics aus `epics/`
   - Zeige Status (bereits importiert oder nicht)
   - User wählt Epic aus

2. **Jira-Konfiguration**
   - Falls nicht vorhanden, erstelle `.jira-config.json`:
     - Project Key
     - Base URL
     - Epic/Story Issue Types
   - Zeige Konfiguration zur Bestätigung

3. **Starte jira-importer Subagent**
   ```
   Importiere Epic {epic_key} zu Jira:
   - Epic-Ordner: epics/{epic_folder}
   - Jira-Config: .jira-config.json

   Erstelle:
   1. Jira Epic
   2. Alle Jira Stories mit Epic Link
   3. Story-Abhängigkeiten als Links
   4. Mapping: epics/{epic_folder}/jira-mapping.json
   ```

4. **Zeige Ergebnis**
   ```
   ✅ Epic: {jira_key} ({url})
   ✅ Stories: {count} importiert
   🔗 Abhängigkeiten: {count}
   ```

## Output
- `epics/{epic_folder}/jira-mapping.json`
- Konsolenausgabe: Jira Keys und URLs
