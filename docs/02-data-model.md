# 02 — Data Model

*[← Back to overview](../README.md)*

PostgreSQL is the single source of truth: 71 tables, SQLAlchemy 2.0 async ORM (asyncpg), Alembic-managed schema. Three Postgres extensions do heavy lifting that would otherwise need extra infrastructure: **pgvector** (semantic search), **pg_bigm** (n-gram lexical search that works for CJK/Thai), and full-text `tsvector` (legacy path).

## Domains

```mermaid
flowchart LR
    subgraph Identity["Identity & teams"]
        users["users · 2FA secrets<br/>refresh tokens · sessions"]
        teams["teams · members<br/>invites · roles"]
    end

    subgraph Mail["Email domain"]
        accounts["connected accounts<br/>OAuth tokens"]
        emails["emails · threads<br/>tracking events"]
    end

    subgraph KB["Knowledge base"]
        kbdata["kb_data<br/>+ 768-d vector column"]
        kbmeta["KB sets · types<br/>health checks"]
    end

    subgraph AI["AI pipeline"]
        drafts["drafts · approval queue<br/>confidence · expiry"]
        prompts["prompt performance<br/>analysis results"]
    end

    subgraph GTM["Leads & campaigns"]
        leads["leads · scores<br/>DM score · PAM"]
        camp["campaigns · A/B versions<br/>schedules · KPIs"]
    end

    subgraph Billing["Billing & ops"]
        sub["subscriptions · quotas<br/>usage counters"]
        ops["audit trails · backups<br/>job records"]
    end

    Identity --> Mail
    Mail --> AI
    KB --> AI
    AI --> GTM
    Identity --> Billing
```

- **Identity & teams** — users, TOTP secrets, token revocation, team membership with roles; teams share an approval queue and pool per-seat billing.
- **Email domain** — connected Gmail/Outlook accounts with OAuth token state, synced messages and threads, open/click tracking events.
- **Knowledge base** — uploaded catalogs/pricing/lead-time/FAQ rows stored as JSONB with a rendered-text column and its 768-d embedding vector side by side (see [RAG engine](03-rag-engine.md) for why the *same* rendered string is embedded and cited).
- **AI pipeline** — generated drafts with confidence scores, per-draft KB citations, an approval queue with 48-hour expiry and restore, prompt-variant performance records.
- **Leads & campaigns** — unified lead scores, decision-maker scores, addressable-market values; campaigns with A/B content versions and delivery schedules.
- **Billing & ops** — Stripe subscription state, quota counters enforced at the API layer, audit trails, backup job records.

## Multi-tenant scoping

Every domain row carries its owning tenant. Isolation is enforced in the **service layer** (queries are tenant-filtered at the point of construction, not ad hoc in each endpoint), and the pattern is covered by regression tests — including one added after an internal review found unauthenticated cross-tenant reads on an analytics endpoint and closed them. The lesson institutionalized: *tenancy bugs are test cases, not code-review vibes.*

## Indexing strategy

| Need | Mechanism |
|---|---|
| "Find rows semantically similar to this enquiry" | pgvector cosine over the embedding column |
| "Find rows containing this SKU / model code, in any language" | pg_bigm n-gram GIN index (bigram match works without word boundaries — critical for Thai and Chinese) |
| Exact joins and quota lookups | Conventional B-tree indexes on tenant + foreign keys |
| Legacy keyword search (KBs without embeddings) | `tsvector` full-text with ILIKE fallback |

Keeping both retrieval legs **inside Postgres** was a deliberate call: no separate vector store to sync, one backup story, one transaction boundary, and hybrid search is a single SQL round-trip.

## Migration discipline

- 31 Alembic migrations, linear history, applied as a deploy step.
- JSONB for flexible payloads (KB rows, analysis results) — schema evolution without table churn for data whose shape belongs to the customer.
- Backwards-compatible rollouts: additive columns first, code that tolerates both shapes, cleanup after.

---

*Next: [03 — RAG engine →](03-rag-engine.md)*
