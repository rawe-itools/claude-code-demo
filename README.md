# Arbeitsschritte im Überblick:

Dies wird ausgelöst wenn das Command `.claude/commands/00-vollstaendiger-workflow.md` ausgeführt wird:

1. Anforderungsdokument analysieren (/01-analysiere-anforderungsdokument)
  - Was passiert: Das Anforderungsdokument wird gescannt und in thematische Cluster aufgeteilt
  - Output: epics-clusters.json
  - Warum: Zerlegt das große Anforderungsdokument in verdauliche, zusammenhängende Themenblöcke

2. Epic-Struktur erstellen (/02-erstelle-epic-struktur)
  - Was passiert: Aus den Clustern wird eine strukturierte Epic-Hierarchie erstellt
  - Output: epics-structure.json
  - Warum: Definiert die finale Epic-Architektur mit Titeln, Beschreibungen und Story-Plänen
  - User-Review: Hier kannst du die Struktur prüfen und bestätigen bevor es weitergeht

3. Epics und Stories generieren (/04-generiere-epics)
  - Was passiert: Generiert die eigentlichen Markdown-Files für Epics und Stories
  - Output: epics/*/epic.md und epics/*/story-XX.md
  - Warum: Erstellt die finalen, detaillierten Arbeitspakete in Jira-kompatiblem Format

4. Validierung (/06-validiere-epics-und-stories)
  - Was passiert: Prüft alle generierten Epics/Stories auf Halluzinationen und Qualität
  - Output: VALIDATION_SUMMARY.md
  - Warum: Qualitätssicherung - stellt sicher, dass nichts erfunden wurde, was nicht in den Anforderungen steht

5. Jira-Import (optional)
  - Bei PASSED: /08-importiere-alle-zu-jira (alles auf einmal)
  - Bei Warnings: /07-importiere-epic-zu-jira (einzeln für bessere Kontrolle)
  - Warum: Überträgt die validierten Epics/Stories ins Jira-System

## Workflow-Visualisierung

```mermaid
graph TD
    %% Styling for dark mode
    classDef inputFile fill:#1e88e5,stroke:#90caf9,stroke-width:3px,color:#ffffff
    classDef outputFile fill:#f57c00,stroke:#ffb74d,stroke-width:3px,color:#ffffff
    classDef process fill:#7b1fa2,stroke:#ce93d8,stroke-width:3px,color:#ffffff
    classDef decision fill:#c2185b,stroke:#f48fb1,stroke-width:3px,color:#ffffff
    classDef success fill:#388e3c,stroke:#81c784,stroke-width:3px,color:#ffffff

    %% Start
    Start([Start: /00-vollstaendiger-workflow]) --> Phase1

    %% Phase 1: Analyse
    Phase1[<b>Phase 1: Analyse</b><br/>📊 Anforderungsdokument analysieren]:::process
    InputDoc[📄 requirements.md<br/><i>Anforderungsdokument</i>]:::inputFile --> Phase1
    Phase1 --> Output1[📦 epics-clusters.json<br/><i>Thematische Cluster</i>]:::outputFile

    %% Phase 2: Struktur
    Output1 --> Phase2[<b>Phase 2: Strukturierung</b><br/>🏗️ Epic-Struktur erstellen]:::process
    Phase2 --> Output2[📋 epics-structure.json<br/><i>Epic-Hierarchie mit Story-Plänen</i>]:::outputFile

    %% User Review
    Output2 --> Review{👤 <b>User-Review</b><br/>Struktur OK?}:::decision
    Review -->|Anpassungen| Phase2
    Review -->|Bestätigt| Phase3

    %% Phase 3: Generierung
    Phase3[<b>Phase 3: Generierung</b><br/>✍️ Epics & Stories erstellen]:::process
    Output2 --> Phase3
    Phase3 --> Output3[📁 epics/*<br/><i>• epic.md<br/>• story-XX.md</i>]:::outputFile

    %% Phase 4: Validierung
    Output3 --> Phase4[<b>Phase 4: Validierung</b><br/>✅ Qualitätsprüfung]:::process
    InputDoc -.->|Referenz| Phase4
    Phase4 --> Output4[📊 VALIDATION_SUMMARY.md<br/><i>Qualitätsbericht</i>]:::outputFile

    %% Phase 5: Import Entscheidung
    Output4 --> ImportDecision{🚦 <b>Validierungsergebnis</b>}:::decision

    %% Import Optionen
    ImportDecision -->|PASSED<br/>Keine Fehler| ImportAll[<b>Komplett-Import</b><br/>🚀 /08-importiere-alle-zu-jira]:::success
    ImportDecision -->|WARNINGS<br/>Warnungen vorhanden| ImportSingle[<b>Einzel-Import</b><br/>🎯 /07-importiere-epic-zu-jira]:::success

    %% Jira
    ImportAll --> Jira[☁️ <b>Jira</b><br/>Epics & Stories im System]:::success
    ImportSingle --> Jira

    %% Legende
    subgraph Legende
        L1[📄 Input-Datei]:::inputFile
        L2[📦 Output-Datei]:::outputFile
        L3[⚙️ Prozess]:::process
        L4[❓ Entscheidung]:::decision
    end
```

### Phasen-Details

#### 📊 **Phase 1: Anforderungsanalyse**
- **Input:** `requirements.md` (Kundenanforderungen)
- **Prozess:** Automatische Themenextraktion und Clustering
- **Output:** `epics-clusters.json` (Gruppierte Anforderungen)
- **Nutzen:** Zerlegt komplexe Anforderungen in handhabbare Themenbereiche

#### 🏗️ **Phase 2: Epic-Strukturierung**
- **Input:** `epics-clusters.json`
- **Prozess:** Erstellt Epic-Hierarchie mit Story-Planung
- **Output:** `epics-structure.json`
- **Checkpoint:** 👤 Manuelle Überprüfung der Struktur

#### ✍️ **Phase 3: Content-Generierung**
- **Input:** `epics-structure.json`
- **Prozess:** Generiert detaillierte Markdown-Dokumente
- **Output:** Epic- und Story-Dateien im `epics/` Verzeichnis
- **Format:** Jira-kompatibles Markdown

#### ✅ **Phase 4: Qualitätssicherung**
- **Input:** Generierte Epics/Stories + Original-Anforderungen
- **Prozess:** Validierung gegen Halluzinationen
- **Output:** `VALIDATION_SUMMARY.md`
- **Ergebnis:** PASSED oder WARNINGS

#### 🚀 **Phase 5: Jira-Integration**
- **Bei PASSED:** Automatischer Komplett-Import
- **Bei WARNINGS:** Kontrollierter Einzel-Import
- **Ziel:** Alle Arbeitspakete im Jira-System