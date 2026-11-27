# Lata Enterprises — Security Audit Report (Vercel build)

**Source audited:** this package (index.html + assets/ + vercel.json) — the
same website as the protected Netlify build, re-packaged for Vercel.
**Date:** 27 November 2026
**Auditor:** Muse (source inspection + live-site checks of the identical
build on Netlify; the Vercel deployment itself does not exist yet, so
Vercel-side headers can only be verified after deploying — see "Not
tested" below.)

## Summary

The site is a fully static single page: no server, no database, no forms,
no user accounts, no API endpoints and no cookies. That architecture removes
most attack surface by itself. No secrets, no vulnerable code paths and no
unsafe links were found. The two gaps found in the earlier audit are fixed
in this build: the two CDN scripts now carry Subresource Integrity, and
security headers are configured in `vercel.json` (Vercel ignores Netlify's
`_headers` file, which is why it is not in this package).

## Findings

| # | Check | Result | Notes |
|---|-------|--------|-------|
| 1 | XSS — user input into the page | PASS | No user input exists anywhere. No forms, no query-parameter handling, no `eval`, no `document.write`. The single `innerHTML` use builds catalogue cards only from the page's own hardcoded product data (image, name, alt text). Nothing a visitor types or sends reaches the DOM. |
| 2 | CSRF | N/A | No forms and no state-changing requests. Nothing to forge. |
| 3 | SQL injection | N/A | No database, no backend, no server code. Nothing to inject into. |
| 4 | Other injection | PASS | No backend, no URL parameters consumed by JS, no dynamic code loading beyond the two pinned CDN scripts (which now have SRI). |
| 5 | Exposed API keys / credentials | PASS | Source grep for api_key, password, secret, token, bearer, AWS keys: zero hits. No `.env` file ships. `.env.example` states no variables are required and holds no values. There are no environment variables at all — the site needs none. |
| 6 | Vulnerable dependencies | PASS | Only two dependencies, both pinned: GSAP 3.12.5 and ScrollTrigger 3.12.5 from cdnjs. No npm / package.json dependency tree exists to audit. Both scripts carry Subresource Integrity (SHA-384) + `crossorigin="anonymous"`, so a tampered CDN file is rejected by the browser instead of running. |
| 7 | Unsafe external links / open redirects | PASS | All 5 `target="_blank"` links (Instagram, Facebook, Google Maps ×2, thelata.com) carry `rel="noopener noreferrer"`. No redirect logic exists in the page — there is nothing an attacker could use for an open redirect. |
| 8 | Unprotected API endpoints | N/A | No API endpoints exist. The only network calls the page makes are: GSAP from cdnjs, Google Fonts, and the visitor's own clicks to Instagram / Facebook / Google Maps / tel: / mailto:. |
| 9 | Insecure forms | N/A | No forms. Contact is by phone (`tel:+919894488870`) and email (`mailto:thelataerode@gmail.com`) links only, so there is no form spam or submission abuse surface. |
| 10 | Malicious file uploads | N/A | No upload feature of any kind. |
| 11 | API abuse / bot abuse | PASS (limited) | No API, no forms, no login — there is nothing for a bot to abuse except requesting pages. Vercel's edge provides basic DDoS mitigation on every plan. Configurable firewall rules (WAF) are limited on Hobby (3 custom rules, 10 IP blocks) and fuller on Pro (40 each); for a static brochure site with no forms, this is not a material gap. |
| 12 | Unauthorised access | N/A | No admin area, no login, no protected content. Everything on the site is public by design. |
| 13 | Clickjacking / framing | PASS (configured) | `vercel.json` sets `X-Frame-Options: DENY` and CSP `frame-ancestors 'none'` on every path. (Takes effect on deployment — verify in DevTools after deploying.) |
| 14 | MIME sniffing | PASS (configured) | `vercel.json` sets `X-Content-Type-Options: nosniff` on every path. |
| 15 | Content-Security-Policy | PASS (configured) | `vercel.json` sets a CSP (see below). The inline script is allowed by its exact SHA-256 hash — no `unsafe-inline` in `script-src`. The hash was recomputed from this exact `index.html` and matches. |
| 16 | HTTPS / SSL / HSTS | PASS (configured) | Vercel issues a free TLS certificate automatically for the domain and forces HTTP → HTTPS. `vercel.json` also sets `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`. **SSL is NOT claimed active until verified after deployment** — check the padlock on https://www.thelata.com once the domain is connected. |
| 17 | Mixed content | PASS | 0 `http://` URLs in the page. Every external resource is `https://` (cdnjs, Google Fonts, Facebook, Instagram, Google Maps, thelata.com). All images and videos are local relative paths. |
| 18 | Referrer / permissions | PASS (configured) | `vercel.json` sets `Referrer-Policy: strict-origin-when-cross-origin` and `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=(), interest-cohort=()`. |
| 19 | Cache control | PASS (configured) | `vercel.json` sets `Cache-Control: public, max-age=86400, must-revalidate` on `/assets/*` (1-day browser cache). HTML gets Vercel's default (always fresh). Filenames are not content-hashed, so a year-long cache would serve stale images after a future update. |
| 20 | SPA fallback / 404s | PASS (configured) | `vercel.json` has one rewrite: `/(.*)` → `/index.html`. Vercel serves real files first, so a genuinely missing asset (e.g. `/assets/no-such-file.jpg`) still returns a real 404 — only unknown page paths fall back to the homepage. No redirect loops: the rule is a single rewrite, not a chain, and the domain redirect (apex → www) is a single hop set in Vercel's domain settings. |

## Content-Security-Policy applied (in `vercel.json`)

```
default-src 'self';
script-src 'self' https://cdnjs.cloudflare.com 'sha256-Pb7VkA78u67DpD9ZXvpaZRy7HfS8F3Ni2TREq9WcGpk=';
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
media-src 'self';
connect-src 'self';
frame-src 'none';
object-src 'none';
base-uri 'self';
form-action 'none';
frame-ancestors 'none';
upgrade-insecure-requests
```

Why each part is there: GSAP comes from cdnjs; the site's only inline script is
allowed by its exact SHA-256 hash (recomputed from this exact file — if that
script is ever edited, the hash in `vercel.json` must be recomputed); inline
`style="…"` attributes (17 of them) and Google Fonts CSS need `style-src
'unsafe-inline'` + fonts.googleapis.com; fonts come from fonts.gstatic.com;
all images and videos are local; there are no iframes and no forms.

## Changes in this Vercel build (vs the Netlify protected build)

1. Added `vercel.json` with the headers, cache rules and rewrite above.
2. Removed `_headers` and `_redirects` (Netlify-only files; Vercel ignores
   them).
3. Nothing else changed: same `index.html` (SRI on both CDN scripts, the
   96px scroll-margin fix), same images, same videos, same content.

## Not tested / remaining

- **Vercel deployment — NOT TESTED.** No Vercel deployment exists yet, so
  the headers, the rewrite and the SSL certificate could not be verified
  live. They are configured in `vercel.json` and must be checked in
  DevTools on the `*.vercel.app` link after the first deploy (see README).
- **Mobile menu tap test — NOT TESTED.** The cloud browser used for the
  live check cannot resize to phone width. The nav links it contains were
  all tested and work on desktop; tap the menu once on a real phone after
  deploying.
- **Dialler / mail-app opening — NOT TESTED.** The `tel:` and `mailto:`
  link targets were verified in code and on the live page, but opening the
  phone dialler or mail app can only be confirmed on a real device.
- **CSP hash maintenance.** If the inline `<script>` in `index.html` is
  ever edited, recompute its SHA-256 (see README) and update `vercel.json`,
  or the script will stop running.
- **Vercel plan — see HOSTING-PLAN-REPORT.md.** Hobby does not permit
  commercial use; this business site needs Pro ($20/month) for the public
  launch.
- **www.thelata.com DNS — NOT CHANGED.** The domain still points at the
  GoDaddy parked page until DNS is changed (see GODADDY-DNS-GUIDE.md).
