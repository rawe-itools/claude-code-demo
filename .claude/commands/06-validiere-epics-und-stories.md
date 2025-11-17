# Validiere Epics und Stories

## Ziel
Validiere Epics und Stories gegen Anforderungen, erkenne Halluzinationen.

## Voraussetzung
- `/04-generiere-epics` wurde ausgeführt
- `epics/*/epic.md` und `epics/*/story-XX.md` existieren

## WICHTIG: Parallelitätslimit
- **Maximal 4 Validierungen gleichzeitig**
- Bei mehr als 4 Epics: In Batches aufteilen

## Aufgabe

1. **Liste Epics**
   - Scanne `epics/` Verzeichnis
   - Zeige User: Epic-ID, Name, Anzahl Stories
   - Berechne Anzahl Batches (max 4 pro Batch)

2. **Starte Validator-Subagents (in Batches)**

   Für jedes Batch:
   - MAXIMAL 4 Validator-Subagents parallel
   - Nutze Task-Tool:
   ```
   Validiere Epic {epic_key} gegen Requirements:
   - Epic-Ordner: epics/{epic_folder}
   - Requirements: {requirements_path}
   - Epics-Struktur: epics-structure.json

   Erstelle: epics/{epic_folder}/VALIDATION_REPORT.md
   ```

3. **Sammle Ergebnisse pro Batch**
   - Warte bis Batch komplett ist
   - Lies alle `VALIDATION_REPORT.md`
   - Bei weiteren Batches: Nächsten Batch starten

4. **Erstelle `VALIDATION_SUMMARY.md`**
   ```markdown
   # Gesamt-Validierungsbericht

   **Status:** ✅ PASSED | ⚠️ WARNINGS | ❌ FAILED
   **Epics mit Status PASSED:** {count}
   **Halluzinationen:** {count}

   | Epic | Status | Issues | Hallucinations |
   |------|--------|--------|----------------|
   | EPIC-001 | ✅ PASSED | 2 (Low) | 0 |
   | EPIC-002 | ⚠️ WARNINGS | 5 (2 High) | 1 |
   ```

## Output
- `VALIDATION_SUMMARY.md`
- `epics/*/VALIDATION_REPORT.md`
