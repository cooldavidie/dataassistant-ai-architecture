# 01 — GCP Infrastructure

*[← Back to overview](../README.md) · Product: [app.dataassistant-ai.com](https://app.dataassistant-ai.com)*

Everything runs on GCP, containerized, with one deliberate constraint: **no service is a snowflake**. Each of the four services builds from its own Dockerfile via its own Cloud Build pipeline and deploys to Cloud Run the same way.

## Service topology

```mermaid
flowchart TB
    subgraph Build["Build & release"]
        GH["GitHub main branch"] --> GA["GitHub Actions CI gate"]
        GH --> CB["Cloud Build<br/>5 pipeline configs"]
        CB --> AR["Container images"]
    end

    subgraph Run["Cloud Run"]
        API["backend — FastAPI + Uvicorn"]
        FE["frontend — static React build"]
        WK["worker — Celery + Beat"]
        MK["marketing — static, 5 locales"]
    end

    subgraph State["Managed state"]
        SQL[("Cloud SQL<br/>PostgreSQL + pgvector + pg_bigm")]
        RD[("Memorystore Redis")]
        SM["Secret Manager"]
        GS["Cloud Storage"]
    end

    AR --> API & FE & WK & MK
    SM -. "secrets injected at deploy" .-> API & WK
    API --> SQL & RD
    WK --> SQL & RD
    WK --> GS
    SCH["Cloud Scheduler"] --> API
    SEN["Sentry — backend + frontend"] -.-> API & FE
```

**Why four services instead of one:** the API must scale on request traffic, the worker on queue depth, and the two static tiers barely at all. Separate Cloud Run services give each its own scaling curve, resource limits, and deploy cadence — a worker deploy can't take down the API.

## Build & deploy

- **Per-service Cloud Build configs** (5 YAML files): build the image, push, deploy to Cloud Run with `--update-secrets` so runtime secrets come from **Secret Manager at deploy time**. Images are secret-free; a leaked image leaks no credentials.
- **Cloud SQL access** goes through the Cloud SQL connector/proxy rather than exposed IPs.
- **Local parity** via docker-compose: Postgres + Redis + API + worker mirror the production topology, so "works locally" means the same wiring, not a different one.
- **Schema changes** ship as Alembic migrations (30 to date) — applied as a deploy step, never by hand.

## CI — and the incident that created it

The CI gate exists because of a real production incident, and the workflow file says so in its own header comment: an import error in a payments module once shipped a broken image, and **Cloud Run silently kept serving the previous revision for three months** — health checks green, deploys "succeeding," new code never actually live.

The GitHub Actions gate now makes that class of failure impossible:

1. `compileall` — every Python file must at least parse.
2. **App-import smoke test** — the FastAPI app must be importable; a bad import fails the build, not the deploy.
3. **Celery-import crash-loop guard** — the worker entrypoint must import cleanly, catching the "worker boots, crashes, reboots forever" failure mode.
4. `pip-audit` (non-blocking) — dependency CVE scan on every push.
5. Frontend production build must succeed.

It's a deliberately minimal gate: the checks that catch whole-system failures, enforced on every push, fast enough that there's never a reason to skip them.

## Async architecture

Celery (Redis broker) runs everything that shouldn't block a request:

- **Mail polling** every 5 minutes per connected inbox (Gmail API / Microsoft Graph), with reply detection and optional 30-day backfill scans.
- **Campaign delivery** on a human-like schedule (drip pacing, quiet hours) rather than burst sends.
- **Open/click tracking** ingestion.
- **Nightly database backups** at 2 AM — dumped and shipped to Google Drive, so a full off-infrastructure copy exists outside the GCP project boundary.
- **Quota resets and maintenance jobs** — roughly a dozen scheduled jobs under Celery Beat.

The worker ships as its own image with the same codebase as the API — one source of truth for models and services, two runtime profiles.

## Observability

- **Sentry on both tiers** — backend exceptions and frontend errors, release-tagged.
- Structured request logging on the API; job-level logging on the worker.
- A live quota/health endpoint that the frontend polls to show soft-warning banners before hard quota gates engage.

---

*Next: [02 — Data model →](02-data-model.md)*
