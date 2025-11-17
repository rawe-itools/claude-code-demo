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