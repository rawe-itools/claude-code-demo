# Analysiere Anforderungsdokument

## Ziel
Identifiziere logische Themencluster aus dem Anforderungsdokument.

## Aufgabe

1. **Anforderungsdokument laden**
   - Frage User nach Pfad (Standard: `Anforderungen/Website-Relaunch.md`)

2. **Extrahiere Struktur**
   - Lies H1/H2/H3 Überschriften
   - Erstelle hierarchische Übersicht

3. **Identifiziere Themencluster**
   - Gruppiere verwandte Anforderungen
   - Basierend auf: Fachliche/Technische Zusammengehörigkeit, Projektphasen

4. **Erstelle `epics-clusters.json`**
   ```json
   {
     "document_path": "Pfad/zum/Dokument.md",
     "analyzed_at": "2025-11-17",
     "total_sections": 12,
     "clusters": [
       {
         "cluster_id": "cluster-01",
         "cluster_name": "CMS Migration",
         "description": "CMS-Wechsel von Typo3 zu FirstSpirit",
         "related_sections": ["2. CMS", "2.3 Module"],
         "estimated_complexity": "hoch",
         "key_requirements": [...]
       }
     ]
   }
   ```

## Output
- `epics-clusters.json`
- Konsolenausgabe: Anzahl Cluster und Namen
