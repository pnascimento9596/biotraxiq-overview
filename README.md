<div align="center">
  <img
    src="assets/biotraxiq-logo-horizontal.png"
    alt="BiotraxIQ"
    width="520"
  />

  <h3>Evidence in. Defensible decisions out.</h3>

  <p>
    Audit-ready procurement intelligence for healthcare technology management.
  </p>

  <p>
    <a href="#capabilities">Capabilities</a> ·
    <a href="#agent-workspace">Agent Workspace</a> ·
    <a href="#auditability-by-design">Auditability</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#methodology-at-a-glance">Methodology</a> ·
    <a href="#access">Access</a>
  </p>

  <p>
    <img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&amp;logoColor=white" />
    <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-111827?logo=nextdotjs&amp;logoColor=white" />
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.136-009688?logo=fastapi&amp;logoColor=white" />
    <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&amp;logoColor=white" />
    <img alt="Proprietary license" src="https://img.shields.io/badge/license-proprietary-B7791F" />
  </p>
</div>

![BiotraxIQ turns RFPs, inventory, work orders, spend, and contracts into governed procurement decisions](assets/biotraxiq-intelligence-flow.png)

<p align="center">
  <em>One evidence chain—from source files to normalized analysis, modeled risk, and an auditable award decision.</em>
</p>

BiotraxIQ helps hospital finance, supply chain, and clinical engineering teams evaluate medical-equipment service strategies with confidence. It brings RFP responses, device inventories, CMMS work orders, spend extracts, contracts, benchmark evidence, and vendor profiles into one governed analytical workflow.

The platform is built for a difficult reality: service bids rarely describe the same scope in the same units. Pass-through pricing, flat fees, funded pools, exclusions, coverage gaps, and incomplete source data can make the lowest-looking bid materially different from the lowest-risk five-year decision.

> **The question BiotraxIQ answers:** Which option actually costs less over time, where is the hidden exposure, and what should the hospital negotiate before award?

BiotraxIQ is a private, access-controlled product. This repository is its public product overview; application source code and operational documentation are maintained privately.

## Capabilities

BiotraxIQ combines four intelligence modules and a governed Agent Workspace on a shared device catalog, evidence model, and analytical pipeline.

| Module | Evidence in | Decisions out |
|---|---|---|
| **RFP Analysis** | Vendor proposals, pricing schedules, inventories, and supporting exhibits | Bid normalization, hidden-cost flags, weighted scoring, Monte Carlo simulation, five-year TCO, and negotiation priorities |
| **Inventory Intelligence** | Device inventories and equipment attributes | Three-tier service classification, parent-child mapping, ghost-asset detection, modality views, risk scoring, and hybrid-service scenarios |
| **Equipment Intelligence** | CMMS work orders and maintained-equipment records | Device matching, PM compliance, reliability signals, service history, and cost-per-device analysis |
| **Financial Intelligence** | AP/PO extracts, benchmark rates, contracts, and coverage mappings | Governed spend scope, benchmark comparisons, derived cost scenarios, renewal visibility, and evidence-backed savings opportunities |
| **Agent Workspace** | Authorized RFP, inventory, equipment, spend, contract, benchmark, and TCO evidence | Workspace-scoped questions, source-aware answer cards, durable advisory memory, daily briefings, and governed PDF/XLSX artifacts |

### A governed analytical workflow

1. **Ingest deterministically.** File type, columns, vendor identity, and source structure are resolved without putting an LLM in the intake path.
2. **Normalize the evidence.** Pricing bases, device identity, coverage, and vendor structures are converted into typed, comparable contracts.
3. **Classify the fleet.** Equipment is evaluated as OEM-dependent, specialized service, general biomed, or explicitly unclassified when the evidence is insufficient.
4. **Analyze cost and risk.** The 28-stage pipeline applies hidden-cost detection, scoring, simulation, benchmark comparisons, modality analysis, and TCO projection.
5. **Preserve provenance.** Source artifacts, admitted inputs, bindings, revisions, and derived outputs remain traceable through the decision.
6. **Deliver decision-ready outputs.** Operators receive interactive analysis plus client-ready PDF and Excel reporting.

### Contract intelligence

Service-contract workflows cover document intake, section and clause extraction, SLA and term analysis, coverage review, gap detection, risk analysis, contract comparison, cost estimation, and source-grounded redline workflows.

The product does not replace legal review. If the underlying contract evidence is unavailable, the production workflow fails closed rather than returning canned language.

## Agent Workspace

The Agent Workspace turns BiotraxIQ's governed analytical services into an evidence-aware operating surface. Ask BiotraxIQ can investigate a procurement question across RFP results, device inventory, CMMS history, AP/PO spend, contracts, benchmark opportunities, and TCO without detaching the answer from the active Workspace or the evidence that produced it.

| Capability | What it enables | Control boundary |
|---|---|---|
| **Governed tool use** | Selects purpose-built read tools for analysis summaries, inventory, equipment, spend, contracts, device/OEM/vendor lookup, benchmark opportunities, and term/TCO views | The server derives Workspace, hospital, facility, and user scope; prompt text cannot widen it |
| **Evidence-first answers** | Streams narrative and structured answer cards with exact sources, data-as-of dates, safe deep links, and visible Extracted / Computed / AI-narrated trust tiers | Missing, ambiguous, unauthorized, or unsupported facts remain explicitly unavailable |
| **Workspace memory and skills** | Can retain explicit user preferences as advisory memory and load bounded product skills for more relevant assistance | Memory is Workspace-scoped, reviewable, deletable, and never authoritative over source evidence |
| **Decision artifacts** | Produces source-bound PDF and XLSX outputs and an on-demand daily report covering renewals, recent analyses, and open benchmark opportunities | Artifact values are copied from governed tool results; absent fields render as unavailable |
| **Shared agent tool layer** | Exposes the same authorized analytical tools through the in-product assistant and authenticated MCP endpoint | Role and per-view capabilities gate discovery and execution across both interfaces |

```mermaid
flowchart LR
    Question["Operator question"] --> Scope["Server-derived Workspace and role scope"]
    Scope --> Tools["Governed analytical tools"]
    Tools --> Evidence["Typed facts, provenance, and availability"]
    Evidence --> Answers["Answer cards and source links"]
    Evidence --> Artifacts["PDF, XLSX, and daily reports"]
    Memory["Advisory memory and product skills"] -. context only .-> Tools
```

This design makes the assistant useful for real operational follow-through while keeping the analytical system—not model prose—the authority for facts and financial values.

## Auditability by design

BiotraxIQ treats evidence quality as part of the product contract, not as a reporting footnote.

- **No fabricated certainty.** Missing or unusable evidence remains typed as unavailable; a genuine measured zero remains zero.
- **Deterministic intake.** Data loading, column mapping, and vendor identification do not depend on model availability.
- **Explicit provenance.** Human-facing figures are tied to source evidence, computation basis, or a clearly labeled demo origin.
- **Separated financial lenses.** Benchmark-vs-bid, actuals-vs-bid, and attribution analyses are never blended into a synthetic “total savings” figure.
- **Read-time financial derivation.** Computed costs are derived and cached server-side rather than persisted into analytical snapshots.
- **Governed revisions.** Corrections are append-only, predecessor-aware, and protected by database constraints and audit records.
- **Tenant-safe access.** Hospital, Workspace, facility, role, and view boundaries are enforced by the API and persistence layers.
- **Fail-honest behavior.** Contract gaps, malformed payloads, partial extraction, and model unavailability are surfaced explicitly instead of silently defaulted.

## Architecture

| Layer | Implementation |
|---|---|
| **Web application** | Next.js 16 App Router, React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Recharts |
| **API** | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy, JWT authentication with HttpOnly cookies |
| **Data** | PostgreSQL 16-compatible schema, Alembic migrations, governed snapshot and source-artifact models |
| **Analytics** | Typed 28-stage pipeline for intake, normalization, classification, risk detection, scoring, simulation, and reporting |
| **Model routing** | Anthropic models behind a task-aware router for bounded downstream classification and analysis; deterministic intake remains model-free |
| **Reporting** | FPDF2 for PDF generation and openpyxl for branded Excel workbooks |
| **Production** | Vercel frontend, Render API, Neon PostgreSQL, and S3-compatible snapshot storage |

The API and frontend share generated OpenAPI contracts. Production readiness is separate from process liveness and verifies database, migration, and object-store dependencies without turning those dependencies into restart health checks.

## Methodology at a glance

### Three-tier equipment classification

| Tier | Service posture | Typical examples |
|---|---|---|
| **OEM-dependent** | Manufacturer service is generally required | Surgical robotics, linear accelerators, cath-lab systems, PET/CT |
| **Specialized service** | Advanced expertise is required; qualified ISOs may compete | CT, MRI, high-end ultrasound, anesthesia, ventilators |
| **General biomed** | Standard BMET capability can support the equipment | Infusion pumps, patient monitors, defibrillators, beds, scales |

Classification uses governed YAML rules and Fennigkoh-Smith-style EM risk inputs. Insufficient evidence remains explicitly unclassified and is excluded from tier-based cost allocation.

### RFP scoring

The scoring model evaluates cost, technical capability, transition planning, operational readiness, references and experience, innovation, cybersecurity, and regulatory compliance. Pain-point adjustments reallocate weight without changing the total, and non-comparable pricing is omitted from cost scoring rather than forced into a synthetic rank.

## Access

[Open BiotraxIQ](https://biotraxiq.vercel.app/) · [Request a demo](mailto:paulo@pnascimento.dev)

This is a public showcase repository. The application source code is maintained privately.

## License

BiotraxIQ is proprietary software. All rights reserved.

*Patent pending.*

## Author

**[Paulo Nascimento](https://github.com/pnascimento9596)**
