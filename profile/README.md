# Lend8 - The Mortgage Marketplace Vertical

**Autonomous, Quantum-Safe, Mortgage Marketplace Vertical** - a Canadian
mortgage marketplace where brokers post deals, lenders publish criteria and bid
with offers, and every deal moves through one recorded lifecycle.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Lend8-dev/lend8/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-lend8.dev-1a73e8.svg)](https://lend8.dev)

**Built on [Sentin8](https://sentin8.dev), which is [OpenID Certified](https://sentin8.dev/certification)** -
the platform underneath this vertical is certified by the OpenID Foundation.

Lend8 separates the deal from its bids. A mortgage deal is one record with one
lifecycle; lender criteria are inclusive range boxes evaluated against a posted
deal; offers settle against the deal; amendments are recorded and applied; share
links are one-shot. The vertical runs on the Sentin8 platform services for
identity, authorization, events, storage, scheduling, notifications and ingress.

**Every lender criterion is a registry row, not a code path.** A criterion row
carries its inclusive range boxes, name and active flag. A second lender,
another region, another lending box - is a new criterion row, with no release.

## Services

| Service | Domain | What it does | Data | Surface |
|---|---|---|---|---|
| **[Lend8:Accounts](https://github.com/Lend8-dev/lend8-accounts)** | People and licences | Person records with contact details, role sets and licence rows | Own schema, outbox and audit journal | Accounts REST API |
| **[Lend8:Mortgages](https://github.com/Lend8-dev/lend8-mortgages)** | Deals | Mortgage deals with applicant, property and financing summaries and the deal lifecycle | Own schema, outbox and audit journal | Mortgages REST API |
| **[Lend8:Offers](https://github.com/Lend8-dev/lend8-offers)** | Offers | Received and posted offers, rate composition and status settlement | Own schema, outbox and audit journal | Offers REST API |
| **[Lend8:Criteria](https://github.com/Lend8-dev/lend8-criteria)** | Criteria | Lender criteria boxes and the deal match result | Own schema, outbox and audit journal | Criteria REST API |
| **[Lend8:Amendments](https://github.com/Lend8-dev/lend8-amendments)** | Amendments | Deal amendments with status, notes, documents and application | Own schema, outbox and audit journal | Amendments REST API |
| **[Lend8:Sharing](https://github.com/Lend8-dev/lend8-sharing)** | Sharing | One-shot share links and notification requests | Own schema, outbox and audit journal | Sharing REST API |

## Apps and verification

| Repository | Description |
|---|---|
| [`lend8-admin`](https://github.com/Lend8-dev/lend8-admin) | The operator console app: a staff-only SDUI rendering host over the admin pages each service publishes |
| [`lend8-app`](https://github.com/Lend8-dev/lend8-app) | The product app: deals, criteria, offers and the personal workspace through the BFF proxy |
| [`lend8-e2e`](https://github.com/Lend8-dev/lend8-e2e) | Playwright browser journeys for the operator console and the product app over the BFF proxy |

## Platform Dependencies

Lend8 depends on these Sentin8 platform services for cross-cutting concerns:

| Platform Service | What Lend8 gets from it | Dependency direction |
|---|---|---|
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | Identity, sign-in, token issuance (user + M2M), JWKS, RBAC authorization, and the Shield policy engine | lend8 -> Auth (verification + M2M identity + Shield policy) |
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | Proxy, delegation gateway, client session custody, token attach | lend8 <- BFF (user tokens proxied to services) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Durable event transport, producer outbox relay, consumer groups | lend8 -> Bus (produce + consume domain events) |
| **[Sentin8:Cron](https://github.com/Sentin8/sentin8-cron)** | Recurring job scheduling (deal expiry sweep) | lend8 -> Cron (schedule registration) |
| **[Sentin8:Post](https://github.com/Sentin8/sentin8-post)** | Notification delivery (share link, offer status) | lend8 -> Post (delivery request) |
| **[Sentin8:Storage](https://github.com/Sentin8/sentin8-storage)** | Object storage for documents and photos | lend8 -> Storage (object reference) |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Business metrics aggregation and telemetry | lend8 -> Stat (event ingestion) |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Organization/environment lifecycle, service enablement, audit ingest | lend8 -> Sys (env lifecycle, audit) |
| **[Sentin8:Captain](https://github.com/Sentin8/sentin8-captain)** | Process supervision, health probes, scale and drain | Captain -> lend8 (process lifecycle) |

## Key Invariants

- **One deal, one lifecycle** - draft, posted, active and the terminal
  statuses are one row whose transitions are checked by the owning service
- **Criteria are data** - a lender's lending box is a row with inclusive
  ranges; adding a box is a write, not a release
- **Matching is asynchronous** - the deal post is the source of truth; the
  match is derived and retryable from the Bus
- **Offers settle with their deal** - a terminal deal settles every active
  offer to `declined` in the same transaction
- **Amendments apply to a deal** - an amendment never creates a mortgage
- **Shares are one-shot** - the share row is deleted in the transaction that
  requests the notification
- **No credential in any table, config, log or artifact** - lender feed and
  mail credentials are resolved by reference

---

**Architecture & Design:** Lend8 and its underlying concepts were designed by
[Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
