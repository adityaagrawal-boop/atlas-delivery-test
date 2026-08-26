# Surface Map - Webrex: AI SEO Schema, JSON-LD

> Complete list of every screen in this product, with importance tier.
> Drives documentation depth and effort allocation.
> Auto-maintained by skill - regenerated on `start atlas`, updated on `continue atlas`.

**Generated:** 2026-06-24
**Source commit:** ac840606e
**Total screens:** 14 (14 documented, 22 excluded features/routes)

---

## By tier

### Critical (5) - Full depth, all edge cases

| Screen                                | Route                      | Documented? | Last touched |
| ------------------------------------- | -------------------------- | ----------- | ------------ |
| Schema Markup (main setup)            | /schema-markup             | Yes         | 2026-06-24   |
| Content Schema (FAQ/Video/Recipe hub) | /content-schema            | Yes         | 2026-06-24   |
| FAQ Snippet Editor                    | /content-schema/productFAQ | Yes         | 2026-06-24   |
| Pricing                               | /pricing                   | Yes         | 2026-06-24   |
| Home / Dashboard                      | /                          | Yes         | 2026-06-24   |

### Important (5) - Full depth, key edge cases

| Screen                  | Route                     | Documented? | Last touched |
| ----------------------- | ------------------------- | ----------- | ------------ |
| Video Snippet Editor    | /content-schema/video     | Yes         | 2026-06-24   |
| Recipe Snippet Editor   | /content-schema/recipe    | Yes         | 2026-06-24   |
| Market Schema           | /market-schema            | Yes         | 2026-06-24   |
| Fix Errors & Duplicates | /fix-errors-duplicates    | Yes         | 2026-06-24   |
| ~~Breadcrumbs~~         | ~~(navigation menu)~~     | Excluded    | 2026-06-25   |
| Onboarding              | (modal overlay, no route) | Yes         | 2026-06-25   |

### Standard (4) - Summary depth

| Screen            | Route              | Documented? | Last touched |
| ----------------- | ------------------ | ----------- | ------------ |
| Learn Guides      | /learn-guides      | Yes         | 2026-06-25   |
| Settings          | /settings          | Yes         | 2026-06-25   |
| Support           | /support           | Yes         | 2026-06-25   |
| Feedback / Review | /feedback, /review | Yes         | 2026-06-25   |

### Excluded (22) - See EXCLUSIONS.md

| Screen                | Route                  | Reason                         |
| --------------------- | ---------------------- | ------------------------------ |
| Meta Tags             | /meta-tags             | Inactive feature (boilerplate) |
| Image Optimizer       | /image-optimizer       | Inactive feature (boilerplate) |
| Blog Post             | /blog-post             | Inactive feature (boilerplate) |
| Broken Link           | /broken-link           | Inactive feature (boilerplate) |
| Page Speed            | /page-speed            | Inactive feature (boilerplate) |
| Google Index          | /google-index          | Inactive feature (boilerplate) |
| Google Search Console | /google-search-console | Inactive feature (boilerplate) |
| Google Search Report  | /google-search-report  | Inactive feature (boilerplate) |
| Google Ads            | /google-ads            | Inactive feature (boilerplate) |
| Technical SEO         | /technical-seo         | Inactive feature (boilerplate) |
| SEO Booster           | /seo-booster           | Inactive feature (boilerplate) |
| Speed Booster         | /speed-booster         | Inactive feature (boilerplate) |
| HTML Sitemap          | /html-sitemap          | Inactive feature (boilerplate) |
| Automation            | /automation            | Inactive feature (boilerplate) |
| Admin Panel           | /admin                 | Internal staff only            |

---

## By route group

### Core product (Schema)

- /schema-markup - Schema Markup main setup (Critical)
- /content-schema - Content Schema hub for FAQ/Video/Recipe (Critical)
- /content-schema/productFAQ - FAQ Snippet Editor (Critical)
- /content-schema/video - Video Snippet Editor (Important)
- /content-schema/recipe - Recipe Snippet Editor (Important)
- /market-schema - Market Schema configuration (Important)
- /fix-errors-duplicates - Fix Errors & Duplicates (Important)
- ~~Breadcrumbs - Breadcrumb design and configuration (Excluded — no route, unreachable)~~

### Billing

- /pricing - Pricing and plan management (Critical)

### Dashboard

- / - Home / Dashboard with onboarding (Critical)

### Onboarding

- (first-run) - Onboarding flow (Important)

### Help

- /learn-guides - Learn Guides (Standard)
- /support - Support (Standard)
- /feedback, /review - Feedback & Review (Standard)

### Settings

- /settings - App settings (Standard)

---

## Documentation order

Suggested order for `continue atlas` queue:

1. Critical screens (highest tier first)
   - /schema-markup (core feature entry point)
   - /content-schema (content schema hub)
   - /content-schema/productFAQ (most-used snippet type)
   - /pricing (billing)
   - / (dashboard)
2. Important screens
   - /content-schema/video
   - /content-schema/recipe
   - /market-schema
   - /fix-errors-duplicates
   - Breadcrumbs
   - Onboarding
3. Standard screens
   - /learn-guides
   - /settings
   - /support
   - /feedback, /review

Dev can override via `document <screen>` to jump queue order.

---

## Re-tiering

To change a screen's tier, run: `tier <screen> as <new-tier>`

- Upgrading tier suggests re-documenting screen with deeper coverage
- Downgrading tier keeps existing content (no auto-delete)

---

## Coverage metrics

- **Critical coverage:** 100% (5/5)
- **Important coverage:** 100% (5/5)
- **Standard coverage:** 100% (4/4)
- **Overall coverage:** 100% (14/14)

Updated on every `continue atlas` session.
