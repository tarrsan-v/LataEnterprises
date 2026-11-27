# Lata Enterprises — Vercel Hosting Plan Compatibility Report

**Date:** 27 November 2026
**Sources checked:** Vercel pricing page and fair-use documentation, as
summarised by independent guides checked in November 2026. Plan terms
change; confirm the current figures on vercel.com/pricing before paying.

## Verdict first

**Technically, this site deploys and runs fine on the free Hobby plan.**
It is a pure static site — it uses no functions, no database, no image
transformations and no build minutes beyond a trivial static deploy.

**Legally, Hobby does NOT permit this site.** Lata Enterprises is a
business website that advertises bags for sale (every product is
"CALL FOR PRICE"). Vercel's Terms of Service limit Hobby to personal,
non-commercial use. A business site needs **Pro — $20/month**. This is a
licence rule, not a technical limit: nothing will stop you deploying on
Hobby, and nothing in the dashboard warns you. Vercel can ask you to
upgrade or take the deployment down. You already knew this risk when you
chose Hobby on 26 November — this report records it so the decision is
explicit, not accidental.

## Hobby vs Pro — what matters for this site

| Item | Hobby ($0/month) | Pro ($20/month) |
|---|---|---|
| Price | $0 | $20 per member per month, includes $20 of usage credit |
| Commercial use | **Not permitted** | Permitted |
| Fast data transfer | 100 GB/month | 1 TB included, then metered |
| CDN requests | 1,000,000/month | Metered beyond the credit |
| Function invocations | 1,000,000/month | 1,000,000 included, metered after |
| Active CPU / memory | 4 h / 360 GB-hours per month | Metered beyond the credit |
| Image transformations | 5,000/month | Metered beyond the credit |
| Build minutes | 6,000/month | 24,000/month, then metered |
| Deployments per day | 100 | 6,000 |
| Projects | 200 | Unlimited |
| Domains per project | 50 | Unlimited |
| Concurrent builds | 1 | 12 |
| Build machine | 2 vCPU, 8 GB | 4 vCPU, configurable |
| Runtime logs | 1 hour | 1 day |
| Firewall / WAF rules | 3 custom rules, 10 IP blocks | 40 of each |
| Teammates | 1 person only | Team seats at $20 each |

## What this site actually uses

- **Data transfer:** the only limit that can realistically bind. See
  `BANDWIDTH-ESTIMATE.md`: ~1 MB per first visit, ~3.55 MB per full
  scroll-through. 100 GB covers roughly 66,000–100,000 visits a month.
- **CDN requests:** each visit makes roughly 10–20 requests (HTML, images,
  videos, fonts, GSAP). 1,000,000 requests covers roughly 50,000–100,000
  visits a month.
- **Functions, CPU, memory, image transforms:** **zero.** The site has no
  serverless functions, no `next/image`, no API. These limits do not apply.
- **Build minutes:** the site has no build step (static files only), so a
  deploy takes seconds. 6,000 minutes is effectively unlimited here.
- **Deployments:** 100/day is far above any real need.

So on usage alone, Hobby would serve this site for a long time. The binding
constraint is the commercial-use rule, not the numbers.

## What counts as commercial use

Vercel's Terms of Service (Section 4, updated 19 October 2026): "You shall
only use the Services under a Hobby plan for your personal or
non-commercial use." Vercel's former Fair Use Guidelines defined commercial
use as any deployment used for the financial gain of anyone involved in any
part of its production, including:

- requesting or processing payment from visitors;
- **advertising the sale of a product or service;**
- receiving payment to create, update, or host the site;
- a site whose main purpose is affiliate links;
- showing ads such as Google AdSense.

(Asking for donations does not count as commercial. That exception does not
apply here.) This site advertises bags for sale, so it falls under
"advertising the sale of a product or service". It is commercial use even
though no payment is taken on the site itself.

## What happens if a limit is exceeded (Hobby)

- **Usage limits (bandwidth, requests, etc.):** in most cases you cannot
  buy more on Hobby. The feature stays off until the 30-day cycle resets.
- **Deployments per day:** a rate limit — wait until the next day.
- **Commercial-use breach:** this is not metered, so there is no graceful
  degradation. Vercel may contact you to upgrade to Pro or suspend the
  deployment. There is no public grace period to rely on.

## Cost estimate

- **Hobby:** $0/month, but non-compliant for this business site.
- **Pro:** $20/month platform fee, which includes $20 of usage credit.
  This static site's usage (bandwidth well under 1 TB, no functions, no
  image transforms) stays inside the $20 credit, so the expected bill is
  **$20/month flat** at realistic traffic. If traffic ever exceeded 1 TB
  of transfer, overage would be billed per GB on top — see
  `BANDWIDTH-ESTIMATE.md` for when that could happen (roughly 650,000+
  visits a month).
- **Domain:** thelata.com is already bought from GoDaddy (separate cost,
  already paid). Vercel does not charge for adding a custom domain.
- **SSL certificate:** free, issued automatically by Vercel (Let's Encrypt).

## Recommendation

Deploy on **Pro ($20/month)** for the public launch, because the site is a
business site. If you want to test first, deploy on Hobby to the
`*.vercel.app` preview link, verify everything works, then upgrade to Pro
before connecting www.thelata.com. Do not launch the business domain on
Hobby and leave it there.

No plan has been changed and nothing has been purchased in this work.
