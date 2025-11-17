# Generiere Epics und Stories

## Ziel
Erstelle vollständige Epics mit allen Stories basierend auf der Epic-Struktur.

## Voraussetzung
- `/02-erstelle-epic-struktur` wurde ausgeführt
- Datei `epics-structure.json` existiert
- Epic-Template: `ticket-templates/epic.template.md`
- Story-Template: `ticket-templates/story.template.md`
- Anforderungsdokument ist verfügbar

## Aufgabe

1. **Lade Epic-Struktur**
   - Lies `epics-structure.json`
   - Zeige User Übersicht der zu generierenden Epics

2. **Starte Epic-Story-Generator pro Epic**
   - Erstelle Epic-Ordner: `epics/{sanitized_folder_name}/`
   - Starte EINEN Subagent pro Epic
   - Jeder Subagent erstellt:
     - `epic.md`
     - Alle `story-XX.md` Dateien

   Nutze Task-Tool mit `epic-generator` Subagent:
   ```
   Generiere Epic und alle Stories für {epic_name}:
   - Epic-Struktur: epics-structure.json
   - Requirements: {requirements_path}
   - Epic-Template: ticket-templates/epic.template.md
   - Story-Template: ticket-templates/story.template.md
   - Output: epics/{epic_folder}/

   Erstelle:
   1. epic.md mit vollständigem Frontmatter
   2. Alle Stories als story-XX.md
   3. Aktualisiere epic.md mit Story-Liste
   ```

3. **Sammle Ergebnisse**
   - Validiere dass epic.md und story-XX.md erstellt wurden
   - Zeige Zusammenfassung:
     ```
     ✅ EPIC-001: CMS Migration (epic.md + 8 Stories, 40 SP)
     ✅ EPIC-002: Volltextsuche (epic.md + 5 Stories, 25 SP)
     ...
     ```

4. **Erstelle README**
   - `epics/README.md` mit Epic-Übersicht

## Output
- `epics/{epic-folder}/epic.md`
- `epics/{epic-folder}/story-XX.md`
- `epics/README.md`
