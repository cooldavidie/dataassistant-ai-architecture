# 06 — LLM Operations

*[← Back to overview](../README.md)*

Claude is the only model provider, called through the official SDK with a thin, owned client layer — no orchestration framework. In a product where the AI's output goes to real customers, the LLM is treated like any other production dependency: **budgeted, rate-limited, cached, versioned, and tested for failure.**

## The client layer

One async client wraps every model call in the system, so cross-cutting concerns exist exactly once:

```mermaid
flowchart LR
    A["Callers<br/>analyzer · scorer · responder"] --> C["LLM client layer"]
    C --> T["Model tiering<br/>by task complexity"]
    C --> RL["Per-model<br/>rate limiters"]
    C --> RC["Redis response cache<br/>prompt + model hash"]
    C --> CT["Cost tracker<br/>daily / monthly + breaker"]
    T --> AN["Anthropic API"]
```

- **Model tiering** — a small config map defines each Claude tier (max tokens, temperature, rate limit, cost per million), and `_select_model(complexity)` routes: the workhorse tier for standard analysis and drafting, the top tier only where the task earns it. Routine classification never pays flagship prices.
- **Per-model rate limiters** — client-side token buckets keep the system inside provider limits under load spikes instead of discovering them as 429 storms.
- **Response caching** — Redis, keyed on a hash of prompt + model. Repeated analyses (the same thread re-opened, the same KB probe) cost one call.
- **Cost tracking with a breaker** — every call's spend is tracked into daily and monthly counters; a hard daily ceiling trips a breaker that stops non-essential calls. The system can tell you, live, what today's intelligence cost.

## Prompt management

Prompts are **versioned JSON assets, not string literals** — a registry with named variants per task (quick vs. full email analysis, lead scoring, drafting system prompts), loaded through a prompt manager that records per-variant performance. Changing a prompt is a reviewable diff, and a regression in draft quality is attributable to the exact variant that caused it.

Structured outputs are parsed into Pydantic models at the boundary — the rest of the system consumes typed objects, never raw model text.

## Designed-for-failure

The failure philosophy mirrors the security posture: the model is allowed to fail; the product is not allowed to lie.

- **Chaos tests** cover the API being down, malformed/truncated model output, and hallucinated figures — asserting in each case that drafts are held for humans rather than sent unverified.
- The numeric guard and confidence gate ([03 — RAG engine](03-rag-engine.md)) sit downstream of every generation, so even a bad model day cannot silently reach a customer.
- A **Reply Playground** lets users test KB + rule + tone combinations against sample enquiries without touching real mail — the same pipeline, sandboxed.

## Why no framework

A deliberate choice, not an omission. The pipeline needs: hybrid SQL retrieval inside Postgres, a deterministic output guard, per-tenant confidence policy, cost governance, and evaluable stages. Each of those is a short, owned Python module. An orchestration framework would abstract exactly the layers that differentiate the product — and put a dependency between the system and its own core logic.

---

*Back to [overview](../README.md) · Product: [app.dataassistant-ai.com](https://app.dataassistant-ai.com)*
