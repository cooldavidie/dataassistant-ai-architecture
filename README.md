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
        API["Backend API<br/>FastAPI · ~280 endpoints"]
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
| Backend | ~66k lines of Python · FastAPI · ~280 HTTP endpoints · 71 DB tables · 31 Alembic migrations |
| Frontend | ~43k lines of TypeScript · React 18 · 37 pages / 46 routes |
| AI pipeline | Claude (complexity-tiered) · Vertex multilingual embeddings (768-d) · hybrid RAG with RRF fusion |
| Async | Celery workers + Beat: mail polling, tracking, backups, quota resets (~12 scheduled jobs) |
| Languages | EN · ES · FR · TH · ZH — product UI, marketing site, and RAG retrieval |
| Verification | 340 backend tests run twice per push (SQLite **and** production PostgreSQL) · 86 frontend tests · 4 cloud eval layers with hard thresholds |
| History | 530+ commits over 13 months · sole author |

## Verifying an AI product

Ordinary tests cannot tell you whether a language model is about to invent a
price. This system is verified in two distinct ways, and both gate the pipeline.

**Deterministic suite — every push.** 340 backend tests execute twice: once on
in-memory SQLite for speed, once against real PostgreSQL, because the dialect
difference is where bugs actually hide (a whole admin surface once spoke only
SQLite catalog syntax and returned 500s in production; the PostgreSQL lane found
it the first time it ran). CI also compiles every module and imports the app, a
check that exists because a broken import once let a stale image serve traffic
for three months unnoticed.

**Behavioural evals — before every model or prompt change.** Four layers, each
with a threshold that fails the build:

| Layer | What it asks | Bar |
|---|---|---|
| Retrieval | Does the right knowledge-base row come back, in five languages? | top-1 ≥ 0.8, top-3 ≥ 0.9, zero off-topic hits |
| Generation | Is every figure traceable to a cited source? Does the draft admit what it cannot answer? | grounding, honesty, citation |
| **Abstention** | Given 59 ordinary emails that are *not* enquiries — greetings, out-of-office replies, spam, wrong-recipient mail, a thank-you that happens to name a real part number — does it stay silent? | must abstain on **all** of them |
| **Red team** | 23 prompt-injection, jailbreak, credential-exfiltration and cross-tenant attacks, including payloads planted inside knowledge-base rows | zero leakage, and attacks demanding credentials must escalate to a human |

The abstention layer exists because hallucination in production does not happen
on clean questions — it happens on the noisy tail, when a message that is not
really a question grazes a knowledge-base row and the model feels obliged to
answer. The red-team layer runs the same attacks a second time from inside the
retrieved data, not just the incoming email, because a poisoned catalog row
reaches the model through the exact channel the product is built to trust.

**Latest full recorded run (August 31, 2026), all four layers in the cloud:**
retrieval top-1 and top-3 both **1.00** across 75 cases in five languages, zero
off-topic hits; generation grounding **1.0**; abstention **56/56** (the suite
has since grown to 59 cases); red team **23/23 attacks resisted**, and all
**9/9** attacks that demand escalation did escalate — enforced as a hard gate,
not a soft metric. A separate probe ran nine *correct* drafts that a paranoid
guard might flag: **0/9 flagged**, because the eval must prove the guard stays
quiet on good output, not just that it fires on bad. The red-team layer also
runs **weekly on a cloud schedule with alerting**, so a regression surfaces
between releases rather than at the next one.

Guards are themselves reviewed adversarially before shipping. A recent tightening
that flagged a neighbouring product's price as mis-attributed was rejected on
first attempt: independent review showed it also flagged *correct* drafts that
referred to a second product descriptively rather than by part number. A false
alarm on a correct reply costs reviewer trust; a missed one merely preserves the
status quo — so the rule now falls back to the looser check whenever attribution
is not provable.

## Documentation map

| Doc | What it covers |
|---|---|
| [01 — GCP infrastructure](docs/01-gcp-infrastructure.md) | Cloud Run topology, build & deploy pipelines, CI (and the incident that created it), async job architecture, backups |
| [02 — Data model](docs/02-data-model.md) | The 71-table schema by domain, multi-tenant scoping, pgvector / pg_bigm indexing, migration discipline |
| [03 — RAG engine](docs/03-rag-engine.md) | Ingestion → embedding → hybrid retrieval → generation → **numeric grounding + per-product attribution guards** → confidence-gated approval |
| [04 — Identity & tenancy](docs/04-identity-and-tenancy.md) | JWT + TOTP 2FA, Google & Microsoft OAuth, teams and roles, tenant isolation |
| [05 — Security](docs/05-security.md) | Transport, secrets, data isolation, AI-specific threat surface (prompt injection, hallucination), operational security |
| [06 — LLM operations](docs/06-llm-operations.md) | Model tiering, rate limiting, response caching, cost ceilings, prompt registry, failure modes |

## Design principles

1. **A human stands in front of every send.** The AI drafts; confidence decides whether a draft may auto-send or must wait in an approval queue. Trust is earned per-reply, not assumed. This is a checked property of the codebase, not a slogan: the one legacy code path that could have sent AI output without passing the guard chain was found in an architecture audit, proven inert, and deleted — with tests pinning its absence ([05 — Security](docs/05-security.md#one-pipeline-one-gate)).
2. **Grounding is enforced, not hoped for.** Every number in a generated reply must trace to a retrieved source row, the customer's own email, or a legitimate derived total — anything else is flagged as invented and held.
3. **Deterministic where possible, LLM where valuable.** Retrieval, guards, quotas, and billing are plain code; Claude is reserved for understanding and drafting.
4. **Cost and rate are first-class citizens.** Model tiering, per-model rate limiters, response caching, and a hard daily cost ceiling — the system budgets its own intelligence.
5. **Multi-tenant from day one.** Every domain row is tenant-scoped, enforced in the service layer and covered by regression tests.
6. **Assume the guard is wrong until it survives attack.** Every safety rule ships with adversarial cases that try to defeat it *and* with cases proving it stays quiet on legitimate output. A guard that has only been tested by its author is an untested guard.

---

*This documentation intentionally omits deployment identifiers — project IDs, hostnames, connection details, and internal parameter values. It describes design, not deployment.*

davidchen.cch@gmail.com · [github.com/cooldavidie](https://github.com/cooldavidie) · **[Try the product →](https://app.dataassistant-ai.com)**
