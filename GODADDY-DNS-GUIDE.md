# GoDaddy DNS Guide — connect www.thelata.com to Vercel

**Domain:** thelata.com (registered at GoDaddy)
**Target:** Vercel hosting (project `lata-enterprises-website`, Team EinsTechgen)
**Status:** NOT DONE YET. Nothing here has been changed. Do these steps only
after the site is deployed on Vercel and checked on its `*.vercel.app` link.

## The records Vercel needs

Add these two records in GoDaddy. Vercel will also show them (plus a TXT
verification record) in the project under Settings → Domains after you add
the domain there — **copy exactly what Vercel shows; if it differs from
below, Vercel's values win.**

| Type | Name / Host | Value | Purpose |
|---|---|---|---|
| A | `@` (the root) | `76.76.21.21` | Points thelata.com to Vercel |
| CNAME | `www` | `cname.vercel-dns.com` | Points www.thelata.com to Vercel |

Notes:
- A CNAME cannot sit at the root (`@`) — that is why the root uses an A
  record and only `www` uses a CNAME. Do not put a CNAME on `@`.
- TTL: leave the default (GoDaddy uses 600 seconds / 1 hour). A short TTL
  makes later changes propagate faster.
- Vercel may also ask for a TXT record (`_vercel` → a long string) to prove
  you own the domain. Add it exactly as shown if it appears. It is only
  for verification and does not affect visitors.

## Steps in GoDaddy

1. Log in to GoDaddy → **My Products** → find `thelata.com` → **DNS**
   (or **Manage DNS**).
2. **First, look at the existing records and do not touch the email ones.**
   Keep every MX, SPF (TXT starting `v=spf1`), DKIM and DMARC record
   exactly as they are. The business email is Gmail
   (thelataerode@gmail.com), so there is no custom mail server to move —
   but if any MX/SPF/DKIM/DMARC records exist, leave them alone.
3. **Delete the parking record.** Find the A record for `@` pointing at a
   GoDaddy parking IP (it was `198.18.84.27`, later `198.18.113.10` — the
   value may have changed; any A record for `@` that is not
   `76.76.21.21` is the parking record). Delete it. If there is also a
   CNAME for `www` pointing at GoDaddy's parking host, delete that too.
4. **Add the A record:** Type `A`, Name `@`, Value `76.76.21.21`. Save.
5. **Add the CNAME record:** Type `CNAME`, Name `www`, Value
   `cname.vercel-dns.com`. Save.
6. **Add the TXT verification record** if Vercel showed one. Save.
7. Do not add any other records, and do not change the nameservers.

## Canonical domain (www vs root)

The site's own links use **https://www.thelata.com** as the canonical
address. So in Vercel, after adding both domains:

1. Vercel → project → Settings → Domains.
2. Add `thelata.com` and `www.thelata.com`.
3. Set **www.thelata.com as the primary domain** and redirect
   `thelata.com` → `www.thelata.com`. Vercel does this redirect for you
   once both domains are on the project and one is marked primary.

This gives exactly one canonical address and no redirect loop: every
request ends at `https://www.thelata.com/...` in one hop.

## How Vercel verifies ownership and issues SSL

- After the DNS records are saved, Vercel checks them automatically. When
  it sees the A and CNAME records, the domain shows as verified in
  Settings → Domains.
- Vercel then issues a free TLS certificate (Let's Encrypt) for both
  `thelata.com` and `www.thelata.com` and forces HTTP → HTTPS. You do not
  buy or install a certificate.
- **Do not claim SSL is active until you see it:** after the domain shows
  verified, open `https://www.thelata.com` in a browser and confirm the
  padlock and that the certificate is issued to `www.thelata.com`.

## How to check DNS propagation

DNS changes take minutes to a few hours (usually under 1 hour; up to 24–48
hours in the worst case). Check with:

- `dig thelata.com A +short` — should return `76.76.21.21`
- `dig www.thelata.com CNAME +short` — should return `cname.vercel-dns.com`
- Online: https://dnschecker.org — enter `thelata.com`, choose A, and
  confirm `76.76.21.21` appears worldwide; then check `www.thelata.com`
  for the CNAME.

If the old parking IP still shows after an hour, your network or browser
is caching the old record — try a different network or clear DNS cache
(`ipconfig /flushdns` on Windows, or restart the browser).

## Common mistakes to avoid

- Two A records for `@` (the old parking IP still there alongside
  `76.76.21.21`) — visitors will randomly hit the parked page. Delete
  the parking record.
- A CNAME on `@` instead of an A record — GoDaddy will usually refuse
  it, and it would break MX/email records.
- Pointing `www` at the raw IP instead of `cname.vercel-dns.com`.
- Changing nameservers to Vercel's — not needed and not recommended here;
  keep GoDaddy's nameservers and only change the two records above.
- Connecting the domain before the Vercel deployment works — fix the
  deployment on the `*.vercel.app` link first.
