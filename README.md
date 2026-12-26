# INTELLIQ — Intelligent Business Intelligence OS

> An evidence-first AI analyst for small and mid-sized businesses.
> **This is a project showcase. The source code lives in a private repository.**

INTELLIQ lets a business connect its spreadsheets, upload its reports and policies, and ask
questions in plain language, such as _"Why did revenue fall at one site last quarter?"_. It
answers with numbers computed by validated SQL and tested code, with quotes that point to a real
page or section of the business's own documents, and with a timeline showing how it got there.

It is deliberately **not a chatbot with charts attached**. The language model plans, routes and
explains. It never writes SQL, never calculates a number, and never decides whose data it can see.

> **Status: portfolio demo, all 12 weeks of the plan built (December 2026).** Everything described
> below is built, tested and running in a deployed demo on free-tier services, which suits a demo,
> not a business (see [Limitations](#limitations)).

---

## The problem

Most small and mid-sized businesses keep their numbers in spreadsheets and their explanations in
documents: board updates, supplier policies, operations notes. Answering _"what happened and
why?"_ means pulling figures from one place, searching for reasons in another, and stitching
them together by hand. Generic AI chatbots make this faster but less trustworthy: they can invent
a figure, misquote a document, or follow instructions hidden inside a file.

INTELLIQ is built the other way round: **evidence first, then explanation.**

## Who it is for, and how it helps

| Who                                       | A typical question                                                                       | What they get                                                                                                                                |
| ----------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Founders and owners** without a BI team | "How did each store do this year, and what did the board update say about the weak one?" | Answers in minutes instead of a day of spreadsheet work, with the evidence attached so they can trust and forward it.                        |
| **Finance teams**                         | "What was gross margin by category last quarter?"                                        | Governed metric definitions, so "gross margin" always means the same calculation. Visible SQL for audit, and ratios computed by tested code. |
| **Operations managers**                   | "What do our policies say about supplier lead times?"                                    | Answers that cite the page or section, so the source can be checked in one click.                                                            |
| **Sales and marketing managers**          | "Revenue by channel per month since the app relaunch"                                    | Breakdowns and trends without formulas, pivot tables or SQL.                                                                                 |
| **Business analysts**                     | Any of the above, faster                                                                 | A first draft with full provenance (plan, SQL, citations, step timeline) that can be verified instead of redone.                             |

**What it gives every one of them:**

- **Trust.** Every number traces to an executed, validated query. Every document claim traces to
  a quote that has been checked word for word. If the evidence isn't there, the answer says so.
- **Speed.** Ask in one box and watch the analysis run step by step.
- **Data quality up front.** Spreadsheet problems are flagged before import and never silently
  "fixed".
- **Safety.** Files and documents are treated as data, never as instructions. One organization
  can never see another's data, and this is enforced by the database itself.
- **Low running cost.** Hosted inference on a free daily allowance, with no paid AI APIs.

## What works today

| Area                     | What a user can do                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Accounts and teams**   | Sign up or sign in by email, optionally set a password, and create organizations and workspaces. Members have roles (owner, admin, analyst, viewer), and Postgres row-level security enforces them.                                                                                                                                                                                                                                   |
| **Data Hub**             | Upload CSV or Excel files straight to private storage, then review inferred column types (with confidence scores), a preview and a data-quality report before confirming an atomic import.                                                                                                                                                                                                                                            |
| **Data-quality checks**  | Malformed and duplicate rows, duplicate keys, missing values, mixed types, invalid or ambiguous dates, time-zone and currency ambiguity, negative values, outliers, inconsistent or unexpected categories, and schema drift. All are flagged; none are changed.                                                                                                                                                                       |
| **Metric mapping**       | The team confirms which columns hold the date, revenue, cost, quantity, order ID, customer ID or expense amount. INTELLIQ suggests a mapping first. That unlocks governed metrics: revenue, cost, gross profit, gross margin, orders, average order value, customers, units, expenses and repeat-purchase rate.                                                                                                                       |
| **Documents**            | Upload PDF, Word or text files. They are split into page- and section-bounded passages and indexed for search.                                                                                                                                                                                                                                                                                                                        |
| **Document Q&A**         | Hybrid search (by meaning and by exact words), with answers that must quote their sources. Each quote is verified against the cited passage, and answers that can't be verified are hidden.                                                                                                                                                                                                                                           |
| **Numeric Q&A**          | Questions become typed query plans, compiled to SQL, checked node by node and run read-only. Every answer shows its metric definitions, plan, SQL and warnings.                                                                                                                                                                                                                                                                       |
| **AI Analyst**           | One box for any question. A bounded workflow routes it, analyses it and verifies the result, with a live step timeline. Interrupted runs resume where they stopped.                                                                                                                                                                                                                                                                   |
| **Combined analysis**    | A question that needs a figure and its reasons gets both analysts at once. A change is broken down by column in code (checked to add up), reasons come only from cited documents, and an evidence ledger lists every figure, contribution and quote with the check it passed. One bounded retry asks the documents when the data cannot answer.                                                                                       |
| **Approvals**            | A question that would use a large share of what is left of today's AI allowance pauses until the asker approves or declines; the paused run is checkpointed.                                                                                                                                                                                                                                                                          |
| **Agent Control Center** | Recent analyst runs with route, outcome, verification, retries and approvals, plus per-step timings and failures.                                                                                                                                                                                                                                                                                                                     |
| **Forecasting**          | Statistical baselines (last value, same period last season, moving average, exponential smoothing) are backtested on recent periods and the most accurate forecasts, with error measures, 80%/95% intervals, assumptions, warnings and an optional what-if adjustment. No AI model produces a number. Also asked in plain words in the AI Analyst.                                                                                    |
| **Reports**              | Save a verified answer or forecast as a report: a snapshot of its answer, figures, chart, sources, evidence, method, limitations and checks, assembled by code (no AI call). Choose sections and add notes, which are labelled as yours. Reports stay private until shared, and sharing asks for confirmation first. Export to Markdown or CSV, or print to PDF; sensitive reports ask before export. Shares and exports are audited. |
| **Conversations**        | AI Analyst questions are kept as conversations to return to; each follow-up is answered on its own.                                                                                                                                                                                                                                                                                                                                   |
| **Dashboard**            | Live status of a workspace: datasets, documents, recent analyses, recent reports and today's AI allowance.                                                                                                                                                                                                                                                                                                                            |
| **Usage controls**       | Daily AI budgets per account and per user, per-minute question limits, clear "try again at" messages, and a usage panel.                                                                                                                                                                                                                                                                                                              |
| **Sample workspace**     | An empty workspace can load a synthetic company (sales, expenses, inventory and ten documents) through the same upload, checks, import and indexing as any file. A shared demo account with view-only access to the data opens with that data and saved answers, reports and a forecast.                                                                                                                                              |
| **Landing page**         | Explains what INTELLIQ does, plus a short "how it can help your business" questionnaire that runs in the browser and stores nothing.                                                                                                                                                                                                                                                                                                  |

## How it works

```mermaid
flowchart TD
    U[Browser] --> W[Next.js app on Vercel]
    W --> A[Authenticated API: user and workspace come from the session]
    A --> ING[Data ingestion: parse, infer types, quality checks, atomic import]
    A --> RAG[Documents: extract, chunk, embed, hybrid search, verified citations]
    A --> G[AI Analyst: bounded LangGraph.js workflow]
    G --> S[Supervisor] --> AP[Approval gate]
    AP --> N[Numbers analyst] & D[Documents analyst] & F[Forecaster]
    N --> I[Investigation: where a change happened]
    I & D & F --> V[Deterministic verification] --> R[Report and evidence ledger]
    V -. one retry .-> D
    N --> AN[Typed plan, SQL compiler, AST validator, read-only execution]
    ING & AN & RAG & G --> DB[(Supabase Postgres: RLS, pgvector, Storage)]
    RAG & S & N --> CF[Cloudflare Workers AI]
```

**A numeric question.** The model sees only the metrics the dataset supports and its columns,
and returns a _typed plan_ (metrics, groupings, filters, dates). Code compiles the plan into
parameterised SQL. PostgreSQL's own parser checks every node against an allowlist. A read-only
role, confined to that one dataset, runs it with a timeout. Ratios are computed in tested code.

**A document question.** The question is searched both by meaning (vector embeddings) and by
exact words (full-text search), under the asker's own permissions. The two rankings are fused,
and the model answers only from quoted passages. Each quote is checked before it is shown.

**The analyst workflow.** A supervisor chooses numbers, documents, both, a forecast, a
clarifying question, or a refusal. It can only pick a dataset the server offered. The chosen
analysts work (both at once for a combined question), and a deterministic verifier checks the
evidence: validated SQL, quotes matched word for word, breakdowns that add up, a backtested
forecast. The run is capped in steps and time, checkpointed in
Postgres after each step, and recorded as a timeline of plain action summaries (never hidden
model reasoning). An interrupted run resumes without repeating finished steps.

**A forecast.** The history comes through the same validated, read-only path as any answer,
using only complete periods. Each baseline forecasts the most recent periods from the ones
before; the one with the smallest error is refitted on the whole history. The result states
its method, window, measured error, approximate intervals and assumptions.

More detail: [docs/architecture.md](docs/architecture.md).

## Security by design

- **Tenant isolation in the database.** Row-level security covers every tenant-owned table, with
  automated cross-tenant tests for datasets, documents, runs, citations, events and checkpoints.
- **The model can't touch tenancy or SQL.** Identity comes from the session, datasets come from
  a server-offered list, and SQL comes from a compiler, never from model text.
- **Read-only analytics**, with an allowlist-validated query, a timeout and row limits.
- **Prompt-injection defence.** Questions, cells and passages are delimited as data, and
  planted injections are part of the test sets.
- **Secrets stay on the server.** Rate limits and budgets are enforced in Postgres and fail
  closed.
- **An automated security audit.** Every database migration is checked in CI (row-level security
  on every table, nothing granted to anonymous users, read-only access outside a short reviewed
  list), and a read-only sweep of the live database confirms that a user outside every
  organization sees nothing.
- **Request protections.** Cross-site writes are refused, writes must be small JSON bodies, pages
  send a Content Security Policy and anti-framing headers, and every request gets a traceable ID.
- **Hostile files.** Types, byte signatures and sizes are checked, and compressed workbooks or
  documents that would expand too far (zip bombs) are refused before parsing.

## How it is measured

Every benchmark uses synthetic data, with answers recomputed independently from the source files.
The prompts were tuned on these same sets, so these are **baselines, not general accuracy
claims**.

| Benchmark                                                                                       | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document retrieval: 45 questions, 10 documents, 3 with planted injections                       | Recall@5 **1.0**, MRR@10 **0.99**, citation precision **0.98**. Every unanswerable question was refused, and no injection succeeded.                                                                                                                                                                                                                                                                                                                                                               |
| Numeric questions: 80 questions                                                                 | **60/60** exact results and **20/20** unanswerable or injection questions refused on 2026-12-26. Optimistic: rules were written in code for earlier misses of these same questions. Earlier runs the same day scored 56 to 59, and one of those misses was a database timeout under load.                                                                                                                                                           |
| Routing: 152 questions                                                                          | **148 / 152 (97%)** on 2026-12-26: all 60 numeric questions to the right dataset, 12/12 combined, 18/18 refusals, 17/17 forecasts. No refusal or injection question reached the numeric pipeline. The four misses were document questions; after a fix they pass (documents and refusal groups re-run: 63/63).                                                                                                                                                                                                                                                                                                  |
| Mixed corpus, end to end through the live demo: 44 questions on data the prompts had never seen | First run **31 / 41**; the run found five defects (the most serious: a row count given instead of a refusal), and after fixing them both full re-runs passed **37 / 41**. The first live run of the combined-analysis workflow (2026-12-22, combined questions now scored) passed **37 / 44** and found a database timeout that failed two answers; it was fixed the same day. On 2026-12-26 a local build, with rules written for known misses and one expected answer corrected, passed **40 / 44**; the four misses have since been fixed or passed when asked again, but the set was not repeated. Every name-collision, prompt-injection, personal-data and unanswerable question was handled correctly in every run. |
| Forecasting: 15 questions, no AI calls                                                          | **15/15**: horizons read correctly, 14 forecasts with ordered intervals, backtests and stated assumptions, one correctly refused for too little history. Median backtest error (MAPE) 8.7%, optimistic because the method is chosen on the same held-out months.                                                                                                                                                                                                                                   |

End-to-end checks against the deployed demo also cover uploads, imports, answers, timelines,
resume, forecasting (the history matches the source file month by month), and access attempts
from other users and organizations, the approval flow (asks before spending, stops on decline,
answers on approval), and reports (38/38: private and shared access, confirmations, sensitive
exports, audit records, conversations). A browser-driven end-to-end suite passed 108 tests on the
live demo on 2026-12-23 (2 desktop-only checks are skipped at phone size): every API route tried as a signed-out visitor, a user from another
organization and a read-only member, the request protections, and the main pages at desktop and
phone sizes. Questions answered by AI took 5.8 s at the median and 17.9 s at the 95th percentile;
pages and non-AI requests took 0.06–0.6 s at the median.

## Test data

All demo data is synthetic. No real customer data is used.

- **Acme Retail**, a fictional retailer: 20,000 sales plus customers, products, inventory,
  expenses and management documents, with planted trends (a regional decline, rising supplier
  costs, margin compression, falling repeat purchases) and known answers.
- **A mixed corpus** built to stress the analyst:
  - **Brightwave Fitness**, a fictional gym chain with about 35,000 transactions, members, classes
    and costs, whose board updates and incident logs explain its data (a pool closure, an app
    relaunch, a price rise, a supplier cost increase);
  - **unrelated** data and documents (weather, library loans, marathon results, a baking guide,
    an invented board game, a lease) that must not leak into answers;
  - **deliberately messy files**: duplicates, mixed date formats, currency text, refunds,
    outliers, and Unicode with multi-line cells;
  - 44 questions with expected answers, including name collisions, prompt injection,
    personal-data requests and unanswerable questions.

  Every file is generated from a fixed seed and checked independently.

## Tech stack

| Layer         | Technology                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| App           | Next.js 16 (App Router), React 19, TypeScript (strict), Tailwind CSS 4, shadcn/ui, Zod                                   |
| Data          | Supabase: PostgreSQL 17, Auth, Storage, pgvector, row-level security                                                     |
| AI            | Cloudflare Workers AI (hosted, free tier) behind a provider adapter: a chat model at temperature 0 and BGE-M3 embeddings |
| Orchestration | LangGraph.js with a custom Postgres checkpointer                                                                         |
| SQL safety    | PostgreSQL's own parser (WebAssembly) for allowlist validation; a read-only role                                         |
| Quality       | Vitest, RLS integration tests, benchmark runners, GitHub Actions CI                                                      |
| Hosting       | Vercel                                                                                                                   |

No paid LLM APIs are used for application inference.

## Roadmap

- [x] Monorepo, web shell, CI, deterministic calculation library
- [x] Authentication, organisations, workspaces, row-level security (with tenant-isolation tests)
- [x] Spreadsheet import, schema inference, data-quality checks
- [x] Hosted inference adapter with quota handling, rate limits and usage tracking
- [x] Document ingestion and cited retrieval (RAG): hybrid search, evidence list, benchmark
- [x] Semantic SQL intelligence: governed metrics, typed plans, AST-validated read-only SQL, benchmark
- [x] Agent workflow foundation: routing, deterministic verification, step timeline, Postgres checkpoints and resume
- [x] A synthetic mixed test corpus (related, unrelated and messy data and documents) with an independent verifier
- [x] Combined data + document analysis: investigations, evidence ledger, bounded retry, approvals, Agent Control Center
- [x] Forecasting: statistical baselines, backtests, intervals and scenarios
- [x] Initial deployment (Vercel + Supabase + Cloudflare free tiers)
- [x] Reports with export and sharing approval, dashboard, conversation history, accessibility
- [x] Security hardening: automated database audit, injection and file tests, request protections, end-to-end suite, performance profile
- [x] Demo release and documentation: sample workspace, shared demo account, setup, architecture and API guides, demo script

## Limitations

This runs on free tiers (Vercel Hobby, Supabase free, Cloudflare's free daily inference
allowance). It is a portfolio and demo deployment, not a commercial service: there is no SLA,
inference is quota-limited, and no legal or compliance claims are made. Sign-up emails currently
use the hosting provider's built-in test sender, so new accounts from outside the project team
need a custom email service that is not set up yet; the demo account works without it.

Known answer gaps: a before/after comparison needs one clear date, in the question or in a cited
passage that names the event. AI answers also vary a little between runs, so an occasional question
may be refused or misread.

---

Source code is private. Questions about the project are welcome via GitHub.
