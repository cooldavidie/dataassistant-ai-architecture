# 03 — RAG Engine

*[← Back to overview](../README.md)*

The RAG engine is the heart of the product and the part built with the most care. The bar is not "plausible answers" — it's **replies a sales team will let an AI send to a real customer**. That bar changes the architecture: retrieval is hybrid and multilingual, generation is guarded, and confidence decides who presses send.

The pipeline is hand-built on primitives (no LangChain / LlamaIndex): every stage is a plain, testable Python function whose behavior is owned end to end.

## The full path of one enquiry

```mermaid
sequenceDiagram
    participant E as Inbound email
    participant QU as Query understanding<br/>(Claude pre-step)
    participant HS as Hybrid search<br/>(single SQL round-trip)
    participant G as Draft generation<br/>(Claude)
    participant NG as Numeric guard<br/>(deterministic)
    participant Q as Approval queue / auto-send

    E->>QU: subject + body (any of 5 languages)
    QU->>QU: business-mail gate<br/>(drop newsletters, OOO, thank-yous)
    QU->>HS: rewritten query + extracted SKUs / entities / intent
    HS->>HS: semantic leg (pgvector cosine)<br/>lexical leg (pg_bigm n-gram)
    HS->>G: RRF-fused top rows (k = 60)
    G->>NG: draft in customer's language + tone
    NG->>NG: every number must trace to<br/>source row, customer email, or derived total
    NG->>Q: draft + confidence + flagged figures
    Q->>Q: high confidence: auto-send<br/>otherwise: human approves, edits, or regenerates
```

## Ingestion — the same string is embedded and cited

Customers upload what they already have: CSV / Excel catalogs, pricing sheets, lead-time tables, FAQs. Each row is stored as JSONB, then passed through a deterministic renderer that turns the row into one natural-language string.

That rendered string is used **twice**: it is what gets embedded, and it is what gets cited back to the human reviewer as the source of a draft. There is no gap between "what the model retrieved" and "what the approver audits" — they are literally the same text.

Embeddings are Vertex AI `text-multilingual-embedding-002` (768-d), called with Application Default Credentials inside GCP: no API keys to manage, and customer catalog data never leaves the cloud boundary.

## Why retrieval is hybrid

Two failure modes kill single-leg retrieval in this domain:

- **Semantic-only** misses exact part numbers. A customer asking about "VFD-EL22" needs the row for that SKU, not a row that is cosine-close to it.
- **Lexical-only** fails across languages. Postgres `tsvector('english')` is useless for Thai and Chinese, which have no word boundaries to tokenize.

So both legs run in one SQL round-trip inside Postgres:

1. **Semantic leg** — pgvector cosine similarity over the rendered-row embeddings.
2. **Lexical / SKU leg** — pg_bigm n-gram matching, which works character-wise and therefore survives CJK/Thai and part-number strings equally well.

Results fuse with **Reciprocal Rank Fusion** (`rrf_k = 60`) plus a cosine tiebreak. Before any of that, a locale-aware number normalizer runs over the query so that "3,7 kW" (European decimal comma) and "3.7 kW" retrieve the same rows.

Two deliberate policies:

- **No fallback padding.** If retrieval misses, the system refuses to stuff arbitrary rows into context. A draft grounded in nothing is worse than no draft.
- **A Claude pre-step gates the pipeline.** Newsletters, out-of-office replies, and thank-you notes are classified out before any retrieval or generation spend.

## The numeric grounding guard

The most consequential component in the system is also the least glamorous: a deterministic post-generation check.

**Rule: every number in a generated reply must be one of —**

1. present in a retrieved source row,
2. present in the customer's own email, or
3. a legitimate derived total (a source figure multiplied by a quantity the customer stated).

Anything else is flagged as invented. Flagged drafts are never auto-sent; the flagged figures are shown to the human reviewer explicitly. The guard is multilingual — it understands time and unit expressions across EN / ZH / TH / ES / FR, so "5 週" and "5 weeks" both parse.

This inverts the usual RAG posture. Instead of prompting the model to "only use the provided context" and hoping, the system **verifies the output** against the context. Prompts reduce hallucination frequency; the guard bounds its consequences.

## Confidence-gated human-in-the-loop

Each draft carries a blended confidence score — retrieval strength weighted at 0.7, model self-assessment at 0.3. Retrieval dominates by design: a fluent draft over weak evidence is exactly the case that must not auto-send.

- **High confidence** — eligible for auto-send (per-tenant policy).
- **Otherwise** — the draft waits in an approval queue where a reviewer can send, edit, regenerate with a different tone or KB scope, or discard. Queue entries expire after 48 hours (stale drafts are a liability, not an asset) with restore available.

New tenants start on the safe side of this gate: the moment a tenant's first knowledge-base rows land, a default catch-all rule is created **in draft mode with approval required and a conservative confidence threshold** — so the earliest drafts a team ever sees all arrive in the queue. Auto-send is something a tenant deliberately turns on after watching the drafts, never something they discover already running.

## Evaluated like code

- A checked-in **RAG eval harness** with regression cases — including security-flavored cases (prompt-injection attempts inside customer emails) and real past failures (the locale number-normalization case came from a failing eval).
- **Chaos tests** — Claude API down, malformed model output, hallucinated figures — assert the system degrades to "hold for human" rather than "send unverified."
- Golden behaviors are pinned so a prompt tweak that breaks grounding fails CI, not production.
- **Evals run in both directions** — attack and noise cases that must be caught, and correct-draft probes that must *not* be flagged. A guard that cries wolf on good drafts costs reviewer trust, which is the scarcest resource in a human-in-the-loop product.
- **The security suite is scheduled, not ceremonial** — it runs weekly in the cloud with alerting, so model or prompt drift is caught between releases. Latest recorded results are in the [overview](../README.md#verifying-an-ai-product).

---

*Next: [04 — Identity & tenancy →](04-identity-and-tenancy.md)*
