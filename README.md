# Planova — AI Business Plans & Financial Models

**Live product: [planova.me](https://www.planova.me)** · English / Arabic / French

Planova turns a short description of a business into an investor-ready package: a full written business plan, a linked multi-sheet Excel financial model, and a pitch deck. It is built for founders and SMEs, including in markets (Lebanon, MENA, Africa) where consultants are expensive and good local data is scarce.

> This repository is a project showcase. Planova is a commercial product, so its source code is private. Code walkthroughs are available on request.

---

## What it produces

| Output | What's in it |
|---|---|
| **Business plan** | Executive summary, company description, market research with cited sources, marketing & sales, operations, organisation, financial projections and funding request. Exported to PDF and Word, with right-to-left Arabic support. |
| **Financial model (Excel)** | ~25 linked worksheets with live formulas: assumptions, revenue forecast, COGS, OpEx, payroll, CAPEX & depreciation, income statement, balance sheet, cash flow, monthly cash path, working capital, WACC, DCF valuation, scenarios, sensitivity, unit economics and a summary dashboard. |
| **Pitch deck (PowerPoint)** | A 12-slide deck built from the computed plan and chart data, with industry-specific cover art. |
| **Excel import** | Upload an existing model: Planova maps its rows to its own structure, estimates missing sections and rebuilds a complete model. |

## Screenshots

These come from a demo company ("Harbor Roasters").

**Financial model dashboard**
![Financial model dashboard](docs/screenshots/financial-model-dashboard.png)

**DCF valuation**: FCFF and FCFE methods, equity bridge, validity checks
![DCF valuation](docs/screenshots/valuation-dcf.png)

**Scenarios & sensitivity**: each case re-runs the full model
![Scenarios](docs/screenshots/scenarios.png)

## Architecture

```mermaid
flowchart LR
    U[User · React SPA<br/>EN / AR / FR] -->|REST + Firebase ID token| API

    subgraph Backend [Node.js / Express API]
      API[Routes<br/>auth · rate limits · Zod validation · quota]
      BP[Business-plan<br/>generation]
      FM[Financial engine<br/>+ ExcelJS worksheets]
      RAG[RAG layer<br/>retrieval · grounding · audit]
      PD[Pitch-deck renderer<br/>Python subprocess]
      API --> BP & FM & PD
      BP <--> RAG
      FM <--> RAG
    end

    BP --> LLM[(OpenAI<br/>LLM + embeddings)]
    RAG --> WEB[(Web search &<br/>public datasets)]
    API --> FB[(Firebase<br/>Auth · Firestore · Storage)]
    API --> ST[(Stripe<br/>billing & webhooks)]
```

**Stack:** React 18, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query, React Hook Form + Zod · Node.js, Express 5 · OpenAI (generation + `text-embedding-3-small`) · Firebase Auth, Firestore, Storage · Stripe · ExcelJS, Puppeteer/headless Chromium, python-pptx · deployed on Vercel (frontend + serverless API) and Railway (full server).

## Engineering highlights

**1. Grounded, not hallucinated numbers.** Each auto-filled assumption (tax rate, local wages, rent, inflation, prices) is resolved through a fixed source order: the user's own plan first, then sourced public datasets, then industry benchmarks. Only when none of those has a figure does the AI estimate it, and the value is then labelled *"AI estimate — no source found"*. Every figure keeps its source, so the plan and the model can't quietly disagree.

**2. A RAG layer built for business documents.** Uploaded documents, saved plans and a curated knowledge base are chunked, embedded and stored in Firestore, with similarity search done in Node rather than through a separate vector-database vendor. Retrieval quality comes from source-authority weighting, keyword boosting, rewriting of short queries, and contradiction detection across the knowledge base.

**3. A real financial model, not a table of numbers.** The Excel output uses live, linked formulas across all sheets: change an assumption and the statements, cash path, DCF and scenarios recalculate. A three-statement model, two valuation methods (FCFF and FCFE), and scenario and sensitivity grids are generated programmatically, with built-in validity checks.

**4. Production SaaS details.** Tiered subscription and one-time billing with Stripe webhooks; per-user AI quotas; Firebase-token auth middleware; Zod request validation; rate limiting, Helmet headers, an SSRF allowlist and strict CORS; and a pitch-deck path that falls back to client-side generation when the Python renderer isn't available.

**5. Multilingual from the ground up.** All UI strings are translated (English, Arabic, French), and exports handle right-to-left layout and Arabic fonts in PDFs.

## Scale of the project

- 1,100+ commits, designed, built and shipped solo
- ~90 backend service modules, 17 API route groups, ~25 Excel worksheet generators

## About

Built by **Muhieddine Assouma**, a mechanical engineer with an MBA in finance who builds AI products end to end.
[LinkedIn](https://www.linkedin.com/in/muhieddine-assouma-814797b2) · [planova.me](https://www.planova.me)

© Muhieddine Assouma. All rights reserved. The screenshots and text in this repository may not be reused without permission.
