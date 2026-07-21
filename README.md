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
    <a href="#platform">Platform</a> ·
    <a href="#access">Access</a>
  </p>

  <p>
    <img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&amp;logoColor=white" />
    <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-111827?logo=nextdotjs&amp;logoColor=white" />
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.136-009688?logo=fastapi&amp;logoColor=white" />
    <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&amp;logoColor=white" />
    <img alt="Private product" src="https://img.shields.io/badge/product-private-B7791F" />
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
4. **Analyze cost and risk.** The analytical pipeline applies hidden-cost detection, scoring, simulation, benchmark comparisons, modality analysis, and TCO projection.
5. **Preserve provenance.** Source artifacts, admitted inputs, bindings, revisions, and derived outputs remain traceable through the decision.
6. **Deliver decision-ready outputs.** Operators receive interactive analysis plus client-ready PDF and Excel reporting.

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
- **Read-time financial derivation.** Computed costs are derived server-side rather than written back into analytical snapshots.
- **Governed revisions.** Corrections retain predecessor-aware lineage and audit records.
- **Tenant-safe access.** Hospital, Workspace, facility, role, and view boundaries are enforced by the API and persistence layers.
- **Fail-honest behavior.** Contract gaps, malformed payloads, partial extraction, and model unavailability are surfaced explicitly instead of silently defaulted.

## Intelligence surfaces

### Procurement and RFP analysis

The RFP workflow compares vendor proposals that use different pricing and coverage models. It includes bid and pricing-model normalization, scope-gap and hidden-cost analysis, evidence-aware weighted scoring, Monte Carlo modeling, modality and benchmark analysis, executive summaries, multi-year TCO reporting, and corrective revisions that retain analysis lineage.

Cost scoring and head-to-head recommendations are withheld when the available source material does not support a fair comparison.

### Inventory, equipment, and capital planning

Inventory Intelligence classifies equipment into OEM-dependent, specialized-service, and general-biomed tiers. It also covers EM risk, ghost assets, parent-child relationships, modality analysis, inventory quality, and coverage.

Equipment Intelligence connects CMMS work orders to the classified fleet. It covers PM compliance, reliability, work-order volume, maintenance cost, labor and parts signals, lifecycle enrichment, warranty status, end-of-life exposure, and capital-planning recommendations.

Unavailable acquisition or maintenance costs remain unavailable. They are not converted into synthetic zeroes.

### Financial and contract intelligence

The financial workflow handles AP and PO sources with explicit source-type and fiscal-year semantics. It maps spend to device classes, service tiers, and coverage tiers, then supports benchmark and OEM-versus-ISO scenarios. Savings and cost opportunities retain provenance and source-coverage disclosure; AP and PO sources are not blended indiscriminately.

Service-contract workflows cover document intake, clause and term extraction, SLA and coverage review, gap detection, risk analysis, comparison, cost estimation, expirations, and source-grounded redline workflows. If the underlying contract evidence is unavailable, the workflow fails closed instead of returning canned language.

## Platform

| Layer | Technology |
|---|---|
| **Web application** | Next.js 16, React 19, TypeScript, Tailwind CSS v4, shadcn/ui, and Recharts |
| **API** | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy, Alembic, and generated OpenAPI contracts |
| **Data** | PostgreSQL 16-compatible schema and S3-compatible object storage |
| **Analytics** | Typed pipeline for intake, normalization, classification, risk detection, scoring, simulation, and reporting |
| **AI** | Task-routed model workflows behind deterministic intake, typed tool contracts, and server-derived authorization scope |
| **Interfaces** | REST, streamed agent chat, authenticated MCP, PDF, DOCX, and XLSX |
| **Production** | Vercel frontend, Render API, Neon PostgreSQL, and deployment-readiness checks |

## Access

[Open BiotraxIQ](https://biotraxiq.vercel.app/) · [Request a demo](mailto:paulo@pnascimento.dev)

This is a showcase repository. The source code is maintained privately.

Built by [Paulo Nascimento](https://github.com/pnascimento9596)
