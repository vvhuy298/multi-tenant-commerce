<div align="center">

# Multi-Tenant Commerce

**One Laravel and Nuxt deployment serving many independent online shops, each with its own database, found from the request hostname.**

[Read the engineering case study →](https://vvhuy298.github.io/multi-tenant-commerce/)

![Databases 1 plus N, design target](https://img.shields.io/badge/databases-1%20%2B%20N%20%C2%B7%20design%20target-eb6c36?style=flat-square)
![Brotli 3.2 ms per 537 KB page, measured locally](https://img.shields.io/badge/brotli-3.2%20ms%20%2F%20537%20KB%20%C2%B7%20measured%20local-2d3142?style=flat-square)
![81 Terraform resources in production, not verified](https://img.shields.io/badge/prod%20terraform-81%20resources%20%C2%B7%20not%20verified-4f5d75?style=flat-square)

</div>

---

**Status:** Team project; production infrastructure is defined in Terraform. This page covers only my part; load-test numbers are baselines from before my cache work.

**My role:** My part: I owned the infrastructure and delivery pipeline and wrote the search-cache hardening, the sign-up and verification flow, the cart line note with its row locking, the legacy member migration and the storefront compression. The team's part: the tenant resolver, provisioner, cart pricing, checkout fingerprint, payment integration and load tests. The full breakdown is in [My role](#my-role).

> This repository is the public write-up of a multi-tenant e-commerce platform that I contributed to, built by a team. It covers the design and the parts I wrote, with the commit evidence behind each claim. Source code, company and customer details are not published.

## The platform

Several shops run on one deployment. Each has its own storefront domain, admin domain, catalog, customers and database, and a new shop must go live without a deploy. The storefront calls one shared API host, so the shop has to be recovered from the `Origin` header. Queue workers run jobs for any shop in sequence, so no connection or cache may leak between jobs. A load test on 2026-07-08 gave a catalog API plateau of about **11 HTTP/s** (Baseline) at 60 virtual users with one task per service, and a profile of one uncached product search on dev took **5.28 s**, of which **3.28 s** was price and discount evaluation (Baseline). Both are baselines from before my cache hardening and before app autoscaling. I have not rerun them, so there is no after figure.

## The approach

A central database holds the shop registry. Each request maps its host to a registry row, binds that shop's database as the default connection, and is refused if no active shop matches. Caches, locks and queue jobs all carry the registry id.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Architecture: visitors reach a load balancer that sends storefront traffic to a Nuxt storefront and API and admin traffic to a Laravel app; the app looks the shop up in a central registry and uses that shop's own database; Valkey serves cache, locks and queues for Horizon workers; a payment gateway sends callbacks through the load balancer." width="100%"></p>

| | |
|---|---|
| **Registry** | One row per shop: storefront and admin domain, database coordinates, time zone, active flag. The numeric id is the identity. |
| **Resolution** | Host lookup with a 60 s cache. On the shared API host the shop comes from `Origin`, `Referer`, then the forwarded host. |
| **Cache** | Keys carry shop id, scope, version and a parameter hash. Invalidation increments a version. Profile and address data bypasses the cache (TTL 0) so customer data is never served stale or shared across requests. |
| **Workers** | Tenancy starts from the shop id in the job payload and ends after every job, including failures. |

## How a request finds its shop

<p align="center"><img src="docs/diagrams/tenant-resolution.png" alt="Tenant resolution path: infrastructure paths, health probes, a host that maps to an active shop, payment callback routes, API paths and platform hosts are checked in order; a match binds the shop, unknown API calls get a 404 and unknown hosts get a blank page." width="100%"></p>

## Cache with a single-flight lock

<p align="center"><img src="docs/diagrams/cache-single-flight.png" alt="Cache lookup: a hit returns the payload; a miss takes a per-key lock so one holder computes; everyone else waits up to 55 seconds and then reads once more; a shop admin save increments the scope version." width="100%"></p>

## Decisions from the work

| Decision | Instead of | Why |
|---|---|---|
| Drop the rotating discount slot from search keys | Keep it so discounts flip on the minute | It expired every key at once and caused a cache stampede on 2026-08-29. A 120 s TTL bounds the staleness. |
| A waiter that times out reads once and fails | Compute on timeout | If waiting requests compute on timeout, they all hit the database together when the lock expires, causing a second stampede. |
| Bump search after queued tag sync | TTL alone | Tag sync runs as a queued job, so an observer fires before the rows exist. |
| Brotli quality 5, async, in the Nuxt server | Default quality 11, or compression at the load balancer | About 3.2 ms against about 430 ms for a 537 KB page (Measured — local). The load balancer does not compress and the only CloudFront distribution serves media. |
| Keep page HTML uncached | ISR and SWR on public pages | Prices depend on customer group, and with SWR on `/news` a reload on a shop went to `/landing` and then to `/`. I added the rules and removed them within six hours. |
| Reject unverified users in middleware | Revoke old tokens one by one | One check covers every token issued under the old rule. |
| One task-definition revision per deploy | Forced redeploy of one definition | Each deploy points to a commit-tagged image, so a rollback returns to a known build instead of re-pulling a mutable tag. |

## Engineering highlights

- Search cache stampede: the search key contained a discount time slot that rotated each minute. I removed it, added a per-key lock with a 55 s wait under the web server's 60 s timeout, and wrote a test that crosses a minute boundary and expects the old payload.
- Stale search results after admin edits (2026-08-30): price, option and tag saves did not bump the search version, and tag sync runs in a queue job, so I bump after the job finishes. Eight tests (Test count) go with it, along with per-request memoisation of tax lookups that is isolated per shop.
- Cart row locks: add, update, merge and reconcile lock the cart row, re-check ownership under the lock, and lock guest and user carts in ascending id order so merges cannot deadlock. I added them in the cart line note commit. No failing case is recorded behind them.
- HttpOnly cookie lockout: making email verification mandatory left old sessions in an HttpOnly cookie that page script cannot clear, and logout sat behind the same check. The 403 now clears the cookie.
- Legacy member migration: first login verifies against a read-only legacy table using the old hash scheme, rate-limits per shop and hashed email, creates the account in one transaction, and never copies points. The account reads points live and returns null if unlinked, locked or deleted.

## Tests and CI

- I did not run the suites for this write-up. About 118 backend test methods and 92 storefront cases (Test count) are in my commits, counted from added lines.
- Backend CI runs the code-style check and the parallel test run. Storefront CI runs the type check, unit tests and a production build.

## Infrastructure

| | Dev | Production |
|---|---|---|
| Compute | ECS on one `t3a.medium` | Fargate |
| Database | RDS MySQL `db.t3.micro` | Aurora MySQL, one `db.r5.large` writer |
| Media | S3, public read | S3 behind CloudFront with origin access control |
| Scaling | none | App service 2 to 20 tasks at 60% CPU |

No NAT gateway in either environment. Fargate tasks run in public subnets with public addresses and reach ECR, SSM and logs through the internet gateway. Data stores sit in private subnets. The production Terraform defines 81 resources (Not verified).

## Limits

Database-per-shop isolation relies on every code path using the shop connection. The app task carries database root credentials to create shop databases. Secrets are plain SSM strings, because my 2026-05-14 infra note judged KMS overhead not worth it behind IAM and the VPC boundary. Cache, locks and queue share one Valkey node with failover off, and Aurora has one writer. The production Terraform has no alarms and no web application firewall. The full list is in the [case study](https://vvhuy298.github.io/multi-tenant-commerce/#limits).

## My role

I contributed 77 non-merge commits to the backend and 60 to the storefront, from 2026-04-23 to 2026-12-01. I wrote the first Terraform for dev and production and 32 of the 62 commits that touch the infra folder, the CI and deploy workflows, the search-cache hardening, the sign-up and verification flow, the cart line note and its row locking, the legacy member migration and the storefront compression. The tenant resolver, provisioner, cart pricing, checkout fingerprint and payment integration were written by teammates.

## Stack

`Laravel 12` · `Lunar` · `Stancl tenancy` · `Filament` · `Laravel Horizon` · `Nuxt 4` · `Vue 3` · `Pinia` · `MySQL / Aurora` · `Valkey` · `AWS ECS Fargate` · `ALB` · `CloudFront` · `S3` · `SSM Parameter Store` · `Terraform` · `GitHub Actions`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | The full engineering case study, published with GitHub Pages |
| [`docs/diagrams/`](docs/diagrams) | Diagram images used above |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
