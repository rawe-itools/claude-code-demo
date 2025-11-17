# Validiere Epics und Stories gegen Anforderungen

## Ziel
Führe eine umfassende Validierung aller erstellten Epics und Stories durch, um Halluzinationen zu erkennen und Qualität sicherzustellen.

## Voraussetzung
- Epics wurden mit `/04-generiere-epics` erstellt
- Stories wurden mit `/05-generiere-stories` erstellt
- Verzeichnis `epics/` enthält Epic-Ordner mit epic.md und story-XX.md Dateien
- Original-Anforderungsdokument ist verfügbar
- `epics-structure.json` existiert

## Warum Validierung?

### Probleme die erkannt werden:
1. **Halluzinationen**: Erfundene technische Details, API-Endpoints, Metriken
2. **Inkonsistenzen**: Widersprüche zwischen Epic, Stories und Anforderungen
3. **Unvollständigkeit**: Fehlende Abschnitte, vage Akzeptanzkriterien
4. **Qualitätsprobleme**: Unrealistische Schätzungen, schlechte Struktur

## Kontext-Engineering

**WICHTIG - Parallele Validierung:**
- Validiere mehrere Epics PARALLEL mit Subagents (Fork + Gather Pattern)
- Jeder Validator-Subagent bearbeitet EIN Epic komplett
- Maximiere Parallelität für schnelle Validierung

## Aufgabe

### 1. Vorbereitung

a) **Liste alle Epics auf**
   - Scanne `epics/` Verzeichnis
   - Identifiziere alle Epic-Ordner
   - Zeige dem User eine Liste:
     ```
     Gefundene Epics zur Validierung:
     1. EPIC-001 - CMS Migration und Setup (8 Stories)
     2. EPIC-002 - Volltextsuche Implementation (5 Stories)
     3. EPIC-003 - API Integration Produktdaten (6 Stories)
     ...
     ```

b) **User-Auswahl**
   - Frage: "Alle Epics validieren oder spezifische auswählen?"
   - Bei "Alle": Validiere alle Epics parallel
   - Bei "Spezifisch": User wählt Epic-IDs aus

### 2. Parallele Validierung starten

**Für jedes zu validierende Epic:**

Starte einen `validator` Subagent mit folgenden Parametern:

```json
{
  "epic_folder": "epics/epic-001-cms-migration-und-setup",
  "epic_key": "EPIC-001",
  "epic_name": "CMS Migration und Setup",
  "requirements_document": "Anforderungen/Website-Relaunch.md",
  "epics_structure_path": "epics-structure.json",
  "related_sections": ["2. Content Management System", "2.1 CMS-Migration"]
}
```

**WICHTIG:**
- Starte ALLE Validator-Subagents PARALLEL
- Nutze Task-Tool mit mehreren parallelen Aufrufen
- Jeder Subagent validiert sein Epic unabhängig

### 3. Sammle Validierungs-Ergebnisse

Nachdem alle Validator-Subagents fertig sind:

a) **Lies alle Validation Reports**
   - Jeder Subagent erstellt: `epics/{epic-folder}/VALIDATION_REPORT.md`
   - Sammle alle Reports

b) **Aggregiere Ergebnisse**
   - Zähle Gesamt-Issues
   - Kategorisiere nach Severity
   - Identifiziere häufigste Probleme

### 4. Erstelle Gesamt-Validierungsbericht

Erstelle: `VALIDATION_SUMMARY.md` im Projekt-Root

```markdown
# Gesamt-Validierungsbericht: Alle Epics

**Validierungsdatum:** {date}
**Validierte Epics:** {count}
**Validierte Stories:** {total_count}

---

## Executive Summary

**Gesamt-Status:** ✅ PASSED | ⚠️  NEEDS ATTENTION | ❌ CRITICAL ISSUES

**Übersicht:**
- Epics mit Status PASSED: {count} ({percentage}%)
- Epics mit Warnings: {count} ({percentage}%)
- Epics mit kritischen Issues: {count} ({percentage}%)

**Gesamt-Issues:**
- 🚨 Critical: {count}
- ⚠️  High: {count}
- ℹ️  Medium: {count}
- 💡 Low: {count}

**Halluzinationen erkannt:** {count}

---

## Epic-Status Übersicht

| Epic ID | Epic Name | Status | Stories | Issues | Hallucinations |
|---------|-----------|--------|---------|--------|----------------|
| EPIC-001 | CMS Migration | ✅ PASSED | 8 | 2 (Low) | 0 |
| EPIC-002 | Volltextsuche | ⚠️  WARNINGS | 5 | 5 (2 High, 3 Medium) | 1 |
| EPIC-003 | API Integration | ❌ FAILED | 6 | 12 (4 Critical, 8 High) | 5 |
...

---

## Kritische Probleme (Sofortige Aufmerksamkeit erforderlich)

### 🚨 Halluzinationen ({count} gefunden)

#### EPIC-002 - Story-03
- **Problem:** Erfundener API-Endpoint
- **Detail:** `GET /api/v1/search/suggest` ist nicht in Anforderungen spezifiziert
- **Aktion:** Entfernen oder als [TBD - API Design erforderlich] markieren
- **Priorität:** Hoch

#### EPIC-003 - Epic Technische Anforderungen
- **Problem:** Erfundene Performance-Metrik
- **Detail:** "API Response Zeit < 50ms" - Anforderungen spezifizieren "< 200ms"
- **Aktion:** Korrigieren auf 200ms
- **Priorität:** Mittel

...

---

## Häufigste Probleme

### 1. Vage Akzeptanzkriterien ({count} Vorkommen)
**Beispiele:**
- "System funktioniert korrekt" → Nicht testbar
- "Benutzer ist zufrieden" → Nicht messbar

**Empfehlung:** Akzeptanzkriterien mit spezifischen, messbaren Bedingungen ersetzen

### 2. Fehlende Subtasks ({count} Vorkommen)
**Betroffene Stories:** EPIC-001-S04, EPIC-002-S02, ...

**Empfehlung:** Jede Story sollte 4-8 konkrete Subtasks haben

### 3. Story Point Diskrepanzen ({count} Vorkommen)
**Beispiel:** EPIC-001
- Epic schätzt: 40 SP
- Stories summieren: 43 SP
- Differenz: 3 SP

**Empfehlung:** Schätzungen angleichen

---

## Epic-Detailberichte

### ✅ EPIC-001: CMS Migration und Setup
**Status:** PASSED
**Stories:** 8
**Issues:** 2 (Low)
**Detailbericht:** [epics/epic-001-cms-migration-und-setup/VALIDATION_REPORT.md](epics/epic-001-cms-migration-und-setup/VALIDATION_REPORT.md)

**Zusammenfassung:**
Sehr gute Qualität. Alle Anforderungen korrekt umgesetzt. Kleinere Verbesserungen bei Story-04 Akzeptanzkriterien möglich.

---

### ⚠️  EPIC-002: Volltextsuche Implementation
**Status:** WARNINGS
**Stories:** 5
**Issues:** 5 (2 High, 3 Medium)
**Halluzinationen:** 1
**Detailbericht:** [epics/epic-002-volltextsuche-implementation/VALIDATION_REPORT.md](epics/epic-002-volltextsuche-implementation/VALIDATION_REPORT.md)

**Hauptprobleme:**
1. Halluzinierter API-Endpoint in Story-03 (High)
2. Vage Akzeptanzkriterien in Story-02 (Medium)
3. Fehlende Subtasks in Story-04 (Medium)

**Empfohlene Aktionen:**
- Story-03 überarbeiten und API-Endpoints entfernen oder als [TBD] markieren
- Story-02 Akzeptanzkriterien präzisieren
- Story-04 Subtasks hinzufügen

---

### ❌ EPIC-003: API Integration Produktdaten
**Status:** CRITICAL ISSUES
**Stories:** 6
**Issues:** 12 (4 Critical, 8 High)
**Halluzinationen:** 5
**Detailbericht:** [epics/epic-003-api-integration-produktdaten/VALIDATION_REPORT.md](epics/epic-003-api-integration-produktdaten/VALIDATION_REPORT.md)

**Hauptprobleme:**
1. Mehrere erfundene API-Endpoints ohne Basis in Anforderungen (Critical)
2. Erfundene Datenbank-Schemas (Critical)
3. Performance-Metriken weichen von Anforderungen ab (High)
4. Technologie-Stack enthält nicht spezifizierte Libraries (High)

**Empfohlene Aktionen:**
- Epic komplett überarbeiten
- Alle technischen Details gegen Anforderungen validieren
- Erfundene Spezifikationen entfernen
- Stories neu generieren mit stricter adherence zu Requirements

---

## Qualitäts-Metriken (Gesamt)

| Metrik | Ziel | Ist | Status |
|--------|------|-----|--------|
| Epics ohne kritische Issues | 100% | {%} | {status} |
| Stories mit spezifischen AK | 100% | {%} | {status} |
| Stories mit Given-When-Then | 100% | {%} | {status} |
| Stories mit 4-8 Subtasks | 100% | {%} | {status} |
| Halluzinationsfreie Dokumente | 100% | {%} | {status} |
| Story Points konsistent | 100% | {%} | {status} |

---

## Handlungsempfehlungen

### Sofort (Kritisch)
1. ❌ EPIC-003 vollständig überarbeiten (5 Halluzinationen)
2. ❌ Alle erfundenen API-Endpoints entfernen oder als [TBD] markieren (3 Vorkommen)
3. ❌ Performance-Metriken korrigieren (2 Vorkommen)

### Kurzfristig (Hoch)
1. ⚠️  Vage Akzeptanzkriterien präzisieren (8 Stories betroffen)
2. ⚠️  Story Point Diskrepanzen auflösen (3 Epics)
3. ⚠️  Fehlende Subtasks ergänzen (5 Stories)

### Mittelfristig (Verbesserungen)
1. 💡 Konsistenz der Terminologie verbessern
2. 💡 Mehr Kontext in Story-Beschreibungen
3. 💡 Test-Szenarien detaillierter ausformulieren

---

## Nächste Schritte

1. **Review kritische Issues** mit Team/Product Owner
2. **Betroffene Epics/Stories überarbeiten**
3. **Erneute Validierung** der überarbeiteten Artefakte
4. **Freigabe** für Jira-Import nach erfolgreicher Validierung

---

## Anhang

### Detailberichte pro Epic
{Liste aller Links zu VALIDATION_REPORT.md Dateien}

### Validierungs-Konfiguration
- Validator Version: 1.0
- Anforderungsdokument: {path}
- Validierungsdatum: {date}
- Validierte Epics: {count}
- Validierte Stories: {count}

---

**Erstellt von:** Claude Code Validator Orchestrator
**Gesamtdauer:** {duration}
```

### 5. Präsentiere Ergebnisse

Zeige dem User eine zusammengefasste Ausgabe:

```
🔍 VALIDIERUNG ABGESCHLOSSEN

📊 Übersicht:
✅ PASSED: {count} Epics
⚠️  WARNINGS: {count} Epics
❌ FAILED: {count} Epics

🚨 Kritische Probleme: {count}
   └─ Halluzinationen: {count}
   └─ Strukturelle Fehler: {count}
   └─ Fehlende Informationen: {count}

📄 Gesamt-Bericht: VALIDATION_SUMMARY.md
📂 Detail-Berichte: epics/*/VALIDATION_REPORT.md

{Wenn kritische Issues gefunden:}
⚠️  ACHTUNG: {count} kritische Issues gefunden, die sofortige Aufmerksamkeit erfordern!
Siehe VALIDATION_SUMMARY.md für Details.

{Wenn alles gut:}
✅ Alle Epics und Stories sind validiert und bereit für Jira-Import!
```

### 6. Optionale Aktionen

Frage den User:
```
Möchten Sie:
1. Detailbericht für ein spezifisches Epic anzeigen?
2. Automatische Korrekturen für einfache Issues durchführen?
3. Betroffene Epics/Stories neu generieren?
4. Mit Jira-Import fortfahren (nur wenn Status PASSED)?
```

## Output

- Datei: `VALIDATION_SUMMARY.md` - Gesamt-Übersicht
- Dateien: `epics/{epic-folder}/VALIDATION_REPORT.md` - Pro Epic Detail-Report
- Konsolenausgabe: Zusammenfassung mit Status

## Qualitätskriterien für Validierung

Eine erfolgreiche Validierung bedeutet:
- ✅ Alle Epics und Stories wurden geprüft
- ✅ Halluzinationen wurden erkannt und dokumentiert
- ✅ Strukturelle Probleme wurden identifiziert
- ✅ Qualitäts-Metriken wurden berechnet
- ✅ Konkrete Handlungsempfehlungen wurden gegeben
- ✅ Reports sind vollständig und nachvollziehbar

## Wichtig

- **Parallele Ausführung:** Nutze Subagents parallel für schnelle Validierung
- **Keine automatischen Korrekturen:** Validator erkennt nur Probleme, korrigiert nicht automatisch
- **Evidence-based:** Jedes Issue muss mit Verweis auf Anforderungsdokument belegt sein
- **Severity-driven:** Kritische Issues (Halluzinationen) haben höchste Priorität
