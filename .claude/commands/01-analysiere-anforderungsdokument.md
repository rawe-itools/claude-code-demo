# Analysiere Anforderungsdokument und identifiziere Themencluster

## Ziel
Erstelle eine kompakte Analyse eines Anforderungsdokuments und identifiziere logische Themencluster, die später zu Epics werden.

## Kontext-Engineering
Um den Context zu schonen, arbeite NICHT mit dem gesamten Dokument auf einmal. Nutze stattdessen:
1. Lies nur die Überschriften-Struktur (H1, H2, H3) des Dokuments
2. Erstelle eine Grobübersicht der Hauptthemen
3. Lies bei Bedarf einzelne relevante Abschnitte gezielt nach

## Aufgabe

1. **Identifiziere das Anforderungsdokument**
   - Frage den User nach dem Pfad zum Anforderungsdokument
   - Wenn bereits bekannt, nutze: `Anforderungen/Website-Relaunch.md`

2. **Extrahiere Struktur**
   - Lies das Dokument und extrahiere alle H1/H2/H3 Überschriften
   - Erstelle eine hierarchische Übersicht der Dokumentstruktur

3. **Identifiziere Themencluster**
   Gruppiere verwandte Anforderungen zu logischen Themenclustern basierend auf:
   - Fachliche Zusammengehörigkeit (z.B. alle CMS-bezogenen Anforderungen)
   - Technische Zusammengehörigkeit (z.B. alle API-Integrationen)
   - Projektphasen (z.B. Migration, Go-Live, Schulung)
   - Systemgrenzen (z.B. Frontend, Backend, Infrastruktur)

4. **Erstelle Cluster-Übersicht**
   Erstelle eine JSON-Datei: `epics-clusters.json` mit folgender Struktur:
   ```json
   {
     "document_path": "Pfad/zum/Dokument.md",
     "analyzed_at": "2025-11-17",
     "total_sections": 12,
     "clusters": [
       {
         "cluster_id": "cluster-01",
         "cluster_name": "CMS Migration und Setup",
         "description": "Alle Anforderungen bezüglich CMS-Wechsel von Typo3 zu FirstSpirit",
         "related_sections": ["2. Content Management System", "2.3 Redaktionelle Module"],
         "estimated_complexity": "hoch",
         "key_requirements": [
           "FirstSpirit Installation und Konfiguration",
           "Redaktionelle Module implementieren",
           "Workflow-Management"
         ]
       }
     ]
   }
   ```

5. **Qualitätskriterien**
   - Jeder Cluster sollte ein eigenständiges, abgeschlossenes Thema repräsentieren
   - Cluster sollten möglichst unabhängig voneinander sein (geringe Kopplung)
   - Pro Dokument: 5-15 Cluster (nicht zu granular, nicht zu grob)
   - Cluster-Namen sollten aussagekräftig und selbsterklärend sein

## Output
- Datei: `epics-clusters.json` im Projekt-Root
- Konsolenausgabe: Zusammenfassung mit Anzahl Cluster und deren Namen

## Wichtig
- Arbeite effizient mit dem Context - nicht das ganze Dokument auf einmal laden
- Bei sehr langen Dokumenten (>500 Zeilen): Nutze Grep/Glob für Überschriften-Extraktion
- Die Cluster sind noch KEINE finalen Epics - nur eine strukturierte Vorstufe
