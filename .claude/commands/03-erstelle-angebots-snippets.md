# Erstelle Angebots-Snippets für kommerzielle Nutzung

## Ziel
Transformiere technische Anforderungen in kommerzielle Angebots-Textbausteine, die eine Agentur für Angebotserstellung nutzen kann.

## Voraussetzung
- Anforderungsdokument ist bekannt
- Optional: `epics-clusters.json` existiert (für bessere Strukturierung)

## Kontext-Engineering
- Nutze `epics-clusters.json` als Struktur-Grundlage
- Lies nur bei Bedarf spezifische Abschnitte des Original-Anforderungsdokuments
- Arbeite Cluster für Cluster, um Context zu sparen

## Aufgabe

1. **Identifiziere Anforderungsdokument**
   - Frage User nach Pfad oder nutze bekanntes Dokument
   - Prüfe ob `epics-clusters.json` existiert

2. **Extrahiere kommerzielle Informationen**
   Für jeden thematischen Bereich, erstelle:
   - **Leistungsbeschreibung**: Was wird gemacht? (kundenorientiert)
   - **Nutzen-Argumentation**: Warum ist das wichtig?
   - **Technische Highlights**: Besondere technische Lösungen
   - **Aufwandsschätzung**: Grobe Kategorisierung (klein/mittel/groß)

3. **Erstelle Snippet-Kategorien**
   Strukturiere Snippets nach:
   - **Executive Summary**: Projekt-Übersicht, Ziele, Nutzen
   - **Leistungspakete**: Gruppierte Funktionalitäten
   - **Technologie-Stack**: Eingesetzte Technologien und deren Vorteile
   - **Projektansatz**: Methodik, Qualitätssicherung, Prozesse
   - **Zusatzleistungen**: Optional buchbare Services

4. **Format für Angebots-Snippets**
   Erstelle Datei: `angebots-snippets.md`

   Struktur:
   ```markdown
   # Angebots-Textbausteine

   ## Executive Summary

   ### Projektziel
   [Kundenzentrierte Beschreibung des Projektziels]

   ### Geschäftlicher Nutzen
   [Welche Business-Probleme werden gelöst?]

   ---

   ## Leistungspakete

   ### Leistungspaket 1: [Name]

   **Beschreibung:**
   [Kundenorientierte Beschreibung der Leistungen]

   **Umfang:**
   - [Leistung 1]
   - [Leistung 2]
   - [Leistung 3]

   **Nutzen:**
   - [Nutzen 1]
   - [Nutzen 2]

   **Technische Highlights:**
   - [Highlight 1]
   - [Highlight 2]

   **Aufwand:** [Klein/Mittel/Groß] - [X-Y Personentage]

   ---
   ```

5. **Tone of Voice**
   - Professionell und lösungsorientiert
   - Nutzen vor Features
   - Technisch präzise, aber verständlich
   - Überzeugend ohne übertrieben zu sein
   - Konkrete Beispiele wo möglich

6. **Spezielle Snippets**
   Erstelle auch:
   - **Risiken und Mitigationen**: Transparente Darstellung möglicher Herausforderungen
   - **Abgrenzung**: Was ist explizit NICHT im Scope
   - **Erfolgskriterien**: Messbare Projektziele
   - **Referenz-Argumentation**: Vergleichbare Projekte (generisch)

## Output
- Datei: `angebots-snippets.md`
- Struktur: Nach Leistungspaketen gruppiert
- 5-15 Leistungspakete mit jeweils detaillierten Snippets

## Verwendung
Diese Snippets können direkt in Angebots-Dokumente kopiert und kundenbezogen angepasst werden.

## Qualitätskriterien
- Jedes Snippet ist standalone verwendbar
- Klare Trennung von Nutzen und Features
- Aufwandsschätzungen sind realistisch und konsistent
- Keine technischen Anforderungen ohne Business-Begründung
- Sprache ist verkaufsorientiert aber ehrlich
