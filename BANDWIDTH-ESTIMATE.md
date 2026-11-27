# Lata Enterprises — Estimated Monthly Bandwidth Requirements

**Date:** 27 November 2026
**Basis:** actual file sizes in this package. These are estimates, not
measurements — they assume the sizes below and the visit patterns stated.
A visit's real transfer depends on how far the visitor scrolls and what
their browser has cached.

## Per-visit transfer (measured file sizes)

| What the visitor does | Transfer | Why |
|---|---|---|
| Opens the homepage, first view only | ~1.0 MB | HTML 66 KB + hero poster 65 KB + hero video 807 KB + logo ~35 KB + fonts ~50 KB + GSAP ~116 KB (GSAP and fonts may already be cached from other sites) |
| Scrolls through the whole page | ~3.55 MB | Everything: HTML 66 KB + all WebP images 1.41 MB + all 3 videos 2.07 MB |
| Repeat visit (assets cached) | ~0.1 MB | HTML only — images and videos are cached for 1 day (`max-age=86400`) |

Use **1.5 MB per visit** as a planning average (between a quick first view
and a full scroll-through, allowing for some repeat visits).

## Monthly bandwidth by traffic level

| Visits / month | Bandwidth at 1.5 MB/visit | vs Hobby 100 GB | vs Pro 1 TB |
|---:|---:|---|---|
| 1,000 | ~1.5 GB | 1.5% | 0.15% |
| 10,000 | ~15 GB | 15% | 1.5% |
| 50,000 | ~75 GB | 75% | 7.5% |
| 66,000 | ~100 GB | **100% — Hobby limit** | 10% |
| 100,000 | ~150 GB | over the Hobby cap | 15% |
| 650,000 | ~1 TB | over the Hobby cap | **100% — Pro included limit** |

A second limit also matters: **1,000,000 CDN requests/month on Hobby**.
Each visit makes roughly 10–20 requests, so 1M requests is reached at
roughly 50,000–100,000 visits a month — around the same point as the
bandwidth cap. Both limits bind at similar traffic levels.

## The 500-concurrent-visitor scenario

500 people arriving at once and each loading the first view (~1 MB) is
about **500 MB** of transfer in that burst — half a percent of Hobby's
monthly 100 GB. The earlier load test on the same files transferred ~446 MB
across all five runs (50/100/250/500 concurrent + video) with zero failed
requests. A 500-visitor burst is not a bandwidth problem on either plan;
it is a question of response time under concurrency, which can only be
measured on a real deployment (see `LOAD-TEST-REPORT.md`).

## What this means

- For a small business site (a few thousand visits a month), bandwidth is
  a non-issue on either plan — a few GB a month.
- Hobby's 100 GB cap is reached only at roughly 66,000 visits a month.
- Pro's 1 TB cap is reached only at roughly 650,000 visits a month.
- The binding reason to choose Pro is the commercial-use rule, not
  bandwidth — see `HOSTING-PLAN-REPORT.md`.
