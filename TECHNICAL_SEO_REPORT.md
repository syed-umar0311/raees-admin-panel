# Technical SEO Report (auto-generated)

## What this run changed

- `sitemap.xml`: sitemap with 1 URLs
- `robots.txt`: allowed 13 AI crawlers
- https://raees-admin-panel.vercel.app/: canonical

## AI Rendering & Content Accessibility (AEO Parameter 8)

Most AI crawlers (GPTBot, ClaudeBot, PerplexityBot) do not run JavaScript. Each page was
fetched without JavaScript and its visible text counted (scripts, styles and hidden
elements excluded):

| URL | HTTP | Words without JS | Words rendered | Verdict |
|---|---|---|---|---|
| https://raees-admin-panel.vercel.app/ | 200 | 266 | 557 | partly_js |

Pages marked js_dependent / partly_js build their content in the browser. AI crawlers
see little or none of it. Render that content on the server (Next.js server components,
static generation, or pre-rendering) — no robots.txt or sitemap change can fix this.

## AI Discoverability (AEO Parameter 10)

- No orphan pages among the audited URLs (based on the CSV's `internal_links` column).

## HTTPS / mobile viewport / canonical (from the audit CSV)

| URL | HTTPS | Notes |
|---|---|---|
| https://raees-admin-panel.vercel.app/ | ✅ | had no canonical tag |

## What to expect in the next audit

robots.txt, sitemap, llms.txt and canonical tags feed the crawlability and discoverability
parameters, which are about 5–10% of the AI readiness score each. Most of the score comes
from the page content (answers, entities, trust signals), so expect a small change from
these files alone. AI engines also need days to weeks to re-crawl.

## Still to check with a live tool
- Core Web Vitals (LCP, CLS, INP) — PageSpeed Insights
- 404 / 5xx status codes across the whole site — a crawler such as Screaming Frog
- CDN/WAF bot blocking (e.g. Cloudflare bot-fight mode) — robots.txt can't override it
