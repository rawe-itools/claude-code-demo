# Generiere User Stories für ein Epic

## Ziel
Erstelle detaillierte User Stories basierend auf einem spezifischen Epic und speichere sie im entsprechenden Epic-Ordner.

## Voraussetzung
- `/04-generiere-epics` wurde ausgeführt
- Epic-Ordner existieren unter `epics/`
- Story-Template: `ticket-templates/story.template.md`
- Original-Anforderungsdokument ist verfügbar

## Kontext-Engineering
**KRITISCH - Story-für-Story Vorgehen:**
1. User wählt EIN Epic aus
2. Lies NUR das entsprechende `epic.md`
3. Lies NUR die relevanten Abschnitte aus dem Anforderungsdokument
4. Generiere Stories einzeln oder in kleinen Batches (3-5 Stories)
5. NICHT alle Stories auf einmal bei großen Epics

## Aufgabe

1. **Epic-Auswahl**
   - Liste verfügbare Epics auf (aus `epics/` Ordner)
   - User wählt Epic aus ODER gibt Epic-ID an
   - Validiere dass Epic existiert

2. **Epic-Analyse**
   - Lies `epic.md` des gewählten Epics
   - Extrahiere:
     - Umfang (In Scope Items)
     - Akzeptanzkriterien
     - Technische Anforderungen
     - Geschätzte Anzahl Stories (aus `epics-structure.json`)

3. **Story-Identifikation**
   Identifiziere einzelne User Stories basierend auf:
   - **Funktionale Anforderungen**: Jede größere Funktionalität = Story
   - **Technische Tasks**: Setup, Konfiguration, Migration = technische Story
   - **Nicht-funktionale Anforderungen**: Performance, Security = Story
   - **Story-Größe**: Jede Story sollte in 1-3 Tagen umsetzbar sein
   - **Unabhängigkeit**: Stories sollten möglichst unabhängig sein

4. **Story-Planung erstellen**
   Erstelle erst eine Übersicht: `epics/{epic-folder}/stories-plan.json`
   ```json
   {
     "epic_key": "EPIC-001",
     "epic_name": "CMS Migration und Setup",
     "total_stories": 8,
     "stories": [
       {
         "story_id": "story-01",
         "title": "FirstSpirit CMS Installation und Basis-Konfiguration",
         "story_type": "technical|feature|bug|spike",
         "priority": "Critical|High|Medium|Low",
         "estimated_story_points": 5,
         "dependencies": []
       },
       {
         "story_id": "story-02",
         "title": "Benutzer- und Rechteverwaltung implementieren",
         "story_type": "feature",
         "priority": "High",
         "estimated_story_points": 3,
         "dependencies": ["story-01"]
       }
     ]
   }
   ```

5. **User-Review der Story-Planung**
   - Zeige dem User die Story-Liste
   - Frage ob Anpassungen gewünscht sind
   - Bei Bedarf: Stories splitten, mergen oder anpassen

6. **Story-Generierung**
   Für jede Story in der Planung:

   a) **Lade Story-Template**
      - Template: `ticket-templates/story.template.md`

   b) **Fülle Frontmatter**
      ```yaml
      title: "Story-Titel aus der Planung"
      story_key: "EPIC-001-S01"
      epic_key: "EPIC-001"
      story_points: 5
      priority: "High"
      assignee: ""
      labels: ["cms", "setup", "backend"]
      ```

   c) **User Story Formulierung**
      ```
      **Als** [Redakteur/Administrator/Endbenutzer/Entwickler]
      **möchte ich** [konkrete Funktionalität]
      **damit** [geschäftlicher/technischer Nutzen]
      ```
      - Identifiziere die richtige Persona
      - Formuliere klar und spezifisch
      - Fokus auf "Warum" nicht nur "Was"

   d) **Beschreibung**
      - Detaillierte Beschreibung der Implementierung
      - Technische Details aus Epic und Anforderungsdokument
      - Kontext und Hintergrundinformationen

   e) **Akzeptanzkriterien (Given-When-Then)**
      - Mindestens 3-5 testbare Kriterien
      - Format: **Given** [Kontext] **When** [Aktion] **Then** [Ergebnis]
      - Decken funktionale und nicht-funktionale Anforderungen ab

   f) **Technische Details**
      - **Betroffene Komponenten**: Frontend/Backend/API/Datenbank
      - **Technischer Ansatz**: Wie soll implementiert werden?
      - **API-Endpoints**: Falls relevant (mit Beispielen)
      - **Datenmodell-Änderungen**: Falls relevant

   g) **Design & UI/UX**
      - Referenz zu Design-Dokumenten (falls vorhanden)
      - Beschreibung der Benutzeroberfläche
      - Interaktionslogik

   h) **Abhängigkeiten**
      - Aus `dependencies` in der Story-Planung
      - Externe Abhängigkeiten (APIs, Systeme)

   i) **Test-Strategie**
      - Unit Tests: Was muss getestet werden?
      - Integration Tests: Welche Integrationen?
      - E2E Tests: Welche User-Flows?
      - Manuelle Tests: Spezifische Test-Szenarien

   j) **Subtasks**
      - Breche Story in 3-8 konkrete Subtasks herunter
      - Jeder Subtask = 0.5-4 Stunden Arbeit
      - Beispiele:
        - "Datenbank-Migration Script erstellen"
        - "API-Endpoint implementieren"
        - "Unit Tests schreiben"
        - "Dokumentation aktualisieren"

7. **Speichere Story**
   - Datei: `epics/{epic-folder}/story-{XX}.md`
   - XX = fortlaufende Nummer (01, 02, 03, ...)
   - Encoding: UTF-8

8. **Batch-Verarbeitung**
   - Bei vielen Stories (>10): Verarbeite in Batches von 5 Stories
   - Zeige Fortschritt: "Story 5/15 erstellt..."
   - Nach jedem Batch: User fragen ob weitermachen

9. **Aktualisiere Epic**
   Nach Story-Erstellung:
   - Füge am Ende von `epic.md` eine Liste aller Stories hinzu:
     ```markdown
     ## Stories

     - [EPIC-001-S01](./story-01.md) - FirstSpirit Installation und Konfiguration (5 SP)
     - [EPIC-001-S02](./story-02.md) - Benutzer- und Rechteverwaltung (3 SP)
     ```

## Story-Größenrichtlinien
- **Small (1-3 SP)**: Einfache Features, Konfiguration, kleinere Änderungen
- **Medium (5-8 SP)**: Standard Features, moderate Komplexität
- **Large (13+ SP)**: Komplex → MUSS gesplittet werden in kleinere Stories

## Story-Typen
- **Feature**: Neue Funktionalität für Endbenutzer
- **Technical**: Technische Aufgaben ohne direkten User-Wert (Setup, Refactoring)
- **Bug**: Fehlerbehebung
- **Spike**: Recherche/Proof-of-Concept (timeboxed)

## Output
- Pro Story: `epics/{epic-folder}/story-{XX}.md`
- `epics/{epic-folder}/stories-plan.json`
- Aktualisierte `epics/{epic-folder}/epic.md` mit Story-Liste

## Qualitätskriterien
- User Stories folgen dem "Als-Möchte-Damit" Format
- Akzeptanzkriterien sind testbar und spezifisch
- Jede Story hat 3-8 sinnvolle Subtasks
- Story Points sind konsistent über das Epic hinweg
- Abhängigkeiten sind korrekt referenziert
- Technische Details sind konkret genug für Entwickler
- Test-Strategie deckt alle wichtigen Szenarien ab

## Wichtig
- Stories müssen unabhängig verständlich sein (ohne Epic lesen zu müssen)
- Vermeide zu große Stories (max 8 SP, sonst splitten)
- Priorisiere Stories innerhalb des Epics (dependencies beachten)
- Bei Unklarheiten: "[TBD]" markieren und User informieren
