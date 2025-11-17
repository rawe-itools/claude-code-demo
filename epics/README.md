# Website Relaunch TechnoMech - Epics & Stories

Generiert am: 2025-11-17

## Projekt-Übersicht

**Projekt:** Website Relaunch TechnoMech
**Projekt-Key:** WMRL
**Quelle:** Anforderungen/Website-Relaunch.md

**Gesamt:**
- 15 Epics
- 132 Dateien (15 Epics + 117 Stories)
- 437 Story Points
- 4 Projektphasen

## Epics nach Phase

### Phase 1: Foundation & Infrastructure (68 SP)

| Epic-ID | Epic Name | Priority | Stories | Story Points | Ordner |
|---------|-----------|----------|---------|--------------|--------|
| EPIC-001 | Hosting & Infrastruktur Setup | Critical | 7 | 21 | epic-001-hosting-infrastruktur-setup |
| EPIC-002 | CMS Migration & FirstSpirit Setup | Critical | 10 | 34 | epic-002-cms-migration-firstspirit-setup |
| EPIC-003 | Mehrsprachigkeit & Internationalisierung | High | 5 | 13 | epic-003-mehrsprachigkeit-internationalisierung |

### Phase 2: Core Development (239 SP)

| Epic-ID | Epic Name | Priority | Stories | Story Points | Ordner |
|---------|-----------|----------|---------|--------------|--------|
| EPIC-004 | Redaktionelle Module & Templates | Critical | 9 | 57 | epic-004-redaktionelle-module-templates |
| EPIC-005 | Frontend & Design Implementation | Critical | 10 | 34 | epic-005-frontend-design-implementation |
| EPIC-006 | Formulare & Interaktionen | High | 7 | 21 | epic-006-formulare-interaktionen |
| EPIC-007 | News & Blog System | Medium | 5 | 13 | epic-007-news-blog-system |
| EPIC-008 | SEO & Marketing Integration | High | 8 | 21 | epic-008-seo-marketing-integration |
| EPIC-009 | Content Migration | Critical | 12 | 55 | epic-009-content-migration |
| EPIC-010 | Produktkatalog & Features | Critical | 8 | 34 | epic-010-produktkatalog-features |

### Phase 3: Advanced Features (102 SP)

| Epic-ID | Epic Name | Priority | Stories | Story Points | Ordner |
|---------|-----------|----------|---------|--------------|--------|
| EPIC-011 | API-Integration Produktdaten | High | 7 | 34 | epic-011-api-integration-produktdaten |
| EPIC-012 | Volltextsuche | High | 8 | 34 | epic-012-volltextsuche |

### Phase 4: Testing, Training & Go-Live (68 SP)

| Epic-ID | Epic Name | Priority | Stories | Story Points | Ordner |
|---------|-----------|----------|---------|--------------|--------|
| EPIC-013 | Testing & Quality Assurance | Critical | 10 | 34 | epic-013-testing-quality-assurance |
| EPIC-014 | Schulung & Dokumentation | High | 7 | 21 | epic-014-schulung-dokumentation |
| EPIC-015 | Go-Live & Support | Critical | 4 | 13 | epic-015-go-live-support |

## Statistiken

**Prioritäten:**
- Critical: 8 Epics (293 SP)
- High: 6 Epics (131 SP)
- Medium: 1 Epic (13 SP)

**Story-Verteilung:**
- Phase 1: 22 Stories (68 SP)
- Phase 2: 59 Stories (239 SP)
- Phase 3: 15 Stories (102 SP)
- Phase 4: 21 Stories (68 SP)

**Durchschnittliche Story Points pro Epic:** 29,1 SP
**Durchschnittliche Story Points pro Story:** 3,7 SP

## Epic-Abhängigkeiten

```mermaid
graph TD
    EPIC001[EPIC-001: Hosting]
    EPIC002[EPIC-002: CMS Migration]
    EPIC003[EPIC-003: Mehrsprachigkeit]
    EPIC004[EPIC-004: Module & Templates]
    EPIC005[EPIC-005: Frontend]
    EPIC006[EPIC-006: Formulare]
    EPIC007[EPIC-007: News/Blog]
    EPIC008[EPIC-008: SEO]
    EPIC009[EPIC-009: Content Migration]
    EPIC010[EPIC-010: Produktkatalog]
    EPIC011[EPIC-011: API Integration]
    EPIC012[EPIC-012: Volltextsuche]
    EPIC013[EPIC-013: Testing]
    EPIC014[EPIC-014: Schulung]
    EPIC015[EPIC-015: Go-Live]

    EPIC001 --> EPIC002
    EPIC002 --> EPIC003
    EPIC002 --> EPIC004
    EPIC004 --> EPIC005
    EPIC004 --> EPIC007
    EPIC004 --> EPIC010
    EPIC005 --> EPIC006
    EPIC005 --> EPIC008
    EPIC004 --> EPIC009
    EPIC007 --> EPIC009
    EPIC010 --> EPIC011
    EPIC009 --> EPIC012
    EPIC010 --> EPIC012
    EPIC005 --> EPIC013
    EPIC006 --> EPIC013
    EPIC009 --> EPIC013
    EPIC010 --> EPIC013
    EPIC011 --> EPIC013
    EPIC012 --> EPIC013
    EPIC013 --> EPIC014
    EPIC013 --> EPIC015
    EPIC014 --> EPIC015
```

## Qualitätskriterien

Alle Epics und Stories wurden auf **Product Owner Level** erstellt:

- Basieren ausschließlich auf Anforderungen aus dem Anforderungsdokument
- KEINE technischen Implementierungsdetails halluziniert
- Technische Entscheidungen mit [TBD] markiert für Team-Refinement
- Akzeptanzkriterien fachlich testbar (Given-When-Then Format)
- Fokus auf "Was" statt "Wie"

## Nächste Schritte

1. **Validierung**: `/06-validiere-epics-und-stories` ausführen
2. **Review**: Product Owner Review der generierten Epics/Stories
3. **Jira Import**: Bei erfolgreicher Validierung mit `/08-importiere-alle-zu-jira`
4. **Team Refinement**: Development Team ergänzt technische Details ([TBD]-Markierungen)

## Ordnerstruktur

```
epics/
├── README.md (diese Datei)
├── epic-001-hosting-infrastruktur-setup/
│   ├── epic.md
│   └── story-01.md ... story-07.md
├── epic-002-cms-migration-firstspirit-setup/
│   ├── epic.md
│   └── story-01.md ... story-10.md
├── epic-003-mehrsprachigkeit-internationalisierung/
│   ├── epic.md
│   └── story-01.md ... story-05.md
├── epic-004-redaktionelle-module-templates/
│   ├── epic.md
│   └── story-01.md ... story-09.md
├── epic-005-frontend-design-implementation/
│   ├── epic.md
│   └── story-01.md ... story-10.md
├── epic-006-formulare-interaktionen/
│   ├── epic.md
│   └── story-01.md ... story-07.md
├── epic-007-news-blog-system/
│   ├── epic.md
│   └── story-01.md ... story-05.md
├── epic-008-seo-marketing-integration/
│   ├── epic.md
│   └── story-01.md ... story-08.md
├── epic-009-content-migration/
│   ├── epic.md
│   └── story-01.md ... story-12.md
├── epic-010-produktkatalog-features/
│   ├── epic.md
│   └── story-01.md ... story-08.md
├── epic-011-api-integration-produktdaten/
│   ├── epic.md
│   └── story-01.md ... story-07.md
├── epic-012-volltextsuche/
│   ├── epic.md
│   └── story-01.md ... story-08.md
├── epic-013-testing-quality-assurance/
│   ├── epic.md
│   └── story-01.md ... story-10.md
├── epic-014-schulung-dokumentation/
│   ├── epic.md
│   └── story-01.md ... story-07.md
└── epic-015-go-live-support/
    ├── epic.md
    └── story-01.md ... story-04.md
```

## Labels-Übersicht

- **infrastructure, hosting, security, devops** (EPIC-001)
- **cms, migration, firstspirit, setup** (EPIC-002)
- **i18n, multilingual, infrastructure** (EPIC-003)
- **cms, templates, modules, content** (EPIC-004)
- **frontend, responsive, performance, accessibility** (EPIC-005)
- **forms, interaction, gdpr, spam-protection** (EPIC-006)
- **news, blog, content, social-media** (EPIC-007)
- **seo, analytics, marketing, tracking, gdpr** (EPIC-008)
- **migration, content, quality-assurance, redirects** (EPIC-009)
- **product-catalog, filtering, products** (EPIC-010)
- **api, integration, pim, erp, products** (EPIC-011)
- **search, elasticsearch, auto-suggest, filtering** (EPIC-012)
- **testing, qa, security, performance, accessibility** (EPIC-013)
- **training, documentation, knowledge-transfer** (EPIC-014)
- **go-live, support, monitoring, warranty** (EPIC-015)

---

*Generiert mit Claude Code am 2025-11-17*
