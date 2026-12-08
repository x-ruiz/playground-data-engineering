# Job Market Pulse — High-Level Plan

| Field | Value |
| :--- | :--- |
| **Status** | `Ideation` (not a spec; breaks down into specs, see §8) |
| **Owner** | Xavier Ruiz |
| **Goal** | A dashboard showing the state of the job market for software, platform, data and data-platform engineering |
| **Fits into** | [`platform-unified-data`](../../platform-unified-data/README.md) as a new `job_market` domain (Data Mesh, view-first lakehouse) |
| **Lifecycle** | Playground project; graduates to its own repo once stable (`graduate-playground-project`) |

> Everything below is intent and direction. Tool names, field names and schedules are deliberately left open until each spec pins them.

---

## 1. Questions the Dashboard Should Answer

| Theme | Example questions |
| :--- | :--- |
| Demand | Is hiring up or down for each role family over time? Which role family is growing fastest? |
| Skills | Which skills and tools are most requested, and which are rising or fading? |
| Compensation | What are posted and disclosed salary bands per role family, level and region? |
| Shape of work | Remote / hybrid / on-site mix, seniority mix, company-size mix |
| Macro context | How do postings track layoffs and broader labor-market indicators? |

**Granularity: both, as a hierarchy.** The headline trend is all tech roles combined, which is statistically robust even from a small source set. Role families are a drill-down below it, and each family chart shows posting counts so thin data is visible instead of hidden. Whether per-family insight is reliable is an empirical question, so Phase 0 measures daily posting volume per family and sets a minimum-volume threshold below which a family is shown only as part of the combined view. Data platform is the likeliest to fall under it, since few titles say so explicitly.

The four target **role families** (software, platform, data, data platform) are a classification we own. They are not a field any source provides. This is the central modelling problem (see §6).

---

## 2. Batch vs Real-Time

**Recommendation: batch (daily), streaming off.**

- Postings and macro indicators change on the scale of days to months. Minute-level freshness adds cost and complexity without changing a single chart.
- It matches the platform default: Spec 03 `enable_streaming = false` means zero idle compute.
- The raw layer keeps every snapshot, so a later move to higher frequency or streaming only changes the trigger. It does not change the storage design.

Revisit only if a source offers push or webhook delivery that is worth showing live.

---

## 3. Architecture

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart LR
    subgraph Sources["External Sources (candidates, validated in a spike)"]
        JB(["Job postings\nboard feeds · aggregators"])
        TX(["Community hiring threads\nfree-text, monthly"])
        SAL(["Salary disclosures\nbulk public files"])
        MAC(["Macro indicators\nlabor stats · layoffs"])
    end

    subgraph Ingest["Batch Ingestion (per source)"]
        SCH["Scheduler · daily"]
        JOB["Containerized fetch job\nno business logic"]
    end

    subgraph Domain["Domain bucket: job_market"]
        RAW[("raw/\nimmutable, as received\nreplayable")]
        QRN[("quarantine/\nmalformed")]
        BRZ[("Bronze · Iceberg\nbronze.job_market.*")]
    end

    subgraph Serve["View-first BigQuery"]
        SIL["silver_job_market\nnormalized · deduped · classified"]
        GLD["gold_job_market\nPublished data products"]
    end

    DASH(["Dashboard"])

    Sources ==>|"daily pull"| SCH
    SCH ==>|"trigger"| JOB
    JOB ==>|"write as-is"| RAW
    JOB -.->|"bad records"| QRN
    JOB ==>|"append + metadata"| BRZ
    BRZ ==>|"pruned read"| SIL
    SIL ==>|"publish"| GLD
    GLD ==>|"query"| DASH

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7

    class GLD,DASH core
    class SCH,JOB,SIL service
    class RAW,QRN,BRZ store
    class JB,TX,SAL,MAC external

    style Sources fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
    style Ingest fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
    style Domain fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
    style Serve fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
```

---

## 4. Data Sources (Candidates)

Source choice is the biggest unknown, so the first piece of work is a spike (§8, Phase 0). Categories to evaluate:

| Category | What it gives | Strengths | Watch-outs |
| :--- | :--- | :--- | :--- |
| Company job-board feeds (public applicant-tracking-system endpoints) | Structured postings per company | Clean, free, stable; you choose the company list | Coverage is only the companies you list; list curation is ongoing work |
| Job aggregator APIs | Broad postings across many employers | Wide coverage, search by keyword | Rate limits, quotas, licensing terms, duplicates of the same posting |
| Community hiring threads | Free-text monthly posts | Long history, strong tech skew, good for skill trends | Unstructured, needs text extraction |
| Salary disclosure bulk files (government filings) | Real offered wages by title and employer | Ground truth for compensation | Lagged, skewed to visa-sponsoring employers |
| Macro labor statistics and layoff trackers | Openings, hires, layoffs | Context for trend lines | Different cadence and granularity than postings |
| Scraping major consumer job sites | Largest coverage | n/a | **Avoid**: terms-of-service and legal risk |

**Selection criteria:** legal to store and use, stable access, history available or accumulable, enough tech-role signal, and cheap to run on a daily schedule.

**Start small:** one structured postings source plus one macro source is enough to prove the pipeline end to end. Add sources one at a time (each is a small, repeatable spec).

---

## 5. Storage Layers and Formats

This project does not invent storage. It follows the lakehouse contract in [Spec 03](../../platform-unified-data/specs/03_data_lakehouse_architecture.md).

| Layer | Contents | Format | Notes |
| :--- | :--- | :--- | :--- |
| `raw/` | Source responses exactly as received, partitioned by source and ingest date | Source-native (mostly JSON), compressed | Immutable and replayable; retention from the domain manifest |
| `quarantine/` | Records that failed basic hygiene | Same as raw | Keeps ingestion free of business logic |
| Bronze | One Iceberg table per source entity, plus the platform's mandatory metadata columns | Iceberg (BigLake REST catalog) | Source-faithful typing; no classification or cleanup here |
| Silver | Normalized, deduplicated postings with derived fields (role family, skills, location, seniority) | BigQuery views first | Domain-internal; the escape hatch is materializing hot views (Spec 03 `REQ-09`) |
| Gold | Published data products the dashboard reads | BigQuery views | One interface per question theme in §1 |

**Snapshots vs events:** a posting is not an event, it is a thing that is open for a while. Plan to land daily snapshots in Bronze and derive posting lifecycle (first seen, last seen, open duration, reposted) in Silver. Hiring-velocity charts depend on this, so it must be settled early.

---

## 6. Hard Problems to Design Around

| Problem | Why it matters | Direction |
| :--- | :--- | :--- |
| **Role-family classification** | Titles are messy ("Platform", "DevOps", "Data Platform", "Analytics Engineer" overlap) | Start with transparent rules over title and description; keep the taxonomy as versioned reference data; consider LLM-assisted classification later (ties to `playground-ai-engineering`) |
| **Cross-source deduplication** | The same job appears in several feeds | Define a stable posting identity in Silver; accept imperfect matching at first |
| **Skill extraction** | Skill demand is a headline metric | Controlled skill vocabulary first; free-form extraction later |
| **Location and salary normalization** | Needed for regional and compensation views | Normalize in Silver; keep original values alongside |
| **View-first vs compute-heavy** | Classification and extraction may be too heavy for views | Expect to use the materialization escape hatch for these Silver steps |
| **Source terms and rate limits** | Can invalidate a source overnight | Record terms per source in the source spec; never depend on a single source |

---

## 7. How It Fits the Existing Platform

| Existing project | Role for this project |
| :--- | :--- |
| `platform-gcp-org-bootstrap` / `foundation-google-cloud` | Org, folder, state and identity foundation; nothing new needed |
| `platform-unified-data` | Hosts the new `job_market` domain: onboarded with a `domain.yaml` (as `financial_market_data` was), table definitions per Spec 08, promoted `dev` → `uat` → `prod`. Streaming stays off. |
| `sdk_lakehouse` | Creates the Bronze tables from the table definitions via the BigLake REST plugin |
| `weather-pipeline` | Reference for Python-based ingestion patterns |
| `project-premier-league-analytics` | Reference for an existing source → raw → processed → dashboard flow; compare approaches before copying them |
| `playground-ai-engineering` | Possible later consumer for LLM-assisted classification and skill extraction |

**Platform dependency:** per Spec 03's roadmap, Specs 04–06 are implemented, Spec 08 is a draft, and 07 (IAM and datasets), 09 (Bronze DDL), 10 (batch ingestion framework), 12 (view deploy) and 13 (DQ and alerting) are not yet written. This project is a good forcing function for those, but it will block on them. Decide per phase whether to wait for the platform spec or prototype locally first.

**Where specs live:** gaps in the platform (batch framework, view deploy) become `platform-unified-data` specs. Job-market-specific work (sources, taxonomy, dashboard) becomes this project's own `specs/`.

---

## 8. Phases (Each Breaks Into Specs)

| Phase | Outcome | Candidate specs |
| :--- | :--- | :--- |
| **0. Spike** | Shortlist of sources with legal and access checked; draft role taxonomy; sample data eyeballed | Source evaluation (findings, not a spec) |
| **1. Domain onboarding** | `job_market` domain exists in `dev`; first Bronze tables defined | Domain onboarding; first source's table definitions |
| **2. First batch ingest** | One postings source lands daily in raw and Bronze | Source ingestion spec (contract, schedule, failure handling) |
| **3. Silver and Gold** | Normalized postings, role families and a first gold product queryable | Posting normalization and lifecycle; role taxonomy; first gold product |
| **4. Dashboard** | First dashboard over gold views | Dashboard (tool choice, panels, refresh) |
| **5. Broaden** | Salary, community-thread and macro sources; skills metrics | One spec per added source; skills extraction |
| **6. Harden** | Data quality checks, alerts, cost review, optional enrichment | Rides on platform Spec 13; enrichment spec |

Phases 0 to 4 are the thin vertical slice. Do not start Phase 5 until a dashboard exists.

---

## 9. Open Questions

1. Which role families are in or out? For example, is analytics engineering "data" or separate?
2. Geography: United States only, or global? This changes source choice significantly.
3. Dashboard tool: low-cost hosted BI over BigQuery, or a custom app? (Defer to Phase 4.)
4. History: is there appetite to backfill, or is forward-only accumulation acceptable? Forward-only makes early start dates valuable.
5. Should the project stay in the playground until Phase 4, or onboard the domain in `platform-unified-data` from the start?
6. Public sharing: private tool for me, or something I might publish? This affects source licensing decisions.

---

## 10. Success Criteria

- A daily batch run lands data from at least two sources with no manual steps.
- Raw data can be replayed to rebuild Bronze, Silver and Gold.
- The dashboard answers at least one question per theme in §1 with trend lines.
- Adding a new source needs only a new source spec and table definitions, with no changes to the platform.
- Idle cost stays near zero between runs.
