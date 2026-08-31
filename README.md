# DataAssistant AI — Architecture

> **This product is live: [app.dataassistant-ai.com](https://app.dataassistant-ai.com)** · marketing: [dataassistant-ai.com](https://www.dataassistant-ai.com) (EN / ES / FR / TH / zh-TW)
>
> The code is private — it's a commercial SaaS. This repository documents **how it is built**: the architecture, the trade-offs, and the operational design. Written by its author, [David Chen](https://github.com/cooldavidie), who designed and built the entire system solo.

**DataAssistant AI** is a multi-tenant B2B SaaS that plugs into a sales team's Gmail or Outlook inbox and uses Claude plus a RAG knowledge base of the company's own product / pricing / lead-time data to score leads, run outbound campaigns, and draft grounded replies to customer enquiries in five languages — with a human approval queue in front of every send.

---

## System at a glance

```mermaid
flowchart LR
    subgraph Clients
        U["Web app<br/>React 18 + TS"]
        M["Marketing site<br/>5 locales"]
    end

    subgraph GCP["GCP — Cloud Run (4 services)"]
        FE["Frontend service"]
        API["Backend API<br/>FastAPI · 300+ endpoints"]
        W["Celery worker<br/>+ Beat scheduler"]
        MK["Marketing service"]
    end

    subgraph Data
        SQL[("Cloud SQL Postgres<br/>pgvector + pg_bigm<br/>71 tables")]
        R[("Redis<br/>cache · broker · quotas")]
    end

    subgraph External
        AN["Anthropic API<br/>Claude, tiered"]
        VX["Vertex AI<br/>multilingual embeddings"]
        GM["Gmail API"]
        MS["Microsoft Graph"]
        ST["Stripe"]
    end

    U --> FE --> API
    M --> MK
    API --> SQL
    API --> R
    W --> SQL
    W --> R
    API --> AN
    API --> VX
    W --> GM
    W --> MS
    API --> ST
```

## Numbers

| Dimension | Scale |
|---|---|
| Backend | ~68k lines of Python · FastAPI · 300+ HTTP endpoints · 71 DB tables · 30 Alembic migrations |
| Frontend | ~42k lines of TypeScript · React 18 · 37 pages / 45 routes |
| AI pipeline | Claude (complexity-tiered) · Vertex multilingual embeddings (768-d) · hybrid RAG with RRF fusion |
| Async | Celery workers + Beat: mail polling, tracking, backups, quota resets (~12 scheduled jobs) |
| Languages | EN · ES · FR · TH · ZH — product UI, marketing site, and RAG retrieval |
| History | 460 commits over 12 months · sole author |

## Documentation map

| Doc | What it covers |
|---|---|
| [01 — GCP infrastructure](docs/01-gcp-infrastructure.md) | Cloud Run topology, build & deploy pipelines, CI (and the incident that created it), async job architecture, backups |
| [02 — Data model](docs/02-data-model.md) | The 71-table schema by domain, multi-tenant scoping, pgvector / pg_bigm indexing, migration discipline |
| [03 — RAG engine](docs/03-rag-engine.md) | Ingestion → embedding → hybrid retrieval → generation → **numeric grounding guard** → confidence-gated approval |
| [04 — Identity & tenancy](docs/04-identity-and-tenancy.md) | JWT + TOTP 2FA, Google & Microsoft OAuth, teams and roles, tenant isolation |
| [05 — Security](docs/05-security.md) | Transport, secrets, data isolation, AI-specific threat surface (prompt injection, hallucination), operational security |
| [06 — LLM operations](docs/06-llm-operations.md) | Model tiering, rate limiting, response caching, cost ceilings, prompt registry, failure modes |

## Design principles

1. **A human stands in front of every send.** The AI drafts; confidence decides whether a draft may auto-send or must wait in an approval queue. Trust is earned per-reply, not assumed.
2. **Grounding is enforced, not hoped for.** Every number in a generated reply must trace to a retrieved source row, the customer's own email, or a legitimate derived total — anything else is flagged as invented and held.
3. **Deterministic where possible, LLM where valuable.** Retrieval, guards, quotas, and billing are plain code; Claude is reserved for understanding and drafting.
4. **Cost and rate are first-class citizens.** Model tiering, per-model rate limiters, response caching, and a hard daily cost ceiling — the system budgets its own intelligence.
5. **Multi-tenant from day one.** Every domain row is tenant-scoped, enforced in the service layer and covered by regression tests.

---

*This documentation intentionally omits deployment identifiers — project IDs, hostnames, connection details, and internal parameter values. It describes design, not deployment.*

davidchen.cch@gmail.com · [github.com/cooldavidie](https://github.com/cooldavidie) · **[Try the product →](https://app.dataassistant-ai.com)**
