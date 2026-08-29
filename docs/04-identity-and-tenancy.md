# 04 — Identity & Tenancy

*[← Back to overview](../README.md)*

The product reads and sends email on a company's behalf — the identity layer has to earn that. Three concerns are kept separate: **who you are** (authentication), **what your team shares** (tenancy), and **what the product may touch in your mailbox** (delegated OAuth scopes).

## Authentication

- **Password auth** with bcrypt hashing, JWT access tokens plus refresh-token rotation, and server-side revocation — sign-out actually invalidates, not just deletes a cookie.
- **TOTP two-factor** (authenticator-app based) as an account-level option.
- **OAuth sign-in and mailbox connection** via Google and Microsoft (MSAL), with proper `state` validation on the round-trip. Sign-in identity and mailbox connection are separate grants — connecting Outlook does not entangle it with how the user logs in.

## Mailbox connections

```mermaid
flowchart LR
    U["User"] -->|OAuth consent| P["Google / Microsoft"]
    P -->|scoped tokens| S["Token store<br/>per connected account"]
    S --> W["Celery worker"]
    W -->|poll every 5 min| M["Mailbox"]
    W -->|drafts + sends| M
```

- Scopes are the minimum the feature set needs; the Gmail integration is going through Google's verification track (CASA security assessment) for restricted-scope apps.
- Tokens are stored per connected account with refresh handling in the worker; a failed refresh degrades that one account's polling, never the tenant.
- Per-account email signatures and send-as identity, so drafts leave in the right voice.

## Teams as the tenant unit

A tenant is a team, not a login:

- **Roles and invites** — members join by invite with role-based permissions; billing is per-seat, so the team model and the Stripe subscription quantity are the same fact.
- **Shared approval queue** — inbound drafts land in one queue the whole team can triage, with audit trails recording who approved, edited, or discarded what.
- **Shared knowledge bases** — catalogs and pricing belong to the team; retrieval always runs inside the team boundary.

## Tenant isolation

Isolation is a service-layer invariant, not an endpoint-by-endpoint habit: queries are constructed tenant-scoped at the data-access layer, so an endpoint has to go out of its way to leak.

It is also a **tested** invariant. An internal review once found analytics endpoints readable across tenants without authentication; the fix landed together with regression tests that pin the closed behavior. Tenancy bugs get the same treatment as physics bugs in a simulator — a failing test forever, not a memory.

Admin operations (database backup console, migrations tooling) live behind a separate admin surface, not mixed into tenant-facing endpoints.

---

*Next: [05 — Security →](05-security.md)*
