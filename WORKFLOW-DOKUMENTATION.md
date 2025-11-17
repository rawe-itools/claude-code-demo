# Workflow: Anforderungsdokument zu Jira Epics & Stories

## Übersicht

Dieser Workflow transformiert ein Anforderungsdokument schrittweise in strukturierte Jira Epics und User Stories. Der Prozess ist optimiert für große Dokumente durch Context-Engineering und schrittweise Verarbeitung.

## Prozess-Übersicht

```
Anforderungsdokument
        ↓
[01] Analyse & Clustering
        ↓
  epics-clusters.json
        ↓
[02] Epic-Struktur erstellen
        ↓
  epics-structure.json
        ↓
[03] Angebots-Snippets (optional, parallel)
        ↓
  angebots-snippets.md
        ↓
[04] Epics generieren
        ↓
  epics/epic-XXX-name/epic.md
        ↓
[05] Stories generieren (pro Epic)
        ↓
  epics/epic-XXX-name/story-YY.md
```

## Schritt-für-Schritt Anleitung

### Schritt 1: Anforderungsdokument analysieren
**Command:** `/01-analysiere-anforderungsdokument`

**Was passiert:**
- Extraktion der Dokumentstruktur (Überschriften)
- Identifikation thematischer Cluster
- Gruppierung verwandter Anforderungen

**Output:**
- `epics-clusters.json` - Kompakte Cluster-Übersicht

**Dauer:** 2-5 Minuten

**Context-Verbrauch:** Niedrig (arbeitet nur mit Struktur)

---

### Schritt 2: Epic-Struktur erstellen
**Command:** `/02-erstelle-epic-struktur`

**Was passiert:**
- Transformation Cluster → Epics
- Priorisierung und Phasen-Zuordnung
- Abhängigkeiten identifizieren
- Ordnernamen sanitizen

**Output:**
- `epics-structure.json` - Vollständige Epic-Metadaten
- Konsolen-Tabelle zur Review

**Dauer:** 3-5 Minuten

**Context-Verbrauch:** Niedrig (arbeitet mit JSON)

**User-Interaktion:** Review und Bestätigung der Epic-Struktur

---

### Schritt 3: Angebots-Snippets erstellen (Optional)
**Command:** `/03-erstelle-angebots-snippets`

**Was passiert:**
- Transformation technischer Anforderungen in kommerzielle Texte
- Erstellung verkaufsorientierter Leistungsbeschreibungen
- Nutzen-Argumentation für jedes Leistungspaket

**Output:**
- `angebots-snippets.md` - Wiederverwendbare Textbausteine

**Dauer:** 5-10 Minuten

**Context-Verbrauch:** Mittel

**Hinweis:** Kann parallel zu anderen Schritten oder später ausgeführt werden

---

### Schritt 4: Epics generieren
**Command:** `/04-generiere-epics`

**Was passiert:**
- Erstellung Epic-Ordner für jedes Epic
- Generierung vollständiger `epic.md` mit Frontmatter
- Detaillierte Beschreibungen basierend auf Anforderungsdokument
- Akzeptanzkriterien, Risiken, Abhängigkeiten

**Output:**
```
epics/
├── epic-001-cms-migration-und-setup/
│   └── epic.md
├── epic-002-volltextsuche-implementation/
│   └── epic.md
└── README.md
```

**Dauer:** 10-20 Minuten (abhängig von Anzahl Epics)

**Context-Verbrauch:** Mittel (Epic-für-Epic Verarbeitung)

**Batch-Verarbeitung:** Max. 3-5 Epics pro Durchlauf

---

### Schritt 5: Stories generieren
**Command:** `/05-generiere-stories`

**Was passiert:**
- User wählt ein Epic aus
- Story-Planung wird erstellt und reviewed
- Generierung detaillierter User Stories
- Stories werden im Epic-Ordner gespeichert

**Output pro Epic:**
```
epics/epic-001-cms-migration-und-setup/
├── epic.md (aktualisiert mit Story-Links)
├── stories-plan.json
├── story-01.md
├── story-02.md
├── story-03.md
└── ...
```

**Dauer:** 5-15 Minuten pro Epic (abhängig von Story-Anzahl)

**Context-Verbrauch:** Mittel (Story-für-Story Verarbeitung)

**User-Interaktion:**
- Epic-Auswahl
- Review der Story-Planung
- Bei vielen Stories: Batch-Bestätigung

**Hinweis:** Dieser Schritt wird für jedes Epic wiederholt ausgeführt

---

## Finale Verzeichnisstruktur

```
projekt-root/
├── Anforderungen/
│   └── Website-Relaunch.md          # Original-Anforderungsdokument
├── ticket-templates/
│   ├── epic.template.md              # Template für Epics
│   └── story.template.md             # Template für Stories
├── .claude/
│   └── commands/
│       ├── 01-analysiere-anforderungsdokument.md
│       ├── 02-erstelle-epic-struktur.md
│       ├── 03-erstelle-angebots-snippets.md
│       ├── 04-generiere-epics.md
│       └── 05-generiere-stories.md
├── epics-clusters.json               # Zwischenartefakt: Cluster
├── epics-structure.json              # Zwischenartefakt: Epic-Struktur
├── angebots-snippets.md              # Optional: Kommerzielle Snippets
└── epics/                            # Finale Epics & Stories
    ├── README.md
    ├── epic-001-cms-migration-und-setup/
    │   ├── epic.md
    │   ├── stories-plan.json
    │   ├── story-01.md
    │   ├── story-02.md
    │   └── ...
    ├── epic-002-volltextsuche-implementation/
    │   ├── epic.md
    │   ├── stories-plan.json
    │   └── ...
    └── epic-003-.../
```

## Context-Engineering Strategien

### Problem: Große Anforderungsdokumente sprengen den Context

### Lösungen:

1. **Schrittweise Verarbeitung**
   - Nicht das gesamte Dokument auf einmal laden
   - Arbeite mit Zwischenartefakten (JSON-Dateien)

2. **Gezielte Abschnitt-Lesung**
   - Nutze `related_sections` aus Cluster-Analyse
   - Lies nur relevante Teile des Original-Dokuments

3. **Batch-Verarbeitung**
   - Max. 3-5 Epics pro Durchlauf
   - Max. 5 Stories pro Durchlauf
   - User kann Prozess unterbrechen und fortsetzen

4. **Strukturextraktion**
   - Bei sehr langen Dokumenten: Nutze Grep für Überschriften
   - Arbeite mit Dokumentstruktur statt vollständigem Inhalt

5. **Kompakte Zwischenformate**
   - JSON statt Markdown für Metadaten
   - Nur essenzielle Informationen in Zwischenartefakten

## Best Practices

### Für optimale Ergebnisse:

1. **Anforderungsdokument-Qualität**
   - Klare Überschriften-Hierarchie (H1, H2, H3)
   - Strukturierte Abschnitte
   - Nummerierung hilft bei Referenzierung

2. **Review-Punkte nutzen**
   - Nach Schritt 2: Epic-Struktur reviewen
   - Nach Story-Planung: Stories reviewen
   - Bei Bedarf anpassen vor Generierung

3. **Iterativer Ansatz**
   - Nicht alle Epics auf einmal erstellen
   - Erstelle 2-3 Epics, reviewe Qualität
   - Passe Templates oder Prompts an wenn nötig
   - Dann restliche Epics erstellen

4. **Story-Größe kontrollieren**
   - Große Stories (>8 SP) sollten gesplittet werden
   - Lieber mehr kleinere Stories als wenige große
   - Stories sollten in 1-3 Tagen umsetzbar sein

5. **Technische Details bewahren**
   - Alle relevanten technischen Spezifikationen übernehmen
   - Links zu Original-Anforderungen beibehalten
   - Bei Unklarheiten: [TBD] markieren

## Anpassungsmöglichkeiten

### Templates anpassen:
- `ticket-templates/epic.template.md` - Struktur des Epic-Tickets
- `ticket-templates/story.template.md` - Struktur des Story-Tickets

### Commands anpassen:
- `.claude/commands/0X-*.md` - Prompt-Anweisungen für jeden Schritt

### Namenskonventionen:
- Epic-IDs: EPIC-XXX (in `02-erstelle-epic-struktur.md`)
- Story-IDs: EPIC-XXX-SYY (in `05-generiere-stories.md`)
- Ordnernamen: Sanitization-Regeln in Commands definiert

## Typische Projekt-Größen

| Projekt-Typ | Epics | Stories | Gesamt-Dauer |
|-------------|-------|---------|--------------|
| Klein | 3-5 | 15-30 | 1-2 Stunden |
| Mittel | 6-10 | 30-60 | 2-4 Stunden |
| Groß | 11-20 | 60-150 | 4-8 Stunden |
| Enterprise | 20+ | 150+ | 8+ Stunden |

**Hinweis:** Zeiten beinhalten Review und Anpassungen

## Weiterverwendung der Artefakte

### Jira Import:
- Frontmatter kann für automatischen Import genutzt werden
- Epic-Keys und Story-Keys als Referenzen
- Labels für Jira-Labels

### Confluence Dokumentation:
- Epic-Beschreibungen können direkt übernommen werden
- Markdown → Confluence mit Konverter-Tools

### Angebotserstellung:
- `angebots-snippets.md` für kommerzielle Dokumente
- Copy-Paste in Word/Pages/Google Docs

### Projektplanung:
- `epics-structure.json` für Timeline-Tools
- Story Points für Sprint-Planung
- Abhängigkeiten für Gantt-Charts

## Troubleshooting

### Context-Limit erreicht?
→ Nutze kleinere Batches (2-3 Epics/Stories statt 5)
→ Lösche temporäre Dateien zwischen Schritten

### Stories zu generisch?
→ Passe `/05-generiere-stories.md` an für mehr Detail-Tiefe
→ Füge mehr spezifische Beispiele in Prompts hinzu

### Epics überschneiden sich?
→ Überarbeite `/02-erstelle-epic-struktur.md`
→ Definiere klarere Scope-Grenzen

### Zu viele/wenige Stories pro Epic?
→ Passe Story-Größenrichtlinien in `/05-generiere-stories.md` an
→ Nutze Story-Planung Review intensiver

## Support & Feedback

Bei Problemen oder Verbesserungsvorschlägen:
- Passe Commands in `.claude/commands/` an
- Passe Templates in `ticket-templates/` an
- Dokumentiere Learnings für zukünftige Projekte

---

**Version:** 1.0
**Letzte Aktualisierung:** November 2025
