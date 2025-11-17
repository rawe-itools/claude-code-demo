# Vollständiger Workflow

## Ziel
Führe den kompletten Workflow aus: Anforderungsdokument → Validierte Epics & Stories.

## Schritte

1. **Anforderungsdokument analysieren**
   - SlashCommand: `/01-analysiere-anforderungsdokument`
   - Output: `epics-clusters.json`

2. **Epic-Struktur erstellen**
   - SlashCommand: `/02-erstelle-epic-struktur`
   - Output: `epics-structure.json`
   - User-Review: Epic-Struktur bestätigen

3. **Epics und Stories generieren**
   - SlashCommand: `/04-generiere-epics`
   - Output: `epics/*/epic.md` und `epics/*/story-XX.md`

4. **Validierung**
   - SlashCommand: `/06-validiere-epics-und-stories`
   - Output: `VALIDATION_SUMMARY.md`

5. **Jira-Import** (optional)
   - Bei Status PASSED: `/08-importiere-alle-zu-jira`
   - Bei Warnings: `/07-importiere-epic-zu-jira` (einzeln)
