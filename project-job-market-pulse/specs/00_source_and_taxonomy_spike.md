# Spec 00: Source & Taxonomy Spike

| Field | Value |
| :--- | :--- |
| **Status** | `Draft (Pending Approval)` |
| **Owner** | Xavier Ruiz |
| **Component** | `project-job-market-pulse/findings/` · Research spike |
| **Archetype / Tier** | Data Pipeline (discovery) · Mini-Spec (`7 TCs`) |
| **Footprint (est.)** | ~4 files · ~300 changed lines (budget: ≤ 15 files, ≤ 800 lines; excl. lockfiles/generated) |
| **Depends On** | none |

---

## 1. Overview & Design

### TL;DR
The project plan leaves three questions open that every later spec depends on: which job-data sources are legal and usable, how postings map to the four role families, and whether each family has enough volume to chart on its own. This spec defines a time-boxed spike that answers them with measured sample data and records the answers as reviewed findings, so the ingestion and modelling specs start from facts instead of guesses.

### Architecture

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart LR
    subgraph Inputs["1. Inputs"]
        CAND(["Candidate source categories\nfrom the project plan"])
        SMP[("Daily sample pulls\nlocal only · never committed")]
    end

    subgraph Analysis["2. Analysis"]
        SCORE{"Source scorecard\nlegal · access · history\nsignal · cost"}
        TAX["Role taxonomy v0\nrules over title + description"]
        VOL["Volume per role family\nper day · over sample window"]
    end

    subgraph Findings["3. Reviewed Findings"]
        SRC[("Shortlist + terms notes")]
        REF[("Taxonomy reference data")]
        THR[("Minimum-volume threshold")]
    end

    CAND ==>|"evaluate"| SCORE
    SCORE ==>|"pass: pull samples"| SMP
    SMP ==>|"classify"| TAX
    TAX ==>|"count"| VOL
    SCORE ==>|"record"| SRC
    TAX ==>|"version"| REF
    VOL ==>|"decide"| THR

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7
    classDef guard fill:#3B0764,stroke:#E879F9,stroke-width:2px,stroke-dasharray:5 3,color:#FAF5FF

    class TAX,VOL service
    class SMP,SRC,REF,THR store
    class CAND external
    class SCORE guard

    style Inputs fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
    style Analysis fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
    style Findings fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
```

### Key Design Decisions
- **Measure, then specify:** per-family data sufficiency is an empirical question, so the spike samples real data rather than reasoning about it.
- **Samples stay local:** source terms often forbid redistribution, so raw samples are never committed; only counts, schemas and conclusions are.

### Done Looks Like
- The findings in §4 exist, are reviewed in a PR, and answer every decision in §4.1.
- `TC-001`–`TC-007` pass.

---

## 2. Scope

### In Scope
- Score candidate source categories against fixed criteria and shortlist at least one postings source and one macro source.
- Pull a multi-day sample from each shortlisted source for local analysis.
- Draft a versioned role taxonomy for the four role families plus an `other` bucket.
- Measure daily posting volume per role family and set the minimum-volume threshold.
- Record which fields each shortlisted source exposes, for the later Bronze table specs.

### Out of Scope (Non-Goals)
- **Ingestion code, scheduling or storage:** the spike writes nothing to the platform; those are later specs.
- **Skills extraction, salary normalization, deduplication logic:** measured only as feasibility notes, not built.

---

## 3. Functional Requirements

### Source Evaluation

| ID | What | Why | How |
| :--- | :--- | :--- | :--- |
| `REQ-01` | Score every candidate source category on the fixed criteria | Prevents picking a source by familiarity and surfaces legal risk early | One scorecard row per source per §4.2 |
| `REQ-02` | Record usage terms per shortlisted source | A source can become unusable overnight if terms forbid storage or reuse | Terms note with link and retrieval date per source |
| `REQ-03` | Pull a daily sample over the minimum window | Lifecycle and volume cannot be judged from one snapshot | Consecutive daily pulls kept in a local, untracked location |

### Taxonomy and Volume

| ID | What | Why | How |
| :--- | :--- | :--- | :--- |
| `REQ-04` | Publish role taxonomy v0 as reviewed reference data | Every later layer needs one agreed definition of the four families | Versioned file listing family, matching rules and an `other` fallback per §4.3 |
| `REQ-05` | Measure daily posting volume per role family | Decides which families can be charted alone | Count classified samples per family per day and report min, median and max |
| `REQ-06` | Set the minimum-volume threshold | Stops thin families from showing misleading trends | Threshold chosen from the measured distribution; below it a family appears only in the combined view |
| `REQ-07` | Record exposed fields per shortlisted source | Lets the Bronze table specs be written without re-exploring | Field inventory table per source |

---

## 4. Contract & Blueprint

### 4.1 Decisions the Findings Must Contain

| Decision | Content | Consumed By |
| :--- | :--- | :--- |
| First postings source | One source with scorecard and terms note | Ingestion and table specs |
| First macro source | One source with scorecard and terms note | Ingestion and table specs |
| Geographic scope | Region(s) covered, stated once | Domain description |
| Taxonomy v0 | Reference file and version | Normalization specs |
| Minimum-volume threshold | One number with the measured evidence | Dashboard and gold-product specs |
| Snapshot cadence | How often to pull so lifecycle can be derived | Ingestion spec |

### 4.2 Scorecard Criteria

| Criterion | Pass Condition | Weight |
| :--- | :--- | :--- |
| Terms | Storage and analytical reuse are permitted | Gate (fail excludes) |
| Access | Stable, documented, no credentials that cost money | Gate (fail excludes) |
| History | Past data available, or daily accumulation is feasible | High |
| Tech-role signal | Enough software and data roles to classify | High |
| Field richness | Title, description, location, posted date at minimum | Medium |
| Run cost | Fits a free tier at one pull per day | Medium |

### 4.3 Taxonomy Reference Data

| Field | Type | Rule |
| :--- | :--- | :--- |
| `version` | integer | Increments on any rule change |
| `family` | string | One of the four families or `other` |
| `rules` | list | Title and description matchers, evaluated in a stated precedence |

A posting matches exactly one family; ties resolve by the stated precedence.

### 4.4 Sample Parameters

| Parameter | Default | Constraint |
| :--- | :--- | :--- |
| Sample window | 7 consecutive days | Not fewer than 7 |
| Pull frequency | Once per day | Within source rate limits and free tier |

---

## 5. Invariants & Failure Modes

### Key Invariants
- **No raw data in git:** only counts, schemas, terms notes and taxonomy rules are committed.
- **Gates are binary:** a source failing the terms or access gate is excluded regardless of other scores.

### Failure Modes

| Condition | Expected Behavior | Guarantee |
| :--- | :--- | :--- |
| No source passes the gates | Findings state this and the project stops at this spec | No downstream spec is drafted on an unusable source |
| A family is below threshold in every source | Family is recorded as combined-view only | Dashboard scope shrinks, not the platform design |
| Taxonomy leaves most postings in `other` | Rules are revised and counts re-measured | Volumes are reported only for an accepted taxonomy |

---

## 6. Acceptance & Verification (`TC-*`)

| Case | Scenario | Pass Condition |
| :--- | :--- | :--- |
| `TC-001` (`REQ-01`) | Scorecard completeness | Every candidate category has a row with every §4.2 criterion scored |
| `TC-002` (`REQ-02`) | Terms recorded | Each shortlisted source has a terms note with link and retrieval date |
| `TC-003` (`REQ-03`) | Sample window | Each shortlisted source has at least 7 consecutive daily pulls, none committed to git |
| `TC-004` (`REQ-04`) | Taxonomy valid | `role_taxonomy.yaml` has a version, the four families plus `other`, and a stated precedence |
| `TC-005` (`REQ-05`) | Volumes reported | `volume.md` lists min, median and max daily postings per family per source |
| `TC-006` (`REQ-06`) | Threshold evidenced | One threshold number is stated with the window it was derived from |
| `TC-007` (`REQ-07`) | Fields inventoried | Each shortlisted source lists title, description, location and posted-date availability |
