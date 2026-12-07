# INTELLIQ — Intelligent Business Intelligence OS

> An evidence-first AI analyst for small and mid-sized businesses.
> **This is a project showcase. The source code lives in a private repository.**

INTELLIQ lets a business connect its spreadsheets and upload its documents, then ask questions in
plain language — _"Why did revenue fall in the north region last month?"_ — and get answers backed
by deterministic calculations, governed metric definitions and real citations to the source
documents.

It is deliberately **not** a chatbot with charts attached. Numbers come from validated SQL and
tested code; the language model plans, explains and summarises, but never invents a figure.

## Status

🚧 **Early development.** Done so far: the monorepo, CI pipeline, deterministic calculation library,
email/password authentication, and multi-tenant organizations and workspaces protected by Postgres
row-level security, with automated cross-tenant isolation tests, and a hosted-inference adapter
(Cloudflare Workers AI free tier) with schema-validated output, a fallback model, a usage ledger,
daily budgets and an admin-only health check. A private demo deployment runs on Vercel (Tokyo
region, next to the database). The Data Hub works: CSV/Excel files upload straight to private
storage. Each file is validated, its column types are inferred with confidence scores, and it is
checked for data-quality issues before anyone confirms an import. The checks cover malformed and
duplicate rows, invalid dates and numbers, mixed currencies, ambiguous date formats, inconsistent
categories, outliers and schema drift; issues are flagged, never silently fixed. Imports are
atomic and idempotent. A synthetic retailer dataset (20,000 sales with planted trends and known
answers) is used for testing. The inference layer is finished: any workspace member can call the hosted model through a protected endpoint whose output is schema-validated. Requests are rate-limited in the database so limits hold across serverless instances, quota errors say when the free allowance resets, and a Settings page shows AI usage against the daily budget. Document Q&A works too: PDF, Word and text files are split into page- or section-bounded passages, embedded (BGE-M3) and stored in pgvector with a full-text index. A question searches both by meaning and by exact words under the asker's own row-level security (the two rankings are merged with Reciprocal Rank Fusion), and the model must quote its sources. Every quote is checked word-for-word against the cited passage before the answer is shown, so each citation points to a real page or section. Answers without a verifiable quote are hidden, and unanswerable questions say so. A recorded benchmark of 45 synthetic questions (10 documents, including three with planted prompt-injection attempts) scores Recall@5 1.0, MRR@10 0.99 and citation precision 0.98; all unanswerable questions were refused and no injection succeeded. These numbers come from a small synthetic set tuned on itself, so they are a baseline, not a general claim. The demo now has a public landing page that explains what works today and what is still in development, and a short "how it can help your business" questionnaire (industry, revenue band, where data lives, how reporting is done) that suggests where to start. It runs entirely in the browser and stores nothing. A security pass also closed an open-redirect edge case and a document re-indexing race. Numeric questions over imported spreadsheets work too. An editor confirms which column is the date, revenue, cost, order ID and so on. The model then only turns a question into a typed plan of governed metrics, groupings, filters and dates; it never writes SQL or a number. Code compiles the plan into parameterised SQL, PostgreSQL's own parser (in WebAssembly) checks every node of the query against an allowlist, and a dedicated read-only database role confined by row-level security to one dataset runs it with a 5-second timeout. Ratios such as margin and average order value are computed in tested code, and every answer shows its metric definitions, the plan, the SQL and its parameters. A recorded benchmark of 80 synthetic questions, scored against numbers recomputed independently from the source files, scores 95% exact results (all 30 simple questions, 27 of 30 complex ones; every miss was the model choosing a grouping, never a wrong calculation) and refused all 20 unanswerable or injection-style questions. That is below the 98% target and comes from a small synthetic set, so it is a baseline, not a general claim. The AI Analyst now ties these together. A supervisor step decides whether a question needs the numeric pipeline or the document pipeline; the model can only pick a dataset the server offered. That analyst answers, then a deterministic check confirms the evidence: numbers must come from executed, validated SQL, and document answers must quote their sources word for word. The question runs as a bounded LangGraph.js workflow after the request returns, with per-step time limits and a step cap. Every step is recorded as a timeline the user watches live, and the workflow state is checkpointed in Postgres after each step, so an interrupted run resumes where it stopped instead of starting over. Background work still reads data under the asker's own row-level security. A routing benchmark of 113 synthetic questions sends 96% to the right place (all 60 numeric questions to the right dataset, and no refusal or injection question to the numeric pipeline); the prompt was tuned on that same set, so this is a baseline. Questions that need data and documents together, with an evidence ledger and one bounded retry, are next. This page is updated as milestones land; nothing below is
described as working until it does.

## What it is designed to do

| Capability                 | Approach                                                                                     |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| Questions over data        | LLM produces a typed query plan → semantic metrics layer → SQL compiler → AST validator → read-only execution |
| Questions over documents   | Hybrid retrieval (pgvector dense search + Postgres full-text) fused with Reciprocal Rank Fusion, with page/section citations |
| Combined investigations    | A bounded LangGraph.js workflow joins SQL results and document evidence into an evidence ledger, then verifies it |
| Forecasting                | Statistical baselines (naive, seasonal naive, moving average, exponential smoothing) with backtesting — never model-generated numbers |
| Multi-tenancy              | Organization/workspace scoping enforced server-side and by Postgres row-level security        |

## Architecture

```mermaid
flowchart TD
    U[Browser] --> W[Next.js app on Vercel]
    W --> A[Authenticated API layer]
    A --> AUTH[Auth + tenant authorization]
    A --> ING[Ingestion: CSV/XLSX, PDF/DOCX/TXT]
    A --> AN[Analytics: semantic layer → SQL compiler → validator]
    A --> RAG[RAG: chunking → embeddings → hybrid retrieval → citations]
    A --> G[LangGraph.js workflow]
    G --> N1[Planner] & N2[SQL analyst] & N3[RAG analyst] & N4[Verifier] & N5[Report]
    ING & AN & RAG & G --> DB[(Supabase Postgres + pgvector)]
    RAG & G --> CF[Cloudflare Workers AI]
```

More detail: [docs/architecture.md](docs/architecture.md).

## Design principles

1. Evidence before eloquence.
2. Correct numbers before fluent explanations.
3. Every result scoped to an authorised organisation and workspace.
4. Clear uncertainty and data-quality warnings.
5. Human approval for consequential actions.
6. Retrieved documents are treated as untrusted data, never as instructions (prompt-injection defence).

## Tech stack

- **App:** Next.js (App Router), React, TypeScript (strict), Tailwind CSS, shadcn/ui, Zod, Recharts
- **Data:** Supabase — PostgreSQL, Auth, Storage, pgvector, row-level security
- **AI:** Cloudflare Workers AI (hosted, free tier) behind a provider adapter; LangGraph.js orchestration
- **Quality:** Vitest, Playwright, GitHub Actions CI, a synthetic benchmark set for retrieval and SQL accuracy
- **Hosting:** Vercel

No paid LLM APIs are used for application inference.

## Roadmap

- [x] Monorepo, web shell, CI, deterministic calculation library
- [x] Authentication, organisations, workspaces, row-level security (with tenant-isolation tests)
- [x] Spreadsheet import, schema inference, data-quality checks
- [x] Hosted inference adapter with quota handling, rate limits and usage tracking
- [x] Document ingestion and cited retrieval (RAG): hybrid search, evidence list, benchmark
- [x] Semantic SQL intelligence: governed metrics, typed plans, AST-validated read-only SQL, benchmark
- [x] Agent workflow foundation: routing, deterministic verification, step timeline, Postgres checkpoints and resume
- [ ] Combined data + document analysis with evidence ledger and bounded retry
- [ ] Forecasting and investigations
- [x] Initial deployment (Vercel + Supabase + Cloudflare free tiers)
- [ ] Reports, dashboards and production release

## Demo data

All demo data is synthetic (a fictional retailer). No real customer data is used.

---

Source code is private. Questions about the project are welcome via GitHub.
