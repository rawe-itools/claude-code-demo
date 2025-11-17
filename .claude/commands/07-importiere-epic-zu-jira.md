# Importiere einzelnes Epic zu Jira

## Ziel
Importiert EIN Epic mit ALLEN seinen Stories zu Jira via MCP Tool.

## Voraussetzung
- `/05-generiere-stories` wurde ausgeführt
- Epic-Ordner mit epic.md und story-XX.md Dateien existiert
- Jira MCP Tool ist konfiguriert und verfügbar
- Optional: `/06-validiere-epics-und-stories` wurde ausgeführt (empfohlen)

## Warum pro Epic?

### Optimale Granularität
- ✅ **Context-Window:** Ein Epic + Stories passen problemlos
- ✅ **Jira-Hierarchie:** Epic und Stories werden korrekt verknüpft
- ✅ **Fehler-Isolation:** Bei Problemen nur dieses Epic betroffen
- ✅ **User-Kontrolle:** Kann Epic-für-Epic reviewen und importieren
- ✅ **Wiederholbar:** Einzelnes Epic einfach erneut importierbar

### Vorteile gegenüber Massen-Import
- Weniger fehleranfällig
- Bessere Kontrolle
- Klare Zuordnung Story → Epic in Jira
- Schrittweise Migration möglich

## Aufgabe

### 1. Epic-Auswahl

a) **Liste verfügbare Epics**
   Scanne `epics/` Verzeichnis und zeige:
   ```
   📋 Verfügbare Epics für Jira-Import:

   1. ✅ EPIC-001 - CMS Migration und Setup
      Stories: 8 | Story Points: 40
      Status: ⚠️  Noch nicht importiert

   2. ✅ EPIC-002 - Volltextsuche Implementation
      Stories: 5 | Story Points: 25
      Status: ✅ Bereits importiert (PROJ-123)

   3. ✅ EPIC-003 - API Integration Produktdaten
      Stories: 6 | Story Points: 28
      Status: ⚠️  Noch nicht importiert
   ```

   **Status ermitteln:**
   - Prüfe ob `jira-mapping.json` existiert im Epic-Ordner
   - Falls ja: Zeige Jira Key und Status "Bereits importiert"
   - Falls nein: Status "Noch nicht importiert"

b) **User-Auswahl**
   ```
   Welches Epic möchten Sie zu Jira importieren?
   (Nummer eingeben oder Epic-ID wie "EPIC-001")
   ```

c) **Validierung**
   - Prüfe ob Epic existiert
   - Prüfe ob Stories vorhanden sind (mindestens 1)
   - Warne wenn bereits importiert (aber erlaube Re-Import)

### 2. Pre-Import Validierung

a) **Validierungs-Status prüfen**
   Falls Validierung durchgeführt wurde:
   ```
   🔍 Validierungs-Status: {status}

   {Falls Warnings/Failures:}
   ⚠️  Dieses Epic hat Validierungs-Issues:
   - {Issue 1}
   - {Issue 2}

   Möchten Sie trotzdem importieren? (ja/nein)
   ```

b) **Jira-Konfiguration prüfen**
   ```
   🔧 Jira-Konfiguration:

   Project Key: {project_key}
   Jira Instance: {base_url}
   Epic Issue Type: {epic_type}
   Story Issue Type: {story_type}

   Konfiguration korrekt? (ja/bearbeiten)
   ```

   Falls "bearbeiten":
   - Frage nach Project Key
   - Frage nach Base URL
   - Frage nach Issue Types (mit Defaults)

c) **Epic-Preview**
   Zeige Zusammenfassung was importiert wird:
   ```
   📊 Import-Preview: {epic_name}

   Epic:
   - Titel: {title}
   - Priorität: {priority}
   - Labels: {labels}
   - Story Points (gesamt): {total_sp}

   Stories ({count}):
   1. story-01.md - {title} ({sp} SP)
   2. story-02.md - {title} ({sp} SP)
   3. story-03.md - {title} ({sp} SP)
   ...

   Abhängigkeiten: {dependency_count} Story-Verknüpfungen

   Import starten? (ja/nein)
   ```

### 3. Import mit Subagent

**WICHTIG:** Nutze den `jira-importer` Subagent

a) **Bereite Input vor**
   Erstelle temporäre Config: `epics/{epic_folder}/.jira-import-config.json`
   ```json
   {
     "epic_folder": "epic-001-cms-migration-und-setup",
     "epic_path": "epics/epic-001-cms-migration-und-setup/epic.md",
     "jira_config": {
       "project_key": "WEB",
       "base_url": "https://acme.atlassian.net",
       "epic_issue_type": "Epic",
       "story_issue_type": "Story",
       "link_type_blocks": "Blocks",
       "custom_fields": {
         "epic_link": "customfield_10014",
         "story_points": "customfield_10016"
       }
     }
   }
   ```

b) **Starte jira-importer Subagent**
   ```
   🚀 Starte Jira-Import für Epic: {epic_name}

   Der jira-importer Subagent wird nun:
   1. Epic in Jira erstellen
   2. Alle Stories erstellen und mit Epic verknüpfen
   3. Story-Abhängigkeiten als Links erstellen
   4. Mapping-Datei speichern

   Bitte warten...
   ```

   Nutze Task-Tool:
   ```
   Task: Jira-Import für {epic_name}

   Prompt:
   "Importiere das Epic aus dem Ordner epics/{epic_folder} zu Jira.

   Lies die Konfiguration aus: epics/{epic_folder}/.jira-import-config.json

   Erstelle:
   1. Jira Epic mit allen Metadaten
   2. Alle Jira Stories mit Epic Link
   3. Story-Abhängigkeiten als Jira Links
   4. Mapping-Datei: epics/{epic_folder}/jira-mapping.json

   Gib eine detaillierte Zusammenfassung zurück mit:
   - Jira Epic Key und URL
   - Liste aller Story Keys und URLs
   - Anzahl verknüpfter Abhängigkeiten
   - Eventuelle Fehler oder Warnings

   Bei Fehlern: Fahre mit verbleibenden Stories fort und liste Fehler am Ende."

   Subagent: jira-importer
   ```

### 4. Ergebnisse verarbeiten

a) **Validiere Subagent-Output**
   - Prüfe ob `jira-mapping.json` erstellt wurde
   - Lies Mapping-Datei
   - Extrahiere Epic Key und Story Keys

b) **Zeige Zusammenfassung**
   ```
   ✅ JIRA-IMPORT ERFOLGREICH: {epic_name}

   📊 Epic:
      Jira Key: {epic_jira_key}
      URL: {epic_url}
      Status: Erstellt

   📝 Stories importiert: {success_count}/{total_count}
      ✅ story-01.md → PROJ-124 - {title} ({sp} SP)
      ✅ story-02.md → PROJ-125 - {title} ({sp} SP)
      ✅ story-03.md → PROJ-126 - {title} ({sp} SP)
      ...

   🔗 Abhängigkeiten verknüpft: {dependency_count}
   📈 Gesamt Story Points: {total_sp}
   ⏱️  Import-Dauer: {duration}

   📁 Mapping gespeichert: epics/{epic_folder}/jira-mapping.json

   {Falls Fehler auftraten:}
   ⚠️  Probleme ({error_count}):
      ❌ story-04.md - Fehler: {error_message}

   🔗 Jira-Links:
      Epic: {epic_url}
      Board: {board_url}
   ```

c) **Bei Fehlern**
   ```
   ⚠️  IMPORT MIT PROBLEMEN ABGESCHLOSSEN

   ✅ Erfolgreich: {success_count}/{total_count} Stories
   ❌ Fehlgeschlagen: {error_count}

   Fehler-Details:
   1. story-04.md - {error_message}
   2. story-07.md - {error_message}

   Optionen:
   1. Fehlgeschlagene Stories manuell in Jira anlegen
   2. Stories korrigieren und erneut importieren (nur fehlgeschlagene)
   3. Fortfahren (fehlgeschlagene Stories überspringen)

   Ihre Wahl: (1/2/3)
   ```

### 5. Post-Import Aktionen

a) **Aktualisiere Epic-Datei (optional)**
   Füge Jira-Info zum epic.md hinzu:
   ```markdown
   <!-- Jira Import Info -->
   **Jira Epic:** [PROJ-123](https://acme.atlassian.net/browse/PROJ-123)
   **Importiert am:** 2025-11-17
   ```

b) **Cleanup**
   - Lösche `.jira-import-config.json` (temporary)
   - Behalte `jira-mapping.json` (permanent)

c) **Nächste Schritte vorschlagen**
   ```
   🎯 Nächste Schritte:

   1. Epic in Jira reviewen: {epic_url}
   2. Stories dem Sprint zuweisen (falls Scrum)
   3. Workflow-Status prüfen
   4. Weiteres Epic importieren mit /07-importiere-epic-zu-jira
   5. Oder alle verbleibenden Epics mit /08-importiere-alle-zu-jira

   Weiteres Epic importieren? (ja/nein)
   ```

## Re-Import Handling

Falls Epic bereits importiert wurde (jira-mapping.json existiert):

### Option A: Update
```
⚠️  Dieses Epic wurde bereits importiert:
Epic: PROJ-123 (erstellt am {date})

Möchten Sie:
1. Überspringen (nichts tun)
2. Aktualisieren (Epic und Stories in Jira updaten)
3. Neu erstellen (neues Epic + Stories, alte bleiben)

Empfehlung: Option 1 (Überspringen)

Ihre Wahl: (1/2/3)
```

### Bei Option 2 (Update):
- Verwende existierende Jira Keys aus Mapping
- Update Epic Description, Labels, etc.
- Neue Stories: Erstellen
- Existierende Stories: Updaten
- Gelöschte Stories: In Jira lassen (Warnung)

## Jira-Konfiguration

### Erste Nutzung
Falls keine Jira-Config existiert, erstelle:
```
📋 Jira-Konfiguration Setup

Es wurde keine Jira-Konfiguration gefunden.
Lassen Sie uns eine erstellen:

1. Jira Project Key (z.B. "PROJ", "WEB"):
   > {user_input}

2. Jira Base URL (z.B. "https://your-company.atlassian.net"):
   > {user_input}

3. Epic Issue Type (Standard: "Epic"):
   > {user_input oder Enter für Standard}

4. Story Issue Type (Standard: "Story"):
   > {user_input oder Enter für Standard}

Konfiguration speichern in: .jira-config.json? (ja)
```

Speichere in Projekt-Root: `.jira-config.json`

### Custom Fields Detection
```
🔍 Ermittle Jira Custom Fields...

Versuche automatisch zu erkennen:
- Epic Link Field: customfield_10014 ✅
- Story Points Field: customfield_10016 ✅

Falls falsch, können Sie dies in .jira-config.json anpassen.
```

## Fehlerbehandlung

### Epic nicht gefunden
```
❌ Epic nicht gefunden: {epic_id}

Verfügbare Epics:
{Liste der Epics}

Bitte wählen Sie ein verfügbares Epic.
```

### Keine Stories vorhanden
```
⚠️  Epic {epic_name} hat keine Stories!

Sie müssen erst Stories erstellen mit:
/05-generiere-stories

Abbruch.
```

### Jira MCP Tool nicht verfügbar
```
❌ Jira MCP Tool nicht verfügbar!

Bitte stellen Sie sicher, dass:
1. MCP Server für Jira konfiguriert ist
2. Verbindung zu Jira funktioniert
3. Authentifizierung korrekt ist

Hilfe: https://docs.mcp.io/jira-integration

Abbruch.
```

### Jira API Fehler
```
❌ Jira API Fehler beim Erstellen von {item}

Fehler: {error_message}

Mögliche Ursachen:
- Fehlende Berechtigungen
- Ungültiger Project Key
- Required Fields fehlen
- Network/Timeout Probleme

Möchten Sie:
1. Wiederholen
2. Überspringen
3. Abbrechen

Ihre Wahl: (1/2/3)
```

## Output

- Datei: `epics/{epic_folder}/jira-mapping.json` - Mapping lokale Keys → Jira Keys
- Optional: Aktualisierte `epic.md` mit Jira-Links
- Konsolenausgabe: Detaillierte Zusammenfassung mit URLs

## Qualitätskriterien

Ein erfolgreicher Import bedeutet:
- ✅ Epic in Jira erstellt mit korrektem Issue Type
- ✅ Alle Stories in Jira erstellt
- ✅ Epic Link bei jeder Story gesetzt
- ✅ Story-Abhängigkeiten als Jira Issue Links erstellt
- ✅ Labels und Priority übernommen
- ✅ Story Points gesetzt (falls verfügbar)
- ✅ Mapping-Datei vollständig
- ✅ Alle Jira URLs funktionieren
- ✅ Markdown korrekt zu Jira Markup konvertiert

## Wichtig

### Keine automatischen Änderungen an Stories
Dieser Import ist read-only bezüglich der lokalen Dateien:
- Lokale epic.md und story-XX.md werden NICHT verändert
- Nur jira-mapping.json wird erstellt
- Original-Dateien bleiben Quelle der Wahrheit

### Idempotenz
Mehrfaches Ausführen sollte sicher sein:
- Prüfe auf Duplikate
- Frage User bei Re-Import
- Update statt Create bei existierenden Issues

---

**Version:** 1.0
**Letzte Aktualisierung:** November 2025
