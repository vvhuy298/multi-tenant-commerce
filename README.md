<div align="center">

# Multi-Tenant Commerce

**A Laravel and Nuxt platform that runs many online shops on one deployment. Each request finds its shop from the hostname and uses that shop’s own database.**

[Read the case study →](https://vvhuy298.github.io/multi-tenant-commerce/)

</div>

---

**Status:** Team project. This page covers my part.

**My part:** Infrastructure and delivery pipeline, search cache hardening, sign-up and verification, cart locking, member migration, page compression. 137 commits in two repositories.

**The team’s part:** Finding the shop from the hostname, creating shops, the base cache scheme, cart pricing, checkout, payments and load tests.

This repository holds the write-up. Source code and customer details are not published.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Architecture: visitors reach a load balancer that sends storefront traffic to a Nuxt storefront and API and admin traffic to a Laravel app; the app looks the shop up in a central registry and uses that shop's own database; Valkey serves cache, locks and queues for Horizon workers; a payment gateway sends callbacks through the load balancer." width="100%"></p>

## Key figures

| 430 → 3.2 ms | ≈ 210 | 2 → 20 | 1 + N |
|---|---|---|---|
| To compress a 537 KB page | Tests I added | App tasks, autoscaling range | Databases: registry + shops |

Compression time is from my local benchmark, Brotli level 5 against the default 11. It is not a page speed result.

## Hard problems

| Problem | Solution |
|---|---|
| **Every cache key expiring at once** | Search keys changed every minute, so all workers recomputed together. Now the key is stable and one lock holder computes while the rest wait. |
| **Long cache, fresh edits** | Saving a price, option, tag or collection moves the cache version. Tags wait for their queued job to finish first. |
| **Two carts, one login** | Merging a guest cart locks both carts in a fixed order, so two merges of the same pair cannot deadlock. |
| **Passwords from an old store** | The first login checks the old hash over a read-only connection, then creates the new account. Members keep their password. |

## How a request finds its shop

<p align="center"><img src="docs/diagrams/tenant-resolution.png" alt="Tenant resolution path: infrastructure paths, health probes, a host that maps to an active shop, payment callback routes, API paths and platform hosts are checked in order; a match binds the shop, unknown API calls get a 404 and unknown hosts get a blank page." width="100%"></p>

## Cache with a single worker per key

<p align="center"><img src="docs/diagrams/cache-single-flight.png" alt="Cache lookup: a hit returns the payload; a miss takes a per-key lock so one holder computes; everyone else waits up to 55 seconds and then reads once more; a shop admin save increments the scope version." width="100%"></p>

## Limits

- Load tests ran before my cache work. There is no after measurement.
- One cache node holds cache, locks and queues, with no failover.
- Only the app service rolls back by itself.
- Re-pointing a domain can take up to 60 seconds.

## Stack

`Laravel 12` · `Lunar` · `Stancl tenancy` · `Filament` · `Laravel Horizon` · `Nuxt 4` · `Vue 3` · `Pinia` · `MySQL / Aurora` · `Valkey` · `AWS ECS Fargate` · `ALB` · `CloudFront` · `S3` · `SSM Parameter Store` · `Terraform` · `GitHub Actions`

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
