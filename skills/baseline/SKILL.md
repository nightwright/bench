---
name: baseline
description: NightWright project baseline — spins up a new project from zero (repo, Cloudflare infra, plumbing, day-1 web presence) or audits an existing project against the same verifiable list. Distinct from joe's app-baseline-checklist, which gates app completeness; this one gates project infrastructure. Every item is verifiable; output is a pass/fail table with evidence. Trigger phrases include "new project", "spin up a project", "project audit", "inception checklist", "run the checklist".
triggers:
  - user
  - model
allowed-tools:
  - read
  - exec
  - write
  - edit
  - grep
  - webfetch
  - web_search
---

# Baseline — project inception checklist

One checklist, two modes:

- **Inception** — new project. Everything starts ❌ and the list is the
  work plan. Execute top to bottom, marking items as they land.
- **Audit** — existing project. Verify each item against reality, report
  what's done and what's missing. Read-only except for the report.

When the user says "new project", "spin up X", "project audit", or "run
the checklist" on a repo, this is the procedure. Don't improvise a
project setup from memory — the list exists because improvising missed
things.

## Verification classes — the honesty rule

Every item is one of three classes. Never blur them:

- **MACHINE** — verifiable with curl, DNS lookups, git, or repo
  inspection. Mark ✅/❌ with the evidence you actually collected. Never
  mark these from assumption.
- **ATTEST** — invisible from outside (Search Console, Bing, Cloudflare
  dashboard toggles). Ask the user, or mark ⚪ unverified. A checklist
  that green-marks things it can't see is worse than none. If a
  Cloudflare API token or wrangler auth is available on the machine,
  some of these upgrade to MACHINE — check first.
- **JUDGE** — needs a decision or project-type logic (N/A). State the
  reasoning in one line.

Marks: ✅ done · ❌ missing/broken · 🟡 partial · ⚪ unverified or N/A.
Every non-✅ row gets a one-line note. This matches the bench's shared
marks — don't invent new ones.

## Report format

One table per section, columns: mark, item, evidence/note. End with a
punch list of ❌ and 🟡 rows in priority order — that's the work. In
audit mode the report is the deliverable; in inception mode the report
is updated as items land.

---

## A. Inception

| # | Item | Class | How to verify / pass criteria |
|---|---|---|---|
| A1 | Repo exists under the `nightwright` org — never personal `gembry` | MACHINE | `gh repo view nightwright/<name>` or git remote. If it landed on gembry: `gh api -X POST repos/gembry/<name>/transfer -f new_owner=nightwright` |
| A2 | Visibility correct — client work always private; studio/public projects per user call | MACHINE | `gh repo view --json visibility` |
| A3 | Name is unique as a brand — search the exact name in Google, app stores, GitHub before committing | MACHINE (web_search) | Shared names hand your brand searches to whoever got there first |
| A4 | For sites: repo name = the domain it serves | JUDGE | House convention (`nightwright.dev` repo → nightwright.dev) |
| A5 | 5-page small-site plan before anything bigger: home, product/service, pricing, about, one page showing the thing working | JUDGE | The only keyword a new domain needs to win is the brand name |

## B. Infrastructure (Cloudflare-first)

| # | Item | Class | How to verify / pass criteria |
|---|---|---|---|
| B1 | DNS on Cloudflare | MACHINE | `nslookup -type=NS <domain>` → `*.ns.cloudflare.com` |
| B2 | Cloudflare Pages project, **git-connected** — never `wrangler pages deploy` / direct-upload | ATTEST (MACHINE if wrangler authenticated) | Git-connected means main = production, branches = previews, deploys happen on push |
| B2b | If GitHub Actions exist: `paths-ignore` for docs-only changes, `concurrency` + `cancel-in-progress`, no redundant scheduled suites (see bench contract — Actions hygiene) | MACHINE | Read `.github/workflows/*.yml` — missing any of the three burns metered minutes |
| B3 | Custom domain attached — subdomain pattern `<project>.nightwright.dev` unless a client-owned domain exists | MACHINE | `curl -sI https://<domain>` returns a response; DNS CNAME present |
| B4 | **One canonical host picked** — apex or www, not both | JUDGE | Decision recorded in AGENTS.md |
| B5 | **All four variants resolve in one hop** — this is the most common new-build failure | MACHINE | `curl -sI` on `http://apex`, `https://apex`, `http://www`, `https://www`. Pass: each non-canonical variant is a single 301 straight to the canonical URL, then a 200. Chains of 2+ redirects fail. The classic chain: `http://www` → `https://www` → `https://apex` — fix with a Cloudflare redirect rule |
| B6 | Cloudflare AI-crawler settings reviewed before launch — the Training toggle also blocks multi-purpose crawlers like googlebot/bingbot per Cloudflare's own docs; one toggle can cut a new domain off from search | ATTEST | Search crawlers allowed (OAI-SearchBot, PerplexityBot, Claude-SearchBot, googlebot, bingbot). OAI-SearchBot and GPTBot are separate settings — search can be allowed while training is blocked |
| B7 | HTTPS everywhere, valid cert | MACHINE | `curl -sI https://<domain>` 200, no cert error |

## C. Project plumbing

| # | Item | Class | How to verify / pass criteria |
|---|---|---|---|
| C1 | `AGENTS.md` at repo root — stack, conventions, deploy targets, off-limits areas | MACHINE | File exists and answers: how it builds, how it deploys, what's forbidden |
| C2 | `.devin/TIME.md` exists in the house format — `\| Date \| Duration \| Work \| Notes \|` table plus `## Totals` | MACHINE | Read it |
| C3 | Bench installed — invoke the `bench` skill, don't copy personas from another project | MACHINE | `.devin/skills/<persona>/FINDINGS.md` seeded per the bench install procedure |
| C4 | `.devin/` gitignored when the repo root is the deploy root | MACHINE | `.gitignore` — the time log and findings never ship publicly |
| C5 | `robots.txt` and `sitemap.xml` in the deploy output | MACHINE | Files exist in the published directory |

## D. Day-1 web presence

Verify against the **live** site, not just the source — source lies,
deploys drift.

| # | Item | Class | How to verify / pass criteria |
|---|---|---|---|
| D1 | robots.txt allows everything indexable + `Sitemap:` line listing the sitemap index | MACHINE | `curl https://<domain>/robots.txt`. Never use robots.txt for index control — noindex only works if the page is crawlable |
| D2 | Sitemap per template + sitemap index — not one giant file. N/A for tiny sites (a holding page needs one file) | MACHINE + JUDGE | `curl` the sitemap. Limits: 50k URLs / 50MB per file. Per-template lets Search Console show one template at 90% indexed and another at 20% instead of a blended number |
| D3 | `lastmod` honest — only when content meaningfully changed | JUDGE | Stamping every URL with today's date on every deploy teaches Google to ignore it. Google ignores priority/changefreq entirely |
| D4 | Self-referencing absolute canonical on every indexable page | MACHINE | `curl -s <url> \| grep -i canonical` — absolute https URL on the one canonical host, no parameters |
| D5 | Canonical, sitemap `<loc>`, and internal links are the exact same string | MACHINE | Compare them. When the three disagree on a new site, Google picks for you |
| D6 | No accidental blocks — no `x-robots-tag` header, no `<meta name="robots" content="noindex">` left over from staging | MACHINE | `curl -sI` grep x-robots-tag; `curl -s` grep `name="robots"`. The classic new-site killer |
| D7 | Real `<a href>` links for anything you want ranked — no onclick-only navigation | MACHINE (source grep) | Google can't follow JS-only navigation. Rule of thumb: every ranked page within 3 clicks of home, every new page gets 2+ internal links the day it ships |
| D8 | JSON-LD: `Organization` (logo, `sameAs` to every owned profile) + `WebSite` (name, alternateName) on the homepage | MACHINE | `curl -s` the homepage, parse the ld+json block. This is how Google connects the brand name to the domain |
| D9 | Favicon crawlable, 48px+ — SVG alone is risky, ship a PNG/ICO fallback | MACHINE | grep the icon link tags; the favicon URL returns 200 |
| D10 | IndexNow — key file at `/<key>.txt` (key inside, 8–128 chars), ping the API on add/update/delete. N/A for rarely-changing small sites | MACHINE + JUDGE | Key file exists in deploy output and returns 200. One ping reaches Bing/Yandex/Seznam/Naver/Yep — but not Google, so it never replaces sitemaps |
| D11 | Analytics measuring something — GA4 and/or first-party (Cloudflare Web Analytics, host analytics) | MACHINE | grep the rendered HTML for the beacon. In GA4: custom channel group "AI assistants" with Source matching `.*(chatgpt\|openai\|perplexity\|copilot\|gemini\|claude).*` above Referral — ATTEST |
| D12 | External links `target="_blank" rel="noopener"`; internal same-tab | MACHINE (source) | House convention |
| D13 | Rendered-HTML check — what Google actually sees matches view-source | ATTEST | Search Console URL Inspection → Test live URL → View tested page. If pricing/main content/links are missing in that view, they're missing for the crawler |
| D14 | Core Web Vitals lab check per template (field data won't exist yet — it needs a 28-day CrUX window) | MACHINE | PageSpeed Insights API per template. Fix templates, not pages |

## E. Measurement setup (week 0)

| # | Item | Class | How to verify / pass criteria |
|---|---|---|---|
| E1 | Search Console **Domain property** — not URL-prefix. DNS TXT record, covers all subdomains + both schemes, stays in DNS forever | ATTEST | Ask the user |
| E2 | Bing Webmaster Tools — import from Search Console (one minute). BWT's AI Performance report shows Copilot/Bing AI citations | ATTEST | |
| E3 | Every child sitemap submitted in Search Console | ATTEST | Indexing → Pages can then filter by sitemap |
| E4 | Homepage requested in URL Inspection first, then key pages | ATTEST | Google's own advice for new sites. Daily quota; re-requesting doesn't speed anything up |
| E5 | Brand regex saved — `name\|misspelling\|variant` — so brand vs non-brand can be split before Google's built-in filter has volume | ATTEST | This split is the honest answer to "is it ranking or is it just people searching the name" |

## F. Post-launch cadence (weeks 1–8)

Not launch-day items — the rhythm that tells you what to build next.
Audit mode checks whether this ritual exists, not whether the numbers
are good. All ATTEST unless the user hands over exports.

- **Weekly:** Indexing → Pages per sitemap. "Discovered – not indexed"
  = patience + internal links; "Crawled – not indexed" = quality or
  duplication signal on that template.
- **Weekly:** brand vs non-brand impressions/clicks, screenshotted.
- **Weeks 2–4:** question queries — regex `^(who|what|why|how|when|where|is|can|does)\b`.
  Every row is a question Google already tested the site on; each is an
  H2 or a page.
- **Weeks 3–6:** positions 11–30 sorted by impressions. Improve the
  page that already ranks before writing anything new.
- **Weeks 4–8:** Generative AI performance report in Search Console,
  plus BWT AI Performance for citations.
- **Throughout:** Search Console is the source of truth for the first
  two months. Rank trackers lag badly on new domains. Expect a curve,
  not a line — react to the 28-day trend, never a single day.

## N/A logic by project type

Don't spuriously red-mark things that don't apply:

- **Holding/landing site (1–5 pages):** D2 per-template sitemaps N/A,
  D10 IndexNow usually N/A, F mostly N/A until real content exists.
- **Web app behind auth:** marketing surface gets the full list; the
  app itself gets noindexed on purpose — that's correct, not a finding.
- **Client site:** A2 private repo always; B3 client-owned domain
  instead of the subdomain pattern; everything else unchanged.
- **No public web surface at all** (CLI tool, library): sections D–F
  are ⚪ N/A; the checklist still covers A–C.

## Handoffs into the bench

This skill sets up; it doesn't do ongoing lanes. Once items land:

- **seo-guy** verifies D/E sections in depth on any real site (`seo
  launch <url>`) — treat this checklist as the floor, his audit as the
  ceiling.
- **webmaster** takes over deploy health and SEO plumbing once the site
  is live.
- **hal** owns distribution and launch marketing — the reddit/HN/dev.to
  playbook is his lane, not this checklist.
- **joe** owns the backlog the punch list feeds into.

Findings worth keeping go in the project's `.devin/skills/` memory per
the bench contract. In audit mode, offer to write the punch list as a
builder handoff prompt in the standard bench format.
