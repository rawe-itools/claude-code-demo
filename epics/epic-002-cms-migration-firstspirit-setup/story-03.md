---
title: "Benutzer- und Rechteverwaltung"
story_key: "EPIC-002-S03"
epic_key: "EPIC-002"
story_points: 3
priority: "High"
assignee: "[TBD]"
labels: ["cms", "firstspirit", "user-management", "permissions"]
---

## User Story

**Als** CMS-Administrator
**möchte ich** eine strukturierte Benutzer- und Rechteverwaltung mit mindestens 3 Rollen einrichten
**damit** Redakteure, Autoren und Administratoren gemäß ihren Verantwortlichkeiten auf FirstSpirit zugreifen können

## Beschreibung

Einrichtung der Benutzer- und Rechteverwaltung in FirstSpirit gemäß den Anforderungen aus dem Anforderungsdokument. Es müssen mindestens 3 Rollen konfiguriert werden: Administrator, Redakteur und Autor.

Umfang:
- Definition der Rollen und deren Berechtigungen
- Konfiguration der Rollen in FirstSpirit
- Erstellung von Test-Benutzern für jede Rolle
- Dokumentation der Rollen und Berechtigungen
- Vorbereitung für die spätere Redaktionsschulung (EPIC-008)

Die genaue Anzahl der Redakteure ist bekannt: 5-8 Redakteure werden geschult (gemäß Abschnitt 8.1).

## Akzeptanzkriterien

- [ ] **Given** FirstSpirit ist installiert **When** die Rollen-Struktur definiert wird **Then** sind mindestens 3 Rollen spezifiziert (Administrator, Redakteur, Autor) mit klar abgegrenzten Berechtigungen
- [ ] **Given** die Rollen-Definition **When** diese in FirstSpirit konfiguriert wird **Then** sind alle 3 Rollen in FirstSpirit angelegt und funktionsfähig
- [ ] **Given** die konfigurierten Rollen **When** Test-Benutzer erstellt werden **Then** existiert mindestens ein Test-Benutzer pro Rolle zur Verifizierung
- [ ] **Given** die Berechtigungen **When** diese getestet werden **Then** kann jede Rolle nur die ihr zugewiesenen Funktionen ausführen (Prinzip der minimalen Berechtigung)
- [ ] **Given** die Rollen-Konfiguration **When** diese dokumentiert wird **Then** ist für jede Rolle klar beschrieben, welche Berechtigungen sie hat und welche nicht

## Abhängigkeiten

- [ ] EPIC-002-S02: FirstSpirit Basis-Installation muss abgeschlossen sein

## Offene Punkte für Development Team

### Technische Klärung erforderlich
- [ ] [TBD - FirstSpirit Rollen-Konfiguration muss technisch umgesetzt werden]
- [ ] [TBD - Berechtigungsmatrix muss im Detail ausgearbeitet werden]
- [ ] [TBD - Integration mit möglichen externen Authentication-Systemen muss geprüft werden (LDAP, SSO)]

### Fachliche Klärung erforderlich
- [ ] [TBD - Genaue Abgrenzung zwischen Redakteur und Autor muss mit Auftraggeber abgestimmt werden]
- [ ] [TBD - Zusätzliche Rollen über die 3 Basis-Rollen hinaus müssen mit Auftraggeber definiert werden]

### Test-Strategie
- [ ] [TBD - Test-Szenarien für Berechtigungsprüfung müssen definiert werden]

## Definition of Ready

- [x] Anforderungen aus Anforderungsdokument übernommen (Abschnitt 2.2, 8.1, 8.2)
- [x] Akzeptanzkriterien definiert (fachlich)
- [x] Abhängigkeiten identifiziert
- [x] Story Points geschätzt

## Notizen

**Aus Anforderungsdokument (Abschnitt 2.2):**
- Benutzer- und Rechteverwaltung (mindestens 3 Rollen: Administrator, Redakteur, Autor)

**Aus Anforderungsdokument (Abschnitt 8.1):**
- Schulung für 5-8 Redakteure geplant (2 Termine à 4 Stunden)

**Aus Anforderungsdokument (Abschnitt 8.2):**
- Schulung für 2 Administratoren (1 Termin à 4 Stunden)

**Typische Berechtigungen (als Ausgangspunkt für Team-Refinement):**
- **Administrator:** Vollzugriff, System-Verwaltung, Benutzer-Verwaltung
- **Redakteur:** Content erstellen/bearbeiten/freigeben, Media-Management
- **Autor:** Content erstellen/bearbeiten (ohne Freigabe-Berechtigung)

**Hinweis:** Die genaue Abgrenzung muss mit dem Auftraggeber abgestimmt werden, da unterschiedliche Organisations-Modelle möglich sind.

---

**WICHTIG:** Diese Story enthält NUR fachliche Anforderungen auf PO-Level.
Technische Details werden vom Development Team während Sprint Planning/Refinement ergänzt.
