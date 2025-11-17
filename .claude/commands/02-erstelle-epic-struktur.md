# Erstelle Epic-Struktur

## Ziel
Transformiere Themencluster in Epic-Struktur mit Metadaten.

## Voraussetzung
- `/01-analysiere-anforderungsdokument` wurde ausgeführt
- `epics-clusters.json` existiert

## Aufgabe

1. **Lade Cluster-Daten**
   - Lies `epics-clusters.json`

2. **Epic-Mapping erstellen**
   - Transformiere jeden Cluster in Epic-Metadaten
   - Priorisiere nach Abhängigkeiten, Business Value, Risiko
   - Ordne in Phasen ein (Foundation, Core, Enhancement)

3. **Erstelle `epics-structure.json`**
   ```json
   {
     "project_name": "Website Relaunch",
     "total_epics": 10,
     "phases": {...},
     "epics": [
       {
         "epic_id": "EPIC-001",
         "epic_name": "CMS Migration",
         "sanitized_folder_name": "epic-001-cms-migration",
         "priority": "Critical",
         "estimated_story_points": 40,
         "estimated_stories": 8,
         "dependencies": ["EPIC-002"],
         "phase": "Phase 1",
         "labels": ["cms", "migration"]
       }
     ]
   }
   ```

4. **User-Review**
   - Zeige Tabelle: Epic-ID | Name | Priorität | Phase | Story Points
   - Frage nach Anpassungen

## Naming Convention
- Format: `epic-XXX-kurzer-name`
- Lowercase, Bindestriche, keine Sonderzeichen

## Output
- `epics-structure.json`
- Konsolenausgabe: Epic-Tabelle
