# Vollständiger Workflow: Anforderungsdokument zu Jira Epics & Stories

## Ziel
Führt den kompletten Workflow aus, um aus einem Anforderungsdokument validierte Epics und Stories zu erstellen.

## Beschreibung
Dieser Command orchestriert alle Schritte des Workflows sequenziell:
1. Analyse des Anforderungsdokuments
2. Erstellung der Epic-Struktur
3. Generierung von Angebots-Snippets (optional)
4. Parallele Generierung aller Epics
5. Parallele Generierung aller Stories
6. Parallele Validierung aller Artefakte

## Voraussetzung
- Ein Anforderungsdokument existiert (z.B. `Anforderungen/Website-Relaunch.md`)
- Templates sind vorhanden (`ticket-templates/`)
- Subagents sind konfiguriert (`.claude/agents/`)

## Workflow-Ausführung

### Vorbereitung

Zeige dem User eine Übersicht:
```
🚀 VOLLSTÄNDIGER WORKFLOW
=========================

Dieser Workflow führt folgende Schritte aus:

1️⃣  Anforderungsdokument analysieren
2️⃣  Epic-Struktur erstellen
3️⃣  Angebots-Snippets erstellen (optional)
4️⃣  Epics generieren (parallel mit Subagents)
5️⃣  Stories generieren (parallel mit Subagents)
6️⃣  Validierung durchführen (parallel mit Subagents)

Geschätzte Dauer: 20-30 Minuten
Performance-Gewinn durch Parallelität: ~85%

Möchten Sie fortfahren? (ja/nein)
```

Warte auf User-Bestätigung.

---

### Schritt 1: Anforderungsdokument analysieren

**User-Interaktion:**
```
📋 Schritt 1/6: Anforderungsdokument analysieren
```

Frage den User nach dem Pfad zum Anforderungsdokument:
```
Bitte geben Sie den Pfad zum Anforderungsdokument an:
(Standard: Anforderungen/Website-Relaunch.md)
```

**Ausführung:**
Nutze das SlashCommand-Tool:
```
SlashCommand: /01-analysiere-anforderungsdokument
```

**Nach Abschluss:**
- Validiere dass `epics-clusters.json` erstellt wurde
- Zeige Zusammenfassung der gefundenen Cluster
- Warte auf User-Bestätigung zum Fortfahren

---

### Schritt 2: Epic-Struktur erstellen

**User-Interaktion:**
```
📊 Schritt 2/6: Epic-Struktur erstellen

Aus den {cluster_count} identifizierten Clustern werden nun Epics abgeleitet.
```

**Ausführung:**
Nutze das SlashCommand-Tool:
```
SlashCommand: /02-erstelle-epic-struktur
```

**Nach Abschluss:**
- Validiere dass `epics-structure.json` erstellt wurde
- Zeige Epic-Übersicht (Tabelle)
- **WICHTIG:** Warte auf User-Review und Bestätigung
  - User kann Epic-Struktur anpassen
  - Erst nach Bestätigung weitermachen

---

### Schritt 3: Angebots-Snippets erstellen (Optional)

**User-Interaktion:**
```
💼 Schritt 3/6: Angebots-Snippets erstellen

Möchten Sie kommerzielle Angebots-Snippets erstellen?
Dies ist hilfreich für die Angebotserstellung an Kunden.

(ja/nein/später)
```

**Bei "ja":**
Nutze das SlashCommand-Tool:
```
SlashCommand: /03-erstelle-angebots-snippets
```

**Bei "nein" oder "später":**
- Überspringe diesen Schritt
- Notiere dass Snippets später mit `/03-erstelle-angebots-snippets` erstellt werden können

**Nach Abschluss:**
- Validiere dass `angebots-snippets.md` erstellt wurde (falls ja)
- Kurze Zusammenfassung

---

### Schritt 4: Epics generieren (Parallel)

**User-Interaktion:**
```
🎯 Schritt 4/6: Epics generieren

{epic_count} Epics werden nun PARALLEL mit Subagents generiert.
Dies nutzt den epic-generator Subagent für maximale Performance.

Geschätzte Dauer: ~3-5 Minuten
```

**Ausführung:**
Nutze das SlashCommand-Tool:
```
SlashCommand: /04-generiere-epics
```

**Nach Abschluss:**
- Validiere dass alle Epic-Ordner erstellt wurden
- Prüfe dass jedes Epic eine `epic.md` Datei hat
- Zeige Statistik:
  ```
  ✅ Epics generiert: {success_count}/{total_count}
  📊 Gesamt Story Points: {total_sp}
  ⚡ Parallelität genutzt: {epic_count} Epics gleichzeitig
  ```
- Bei Fehlern: Liste fehlgeschlagene Epics auf
- Warte auf User-Bestätigung zum Fortfahren

---

### Schritt 5: Stories generieren (Parallel)

**User-Interaktion:**
```
📝 Schritt 5/6: Stories generieren

Stories werden nun für alle Epics generiert.

Workflow-Option wählen:
1. Parallel (alle Epics auf einmal) - EMPFOHLEN für maximale Performance
2. Sequenziell (Epic für Epic mit Review)

Ihre Wahl: (1/2)
```

**Bei Option 1 (Parallel):**
```
Alle Story-Planungen werden erstellt und zur Review vorgelegt.
Nach Ihrer Bestätigung werden alle Stories parallel mit Subagents generiert.

Geschätzte Dauer: ~5-8 Minuten
```

**Bei Option 2 (Sequenziell):**
```
Jedes Epic wird einzeln verarbeitet mit Review-Möglichkeit.

Geschätzte Dauer: ~15-25 Minuten
```

**Ausführung:**
Nutze das SlashCommand-Tool:
```
SlashCommand: /05-generiere-stories
```

**Nach Abschluss:**
- Validiere dass alle Stories erstellt wurden
- Prüfe dass `stories-plan.json` in jedem Epic-Ordner existiert
- Zeige Statistik:
  ```
  ✅ Stories generiert: {total_stories}
  📊 Gesamt Story Points: {total_sp}
  📁 Epics verarbeitet: {epic_count}
  ⚡ Performance-Gewinn: {savings}%
  ```
- Liste eventuell fehlende Stories auf
- Warte auf User-Bestätigung zum Fortfahren

---

### Schritt 6: Validierung durchführen (Parallel)

**User-Interaktion:**
```
🔍 Schritt 6/6: Validierung durchführen

Alle Epics und Stories werden nun parallel validiert.
Der validator Subagent prüft auf:
- 🚨 Halluzinationen (erfundene Details)
- ⚠️  Strukturelle Probleme
- ℹ️  Qualitäts-Issues
- 💡 Verbesserungsmöglichkeiten

Geschätzte Dauer: ~2-4 Minuten
```

**Ausführung:**
Nutze das SlashCommand-Tool:
```
SlashCommand: /06-validiere-epics-und-stories
```

**Nach Abschluss:**
- Zeige Validierungs-Zusammenfassung
- Status-Übersicht:
  ```
  ✅ PASSED: {passed_count} Epics
  ⚠️  WARNINGS: {warning_count} Epics
  ❌ FAILED: {failed_count} Epics

  🚨 Halluzinationen gefunden: {hallucination_count}
  ```

---

### Workflow-Abschluss

**Bei erfolgreicher Validierung (alle PASSED):**
```
🎉 WORKFLOW ERFOLGREICH ABGESCHLOSSEN!
=====================================

✅ Alle Schritte durchgeführt
✅ Alle Epics und Stories erstellt
✅ Validierung bestanden

📊 Statistik:
   Epics: {epic_count}
   Stories: {story_count}
   Story Points: {total_sp}
   Validierungs-Status: PASSED

📁 Ergebnisse:
   - Epics: epics/
   - Validierung: VALIDATION_SUMMARY.md
   - Angebots-Snippets: angebots-snippets.md (falls erstellt)

🎯 Nächste Schritte:
   1. Review der generierten Epics und Stories
   2. Jira-Import vorbereiten
   3. Mit Team/Stakeholdern abstimmen

Gesamtdauer: {total_duration}
Zeitersparnis durch Parallelität: ~{savings}%
```

**Bei Validierungs-Warnings oder Failures:**
```
⚠️  WORKFLOW ABGESCHLOSSEN MIT ISSUES
=====================================

Validierung hat Probleme erkannt:

❌ Kritische Issues: {critical_count}
⚠️  Warnings: {warning_count}

🚨 Halluzinationen: {hallucination_count}

📄 Details: VALIDATION_SUMMARY.md

🔧 Empfohlene Aktionen:
   1. VALIDATION_SUMMARY.md reviewen
   2. Betroffene Epics/Stories überarbeiten:
      - Manuelle Korrektur ODER
      - Neu generieren mit /04-generiere-epics oder /05-generiere-stories
   3. Erneute Validierung mit /06-validiere-epics-und-stories

Nach Behebung der Issues:
   - Erneut /06-validiere-epics-und-stories ausführen
   - Bei Status PASSED: Jira-Import starten
```

---

## Workflow-Optionen

### User kann Workflow unterbrechen
An jedem Schritt kann der User:
- **Pausieren**: Workflow später fortsetzen
- **Abbrechen**: Workflow beenden
- **Einzelnen Schritt wiederholen**: Bei Problemen

### Workflow-Resume
Falls unterbrochen, zeige beim nächsten Aufruf von `/00-vollstaendiger-workflow`:
```
🔄 WORKFLOW FORTSETZEN?
=======================

Letzter Schritt: {last_completed_step}
Nächster Schritt: {next_step}

Möchten Sie:
1. An dieser Stelle fortfahren
2. Von vorne beginnen
3. Einzelnen Schritt ausführen

Ihre Wahl: (1/2/3)
```

---

## Fehlerbehandlung

### Wenn ein Schritt fehlschlägt:
```
❌ FEHLER in Schritt {step_number}: {step_name}

Fehler: {error_message}

Optionen:
1. Schritt wiederholen
2. Schritt überspringen (nicht empfohlen)
3. Workflow abbrechen und manuell debuggen

Empfehlung: Option 1 (Wiederholen)

Ihre Wahl: (1/2/3)
```

### Bei kritischen Fehlern:
- Workflow automatisch stoppen
- Detaillierte Fehlermeldung anzeigen
- Anleitung zur manuellen Behebung
- Hinweis welche Commands einzeln ausgeführt werden können

---

## Performance-Tracking

Zeige während des Workflows Fortschritt:
```
⏱️  Workflow-Fortschritt
========================

✅ 1/6 Analyse             (3 min)
✅ 2/6 Epic-Struktur       (4 min)
⏭️  3/6 Angebots-Snippets  (übersprungen)
🔄 4/6 Epic-Generierung    (läuft... 2/10 Epics)
⏳ 5/6 Story-Generierung   (wartet)
⏳ 6/6 Validierung         (wartet)

Geschätzte Restzeit: ~12 Minuten
Gesamt-Fortschritt: 35%
```

---

## Qualitätskriterien

Ein erfolgreicher Workflow-Durchlauf bedeutet:
- ✅ Alle 6 Schritte durchgeführt (oder bewusst übersprungen)
- ✅ Alle erforderlichen Artefakte erstellt
- ✅ Validierung mit Status PASSED oder nur Low/Medium Warnings
- ✅ Keine kritischen Halluzinationen
- ✅ User wurde an relevanten Punkten einbezogen
- ✅ Performance-Metriken wurden angezeigt

---

## Wichtige Hinweise

### User-Interaktion ist essentiell
- Nach Schritt 2 (Epic-Struktur): **User-Review erforderlich**
- Nach Schritt 5 (Stories): **User-Review der Story-Planungen**
- Bei Validierungs-Issues: **User-Entscheidung über nächste Schritte**

### Keine vollautomatische Ausführung
Auch wenn dieser Command alle Schritte orchestriert, werden an kritischen Punkten User-Eingaben benötigt.

### Flexibilität bewahren
User kann jederzeit:
- Einzelne Schritte überspringen
- Zur manuellen Ausführung wechseln
- Workflow anpassen

---

## Ausgabe

- Artefakte in entsprechenden Verzeichnissen (siehe andere Commands)
- Workflow-Log (optional): `workflow-execution.log`
- Performance-Report: Gesamt-Timing und Einsparungen durch Parallelität

---

**Version:** 1.0
**Letzte Aktualisierung:** November 2025
