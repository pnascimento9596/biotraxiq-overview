# BiotraxIQ

**Clinical Engineering Intelligence Platform**

*Patent pending.*

---

## The Problem

Health systems often compare structurally incomparable vendor bids without normalizing pricing model differences, coverage gaps, OEM markup, or ghost asset inflation. As a result, multi-million-dollar clinical engineering procurement decisions can be made on incomplete data rather than a common, auditable basis.

## What BiotraxIQ Does

BiotraxIQ is a SaaS platform for hospital CFOs and procurement teams that normalizes RFP responses, surfaces hidden cost exposure, and turns complex service procurements into auditable decisions.

### Four Integrated Modules

**RFP Analysis** — Normalizes vendor bids, detects hidden costs, applies weighted scoring, runs Monte Carlo simulation, and projects 5-year TCO. It compares bids across pricing models on a common basis.

**Inventory Intelligence** — Analyzes equipment fleets using three-tier device classification: OEM-Dependent, Specialized Service, and General Biomed. It identifies ghost assets, maps parent-child relationships, and scores EM risk.

**Equipment Intelligence** — Parses CMMS work-order data, performs fuzzy device matching, and measures PM compliance, reliability, and cost-per-device performance.

**Financial Intelligence** — Parses hospital spend data, maps costs to device classes and coverage tiers, and projects savings against benchmark pricing.

### Key Numbers

- **6,580 backend tests** passing
- **293 frontend tests defined**
- **28-stage analysis pipeline** orchestrated end-to-end
- **331 device classes**, **96 OEM profiles**, and **17 vendor profiles** in the shared reference catalog
- **9 hidden cost detection patterns**, **8 weighted scoring categories**, and **10,000 Monte Carlo iterations** per simulation

### Architecture

```mermaid
flowchart TB
    subgraph Frontend["Frontend · Vercel"]
        UI["Next.js 16 · Tailwind v4 · shadcn/ui"]
    end
    subgraph Backend["Backend · Render"]
        API["FastAPI · Pydantic v2"]
        Pipeline["28-Stage Analysis Pipeline"]
        Router["Claude API ModelRouter"]
    end
    subgraph Data
        DB[("Neon PostgreSQL")]
        Catalog["Reference Catalog"]
    end
    UI --> API
    API --> Pipeline
    Pipeline --> Router
    Pipeline --> DB
    Pipeline --> Catalog
```

The intake engine is deterministic — no LLM dependency for data loading, column mapping, or vendor identification.

### Impact

**$26M+ in identified savings** across **$296M+ in analyzed spend** — spanning orthopedic implants, biomedical equipment services, biologics, radiology, and clinical engineering contracts.

### Request Access

📩 **[Request a demo](mailto:paulo@pnascimento.dev)**

---

This is a showcase repository. Source code is maintained in a private repository.

Built by [Paulo Nascimento](https://github.com/pnascimento9596)
