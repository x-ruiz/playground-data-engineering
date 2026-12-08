# Spec 01: Job Market Domain Onboarding

| Field | Value |
| :--- | :--- |
| **Status** | `Draft (Pending Approval)` |
| **Owner** | Xavier Ruiz |
| **Component** | `platform-unified-data` · `infra/envs/dev/domains/job_market/` · domain manifest (YAML) |
| **Archetype / Tier** | Infrastructure-as-Code & GitOps · Mini-Spec (`7 TCs`) |
| **Footprint (est.)** | ~1 file · ~15 changed lines (budget: ≤ 15 files, ≤ 800 lines; excl. lockfiles/generated) |
| **Depends On** | `00` |

---

## 1. Overview & Design

### TL;DR
The job market project has no home on the data platform yet. This spec onboards a `job_market` domain in `dev` using the platform's existing self-serve manifest flow, which provisions the domain's storage and nothing else. It unlocks every later ingestion and table spec, which all need a domain bucket to write into.

### Architecture

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart LR
    MAN(["domain manifest\njob_market · dev only"]) ==>|"PR"| GATE{"PR checks\nschema · progression\nplan dev/domains only"}
    GATE ==>|"merge to main"| APPLY["Apply dev/domains\nkeyless GitOps"]
    APPLY ==>|"provisions"| BKT[("Domain bucket\nraw/ · quarantine/ · iceberg/")]
    APPLY -.->|"streaming off"| NOS["No Pub/Sub\nno always-on compute"]
    BKT ==>|"write target for"| LATER(["Later ingestion\nand table specs"])

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7
    classDef async fill:#1E1B2E,stroke:#6B7280,stroke-width:1.25px,stroke-dasharray:4 3,color:#D4D4D8
    classDef guard fill:#3B0764,stroke:#E879F9,stroke-width:2px,stroke-dasharray:5 3,color:#FAF5FF

    class MAN core
    class APPLY service
    class BKT store
    class LATER external
    class NOS async
    class GATE guard
```

### Key Design Decisions
- **Dev only:** promotion to `uat` and `prod` waits until a pipeline exists to justify it.
- **Streaming off:** the project is daily batch, so the manifest never opts into streaming resources.
- **Real owner required:** a placeholder owner is allowed by the schema but flagged at promotion, so the spec requires a real address before merge.
- **Tables are not here:** Bronze table definitions depend on the source chosen in `00`, so they get their own spec.

### Done Looks Like
- The manifest passes the platform's schema and progression checks and the PR plan touches only `dev/domains`.
- `TC-001`–`TC-007` pass.

---

## 2. Scope

### In Scope
- One `job_market` manifest in `dev`, created with the platform's onboarding skill.
- Domain description stating the geographic scope decided in `00`.
- Raw retention chosen to preserve snapshot history.
- Confirmation that the domain bucket exists with the platform's standard prefixes.

### Out of Scope (Non-Goals)
- **`uat` and `prod` promotion:** deferred until a working pipeline exists.
- **Bronze table definitions and creation:** a later spec, once the first source is known.
- **Ingestion jobs, schedulers and ingest identities:** a later ingestion spec.
- **Silver and Gold datasets, analyst IAM, code-ownership entries:** owned by platform specs, not this project.
- **Streaming:** this project is batch only.

---

## 3. Functional Requirements

### Manifest

| ID | What | Why | How |
| :--- | :--- | :--- | :--- |
| `REQ-01` | Create the `job_market` manifest in `dev` only | Keeps the domain unpromoted until justified | Onboarding skill writes it under the dev domains directory; no `uat` or `prod` copy |
| `REQ-02` | Populate the manifest per §4.1 | Gives the platform and reviewers an accurate domain definition | Values come from this spec and the findings of `00` |
| `REQ-03` | Keep streaming disabled | Preserves zero idle compute | The streaming flag is `false` in the manifest |
| `REQ-04` | Set a real owner address | Placeholder owners are only warned about, which hides ownerless domains | Owner value is a monitored mailbox, supplied at implementation time and not recorded in this spec |

### Platform Outcome

| ID | What | Why | How |
| :--- | :--- | :--- | :--- |
| `REQ-05` | Domain bucket provisioned in `dev` | Later specs need a write target | Merge triggers the platform's apply for `dev/domains` only |
| `REQ-06` | No platform changes | The platform already supports self-serve onboarding | The diff is limited to the new manifest |

---

## 4. Contract & Blueprint

### 4.1 Manifest Fields

| Field | Value | Rule |
| :--- | :--- | :--- |
| `schema_version` | `1` | Current platform schema |
| `domain` | `job_market` | Matches the platform's name pattern |
| `business_function` | Labour-market analytics for engineering roles | Plain-text description of the function |
| `owner_group` | A real, monitored address | Must not be a placeholder |
| `description` | Engineering job market trends, scoped to the region from `00` | States geography once |
| `storage.raw_retention_days` | `365` | Within the platform's 7–3650 range |
| `ingestion.enable_streaming` | `false` | Batch only |

### 4.2 Resulting Resources (Platform-Owned)

| Resource | Outcome | Owner |
| :--- | :--- | :--- |
| Domain bucket | One per domain with `raw/`, `quarantine/` and `iceberg/` prefixes | Platform |
| Retention lifecycle | Applies to `raw/` and `quarantine/` only, never `iceberg/` | Platform |
| Streaming resources | None created | Platform |

### 4.3 Manifest Shape

```yaml
schema_version: 1
domain: job_market
business_function: "<labour-market analytics for engineering roles>"
owner_group: "<real monitored address>"
description: "<trend description + region from 00>"
storage:
  raw_retention_days: 365
ingestion:
  enable_streaming: false
```

---

## 5. Invariants & Failure Modes

### Key Invariants
- **Dev only:** no `uat` or `prod` manifest exists for this domain after this spec.
- **Zero idle compute:** with streaming off, no always-on resource is created.
- **No manual edits downstream:** later environments are only ever produced by the platform's promotion workflow.

### Failure Modes

| Condition | Expected Behavior | Guarantee |
| :--- | :--- | :--- |
| Manifest violates the schema | PR check fails | Nothing is applied |
| A manifest for the domain already exists | Onboarding skill refuses to overwrite | Existing file unchanged |
| Owner left as a placeholder | Reviewer rejects against `REQ-04` | Domain never merges ownerless |

---

## 6. Acceptance & Verification (`TC-*`)

| Case | Scenario | Pass Condition |
| :--- | :--- | :--- |
| `TC-001` (`REQ-01`) | Environment scope | Only a dev manifest exists; no `uat` or `prod` copy |
| `TC-002` (`REQ-02`) | Schema validation | The platform's manifest validator passes with the new file |
| `TC-003` (`REQ-03`) | Streaming off | Manifest sets streaming to `false` and the plan creates no streaming resources |
| `TC-004` (`REQ-04`) | Owner check | `owner_group` is not a placeholder address |
| `TC-005` (`REQ-05`) | Bucket exists | After merge, the domain bucket is present in the `dev` project with all three prefixes usable |
| `TC-006` (`REQ-06`) | Minimal diff | PR changes only the new manifest and its plan touches `dev/domains` only |
| `TC-007` (`REQ-01`) | Overwrite guard | Re-running onboarding for the same domain fails without changing the file |
