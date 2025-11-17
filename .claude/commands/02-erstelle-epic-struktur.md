# Erstelle Epic-Struktur aus Themenclustern

## Ziel
Transformiere die identifizierten Themencluster in eine konkrete Epic-Struktur mit Metadaten und Priorisierung.

## Voraussetzung
- Command `/01-analysiere-anforderungsdokument` wurde ausgeführt
- Datei `epics-clusters.json` existiert

## Kontext-Engineering
- Arbeite NUR mit `epics-clusters.json` - NICHT mit dem Original-Anforderungsdokument
- Nur bei spezifischen Rückfragen: Lies gezielt einzelne Abschnitte des Originaldokuments nach

## Aufgabe

1. **Lade Cluster-Daten**
   - Lies `epics-clusters.json`
   - Validiere Struktur und Vollständigkeit

2. **Epic-Mapping erstellen**
   Transformiere jeden Cluster in Epic-Metadaten:
   ```json
   {
     "epic_id": "EPIC-001",
     "epic_name": "CMS Migration und Setup",
     "sanitized_folder_name": "epic-001-cms-migration-und-setup",
     "source_cluster_id": "cluster-01",
     "priority": "Critical|High|Medium|Low",
     "estimated_story_points": 40,
     "estimated_stories": 8,
     "dependencies": ["EPIC-002"],
     "phase": "Phase 1|Phase 2|Phase 3",
     "labels": ["cms", "migration", "backend"]
   }
   ```

3. **Priorisierung und Phasen**
   Ordne Epics in logische Phasen:
   - **Phase 1 - Foundation**: Infrastruktur, Basis-Setup, technische Voraussetzungen
   - **Phase 2 - Core Features**: Haupt-Funktionalitäten, Content-Migration
   - **Phase 3 - Enhancement**: Erweiterungen, Optimierungen, Schulungen

   Priorisiere nach:
   - Abhängigkeiten (was muss zuerst da sein?)
   - Business Value (was bringt den größten Nutzen?)
   - Risiko (was ist kritisch?)

4. **Abhängigkeiten identifizieren**
   - Welche Epics bauen aufeinander auf?
   - Welche können parallel laufen?
   - Markiere kritische Abhängigkeiten

5. **Erstelle Epic-Mapping Datei**
   Erstelle: `epics-structure.json`
   ```json
   {
     "project_name": "Website Relaunch",
     "created_at": "2025-11-17",
     "total_epics": 10,
     "phases": {
       "phase-1": {
         "name": "Foundation",
         "epics": ["EPIC-001", "EPIC-002"]
       },
       "phase-2": {
         "name": "Core Features",
         "epics": ["EPIC-003", "EPIC-004", "EPIC-005"]
       },
       "phase-3": {
         "name": "Enhancement",
         "epics": ["EPIC-006", "EPIC-007"]
       }
     },
     "epics": [
       { /* Epic-Metadaten wie oben */ }
     ]
   }
   ```

6. **User-Review**
   - Zeige dem User eine übersichtliche Tabelle aller Epics
   - Format: Epic-ID | Name | Priorität | Phase | Geschätzte Story Points
   - Frage ob Anpassungen gewünscht sind

## Naming Convention für Ordner
- Lowercase
- Leerzeichen → Bindestriche
- Sonderzeichen entfernen (ä→ae, ö→oe, ü→ue, ß→ss)
- Format: `epic-XXX-kurzer-beschreibender-name`
- Beispiel: `epic-001-cms-migration-und-setup`

## Output
- Datei: `epics-structure.json`
- Konsolenausgabe: Tabelle mit Epic-Übersicht

## Qualitätskriterien
- Jedes Epic hat eindeutige ID (EPIC-001 bis EPIC-999)
- Folder-Namen sind valid (keine Sonderzeichen, keine Leerzeichen)
- Abhängigkeiten sind logisch und vollständig
- Phasen sind ausbalanciert (nicht alle in Phase 1)
