# BiotraxIQ

BiotraxIQ is a private, access-controlled product for hospital finance, procurement, and HTM teams. This repository provides a public overview of the product and its current scope.

## What it covers

BiotraxIQ connects five groups of source data that are often reviewed separately:

- RFP bids, pricing schedules, proposals, and operational responses
- Medical equipment inventories
- CMMS work orders and maintenance actuals
- AP and PO spend extracts
- Service contracts and supporting documents

The platform keeps source identity and workspace scope attached to the analysis. Missing, partial, or contradictory evidence remains visible rather than being replaced with a zero or a guessed result.

## Procurement and RFP analysis

The RFP workflow uses deterministic intake and a multi-stage analysis pipeline to compare vendor proposals that use different pricing and coverage models.

It includes:

- Bid and pricing-model normalization
- Hidden cost, escalation, scope-gap, coverage, transition, and subcontracting analysis
- Evidence-aware weighted scoring
- Monte Carlo analysis for TCO, funded pools, and staffing
- Modality and benchmark analysis
- Executive summaries and multi-year TCO reporting
- Corrective revision and vendor-successor workflows that retain analysis lineage

Cost scoring and head-to-head recommendations are withheld when the available source material does not support a fair comparison.

## Inventory, equipment, and capital planning

Inventory Intelligence classifies equipment into OEM-Dependent, Specialized Service, and General Biomed tiers. It also covers EM risk, ghost assets, parent-child relationships, modality analysis, inventory quality, and coverage.

Equipment Intelligence connects CMMS work orders to the classified fleet. It covers PM compliance, reliability, work-order volume, maintenance cost, labor and parts signals, lifecycle enrichment, warranty status, end-of-life exposure, and capital-planning recommendations.

Unavailable acquisition or maintenance costs remain unavailable. They are not converted into synthetic zeroes.

## Financial intelligence

The financial workflow handles AP and PO source files with explicit source type and fiscal-year semantics. It maps spend to device classes, service tiers, and coverage tiers, then supports benchmark and OEM-versus-ISO scenarios.

Savings and cost opportunities carry provenance and source-coverage disclosure. AP and PO sources are not blended indiscriminately.

## Contract intelligence

Service-contract workflows cover document intake, section and clause extraction, SLA and term analysis, coverage review, gap detection, risk analysis, contract comparison, cost estimation, and source-grounded redline workflows.

The product does not replace legal review. If the underlying contract evidence is unavailable, the production workflow fails closed rather than returning canned language.

## Ask BiotraxIQ and MCP

Ask BiotraxIQ provides workspace-scoped chat across inventory, equipment, spend, contracts, TCO, and analysis results. The same governed read and artifact tools are available through an authenticated MCP endpoint.

Current tool workflows can generate PDF and XLSX artifacts. Model input cannot widen the user, workspace, hospital, or facility scope, and tool results retain provenance.

## Platform

The product includes role-aware workspaces, hospital and facility scope, user invitations, analysis upload and retry, archival and revision workflows, notifications, durable exports, administration, monitoring, and deployment readiness checks.

### Technology

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/Base UI |
| Backend | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy, Alembic |
| Data | Neon PostgreSQL and S3-compatible object storage |
| AI | Task-routed Anthropic workflows behind deterministic intake and typed contracts |
| Interfaces | REST, OpenAPI, streamed chat, MCP, PDF, DOCX, and XLSX |
| Deployment | Vercel and Render |

```mermaid
flowchart LR
    Sources["RFPs, inventory, CMMS, spend, contracts"] --> Intake["Deterministic intake and identity"]
    Intake --> Analysis["Procurement, fleet, finance, contract, and TCO analysis"]
    Analysis --> Evidence["Provenance and typed availability"]
    Evidence --> Product["Dashboards, reports, chat, and MCP"]
```

## Access

[Open BiotraxIQ](https://biotraxiq.vercel.app/) · [Request a demo](mailto:paulo@pnascimento.dev)

This is a showcase repository. The source code is maintained privately.

Built by [Paulo Nascimento](https://github.com/pnascimento9596)
