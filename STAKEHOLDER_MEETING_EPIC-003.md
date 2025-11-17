# Stakeholder-Meeting: EPIC-003 Mehrsprachigkeit & Internationalisierung

**Meeting-Datum:** [TBD]
**Teilnehmer:**
- TechnoMech: Projektleiter, Marketing, IT
- Agentur: Product Owner, Tech Lead
- Optional: SEO-Experte, Designagentur

**Dauer:** 60 Minuten
**Ziel:** Scope-Klärung für 3 Features in EPIC-003

---

## Agenda

1. **Kontext & Hintergrund** (5 Min)
2. **Scope-Frage 1: Sprachumschalter-Funktionalität** (20 Min)
3. **Scope-Frage 2: Hreflang-Tags** (15 Min)
4. **Scope-Frage 3: URL-Format** (10 Min)
5. **Entscheidungen & Nächste Schritte** (10 Min)

---

## 1. Kontext & Hintergrund

### Anforderungsdokument (Abschnitt 6.1)

**Explizite Anforderungen:**
- "Vorbereitung der Infrastruktur für zukünftige Spracherweiterungen"
- "Initial: Deutsch"
- "Geplant (Phase 2): Englisch, Französisch"

**Keine Erwähnung von:**
- Sprachumschalter-UI-Element
- Hreflang-Tags
- Spezifischem URL-Format

### Warum dieses Meeting?

Bei der Epic-Generierung wurden **3 Best-Practice-Features** ergänzt, die nicht explizit im Anforderungsdokument stehen. Diese sind sinnvoll, müssen aber mit TechnoMech abgestimmt werden.

---

## 2. Scope-Frage 1: Sprachumschalter-Funktionalität ⚠️ WICHTIGSTE ENTSCHEIDUNG

### Was wurde erstellt?

**Story EPIC-003-S03:** Komplette Sprachumschalter-Funktionalität
- UI-Element im Header/Footer
- Navigation zur äquivalenten Seite in anderer Sprache
- Fallback wenn Zielseite nicht existiert
- Cookie-Persistierung der Sprachwahl

**Story Points:** 2 SP
**Geschätzter Aufwand:** 1-2 Tage Entwicklung

### Problem

**Anforderungsdokument sagt:**
- Nur "Vorbereitung der Infrastruktur"
- Initial nur Deutsch ausgeliefert

**Frage:**
- Macht ein Sprachumschalter Sinn, wenn nur **eine** Sprache verfügbar ist?

### Optionen zur Entscheidung

#### Option A: ✅ Sprachumschalter JETZT implementieren
**Vorteile:**
- Infrastruktur ist von Anfang an komplett
- Go-Live für EN/FR in Phase 2 ist einfacher (nur Content hinzufügen)
- Zeigt Internationalität der TechnoMech GmbH
- Nutzer sehen, dass weitere Sprachen geplant sind

**Nachteile:**
- Aufwand jetzt (2 SP = 1-2 Tage)
- Sprachumschalter zeigt initial nur "Deutsch" (könnte verwirrend sein)
- Design-Agentur muss Sprachumschalter-Design liefern

**Empfehlung Agentur:** Ja, wenn Phase 2 (EN/FR) innerhalb 6-12 Monate geplant ist

#### Option B: ⏸️ Sprachumschalter in PHASE 2 (bei EN/FR Go-Live)
**Vorteile:**
- Kein Aufwand jetzt
- Sprachumschalter erscheint erst, wenn mehrere Sprachen verfügbar
- Fokus auf Kernfunktionalität für Phase 1

**Nachteile:**
- Zusätzlicher Aufwand in Phase 2 (Frontend-Änderung)
- Potenzielle Design-Änderung (Header-Layout)
- Infrastruktur-Vorbereitung muss trotzdem jetzt erfolgen (Story-01, 02, 04, 05)

**Empfehlung Agentur:** Nur wenn Phase 2 unsicher oder >2 Jahre entfernt

#### Option C: 🔀 Sprachumschalter als "OPTIONAL" markieren
**Vorteile:**
- Flexibilität: Kann später entschieden werden
- Story bleibt im Backlog
- Infrastruktur-Stories (01, 02, 04, 05) werden auf jeden Fall umgesetzt

**Nachteile:**
- Unklarheit bei Sprint Planning
- Potenzielle Verzögerung

### Entscheidungs-Hilfe

**Fragen an TechnoMech:**

1. **Wann ist Phase 2 (EN/FR) realistisch geplant?**
   - [ ] Innerhalb 6 Monate → **Option A empfohlen**
   - [ ] 6-12 Monate → **Option A oder C**
   - [ ] 12-24 Monate → **Option B oder C**
   - [ ] Unsicher/Keine Planung → **Option B**

2. **Wie wichtig ist Internationalität im Markenauftritt?**
   - [ ] Sehr wichtig (europaweit tätig) → **Option A**
   - [ ] Mittel → **Option C**
   - [ ] Niedrig → **Option B**

3. **Budget-Überlegungen:**
   - 2 SP jetzt vs. ca. 3-4 SP später (Frontend-Änderung + Testing)

### 🎯 Entscheidung

**TechnoMech entscheidet:**
- [ ] **Option A:** Sprachumschalter jetzt implementieren → Story EPIC-003-S03 bleibt im Scope
- [ ] **Option B:** Sprachumschalter in Phase 2 → Story EPIC-003-S03 wird entfernt, in Phase-2-Backlog verschoben
- [ ] **Option C:** Als Optional markieren → Story EPIC-003-S03 Priority auf "Low" setzen

**Begründung:** _________________________________

**Auswirkung auf Design:**
- [ ] Designagentur muss Sprachumschalter-Design liefern (wenn Option A)
- [ ] Designagentur informieren, dass Header-Bereich für zukünftigen Sprachumschalter Platz lassen soll (wenn Option B/C)

---

## 3. Scope-Frage 2: Hreflang-Tags (SEO Best Practice)

### Was wurde erstellt?

**Story EPIC-003-S05:** SEO-Optimierung für mehrsprachige Website
- Hreflang-Tags für alle Sprachversionen
- Sprachspezifische Meta-Tags
- XML-Sitemap mit Sprachkennzeichnung
- Canonical-Tags

**Story Points:** 3 SP
**Geschätzter Aufwand:** 2-3 Tage

### Hintergrund: Was sind Hreflang-Tags?

Hreflang-Tags teilen Google mit, welche Sprachversionen einer Seite existieren:

```html
<link rel="alternate" hreflang="de" href="https://technomech.de/produkte" />
<link rel="alternate" hreflang="en" href="https://technomech.de/en/products" />
<link rel="alternate" hreflang="fr" href="https://technomech.de/fr/produits" />
```

**Nutzen:**
- Google zeigt deutschen Nutzern die deutsche Seite
- Vermeidet "Duplicate Content" Probleme
- Verbessert SEO-Rankings in allen Sprachen

### Problem

**Anforderungsdokument sagt:**
- Abschnitt 5.1 erwähnt "strukturierte Daten (Schema.org)" aber **NICHT** hreflang

### SEO-Experten-Meinung

Hreflang-Tags sind **unverzichtbar** für mehrsprachige Websites:
- Ohne Hreflang: Google könnte falsche Sprachversion anzeigen
- SEO-Rankings leiden, wenn mehrere Sprachversionen konkurrieren
- Best Practice seit 2011, von Google empfohlen

### Optionen

#### Option A: ✅ Hreflang-Tags implementieren (EMPFOHLEN)
**Vorteile:**
- SEO-Best-Practice
- Vermeidet zukünftige Probleme in Phase 2
- Geringer Aufwand (technisch einfach)

**Nachteile:**
- 3 SP Aufwand jetzt
- Nicht explizit gefordert

**Agentur-Empfehlung:** ✅ **JA** - Hreflang ist Standard für mehrsprachige Sites

#### Option B: ❌ Hreflang-Tags weglassen
**Vorteile:**
- Kein Aufwand jetzt

**Nachteile:**
- SEO-Probleme in Phase 2 (EN/FR)
- Nachträgliche Implementierung aufwendiger
- Google könnte deutsche Seiten für englische Nutzer anzeigen

**Agentur-Empfehlung:** ❌ **NICHT empfohlen**

### 🎯 Entscheidung

**TechnoMech entscheidet:**
- [ ] **Option A:** Hreflang-Tags implementieren (als SEO-Best-Practice) → Story EPIC-003-S05 bleibt
- [ ] **Option B:** Hreflang-Tags weglassen → Story EPIC-003-S05 wird reduziert (nur Meta-Tags, Sitemap)

**Begründung:** _________________________________

**Hinweis:** Falls SEO-Agentur/Berater beauftragt ist, bitte Meinung einholen.

---

## 4. Scope-Frage 3: URL-Format

### Was wurde erstellt?

**Story EPIC-003-S02:** URL-Struktur und Routing
- Spezifisches Format: `/de/`, `/en/`, `/fr/`
- Beispiele:
  - Deutsch: `https://technomech.de/de/produkte`
  - Englisch: `https://technomech.de/en/products`
  - Französisch: `https://technomech.de/fr/produits`

### Problem

**Anforderungsdokument sagt:**
- Abschnitt 5.1: "Saubere URL-Struktur (sprechende URLs)"
- **KEIN** spezifisches Format vorgegeben

### Alternative URL-Formate

**Option 1: Sprachpräfix im Pfad** `/de/`, `/en/`, `/fr/`
- Beispiel: `technomech.de/de/produkte`
- ✅ Vorteile: Einfach, klar erkennbar, SEO-freundlich
- ⚠️ Nachteile: Längere URLs

**Option 2: Subdomain** `de.technomech.de`, `en.technomech.de`
- Beispiel: `de.technomech.de/produkte`
- ✅ Vorteile: Sprachen technisch getrennt
- ⚠️ Nachteile: Mehr DNS/SSL-Aufwand, schlechter für SEO

**Option 3: Separate Domains** `technomech.de`, `technomech.com`, `technomech.fr`
- Beispiel: `technomech.de` (DE), `technomech.com` (EN)
- ✅ Vorteile: Länderspezifische TLDs
- ⚠️ Nachteile: Hoher Aufwand, mehrfache Kosten

**Option 4: Sprachparameter** `?lang=de`
- Beispiel: `technomech.de/produkte?lang=de`
- ✅ Vorteile: Einfach technisch
- ❌ Nachteile: Schlecht für SEO, nicht empfohlen

### SEO-Empfehlung

**Google empfiehlt:** Option 1 (Sprachpräfix im Pfad) oder Option 2 (Subdomain)

Für TechnoMech empfiehlt Agentur: **Option 1** (Sprachpräfix)
- Einfachste Implementierung
- Beste SEO-Eigenschaften
- Ein SSL-Zertifikat reicht

### 🎯 Entscheidung

**TechnoMech entscheidet URL-Format:**
- [ ] **Option 1:** Sprachpräfix `/de/`, `/en/`, `/fr/` (empfohlen)
- [ ] **Option 2:** Subdomain `de.technomech.de`
- [ ] **Option 3:** Separate Domains (hoher Aufwand)
- [ ] **Option 4:** Parameter `?lang=` (nicht empfohlen)
- [ ] **Andere:** _________________________________

**Begründung:** _________________________________

**Auswirkung:**
- Story EPIC-003-S02 wird mit gewähltem Format aktualisiert
- SEO-Strategie (Hreflang, Sitemap) basiert auf dieser Entscheidung

---

## 5. Phase-2-Zeitplan

### Frage an TechnoMech

**Wann ist realistisch geplant, EN/FR live zu schalten?**

- [ ] Innerhalb 6 Monate nach Go-Live (Phase 1)
- [ ] 6-12 Monate nach Go-Live
- [ ] 12-24 Monate nach Go-Live
- [ ] Noch unklar / keine feste Planung

**Hinweis in Story-Notizen:** "Phase 2 (Englisch/Französisch) ist für 6-12 Monate nach Go-Live geplant"

**Ist dieser Zeitrahmen korrekt?**
- [ ] Ja, bestätigt
- [ ] Nein, bitte anpassen auf: _________________________________

---

## 6. Design-Abhängigkeiten

### Falls Sprachumschalter implementiert wird (Frage 1, Option A)

**Designagentur muss liefern:**
- [ ] Sprachumschalter-Design (Flaggen? Sprachkürzel? Dropdown?)
- [ ] Position (Header? Footer? Beide?)
- [ ] Mobile-Darstellung
- [ ] Hover/Active States

**Kontakt zu Designagentur:**
- [ ] TechnoMech kontaktiert Designagentur
- [ ] Agentur kontaktiert Designagentur
- [ ] Bereits geklärt (Design liegt vor)

**Deadline für Design:** _________________________________

---

## 7. Zusammenfassung & Nächste Schritte

### Entscheidungen getroffen

| Frage | Entscheidung | Auswirkung |
|-------|--------------|------------|
| 1. Sprachumschalter | [ ] Option A / B / C | Story-03: Im Scope / Entfernen / Optional |
| 2. Hreflang-Tags | [ ] Ja / Nein | Story-05: Behalten / Reduzieren |
| 3. URL-Format | [ ] Option _____ | Story-02: Format aktualisieren |
| 4. Phase-2-Zeitplan | _____________ | Notizen aktualisieren |

### Action Items

**Agentur:**
- [ ] Stories in EPIC-003 gemäß Entscheidungen anpassen
- [ ] Validierungsbericht aktualisieren
- [ ] Bei Option A (Sprachumschalter): Designagentur kontaktieren
- [ ] Epic-003 als "READY" markieren nach Anpassungen

**TechnoMech:**
- [ ] Bei Option A: Designagentur beauftragen (Sprachumschalter-Design)
- [ ] Phase-2-Planung (EN/FR) intern konkretisieren
- [ ] SEO-Strategie mit SEO-Berater abstimmen (falls vorhanden)

### Timeline

- **Anpassungen durch Agentur:** 1-2 Tage nach Meeting
- **Design (falls erforderlich):** [Deadline eintragen]
- **EPIC-003 Ready for Sprint Planning:** _________________________________

---

## 8. Meeting-Protokoll

**Teilnehmer:**
- _________________________________
- _________________________________
- _________________________________

**Entscheidungen:** (siehe Abschnitt 7)

**Offene Punkte:**
- _________________________________
- _________________________________

**Nächstes Meeting:** _________________________________

---

**Erstellt:** 2025-11-17
**Vorbereitet von:** Claude Code - Agentur Product Owner
**Dokument-Status:** Entwurf für Stakeholder-Meeting
