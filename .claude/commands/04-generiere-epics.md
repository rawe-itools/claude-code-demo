# Generiere Epics und Stories

## Ziel
Erstelle vollständige Epics mit allen Stories basierend auf der Epic-Struktur.

## Voraussetzung
- `/02-erstelle-epic-struktur` wurde ausgeführt
- Datei `epics-structure.json` existiert
- Epic-Template: `ticket-templates/epic.template.md`
- Story-Template: `ticket-templates/story.template.md`
- Anforderungsdokument ist verfügbar

## WICHTIG: Parallelitätslimit
- **Maximal 4 Epics gleichzeitig**
- Bei mehr als 4 Epics: In Batches aufteilen
- Beispiel: 10 Epics → Batch 1 (4), Batch 2 (4), Batch 3 (2)

## Aufgabe

1. **Lade Epic-Struktur**
   - Lies `epics-structure.json`
   - Zeige User Übersicht der zu generierenden Epics
   - Berechne Anzahl Batches (max 4 pro Batch)

2. **Starte Epic-Story-Generator (in Batches)**

   Für jedes Batch:
   - Erstelle Epic-Ordner: `epics/{sanitized_folder_name}/`
   - Starte MAXIMAL 4 Subagents parallel
   - Jeder Subagent erstellt:
     - `epic.md`
     - Alle `story-XX.md` Dateien (NUR fachliche Anforderungen, PO-Level)

   Nutze Task-Tool mit `epic-generator` Subagent:
   ```
   Generiere Epic und Stories für {epic_name}:
   - Epic-Struktur: epics-structure.json
   - Requirements: {requirements_path}
   - Output: epics/{epic_folder}/

   WICHTIG - Stories auf PO-Level:
   - NUR Anforderungen aus dem Anforderungsdokument
   - KEINE technischen Details (APIs, Datenmodelle, etc.)
   - KEINE Halluzinationen
   - Technische Details mit [TBD] markieren
   - Fokus: Was soll erreicht werden, nicht wie

   Erstelle:
   1. epic.md mit vollständigem Frontmatter
   2. Stories als story-XX.md (fachlich, PO-Level)
   3. Aktualisiere epic.md mit Story-Liste
   ```

3. **Sammle Ergebnisse pro Batch**
   - Warte bis Batch komplett ist
   - Validiere dass epic.md und story-XX.md erstellt wurden
   - Zeige Batch-Zusammenfassung
   - Bei weiteren Batches: Nächsten Batch starten

4. **Gesamt-Zusammenfassung**
   ```
   ✅ EPIC-001: CMS Migration (epic.md + 8 Stories, 40 SP)
   ✅ EPIC-002: Volltextsuche (epic.md + 5 Stories, 25 SP)
   ...

   Batches: {batch_count}
   Gesamt: {epic_count} Epics, {story_count} Stories
   ```

5. **Erstelle README**
   - `epics/README.md` mit Epic-Übersicht

## Output
- `epics/{epic-folder}/epic.md`
- `epics/{epic-folder}/story-XX.md` (PO-Level, keine technischen Details)
- `epics/README.md`
