# Security & data rules: Dark Shadow Journeys

Type: Static travel-guide website  
Last reviewed: 18 Nov 2026  
Owner: Entwisle Fitness / Ao Sato

These are the 5 documents written before (or reviewed after) building. Update this file whenever the app gains a login, a form, a database or a new third-party service.

## 1. Security rules

- No database or server code: the site is static files served by Vercel.
- No passwords, API keys or tokens in the code. Public IDs only (GA4 measurement ID).
- Any text inserted into pages with innerHTML is our own content or escaped first.
- Security headers set in vercel.json: nosniff, Referrer-Policy, X-Frame-Options, Permissions-Policy, HSTS and a Content-Security-Policy. Hosted on Vercel (moved from GitHub Pages, Nov 2026).
- Dependencies: Dependabot opens update PRs monthly where the repo has packages (npm/pip/GitHub Actions).

## 2. Login rules

- Who signs in: Nobody signs in. There are no accounts, roles or admin area.
- How long they stay in: Not applicable.
- What each person can see: Every visitor sees the same public pages. Anything personal stays in that visitor's own browser.

## 3. Data rules

- Collects nothing directly. The enquiry form opens the visitor's own email app (mailto); nothing is stored by the site.
- Google Analytics 4 loads only after cookie consent (consent.js, Consent Mode v2). Privacy & cookies page: /privacy.html.
- Third parties that receive data: Google Analytics 4.
- Deletion: No stored user data. Email enquiries are deleted from the inbox on request.
- Law: UK GDPR + PECR (cookies). EU visitors: EU GDPR. Card numbers are never stored.

## 4. Threat map

| Entry point | Risk | Notes |
|---|---|---|
| Contact email link | Low | Spam only |
| Analytics script | Low | Loads only after consent |

## 5. Launch checklist

- [ ] Security rules above are true for the live site
- [ ] Login rules: attempt limit + session expiry (if any login)
- [ ] Data rules: privacy policy names every third party; consent banner before analytics/ads
- [ ] Threat map reviewed; every High item fixed or accepted in writing
- [ ] UK legal & compliance checklist done (privacy, cookies, terms, business details, accessibility)
- [ ] Security headers verified on the live domain (securityheaders.com)

## Open issues

- None open. (Removed unsupported ATOL/registration claims and fake form, 18 Nov 2026.)

## 7-door check (run after every AI-made change)

Checked 19 Nov 2026. This is a static site: no database, no logins, no payments.

| Door | Status |
|---|---|
| 1. Secret keys in front-end code | Pass: no API keys or secrets in the code (full git history scanned) |
| 2. .env in git / secret scanning | Pass: no .env ever committed. Turn on GitHub secret scanning + push protection |
| 3. RLS on every table | N/A: no database |
| 4. Ownership check per record | N/A: no user accounts or records |
| 5. Admin protected on the server | N/A: no admin area |
| 6. Rate limits on signup/forms | N/A or handled by the form provider (contact is mailto or a hosted form) |
| 7. Payment webhooks verified | N/A: no payments |

If this site ever gains a database, login, AI calls, a form backend or payments, every door above must be re-checked before launch.

## SEO core-update checklist (added 8 Dec 2026, Google December 2026 core update)
Google pre-announced the December 2026 core update on 24 Nov 2026; it starts some time in December, date not given, and 2026 core updates took 12-14 days. Run this before every core update and re-check 7+ days after it finishes.

1. Benchmark clicks: record 28-day clicks, impressions, CTR, position (whole site + top pages) from Search Console before the rollout. Compare the week after it completes with the week before it started.
2. Rollout dates: write the start and end dates here from the Google Search Status Dashboard (status.search.google.com) and add a Search Console annotation on both days.
3. Thin pages: no placeholder text, no near-duplicate town/location pages (>80% same words), no empty index pages. Merge into one stronger page with a 301, or noindex/unpublish until written.
4. First-hand proof on key pages: real photos of real jobs, named owner/author with credentials, real reviews (never invented), dates and specifics only we could know.
5. Internal links to money pages: homepage and top-click pages link to the page that earns (quote form, booking, add-your-business) with descriptive anchor text; every page reachable in 3 clicks; links use the canonical URL form.
6. Crawl errors: Search Console > Pages. Fix 404s that had value (301 to nearest page), check every noindex/robots block is deliberate, one URL form per page (canonical = sitemap = internal links), then Validate fix.
7. AI Overview citations: check Search Console > Performance > Generative AI report monthly, plus manual checks of the top 5 queries in Google AI Mode / ChatGPT / Perplexity (geo-doctor skill). Log cited / not cited.

### Status for this site (8 Dec 2026)
1. Benchmark (28 days to 6 Dec 2026): 2 clicks, 21 impressions, 9.5% CTR, avg position 7.7. Top page /about.html 2/13. DONE
2. Rollout dates: start ____ end ____. OPEN
3. Thin pages: none flagged in Search Console. Recheck journal/guide pages for length before adding more. OK
4. First-hand proof: add real trip photos/first-hand notes where Ao has been; no invented traveller reviews. OPEN
5. Internal links: check guides link to /contact.html (enquiry page). OK
6. Crawl errors: only 3 "Page with redirect" (.co.uk/www variants, deliberate). OK
7. AI Overview citations: check Generative AI report monthly. OPEN
