# Architecture notes

## Answering a question

1. Authenticate the user and resolve their organisation/workspace membership.
2. Validate the request and create a persisted analysis run.
3. Classify intent and produce a typed plan.
4. Route to the SQL path, the document path, or both.
5. Collect results into an **evidence ledger** — query results with provenance, document passages
   with file, page and excerpt.
6. **Verify**: check arithmetic, citation support, contradictions and completeness. At most one
   bounded retry if evidence is insufficient.
7. Produce the answer with citations, assumptions and warnings; persist events and usage.

Runs are persisted in Postgres and polled by the client, so nothing depends on a serverless
function staying alive.

## Why the model never writes raw SQL

```text
question → LLM typed plan → schema validation → semantic metric resolution
         → parameterised SQL compiler → SQL AST validator → read-only role, timeout, row limit
         → deterministic post-calculation → LLM explains the verified result
```

Metrics such as revenue, gross margin, average order value and repeat-purchase rate are defined
once, with documented null/zero handling and unit tests. The model can choose metrics; it cannot
redefine them.

## Retrieval

- Chunking that preserves page numbers and section headings.
- Dense search over 1024-dimension embeddings stored in pgvector.
- Lexical search with Postgres full-text search.
- Reciprocal Rank Fusion (k = 60) to merge rankings.
- Tenant filters applied inside the query, before any passage is returned.
- Retrieved text is delimited as data; instructions found inside documents are never executed.

## Tenant isolation

Every tenant-owned table carries organisation and workspace IDs and has row-level security policies
derived from the authenticated user's memberships. Tenant IDs are injected from the server session —
never accepted from request bodies or from model output. Cross-tenant access tests are part of CI.

## Free-tier honesty

The deployment targets free tiers (Vercel Hobby, Supabase free, Cloudflare Workers AI's daily
allowance). That makes it a portfolio/demo system, not a commercial service: inference is
quota-limited and there is no SLA. When the quota is exhausted the app says so and keeps the run
for retry rather than silently switching providers.
