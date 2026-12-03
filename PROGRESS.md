# PROGRESS.md
# Kansas Prairie Webworks — Claude Code Build Log
# Version 4.0 FINAL

---

## BUILD STATUS: LIVE — ONGOING ITERATION

**Domain:** kansasprairiewebworks.com
**GitHub Repo:** bbotai/kansasprairiewebworks
**Branch:** main
**Started:** 2026-06-10
**Completed:** 2026-06-11 (initial build/launch — see GITHUB PUSH below; site has continued iterating since)

---

## INSTRUCTIONS FOR CLAUDE CODE

- Update this file after EVERY completed phase
- Re-read AGENT_BRIEF.md at the start of each new phase
- Re-read this file at the start of each new phase to know where you left off
- Log any decisions made that were not explicitly in AGENT_BRIEF.md
- Log any errors and how you resolved them
- If you lose context or are unsure where you left off — read this file first

---

## PHASE LOG

### PHASE 1 — PROJECT SCAFFOLD
**Status:** [x] COMPLETE
**Files created:** index.html, about.html, services.html, service-web-design.html, service-google-profile.html, service-facebook-page.html, service-local-seo.html, service-monthly-posting.html, service-web-app.html, pricing.html, portfolio.html, contact.html, service-areas.html, faq.html, terms.html, privacy.html, disclaimer.html, styles.css, main.js, sitemap.xml, robots.txt, CNAME, .gitignore, README.md, images/README.txt
**Notes:** All 25 files created. images/ directory created.

---

### PHASE 2 — styles.css
**Status:** [x] COMPLETE
**File:** styles.css
**Key decisions:** All CSS variables in :root, no hardcoded hex. Glass-morphism cards, hero gradient animation, badge pulse, FB float slide-in, mobile sticky, FAQ accordion max-height transition, scroll animations via IntersectionObserver.
**Notes:** ~1200+ lines. All responsive breakpoints at 1200px/768px/480px.

---

### PHASE 3 — main.js
**Status:** [x] COMPLETE
**File:** main.js
**Functions built:**
- [x] Sticky nav
- [x] Hamburger toggle
- [x] Services dropdown
- [x] Smooth scroll
- [x] FAQ accordion
- [x] Contact form validation
- [x] Blog intake form validation
- [x] IntersectionObserver animations
- [x] Geo-banner (ipapi.co, Midwest states: KS,MO,NE,OK,CO,IA)
- [x] Pricing toggle
- [x] dismissFbFloat() + sessionStorage persistence
**Notes:** All functions wrapped in IIFEs except dismissFbFloat (must be global).

---

### PHASE 4 — index.html
**Status:** [x] COMPLETE
**File:** index.html
**Sections built:**
- [x] Head (meta, schema, fonts, FA) — LocalBusiness JSON-LD
- [x] Nav with dropdown
- [x] Hero (gradient + storm image + badge + animated)
- [x] Facebook Major Section A (warm wheat, 2-col, mockup card, Facebook blue)
- [x] Facebook Social Proof Block (dark bg, 3 glass cards: Follow/Message/Share)
- [x] Google section: INTENTIONALLY OMITTED (no GBP yet — add later)
- [x] Featured package section
- [x] Services cards (6)
- [x] Pricing preview cards
- [x] Service areas strip
- [x] Portfolio preview
- [x] FAQ preview (3 questions)
- [x] Origin story teaser
- [x] CTA banner
- [x] Contact preview
- [x] Footer (with legal links)
- [x] Mobile sticky footer
- [x] Floating Facebook Messenger button (dismissible ✕)
- [x] Geo-banner script
**Notes:** Google Business Profile section intentionally omitted — no GBP created yet.

---

### PHASE 5 — pricing.html
**Status:** [x] COMPLETE
**Notes:** All 4 tiers + web app. Tier 4 featured with glow. $150/$350 toggle. Blog add-on callout. Fine print section.

---

### PHASE 6 — services.html
**Status:** [x] COMPLETE
**Notes:** 6 service cards. Two Client Paths section. Featured complete package with diagonal clip-path.

---

### PHASE 7 — Individual Service Pages (6 pages)
**Status:** [x] COMPLETE
- [x] service-web-design.html — Tier 1 pricing reference, 4 FAQ items
- [x] service-google-profile.html — kpw-ad-google-profile.jpg, Two Paths, lost account section, 4 FAQ
- [x] service-facebook-page.html — Facebook blue (#1877F2) accent, Two Paths, 4 FAQ
- [x] service-local-seo.html — All 7 towns named, 4 FAQ
- [x] service-monthly-posting.html — 3 sub-service tabs, blog intake form with all fields, 4 FAQ
- [x] service-web-app.html — Dark gradient, DogeBeats screenshot + dogebeats.com link, AI-Autonomous label, $2,500+, variable cost disclaimer, 4 FAQ
**Notes:** All pages use class="navbar scrolled" (solid nav, no transparent hero effect).

---

### PHASE 8 — service-areas.html
**Status:** [x] COMPLETE
**Towns covered:**
- [x] Salina / Saline County
- [x] McPherson / McPherson County
- [x] Abilene / Dickinson County
- [x] Bennington / Ottawa County
- [x] Concordia / Cloud County (note: AGENT_BRIEF said Republic County but correct is Cloud County for Concordia)
- [x] Junction City / Geary County
- [x] Manhattan / Riley County
**Notes:** areaServed JSON-LD schema with all 7 cities + Kansas state. Real descriptive paragraphs for each town.

---

### PHASE 9 — faq.html
**Status:** [x] COMPLETE
**Categories built:**
- [x] Pricing & Packages (4 Q&A)
- [x] Ownership & Control (4 Q&A)
- [x] Contracts & Cancellation (3 Q&A)
- [x] Build Process & Timeline (3 Q&A)
- [x] SEO & Google (3 Q&A)
- [x] About KPW & Local (3 Q&A)
- [x] Maintenance & Support (3 Q&A)
**FAQ JSON-LD schema:** [x] — 5 key Q&As in JSON-LD
**All answers in HTML DOM (not JS-rendered):** [x]
**Notes:** 7 categories, all answers in plain HTML. FAQ accordion uses .faq-item/.open class pattern from main.js.

---

### PHASE 10 — about.html
**Status:** [x] COMPLETE
**Sections:**
- [x] Hero with prairie image bg
- [x] Full origin story (California agency, Diehls Trucking)
- [x] Pull quotes in origin story
- [x] Key lines section (4 quotes)
- [x] Why KPW (3 glass cards on dark bg)
- [x] Our Process (4 numbered steps)
- [x] Service area strip with all 7 towns
**Notes:** Used kpw-prairie-wide.jpg as hero background image.

---

### PHASE 11 — portfolio.html
**Status:** [x] COMPLETE
**Cards built:**
- [x] 6 CSS gradient placeholder cards (websites, google, facebook, seo, websites, seo)
- [x] DogeBeats card (screenshot + "View Live at DogeBeats.com" button)
**Notes:** Filter bar with: All | Websites | Google | Facebook | SEO | Web Apps. data-category attributes on each card.

---

### PHASE 12 — contact.html
**Status:** [x] COMPLETE
**Notes:** 3 action buttons (Call/Text/Book). Full contact form with Formspree. Contact info block without street address. Response time note.

---

### PHASE 13 — Legal Pages (3 pages)
**Status:** [x] COMPLETE
- [x] terms.html — KCPA compliance, account ownership (48-hour removal), Saline County jurisdiction, cancellation policy
- [x] privacy.html — data collection, no data selling, Google Analytics, Formspree, deletion rights, Saline County
- [x] disclaimer.html — no ranking guarantee, 48-hour removal clause, third-party platforms, variable costs, Saline County
**Notes:** All 3 pages link to each other in footer legal nav. meta robots noindex.

---

### PHASE 14 — sitemap.xml
**Status:** [x] COMPLETE
**Pages included:** 17
**Base URL:** https://kansasprairiewebworks.com
**Notes:** All 17 HTML pages. Priority: 1.0 (homepage), 0.9 (services/pricing), 0.8 (service pages/contact/areas), 0.7 (faq/portfolio), 0.3 (legal). Legal pages set to yearly changefreq.

---

### PHASE 15 — FINAL REVIEW
**Status:** [x] COMPLETE
**Checks:**
- [x] Cross-page nav/footer/mobile sticky consistent — same template all 17 pages
- [x] Placeholder audit: [KPW_BOOKING_URL] on all CTAs, [KPW_FORMSPREE_ID] on forms
- [x] No [KPW_DOMAIN] remaining — all URLs use kansasprairiewebworks.com
- [x] Visual audit: glass cards on dark sections, gradient hero, .text-pop spans throughout
- [x] SEO: unique title/description per page, LocalBusiness/FAQ/areaServed schemas
- [x] Geo-banner: silent fail, ipapi.co, midwestStates array in main.js
- [x] FAQ: all answers in HTML DOM — no JS rendering
- [x] Legal pages: KCPA in terms/privacy, 48-hr removal, Saline County jurisdiction
- [x] DogeBeats: screenshot + dogebeats.com link on portfolio.html AND service-web-app.html
- [x] File count: 17 HTML + styles.css + main.js + sitemap.xml + robots.txt + CNAME + .gitignore + README.md = COMPLETE
**Notes:** Build complete 2026-06-10. Ready for GitHub push.

---

### GITHUB PUSH
**Status:** [x] COMPLETE
**Repo:** BbotAI/kansasprairiewebworks
**Branch:** main
**Commit message:** Initial build — Kansas Prairie Webworks v1.0
**Push confirmed:** [x] 2026-06-11
**Notes:** 32 files, 8,904 insertions. Pushed successfully to https://github.com/BbotAI/kansasprairiewebworks

---

### SESSION — 2026-07-02 / 2026-07-03 — Sitewide Schema Audit, Use Cases Page, Nav Reorder
**Status:** [x] COMPLETE (Phase 3 — ai-services.html cleanup — NOT started, see below)

**1. Sitewide schema audit + fix**
- Audited all 19 pages for JSON-LD schema completeness, matched against Mike's Services LLC (reference client site) as a known-good pattern.
- Found and fixed: `FAQPage` schema missing entirely on 8 pages that have real, visible FAQ content on the page (index.html, blog.html, and all 6 service pages). Added JSON-LD matching the exact visible Q&A text on each.
- `faq.html`'s own `FAQPage` schema was only 19% complete (5 of 26 visible questions) and the 5 that were present didn't even match the current visible copy — stale/mismatched leftover from an earlier version. Rebuilt to all 26 questions, verbatim from the live page.
- `pricing.html`'s schema was non-functional: a standalone `PriceSpecification` block with no `price` value, not attached to any `Offer`/`Product`. Rebuilt as a `Service` with 10 real, priced `Offer` objects (one per tier/add-on) pulled from the visible pricing cards.
- **Notes:** all fixes verified with a Node-based JSON-LD parser before commit; verified live via direct curl of production, not just local files.

**2. Hero CLS fix (homepage)**
- Cloudflare Web Analytics flagged 0.147 layout shift on `#main-content>section.hero`.
- Prompt's working assumption was a missing-dimensions `<img>` — turned out to be wrong. The hero image is a CSS `background-image` on an absolutely-positioned div inside an already-sized container, so it cannot cause CLS regardless of width/height attributes. Verified this before acting instead of applying the suggested fix blind.
- Real cause: Google Fonts `display=swap` triggering a text-reflow inside the vertically-centered hero content once Poppins/Inter finish loading.
- **Fix:** switched `display=swap` → `display=optional` on index.html's Google Fonts link (scoped to that page only, not sitewide).

**3. New page: use-cases.html**
- "Real Systems. Real Businesses. Real Results." — animated 6-step Legacy Brain pipeline diagram (tool-agnostic language throughout, no vendor/API names exposed) + 3 proof cards (Mike's Services LLC, Lead Generation Engine, DogeBeats) + closing CTA.
- Schema: `Service` + `LocalBusiness` (nested provider) + `BreadcrumbList` + `WebPage`, matching the confirmed ai-services.html reference pattern. No `FAQPage` block (page has no visible FAQ content).
- Added "Use Cases" to nav (this page only, in this phase — sitewide nav update came later, see below).
- Added to sitemap.xml. **GSC indexing submission still needs to be done manually** — no Search Console access/credentials from this environment.
- Verified locally with Playwright (Chromium/WebKit/Firefox) before and after deploy: no console errors, no broken images, no horizontal overflow at 375px or 1440px.

**4. Sitewide nav reorder**
- Old order buried the two most differentiated offerings (AI Services, Use Cases) at the end. New order: Home, About, Services, AI Services, Use Cases, Portfolio, Pricing, Service Areas, Blog, FAQ, Contact.
- Applied identically across all 20 site pages, both desktop nav and mobile hamburger menu.
- Two pre-existing bugs caught and fixed in the same pass — see ERRORS LOG.
- Verified live via Deployments API + direct production fetch + mobile-viewport screenshot of the hamburger menu open, not just a green checkmark.

**5. GitHub Pages deployment incident**
- A real GitHub-side Pages platform incident caused 3 consecutive deployment failures tonight (generic "Deployment failed, try again later"), which persisted even after GitHub marked the incident resolved and after 2 retry-via-empty-commit attempts.
- **Fix that worked:** toggling Pages source off/on in repo Settings → Pages force-reset the stuck deployment pipeline; the next deployment succeeded immediately. **Worth remembering** if deployments ever silently fail again after a platform incident — don't just keep retrying with empty commits, reset the Pages connection first.

**6. Standing lesson adopted:** never trust a green checkmark alone after a push. Every deploy this session was verified via the Deployments API (`environment=github-pages`) for `state: success`, then a direct curl of the live page with a `Last-Modified` header check, before reporting anything as "live."

**Not yet started:** Phase 3 — cleaning up ai-services.html to remove backend-process over-exposure (the step-by-step "how it's built" detail) and link out to the new Use Cases page instead. Explicitly waiting on Kaleb's go-ahead per the original phased plan.

---

### SESSION — 2026-07-28 — GSC Canonical Tag Audit (KPW_CANONICAL_FIX_SKILL)

**Status:** [x] COMPLETE — no code changes required, one gap closed

Ran the canonical-tag audit skill (targets GSC "Alternate page with proper canonical tag" errors) against this repo.

1. **HTML canonical tags** — checked all 20 `.html` files. Every page already had a correct, self-referencing `<link rel="canonical">`; `index.html` correctly pointed to `https://kansasprairiewebworks.com/` (not `/index.html`). No changes needed — this was already fixed in the earlier 2026-06-11 fix pass.
2. **sitemap.xml** — all 20 pages present, all `<loc>` URLs clean (no `/index.html`, correct domain). No changes needed.
3. **robots.txt** — present, `Allow: /` for all listed user-agents, correct `Sitemap:` reference. No changes needed.
4. **Blogger `?m=1` duplicate fix** — `BLOGGER_CANONICAL_FIX.md` did **not** exist in this repo. Created it with the manual Blogger-theme steps for `blog.kansasprairiewebworks.com` (confirmed this domain's blog is Blogger-hosted via the post URLs embedded in blog.html's JSON-LD). **This still requires a manual step in the Blogger dashboard — cannot be automated from the repo.**
5. Added `BLOGGER_CANONICAL_FIX.md` to the README.md file table.

**Note:** internal `href="index.html"` links in nav/footer (relative links between local pages) are correct as-is and out of scope — the skill only targets `<link rel="canonical">` and sitemap `<loc>` entries pointing at `/index.html`, not ordinary internal navigation links.

**Next:** validate the canonical fix in Google Search Console once Google recrawls; complete the Blogger dashboard step per `BLOGGER_CANONICAL_FIX.md`; repeat this skill in mikes_services_llc, pro_cleaning_services, and KPW-TIER4-TEMPLATE repos.

---

### SESSION — 2026-07-28 (cont.) — GSC Full Cleanup, All 3 Sites + Blogger Post Duplicate Found

**Status:** [x] COMPLETE except one item needs Kaleb's decision (see below)

Follow-up pass covering all three KPW client properties in one run, correcting a wrong assumption from earlier the same day.

**Correction to the prior session entry above:** point 4 ("Blogger fix requires a manual dashboard step") was never actually verified — it was written from the skill template's default assumption. Live-checked this time via curl (plain URL + `?m=1`) against all three blogs (blog.kansasprairiewebworks.com, blog.mikeservicesllc.com, blog.procleaningsalinaks.com): **all three already emit correct self-referencing canonical tags, no manual theme edit needed anywhere.** Updated all three `BLOGGER_CANONICAL_FIX.md` files (and KPW-TIER4-TEMPLATE's build instructions) to say so. Also confirmed the Blogger API v3 has no `themes`/`templates` resource at all (checked Google's live discovery doc) — theme HTML can only ever be edited through the Blogger dashboard UI, never automated via API, so this was never a "just call the API" fix regardless of credentials.

**Real bug found and fixed:** `pro_cleaning_services/index.html`'s canonical pointed to `https://procleaningsalinaks.com/index.html` instead of `/` — this was the actual live instance of the GSC "alternate page with proper canonical tag" issue. Fixed and pushed (commit in that repo).

**Template gap found and fixed:** KPW-TIER4-TEMPLATE's `BUILD_COMMAND_TEMPLATE.md` step 4j-1 never special-cased index.html in its canonical instruction — it's what produced the procleaningsalinaks.com bug in the first place. Added the exception, a checklist item, and a new step (4f-1b) requiring `BLOGGER_CANONICAL_FIX.md` on every future build with a Blogger blog, with instructions to verify live before claiming a manual fix is needed.

**Redirect-error investigation (GSC-reported) on blog.kansasprairiewebworks.com — 4 URLs:**
- `web-development-vs-website-design-kansas-small-business_0431377441.html` — **confirmed genuine duplicate post.** Different postId (448614953153943322) than the clean URL's postId (7394745673266303196); clean version published 2026-07-14, duplicate published 2026-07-21 (7 days apart, not a double-click). blog.html only links the clean version. **Not deleted yet** — no OAuth-level Blogger write credentials exist locally (only an API key is stored, in Apps Script Script Properties, not locally; real write access lives inside kpw-agency-brain's own Apps Script authorization). Flagged for Kaleb to either delete manually in the Blogger dashboard (fastest) or have it done via a `clasp run` call into kpw-agency-brain (touches production automation code for a one-off task — bigger ask). **Also worth checking:** whether Publish_Queue/Content_Ideas in Agency Brain queued this topic twice — if so this could recur.
- The other 3 URLs — all live, single post, HTTP 200, no redirect, no duplicate. Likely stale GSC entries; safe to validate directly.

Full breakdown in `GSC_VALIDATION_STEPS.md`.

**Not done — explicitly deferred, needs Kaleb's call:** deleting the duplicate Blogger post above. This is a live, indexed, production content deletion with no easy undo — did not do this without explicit confirmation, even though it was part of the original ask.

---

### SESSION — 2026-07-31 — Full Site Audit + Homepage "Web Development" GSC Gap Fix

**Status:** [x] COMPLETE (1 fix shipped, 2 items identified and deliberately deferred)

Ran the site-audit skill against kansasprairiewebworks.com, reconciled against live `node kpw_seo_check.js kansasprairiewebworks.com` output (GSC + PageSpeed), and verified rendering claims in headless Chrome (Playwright) rather than trusting static file reads alone.

**1. Confirmed the 2026-07-28 known-open items' current state:**
- Duplicate Blogger post (`web-development-vs-website-design-kansas-small-business_0431377441.html`) — **now 404, confirmed deleted** by Kaleb directly in the Blogger dashboard on 2026-07-30. Closed out.
- ai-services.html Phase 3 backend-detail trim — still explicitly deferred, no change.
- GSC Coverage API reporting 0 indexed pages despite 491 impressions/13 clicks this period — reconfirmed as the known false-reading pattern on these sites; not a real issue.

**2. Fix shipped — homepage never said "web development":** GSC opportunity scan flagged `"web development kansas"` at position 1.9 (near top of page 1!) with 19 impressions / 0 clicks over 28 days, and `"web development"` at position 6.2 with 85 impressions / 0 clicks. `service-web-design.html` was already thoroughly optimized for that phrase (title, meta, keywords, schema all say it repeatedly) — but `index.html`'s title, meta description, keywords, OG tags, and LocalBusiness JSON-LD description only ever said "web design," never "development." Since the homepage is the domain's highest-authority page and the most likely candidate actually earning that ranking, added "Web Design & Development" throughout its `<head>` metadata and bumped its sitemap `lastmod` to 2026-07-31. No visible layout change; JSON-LD re-validated after edit. Pushed as commit `b4a9325`.

**3. Found, visually confirmed, but NOT fixed — blurry portfolio screenshot:** `images/screenshot_complete_online.jpg` (used on both index.html and portfolio.html for the "Complete Online Presence — Top Tier" card) is only 206×206px, stretched to `width:100%;height:220px` in the portfolio grid. Confirmed visibly blurry vs. a sharp neighbor card via a headless-Chrome element screenshot comparison. **Blocked on a higher-resolution source image from Kaleb** — cannot manufacture pixels from a small file. Flagged, not resolved.

**4. Found, deliberately NOT touched — dead-looking pricing-toggle code in main.js:** `initPricingToggle()` (main.js ~L367-432) still references `data-tier="maintenance"`/`"active"` and the old $1,200/$800 split pricing removed in the 2026-07-29 overhaul (`312fb32`). No HTML element anywhere carries a `data-tier` attribute (grep-confirmed), so the price-injection branches never fire. **But** the surrounding click-handler — which toggles `.active`/`aria-pressed` on `.pricing-toggle__btn` elements — is the *same* shared handler the live blog-post-count toggle (2 posts/4 posts, service-monthly-posting.html) depends on for its own active-state styling, since that toggle's own handler (`initBlogToggle`) never sets those classes itself. A naive "delete the whole dead function" cleanup would have silently broken the live blog toggle's visual state. Left alone; flagged for a dedicated untangling pass if ever prioritized.

**5. Method note for future sessions:** a first-pass `driver.mjs shot --full-page` screenshot of portfolio.html appeared to show only 3 of 7 portfolio cards rendering — looked like a serious missing-content bug. A follow-up test that scrolled the page incrementally (like a real user) instead of a single full-page capture showed all 7 cards render correctly (`opacity:1`, `.visible` class present). Playwright's full-page capture resizes the viewport and grabs one shot without incrementally triggering scroll-based `IntersectionObserver` animations — **don't trust `--full-page` alone for anything gated by `.animate-on-scroll`; scroll it in steps first.**

**Not fixed this session, not blocked — bigger scope, deferred by choice:**
- Mobile LCP 3.2s on the homepage (threshold 2.5s, measured via kpw_seo_check.js). Hero image preload is already correctly in place (`fetchpriority="high"`, correct `media` breakpoints) — the remaining cause needs a render-blocking-resource waterfall trace, not a quick metadata edit. Scoped as its own session.

---

### SESSION — 2026-08-30 — DogeBeats portfolio links repointed to www (dead apex)

**Status:** [x] COMPLETE

Every "View Live" button for the DogeBeats portfolio piece pointed at
`https://dogebeats.com`, which returns **403 Forbidden**. Anyone clicking
through from the KPW site — a prospect looking at our own portfolio — hit a
Railway error page instead of the product.

**Cause is on the DogeBeats side, not ours.** Railway migrated to a new edge
network. `www.dogebeats.com` is a CNAME and followed the migration; the bare
domain is a hardcoded A record on Railway's retired edge and was stranded. The
fix needs a DNS change at Network Solutions, and Kaleb's login there is
currently lost, so the apex will stay dead for now. `www` serves the full site
normally (verified 200).

**Changed** — 5 live links, apex → `https://www.dogebeats.com/`:

| File | Line | Context |
|---|---|---|
| `index.html` | 551 | homepage portfolio card, "View Live →" |
| `portfolio.html` | 210 | portfolio card, "View Live Site →" |
| `service-web-app.html` | 242 | card image wrapper link |
| `service-web-app.html` | 258 | "View Live at DogeBeats.com" button |
| `use-cases.html` | 980 | use-case card link |

`AGENT_BRIEF.md` lines 626 and 721 updated to match so a future rebuild does
not reintroduce the apex URL.

Visible link text "View Live at DogeBeats.com" was left alone — it reads as a
brand name, not a URL, and is still accurate.

**Revisit when the apex is fixed:** once Network Solutions access is recovered
and `dogebeats.com` resolves again, these can go back to the bare domain if
preferred. They are correct either way — `www` is the canonical host and is not
going to stop working.

---

### SESSION — 2026-08-30 (cont.) — CLS 40% Poor traced to the 2026-07-02 font fix being scoped to index.html

**Status:** [x] COMPLETE

Cloudflare Web Analytics, last 24h, kansasprairiewebworks.com:

| Metric | Result |
|---|---|
| LCP | **100% Good** — P50 616ms, P75 820ms, P90/P99 1,232ms |
| INP | **100% Good** |
| CLS | **60% Good / 40% Poor** |

LCP and INP are healthy — note this is real-user field data and is *far* better
than the 3.2s mobile LCP the lab tool reported on 2026-07-31. Only CLS is a
problem. Cloudflare named both shifting elements:

```
#main-content>section.page-hero>div.container.page-hero__content>h1>TEXT
html>body>nav.navbar>div.navbar__inner>ul.navbar__links>li
```

**Root cause — the 2026-07-02 hero CLS fix was deliberately scoped to
`index.html`, and the shift simply moved to every other page.** That session
correctly diagnosed font-swap text reflow and set `display=optional`, but only
on the homepage. The remaining 20 pages still carried `display=swap`, which
*guarantees* a swap: fallback text paints, the webfont loads, the text reflows.

The correlation is exact — `.page-hero` is used by those 20 pages and never by
`index.html`, which is why the homepage was never flagged. Both named elements
are text-bearing, headings are `Poppins,sans-serif` (very different metrics from
the fallback), and the nav is not resizing: `--nav-height` is a fixed 72px, so
that `<li>` is text reflow inside a stable box. `main.js` only touches the
navbar for scroll/hamburger/dropdown behaviour — no layout injection on load.

**Fix:** `display=swap` → `display=optional` across all 20 remaining pages —
the same change already proven on the homepage. `use-cases.html` has two font
links (a second set for Space Grotesk / IBM Plex / JetBrains Mono); both were
updated. No other markup touched: 20 files, one line each except use-cases' two.

**Tradeoff, unchanged from 2026-07-02:** `optional` gives the font a ~100ms
block period and will not swap afterwards, so on a cold slow connection some
pageviews render entirely in the fallback font. That trade was already accepted
for the homepage; this makes the site consistent rather than introducing a new
compromise.

**Verify in ~24h** once Cloudflare accumulates fresh field data — CLS should
move toward 100% Good. If a residual shift remains on `.page-hero h1`, the next
lever is a `size-adjust`/`ascent-override` `@font-face` fallback matched to
Poppins' metrics, which removes the reflow entirely rather than hiding it.

**Left alone:** `sitemap.xml` had uncommitted `lastmod` edits (08-20 → 08-21)
from a previous session, plus untracked `KPW_WEBSITE_COMPREHENSIVE_OVERHAUL.md`
and `TEMPLATE_GUIDE.md`. Not mine, not committed.

---

> Claude Code logs any build decisions made that were not in AGENT_BRIEF.md

| Phase | Decision | Reason |
|---|---|---|
| Schema Audit (2026-07-02) | Rebuilt pricing.html schema as `Service` + 10 `Offer` objects instead of fixing the existing `PriceSpecification` in place | Original had no `price` field and wasn't attached to any Offer/Product — not fixable without restructuring; matches the working pattern already used on ai-services.html and service-monthly-posting.html |
| Hero CLS Fix (2026-07-02) | Diagnosed root cause as font-swap text reflow, not missing `<img>` dimensions | The hero image is a CSS `background-image` on an absolutely-positioned div, already sized by its container — verified via CSS inspection that width/height attributes would have had zero effect before applying any fix |
| Hero CLS Fix (2026-07-02) | Set `display=optional` on index.html's Google Fonts link only, not sitewide | Scoped to the specific page Cloudflare flagged; trades a possible cold-cache font flash for eliminating the measured shift at its source |
| Use Cases Page (2026-07-02) | Used a real Central Kansas septic-install job-site photo for the Mike's Services proof card instead of a screenshot | No actual blog/Facebook screenshot existed locally (only jobsite photos, a logo, and a Search Console screenshot); async clarifying question to Kaleb went unanswered, proceeded with the tool's own recommended option rather than blocking |
| Use Cases Page (2026-07-02) | Genericized the diagram's "→ Google Sheets" label to plain outcome language | Matches the no-named-vendor instruction in spirit even though Sheets wasn't on the explicit no-list |
| Nav Reorder (2026-07-03) | Fixed contact.html's missing Blog/AI Services nav items in the same pass rather than shipping the gap | Asked Kaleb directly; he chose "fix it now" — real live bug, safest to resolve while already editing that file's nav block |
| DogeBeats Links (2026-08-30) | Repointed all 5 portfolio links to `www.dogebeats.com` rather than waiting for the apex to be fixed | The apex 403s and the fix is blocked on a lost Network Solutions login with no ETA; a portfolio link to our own work is high-visibility and could not stay broken while that is sorted |
| DogeBeats Links (2026-08-30) | Also updated AGENT_BRIEF.md, not just the HTML | The brief is the rebuild source of truth — leaving the apex URL there would have quietly reintroduced the dead link on the next generated pass |
| CLS Fix (2026-08-30) | Extended `display=optional` sitewide instead of keeping it homepage-only | The 2026-07-02 scoping decision was sound at the time — only index.html had been flagged. Cloudflare is now flagging `.page-hero`, which exists on the other 20 pages and never on index.html, so the same fix applies for the same reason |
| CLS Fix (2026-08-30) | Changed only the `display=` parameter, not the loading pattern | index.html also uses an async `rel=preload` + `onload` swap; the other pages use a blocking stylesheet. That difference affects render-blocking, not CLS, and LCP is already 100% Good — changing it would have been unrelated scope with real FOUT risk |

---

## ERRORS LOG
> Claude Code logs any errors encountered and how they were resolved

| Phase | Error | Resolution |
|---|---|---|
| Schema Fix Deploy (2026-07-02/03) | GitHub Pages deployment failed 3x consecutively with "Deployment failed, try again later" during a confirmed GitHub-side Pages platform incident — persisted even after GitHub marked the incident resolved and after 2 empty-commit retries | Toggled Pages source off/on in repo Settings → Pages; force-reset the stuck pipeline and the next deployment succeeded immediately |
| Nav Reorder Script (2026-07-03) | Reorder script's Services-matching regex only recognized desktop's nested-dropdown markup; mobile nav uses a sibling `<ul>` instead of a nested one, so the script silently deleted the entire mobile Services submenu on first run | Caught on the required single-page representative diff (about.html) before it touched any other file; added a second regex pattern for the mobile sibling-`<ul>` structure, re-verified before batch-applying |
| Nav Reorder Script (2026-07-03) | The 3 legal pages (privacy/terms/disclaimer) use a third Services markup variant — mobile nav with no submenu at all — which crashed the script entirely on those files | Added a third fallback pattern for a plain Services link with no submenu; re-ran only on the 3 affected files after fixing |

---

## 2026-09-06 — EMAIL ADDRESS AUDIT, AND THE SITEMAP/NOINDEX CONFLICT

### Which address the sites use — audited, both clean

There are two Google accounts, and only one of them is a typo:

| Address | What it is |
|---|---|
| `kansasprairiewebworks@gmail.com` | the business address, correct spelling |
| `kansasprairiewebowrks@gmail.com` | **"webowrks"** — a real Google account that owns and deploys the Apps Script project. Not a typo in any file; renaming it would be a migration. |

**Both websites are clean.** `kpw-build` uses the correct spelling in 61
places with zero misspellings; `mike's_services_llc` carries no KPW address at
all. Audited across every `.html`, `.js`, `.json`, `.md` and `.txt` in all
six repos — the only occurrences of "webowrks" are in `kpw-agency-brain` docs
and one `Code.gs` comment, all correctly describing the console account.

**The Apps Script sender problem was already closed on 2026-08-04** (version
205, `gmail.settings.basic`, verified `sentAs: kansasprairiewebworks@gmail.com`).
Client-facing mail already leaves from the business address. See
`kpw-agency-brain/SYSTEM_STATUS.md`.

**Formspree checked and clean** (Kaleb, 2026-09-07). The destination lives in
their dashboard rather than the HTML, so it could not be audited from code:

    kpw-build         formspree.io/f/xdavwdpq
    mike's_services   formspree.io/f/xrevelll

Only the correctly spelled address is present on the account; the "webowrks"
variant does not appear there at all. **Every path a contact form or client
email can take is now confirmed on the correct address** — site markup, Apps
Script sender, and Formspree delivery.

Still the first place to look if a form is ever reported as silent: a wrong
destination there swallows submissions with no error anywhere.

(`you@example.com` on Mike's contact form is an input `placeholder` attribute,
i.e. grey hint text in the empty field. Not a real address, nothing to fix.)

### terms/privacy/disclaimer: noindex was right, the sitemap was wrong

Search Console reported `terms.html` as "URL is not available to Google —
Excluded by 'noindex' tag". All three legal pages carry
`<meta name="robots" content="noindex, follow">`, which is correct for legal
boilerplate. They were also listed in `sitemap.xml`, which says the opposite.
Removed the three url blocks, 30 → 27.

**Expect GSC to keep reporting it for weeks.** Google holds the URL until it
stops recrawling. No validation request needed — there is nothing to validate.

---

## 2026-09-06 — LISTEN (READ-ALOUD) ON EVERY BRIEF AND THE HUB

Kaleb reads the Tech Brief but wanted to listen while driving. Every brief and
`/insights/` now carry a Listen button.

Browser `SpeechSynthesis`, not a TTS service: no audio files to host, no
per-article cost, works offline once the page has loaded. Pre-rendered MP3s
were rejected because briefs get updated when their facts change — two were
updated the day before this — and each update would mean regenerating and
re-uploading audio.

**`insights/` is build output. The player lives in
`kpw-tech-brief/lib/listen.js`** and is imported by both builders, so the hub
and the articles cannot drift. Do not edit the player in these HTML files; it
will be overwritten on the next build.

Three things worth remembering, all of them found by testing rather than
guessed at:

**The first voice was unintelligible.** Not a volume or accent problem — the
articles are full of `S7-2026-27`, `TREAS-DO-2026-0496`, `$303.2B`, `24/7`,
`14%` and a wall of acronyms, and a speech engine reads those literally.
Scanning the six live briefs produced the actual list, and `normalise()`
rewrites all of it before speaking. `SEC` → `S.E.C.` so it is spelled;
`GENIUS` stays a word because it is an Act name.

**Voice choice mattered as much as the text.** Browsers were handing back the
legacy Windows SAPI voices. Voices are now scored, with neural and cloud voices
ranked far above those, plus a voice picker and speed control that persist per
device — which good voices exist differs by machine.

**The highlight drifted at speed.** Reported by Kaleb: perfect at 1x, a
paragraph ahead at 1.3x. The highlight was applied when an utterance was
queued, and Chrome fires `onend` fractionally before audio finishes; at higher
rates that fixed lag becomes a whole paragraph. It now moves on `onstart`.

### Mobile took four rounds. Worth reading before touching this again.

Desktop was right first time. Mobile was not, and the reason is that three
separate fixes were shipped on inference instead of evidence:

1. Deduplicating voices on `name` — correct on desktop, wrong on Android,
   where Google TTS returns several different voices under one name. It
   collapsed five voices into one.
2. Hiding the picker on single-voice devices — which then hid the evidence of
   fix 1 being wrong, so the feature looked broken instead.
3. A single-class rule for the hint text, which `.brief-wrap p` outranks, so
   the message was invisible in articles while looking fine on the hub.

**Settled state, confirmed live on both platforms:** voices keyed on
`voiceURI`; picker always visible; hint reports the voice count; `.brief-wrap`
scoped CSS at 0,2,0 for the hint, status and buttons; voice list polled on load
for Android's asynchronous population.

**Outcome:** the phone genuinely has one English voice installed. That is a
device setting (Android → Accessibility → Text-to-speech → Google Speech
Services → Install voice data), not a site defect, and the visible count is
what made that answerable instead of another guess.

**The lesson, in Kaleb's words: "we need to slow down and log when accurate
before moving to next fix."** Correct. The turning point was adding a readout
of the voice count — one observable number ended four rounds of inference.
Make the system report its own state before theorising about it.

### Final state, 2026-09-06

- Desktop: many voices, Andrew Online / Ava Online / Aria Online tied at the
  top of the ranking. Confirmed good by Kaleb.
- Android: one local voice on his handset, which is a device setting rather
  than a defect. Declined to install more, which is a fair call for occasional
  in-car listening.
- The voice count came back out of the card once it had done its diagnostic
  job — a reader does not care, and a bare number raised a question the page
  did not answer. It lives on `#kpw-listen[data-voices]` for debugging, and a
  single-voice device now gets a plain-language pointer to its own
  text-to-speech settings instead.
- Voice choice persists per browser via `localStorage`, so it is a one-time
  decision, not a per-visit one.

**Known ceiling, not worth further work:** Andrew and Ava are Microsoft neural
voices available only through Windows and Edge. They cannot be delivered to
Android by any site-side change. Desktop is as good as the platform allows;
Android is bounded by whatever voice data is installed on the handset.

---

## 2026-09-06 — KANSAS CITY METRO EXPANSION, AND WHY LOCAL SEO WAS NEVER GOING TO WORK

### The diagnosis that changed direction

A full Search Console audit produced one number that reframes everything:
**all 20 clicks in the last 28 days came from queries Google withheld as too
rare to name.** Named queries — 854 impressions of them — produced **zero**
clicks. GSC anonymises rare queries, which is what brand and "near me" searches
look like. So every click was from someone who already knew the name. Nothing
in the discovery footprint converted at all.

Impressions broke down like this:

| Bucket | Impressions | Clicks | Positions |
|---|---|---|---|
| National head terms | 519 | 0 | 1.0 – 6.7 |
| Kansas City metro | 230 | 0 | 54 – 95 |
| **Actual service area** | **92** | 0 | 13 – 33 |
| Brand | 13 | 0 | — |

**The home turf is ~92 impressions a month.** Three a day. Even ranking #1 for
everything local, at a strong 30% CTR, that is roughly one or two leads a
month. Local organic in a market this size cannot fill a pipeline, and no
title-tag work changes that arithmetic. This is a market-size finding, not a
quality one — the site is technically clean.

The 519 national impressions (`web development` at position 4.5, `web design`
at 1.0) produce nothing and are vanity. They are also why impressions "doubled"
while lead flow did not move.

### What was built

**`web-design-johnson-county-ks.html`** — one page, not three. Google's
doorway-page guidance targets near-duplicate location pages, and three thin
city pages from a solo operator is that pattern exactly. Johnson County
contains Shawnee, Overland Park, Lenexa, Olathe and Leawood, so one substantial
page covers 185 of the 186 real metro impressions. Split it later only if it
ranks.

Shawnee alone is 137 of those 226 impressions, at position 82. Impressions at
that depth massively understate demand, because you only appear when someone
scrolls eight pages.

The page does not pretend to be local. Its second section is headed "We're in
Salina, not Shawnee. That's the point," and argues the real case: the distance
costs the client nothing, and what it saves them is metro agency overhead. That
honesty is also what makes it genuinely different content rather than a Salina
page with the city names swapped.

Supporting changes so the site actually claims the geography:

- `index.html` LocalBusiness `areaServed` 12 → 17 entries
- `faq.html` — 6 replacements across schema and visible copy; "primarily in
  Central Kansas" became "across Kansas"
- `service-areas.html` gains a Johnson County section
- `service-web-design.html` links down to it
- `sitemap.xml` at priority 0.9, and `llms.txt`

### Two things worth knowing before editing pages again

**`.section` has no background of its own.** It falls through to
`body{background:var(--white)}` — pure #FFFFFF. A section written as
`<section class="section">` with no inline background renders as a harsh white
band between the dark sections. Every content section on a service page needs
an explicit background. The established rotation, taken from
`service-local-seo.html`, is:

    page-hero → var(--dark) → #1a2535 → var(--section-alt) →
    service-areas-strip → #1A252F (FAQ) → var(--dark) → cta-banner

**The FAQ background is forced by CSS, not by the page.** `styles.css` carries
`section:has(.faq-item){background:var(--dark)!important}` plus a matching
`!important` white on `section.service-faq .section__header h2`. That is why
donor pages appear to set `color:var(--dark)` on a dark FAQ heading and still
render readable. Do not "fix" that inline colour — the stylesheet already wins.

### Voice

The first draft of the new page used no contractions and read like the Tech
Brief. The main site is warmer: 81 contractions across the service pages.
Rewritten to match — the marketing site and `/insights/` are two different
registers and should stay that way.

### Also shipped today

- **Tech Brief article six** — the October comment deadlines
  (`/insights/october-comment-deadlines-sec-crypto-genius-act.html`), with the
  SEC and GENIUS briefs updated to carry their now-fixed comment deadlines.
- **`llms.txt` had no Tech Brief entries at all.** That checklist step had
  never been done for any of the five existing articles, so the entire
  authority publication was invisible to the AI crawlers the site explicitly
  allows. Now covers the hub, methodology and all six briefs.
- `blog.html` gained a Tech Brief block; it previously only reached the cluster
  through the nav and footer.

### Open

- **Google Business Profile has 5 reviews.** `aggregateRating` was deliberately
  NOT added to schema, because the star average was not confirmed and inventing
  review data is a manual-action risk. Add it once the real rating is known.
- The new page needs indexing requested in Search Console.
- Expect 6–12 weeks before the Johnson County page finds its level.

---

## 2026-09-07 — MOBILE NAV REBUILT SITE-WIDE, AND THE STALE-ASSET TRAP THAT BROKE IT

### What changed

The hamburger menu was a flat list that had grown to 19 rows on the homepage,
and the menus had drifted apart across pages — 11, 12, 17 and 18 items
depending on which page you opened. It is now one canonical 8-row menu on all
30 pages, with three collapsible groups:

| Row | Contents |
|---|---|
| Home, About | direct links |
| **Services** ▾ | All Services, Website Design, Google Business Profile, Facebook Business Page, Local SEO, Monthly Posting, Web App / Custom Build, AI Services |
| **Our Work** ▾ | Portfolio, Use Cases |
| Pricing, Service Areas | direct links |
| **Resources** ▾ | Blog, Tech Brief, FAQ |
| Contact | direct link |
| actions | Call Now (solid orange), Get a Quote (orange outline) |

Nothing was removed — all 18 destinations are still reachable, three groups
just start closed. Group headers are `<button>`, not `<a>`, so a tap opens the
group instead of navigating away; the landing page for each group lives inside
it (Services → All Services).

Use Cases was also added to 21 root footers. It had only ever existed in the
nav, so grouping it behind a tap would have left it near-unlinked.

Root pages keep relative hrefs and `insights/` keeps root-relative ones, so
local `file://` preview still works in both. The `insights/` footer is a
slimmer variant with no Portfolio column and was deliberately left alone.

### READ THIS BEFORE CHANGING styles.css OR main.js

**This is the thing that broke the site and cost a round trip.** The markup
deployed, the CSS and JS did not, and the page rendered new HTML against the
old stylesheet and old script. The result on a phone: the `<button>` group
headers fell back to browser defaults — small and black — beside the still
correctly styled `<a>` links, large and white, and nothing opened because the
toggle handler did not exist in the script being served.

The cause was cache, not code. `styles.css` was linked with **no cache-buster
at all**, and `main.js` was left at its existing `?v=4`, so Cloudflare kept
serving both from edge cache against fresh HTML.

**The rule: any change to `styles.css` or `main.js` must bump the `?v=` on
every page that links them, and then the Cloudflare cache must be purged.**
Both files are now at `?v=5` on all 30 pages. Bump to `?v=6` next time —
site-wide, not on the one page being worked on, or pages fall out of sync with
each other.

Purge with the zone token already in the `CLOUDFLARE_API_TOKEN` user env var:

```
POST https://api.cloudflare.com/client/v4/zones/{zone}/purge_cache
     {"purge_everything": true}
```

Zone id for kansasprairiewebworks.com: `4dadb99d608feff583e26a7dff1be8b4`.
Purge **after** the deploy has landed, not before — purging early just refills
the cache from the old origin content. Verify with `curl` against the live
URL, not in a browser, because the browser has its own cache on top.

### Two CSS traps hit while building this

- **`.btn--outline` does not exist in this stylesheet.** Only
  `.btn--outline-orange` does. A `class="btn btn--outline"` silently falls
  through to base `.btn`, whose border is `2px solid transparent` and whose
  colour is inherited — so on the dark mobile menu the button was nearly
  invisible. Check a modifier actually exists before using it; this stylesheet
  has no build step to catch it.
- **The `font:` shorthand resets `font-family`, `font-weight` and
  `font-size`.** The first version of the group-header rule set all three and
  then declared `font:inherit` afterwards, which wiped them. Order matters.

Group headers are now styled to mirror `.navbar__mobile-menu ul li a` exactly
(Poppins 700 / 1.15rem / `#fff` / 52px min-height / same divider) and scoped
to `.navbar__mobile-menu ul li .navbar__mgroup-toggle` so they win on
specificity without `!important`. That matching is deliberate — a group header
should read as a peer of the plain links, not a different kind of control.

The dropdown chevron is `1.3em`, full opacity, brand orange. It was `0.8em` at
`0.7` opacity, which next to 1.15rem bold labels read as a speck rather than
as the thing that opens the group.

### Legal links stay in the footer — decided, not an oversight

Terms, Privacy and Disclaimer are in the footer on every page and are
deliberately **not** in the nav dropdown. The nav carries buying intent and
legal pages carry none; nobody opens a hamburger menu looking for Terms, they
scroll to the bottom. Adding three legal rows would put dead weight back into
the menu that was just cut from 19 rows to 8. The exception would be a
regulated disclosure that has to be surfaced, which does not apply here.

### Verified before push

All 30 pages: 3 toggles / 3 submenus / 3 closed groups each, unique
`aria-controls` ids, balanced `ul`/`li`/`div`/`button`/`nav`/`footer`, and all
18 menu link targets resolve on disk. Then zone purged and nine pages
re-checked live.

---

## REMAINING PLACEHOLDERS AFTER BUILD
> Claude Code confirms which placeholders still need owner replacement

| Placeholder | Location | Owner Action |
|---|---|---|
| [KPW_BOOKING_URL] | All CTA buttons | Add Calendly or booking URL |
| ~~[KPW_GOOGLE_PROFILE_URL]~~ | Google section, footer | DONE — GBP live, 5 reviews, linked on index + contact |
| ~~[KPW_FORMSPREE_ID]~~ | Contact form, blog intake form | DONE — Formspree live |

---

*PROGRESS.md — auto-maintained by Claude Code during build*
*Kansas Prairie Webworks — kansasprairiewebworks.com*

---

## 2026-09-16 — GSC: home links pointed at /index.html; the blog theme has an empty canonical

- **"Alternate page with proper canonical tag" failed validation** on the one URL
  left, `/index.html`. Every page linked `index.html` 4 times (logo, Home x2,
  footer), so Google kept rediscovering it. All 31 pages now use `href="/"`,
  and so does `kpw-tech-brief/lib/chrome.js`, so rebuilds keep it.
- **blog.kansasprairiewebworks.com** emits `<link href='' rel='canonical'/>` on
  every post from a hand-added theme snippet. That causes the blog's Redirect
  error, Page with redirect and Duplicate without user-selected canonical.
  Manual removal in Blogger: `BLOGGER_CANONICAL_FIX.md` (rewritten).
  `KPW_CANONICAL_FIX_SKILL.md` STEP 4 is now verify-only.
- Duplicate post `2026/07/mobile-app-vs-better-website-kansas-business_01643798843.html`
  **deleted in Blogger 2026-09-17** (404, out of the sitemap). `blog.html` had
  carded *both* copies — the July note claiming otherwise was wrong — so the
  card and its BlogPosting schema were removed and the BLOG-n slots renumbered.
  38 cards, 38 posts. Check for BOTH URLs, not just the clean one, if this recurs.
- Cloudflare `always_use_https` is off; `http://` serves 200. Not changed.
- Full record: kpw-agency-brain `SYSTEM_STATUS.md`, 2026-09-16.
---

## 2026-09-18 — why the phone is not ringing, with the arithmetic

Kaleb: still no calls. One contact-form enquiry arrived 09-18, replied to, no
answer yet. Worth being precise about what the numbers can and cannot explain.

### The volume problem, stated honestly

The site got **15 clicks in 28 days**. Even a very good local service site
converts somewhere around 2 to 5 percent of clicks into a call or a form. On 15
clicks that is **zero or one enquiry a month**, which is exactly what happened.
Nothing on the site is broken. There is simply not enough traffic for the
conversion rate to express itself.

So the question is not "why doesn't the site convert", it is "where do the next
hundred relevant visitors come from". Ranked by what actually moves a phone in
a town this size:

### 1. Google reviews, which we have almost certainly under-used

The homepage carries **three genuine recommendations, all from Facebook**: Pro
Cleaning, Diehl's Trucking Service, Mike's Services. The GBP exists
(`cid=16085744185558604384`) and the review link is live on the homepage,
contact page and the Johnson County page.

**Those same three clients have not obviously been asked for the Google
version.** In the local pack, Google review count and recency are among the few
ranking inputs a small business controls directly, and the local pack is where
a "web design salina" searcher actually taps a phone number. Three real reviews
is a different profile from zero.

No `aggregateRating` markup is claimed anywhere on the site, which is correct
and should stay that way until there are real Google reviews to reflect.

### 2. Get the service pages crawled

Seven are `Discovered - currently not indexed`, `Last crawl: N/A`. They are the
pages that would rank for the services themselves. Request Indexing per URL,
in progress, quota hit 09-18.

### 3. Accept what the Salina market is

`web design salina ks` drew **19 impressions in a month** at position 25. Even
at position 1, that term alone is a handful of clicks. The local market for
this phrase is small, and no amount of on-page work changes its size. Ranking
for it is worth having, but it will not by itself produce a weekly call.

### 4. The Johnson County question

`web-design-johnson-county-ks.html` draws ~295 impressions at position 72 from
Overland Park and Shawnee. Competing there from Salina, with no local signal in
that market, is what the 2026-09-13 audit already called a hard sell. It is
also the single reason the site's average position reads 42 instead of ~20.
Either commit to that market properly or stop paying for it in reporting noise.

### 5. The channel the data cannot see

Both paying clients came through people, not search. The three testimonials are
from a trucking firm, a cleaner and an excavator, all local, all relationship
led. The honest read of 90 days of Search Console is that **search is not yet a
lead channel for KPW and will not be one this quarter**. It is worth building,
because the Tech Brief and the service pages compound. It is not worth waiting
on.

### What was actually fixed today

- Sitemap `lastmod` dates corrected on 21 entries, several of which claimed
  2026-06-11 for pages edited 09-13 and 09-16, and the sitemap resubmitted. It
  had not been resubmitted since 2026-06-25.
- The Tech Brief was checked for cannibalisation and cleared: business-side
  clicks went 12 to 25 in the window the briefs went live.

## 2026-11-15 — November report read; four money pages still not indexed

GSC, 10-15 to 11-12 vs 09-17 to 10-14. 974 impressions (down 11%), 13 clicks
(up from 9).

**🔴 The real problem: four core pages are still "Discovered - currently not
indexed", with no crawl ever.** URL Inspection today:

    service-web-design.html     Discovered - currently not indexed   never crawled
    service-web-app.html        Discovered - currently not indexed   never crawled
    service-google-profile.html Discovered - currently not indexed   never crawled
    services.html               Discovered - currently not indexed   never crawled

The other service pages from the 09-18 list are now indexed (local-seo,
monthly-posting, facebook-page, service-areas, pricing, portfolio), most of
them crawled 10-19 to 11-09. Internal linking is not the cause: all eight are
linked from 35 pages. The ones that got indexed most likely got their Request
Indexing before the quota ran out on 09-18. **Kaleb: GSC -> URL Inspection ->
paste each of the four URLs above -> Request Indexing.** Only a signed-in owner
can do this. The API is read-only.

**✅ Requested by Kaleb 2026-11-15 for all four.** Expect a first crawl within
days to about 2 weeks. **Check:** URL Inspection on the four, from about
11-22. If any is still "Discovered" by 12-01, the page itself is the
question (thin or overlapping service copy), not the request.

**The report's "improved 14%" was a mix effect in our favour.**
`web-design-johnson-county-ks.html` (193 impressions at 72 last period) has
drawn **zero impressions since about 10-04**, and that removed the far-off
Overland Park and Shawnee searches from the average. The page is still
indexed (URL Inspection PASS, crawled 11-02). Google has simply stopped
showing it, which fits section 4 above ("commit to that market properly or
stop paying for it in reporting noise"). **Left alone.** Like-for-like, the
repeat searches went 38.7 -> 40.2 (about flat). `web development` 4.8 -> 3.8
and `web hosting` 5.6 -> 4.2 improved. `web development kansas` flips daily
between #1 and #72-87.

**"65 pages showing in Google" was wrong.** The GBP booking button lands on
`contact.html?rwg_token=<unique>`, and GSC lists every token as its own URL
(about 40 of them). contact.html canonicals to the clean URL, so the site is
fine. The report now strips query strings before counting: 65 -> 26. Fixed in
`kpw_credentials/kpw_monthly_report.js`. Dry-run on today's data: 26 pages,
and "slipped from 38.7 to 40.2 on the searches you showed up for in both
months". The sent 11-15 copy was restored.

## 2026-10-17 — share button when opened from the home-screen icon

**Why:** saved to a phone's home screen, the site opens as an app with no
browser bar, so there was no way to share or copy the page link. Desktop and
the normal phone browser were never affected.

**Fix:** a self-contained block appended to the end of `main.js` adds a round
Share button bottom-left, above the Call/Text bar, **only** when
`(display-mode: standalone)` matches or `navigator.standalone` is true. Tap
opens the phone's share sheet (`navigator.share`) with the canonical URL;
where that is missing it copies the link and shows "Link copied", with a
`prompt()` as the last fallback. Button colour #aa5a13 (CTA orange). `main.js` cache query
bumped to `?v=6` on every page, because Cloudflare would otherwise serve
the old script for hours (see the stale-asset trap). Same code on
kansasprairiewebworks.com, mikeservicesllc.com and procleaningsalinaks.com.

**Tested** at 390px in headless Edge with `navigator.standalone` forced on all
three sites. Not yet confirmed on a real phone: open from the home-screen
icon, tap Share.

**Tech Brief pages:** `build-article.js` and `build-hub.js` in kpw-tech-brief
now emit `/main.js?v=6` too, so a rebuild does not undo the bump. Before
this, insights pages loaded `?v=4` and the rest of the site `?v=5`.

**Also 2026-10-17:** Kaleb's last name removed from the tokenization thesis
(byline, Person schema, meta description, llms.txt). It is a crypto opinion
piece that says he provides liquidity, and full name + town + "holds crypto"
is the combination worth not publishing. The name stays on about.html,
founder schema and the blog author schema, where it is the business identity.

🔴 **Cache trap, hit again on 2026-10-17.** A deploy check requested
`main.js?v=6` (and Mike's `?v=3`, Pro's `?v=5`) seconds after the push.
GitHub Pages still had the old main.js, so Cloudflare cached the OLD script
under the NEW version key for 4 hours. Fixed by purging those URLs through
the Cloudflare API (`CLOUDFLARE_API_TOKEN`, purge_cache by file) after the
HTML showed the deploy had landed. **Poll the HTML for deploy, never the
versioned asset.**

## 2026-10-21 — thesis updated: Ethereum and Solana

Rebuilt `insights/what-i-think-is-going-on-with-tokenization.html` from the
kpw-tech-brief JSON: new Ethereum and Solana subsections, sources 56-64
(64 total), dated Update box, dateModified 2026-10-21. check-article and
check-schema pass. Details in kpw-tech-brief/docs/TASKS.md. Kaleb: request
indexing for the thesis URL in Search Console.

## 2026-10-21 — next brief drafted, NOT published: ISO 20022

Draft JSON: `kpw-tech-brief/articles/drafts/iso-20022-standards-tokenized-assets-payment-flows.json`
(28 sources, passes check-article). Private preview:
https://claude.ai/artifact/7hxpS9mJMZu3NbmDRW4mFk . Before it goes live:
Kaleb reviews; hero image; swap the Wikipedia XAU source for the official
ISO 4217 list; confirm IOSCO wording against IOSCO's PDF. Full checklist in
kpw-tech-brief/docs/TASKS.md. Kaleb plans to work on it 2026-10-22, after
the UCM call.

## 2026-11-24 — brief thirteen published: the comment files closed

`insights/comment-files-closed-genius-act-sec-crypto-record.html` (commit 12e3e84).
Treasury's GENIUS Act docket closed with 162 comments and the SEC's Regulation
Crypto Assets file lists 256 entries; the OCC's final GENIUS rule (effective
2027-01-18) was found and three older briefs got dated `updates` entries
(genius-act, october-comment-files, october-comment-deadlines). Home
latest-brief, `blog.html` Tech Brief panel and `llms.txt` point at it.
Details and open items in kpw-tech-brief/docs/TASKS.md (2026-11-24).
Kaleb: Search Console → Request Indexing for the new URL. ISO 20022 draft
still waiting on Kaleb's read.

## 2026-12-03 — GSC "Server error (5xx)" (email of 11-26): scanner noise, no site fix needed

GSC emailed on 11-26 that "Server error (5xx)" is a new reason pages are not
indexed. The email does not list the URLs, and that report is not in the API,
so the cause was traced from Cloudflare and URL Inspection instead.

- **Cloudflare GraphQL (zone analytics):** a burst of **~2,740 HTTP 503s from
  11-16 to 11-23** (321-590 a day; normal is 0-5), gone from 11-24. All of
  them had `originResponseStatus 503`, so **GitHub Pages sent them, not
  Cloudflare rules or our code**. They were vulnerability scanners from a few
  NL/BE/DE IPs (195.178.110.22, 93.123.109.107, 45.148.10.125, several Google
  Cloud ranges) probing paths the site does not have: `/storage/logs/laravel.log`,
  `/wp-admin/install.php`, `/.env*`, `/credentials.json`, `/.git/refs/...`,
  `/insights/null`, `/wp-sitemap.xml`. The only "Googlebot" 5xx was 20 hits
  on `/.env.prod`, almost certainly a scanner spoofing the user agent.
- **No real page got a 5xx:** none on any `.html`, sitemap or robots path.
  The homepage shows the usual 1-5 Cloudflare 522s a day, background noise.
- **Live check:** all 33 sitemap URLs return 200 as both Googlebot and a
  browser. The junk paths now return a normal 404.
- **URL Inspection API (all 33 sitemap URLs):** every fetched page is
  `SUCCESSFUL`. No page shows a server-error fetch state. Most were recrawled
  11-20 to 12-02, after the burst.

**Conclusion:** the 5xx URLs in GSC are scanner junk Google picked up during the
burst. Nothing on the site to fix, and no code change. **Kaleb (optional):**
GSC -> Pages -> "Server error (5xx)" -> Validate fix. The junk URLs will
re-test as 404 and drop out. The API is read-only, so only a signed-in owner
can do this.

**Separate, still open (from 11-15):** `services.html`, `service-web-app.html`
and `service-google-profile.html` are still "Discovered - currently not
indexed", never crawled. **`service-web-design.html` now reads "URL is unknown
to Google"**, worse than the 11-15 "Discovered". Kaleb: URL Inspection ->
Request Indexing on those four.

### Update 2026-12-03: the 5xx URL is `/service-`, a truncated Facebook link

Kaleb opened the GSC report. One affected URL, last crawled Nov 19, 2026
6:23 PM (Googlebot smartphone). The referring page is a KPW Facebook photo post
("Is your Kansas business ready for a digital harvest? Fast-loading,
mobile-first w..."). Cloudflare logs show Googlebot fetching the literal path
**`/service-`** at 2026-11-20 00:23 UTC and getting a 503 from GitHub Pages
during the scanner burst. **The link in that Facebook post was cut off after
`service-`.** Outside the burst it was a bare GitHub 404, so anyone clicking
that post landed on a dead page.

**Fix:** `service-/index.html` sends visitors (instant meta refresh + JS) and
Google (canonical) to `service-web-design.html`, which matches the post's
topic. GitHub Pages serves `/service-` by redirecting to `/service-/`, then
this page. It is `noindex, follow`, so it passes discovery to the web design
page, one of the four never-crawled pages.

**Kaleb:**
1. Edit the Facebook post to use the full link
   `https://kansasprairiewebworks.com/service-web-design.html`.
2. In GSC, open the Server error (5xx) report -> Validate fix.
3. Request Indexing on `service-web-design.html`.
