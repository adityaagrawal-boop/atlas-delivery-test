# Changelog

> Reverse-chronological log of atlas changes.

## 2026-06-25 - Atlas v1 milestone: ready for production use

**Trigger:** quality review (final pass)
**Coverage:**

- Critical: 5/5 documented with full edge cases
- Important: 5/5 documented with key edge cases
- Standard: 4/4 documented with summary depth
- Excluded: 22 (in EXCLUSIONS.md)

**Quality:**

- 0 gaps remaining
- 0 consistency issues
- 0 broken links
- 2 open questions kept (in OPEN-QUESTIONS.md)

**Items reviewed:** 4
**Items fixed:** 2
**Items deferred:** 0

### Fixes applied

- Excluded 6 secondary utility routes found during gap detection: /partner-apps, /seo-plan, /pricing/one-time-plan, /pricing/custom-plan/:type, /oneTimeCharge, /core-web-vitals
- Verified all 38 READMEs, 14 metadata.json files, 14 FEATURE-MAP.md files exist with no broken links

### Kept

- 2 open questions from /schema-markup (readiness score display, review modal trigger) — kept in OPEN-QUESTIONS.md per dev decision

Atlas is production-ready. Use `ask: <question>` for Q&A or `generate <view>` for exports.

---

## 2026-06-25 - Documented all Standard-tier screens (4 screens)

**Trigger:** continue atlas
**Tier:** Standard (all 4)
**Edge cases captured:** Settings SaveBar with leave confirmation, 16 language options, WhatsApp conditional on env var, Frill SSO token dependency for feedback page, review star pre-fill via URL parameter
**Open questions:** none

### Notes

- **All screens now documented** — atlas is at 100% coverage (14/14)
- 4 Standard-tier screens documented in a single session:
  - `/learn-guides` — Static educational hub. 4 sections, 11 external help center articles. No API calls, no interactivity beyond links.
  - `/settings` — Language selector (CommonForm, 16 options) with SaveBar, read-only profile cards (6 fields), subscription plan card, Sync Profile button.
  - `/support` — Multi-channel support hub. Email copy, WhatsApp (conditional), Crisp live chat, Cal.com meeting, Help Center link. All client-side actions.
  - `/feedback` + `/review` — Two independent routes. Feedback: Frill embedded widget (requires SSO token). Review: 5-star rating + textarea, POST /update/review.
- All 4 are simple screens with no sub-feature folders needed

---

## 2026-06-25 - Documented Onboarding

**Trigger:** continue atlas
**Tier:** Important
**Edge cases captured:** Auto-enables Product + Breadcrumb schemas on finish, Cal.com embed pre-fills merchant name/email, modal hides close button via CSS injection, stepCount persisted to profile for resume-on-refresh
**Open questions:** none

### Notes

- Not a route — rendered as conditional modal overlay in Routes.jsx (line 189) when `isOnBoardingDone === false`
- Simplest Important-tier screen: 1 inline feature, no sub-folders
- Single step: "Book Onboarding Demo" via Cal.com embed (`webrex-studio/free-store-schema-audit`)
- On finish: `PUT /user/update` sets `isOnBoardingDone: true` and `schemaData: { product: true, breadcrumb: true }`
- 3 dead code variants noted:
  - `OnBoarding.jsx` (multi-step with SEO issues/pricing) — not imported anywhere
  - `HomeOnboarding.jsx` (post-onboarding educational guide) — imported in unrouted `Index.jsx`
  - `AIOnboardingStep.jsx` (AI conversational onboarding) — not used
- Breadcrumbs design page excluded in same session (no route registered, only reachable via excluded SeoBooster hub)

---

## 2026-06-25 - Excluded Breadcrumbs design page

**Trigger:** continue atlas (discovery during Breadcrumbs documentation attempt)
**Action:** Moved to EXCLUSIONS.md

### Notes

- `client/Pages/Breadcrumbs/` exists with 7 components (Breadcrumbs.jsx, DesignBreadcrumb.jsx, CustomBreadcrumb.jsx, FiveLevelBreadcrumb.jsx, AdvanceSetting.jsx, BlogpostBreadcrumb.jsx, BreadcrumbsFAQ.jsx)
- NOT imported in Routes.jsx — no route registered
- NOT in main navigation menu (`getNavigationLinks()`)
- Only reachable via `/seo-booster/breadcrumbs` which is part of the excluded SeoBooster hub
- The breadcrumb schema toggle (enable/disable structured data) IS active on the Schema Markup page — already documented in schema-config-modal
- Total screens reduced from 15 to 14, excluded count increased from 15 to 16

---

## 2026-06-24 - Documented /fix-errors-duplicates

**Trigger:** continue atlas
**Tier:** Important
**Edge cases captured:** Combined toggle sets both removeScript and removeDuplicateScript simultaneously, tooltip warning when core product schemas not enabled (recommendation not hard block), SchemaDuplicate.jsx is dead code (not routed or imported)
**Open questions:** none

### Notes

- Simplest screen in the app: single warning banner with toggle + 2 static education cards
- 2 inline features documented (cleanup-banner, education-cards) — no sub-feature folders needed
- One button controls both error fixing AND duplicate removal (combined toggle)
- Plan-gated to Pro+ (`removeErrorSchema`)
- PremiumButton upgrade prompt on Free/Growth plans
- CustomMediaCard education cards link to external help center articles
- SchemaDuplicate.jsx exists in same folder but is dead code — NOT routed anywhere

---

## 2026-06-24 - Documented /market-schema

**Trigger:** continue atlas
**Tier:** Important
**Edge cases captured:** Plan-tier market limits (Growth=1, Pro=2, Plus=5, Ultimate=unlimited), staged changes via SaveBar for Add Market and Sync Shipping, per-country overrides vs default fallback, Product schema dependency for ProductReview and ProductMerchant, return policy conditional fields (dependOn), Paused badge for markets exceeding plan limit, currency options limited to market currency + store currency
**Open questions:** none

### Notes

- Most complex non-pricing screen: 2 tabs, 3 modals, nested collapsible cards with per-country tables
- 5 features documented: route-hub (with inline sync + edit modals), markets-tab, default-settings-tab, add-market-modal
- 3 sub-feature folders created
- Markets tab: collapsible cards per added market, each with 3 collapsible sections (Languages, Shipping, Return)
- Default Settings tab: read-only default shipping/return from ProductMerchant, with inline SchemaBase config
- Add Market modal: multi-select Shopify Markets with tier-specific plan limit enforcement
- Sync Shipping modal: stages changes for SaveBar confirmation
- SchemaTable: reusable IndexTable + edit modal for both shipping and return policy editing
- Two form types: shipping (rate, currency, handling min/max, transit min/max) and return policy (8 fields with conditional visibility)
- All market data stored in single private metafield (marketSetting + marketGroups)

---

## 2026-06-24 - Documented /content-schema/recipe

**Trigger:** continue atlas
**Tier:** Important
**Edge cases captured:** No Pages tab (only Products, Collections, Articles), no theme block banner (Recipe has no storefront section block), dynamic array minimum enforcement (1 ingredient, 1 instruction step), nested time objects (day/hours/minutes for prep/cook/total), embedded video object within recipe
**Open questions:** none

### Notes

- Thin wrapper around CommonSnippet.jsx (shared with FAQ and Video)
- 3 features documented: route-hub (with inline delete-confirmation), recipe-snippet-table, recipe-form-modal
- 2 sub-feature folders created
- 3 resource tabs: Products, Collections, Articles (no Pages — unlike FAQ and Video)
- No theme block banner, no CSV, no AI, no static sets, no storefront setup, no bulk operations
- Most complex form among the three content snippet types:
  - Image picker (multi-image)
  - 3 nested time objects (prepTime, cookTime, totalTime — each with day/hours/minutes)
  - 5 categorization fields (keywords, yield, category, cuisine, nutrition)
  - Dynamic ingredient array (1 field per row, min 1)
  - Dynamic instruction array (4 fields per step: name, text, URL, image — min 1)
  - Rating fields (value + count)
  - Nested video object (6 fields: title, description, thumbnailUrl, contentUrl, embedUrl, uploadDate)
- Plan gating: Growth+ to create snippets (no theme section gating — Recipe has no storefront section)

---

## 2026-06-24 - Documented /content-schema/video

**Trigger:** continue atlas
**Tier:** Important
**Edge cases captured:** Theme section plan gate (Pro+ for videoSchemaSection vs Growth+ for videoSchema), resource field disabled in edit mode, duration pattern validation (HH:MM:SS), upload date ISO conversion
**Open questions:** none

### Notes

- Thin wrapper around CommonSnippet.jsx (shared with FAQ and Recipe)
- 3 features documented: route-hub (with 2 atomic inline), video-snippet-table, video-form-modal
- 2 sub-feature folders created
- 4 resource tabs: Products, Collections, Articles, Pages (vs FAQ's 7 tabs)
- No AI generation, no CSV import/export, no static sets, no storefront setup, no bulk operations (all FAQ-only)
- 8 form fields: name, alternateName, description, disambiguatingDescription, contentUrl, thumbnailUrl, embedUrl, duration, uploadDate
- Theme block banner with VideoSectionImage preview and sync/add actions
- Plan gating: Growth+ to create snippets, Pro+ to add theme section
- Save bar integration with leave-confirmation for unsaved changes

---

## 2026-06-24 - Documented / Home/Dashboard

**Trigger:** continue atlas
**Tier:** Critical
**Edge cases captured:** AI-readiness score calculation (7 schema types from metafield status), theme app block sync with Shopify, SERP preview lazy loading, uninstall reason persistence to merchant profile, support availability timezone gating (IST office hours)
**Open questions:** none

### Notes

- Central hub: AI-readiness score + SERP preview + schema status list + app uninstall flow
- 6 features documented: route-hub (with 2 atomic inline), features-overview, schema-status, app-uninstall-modal
- 3 sub-feature folders created
- AI-readiness score counts 7 schema types from featureAnalysis mock (Product, ProductMerchant, ProductReview, Organization, LocalBusiness, Breadcrumb, Article)
- Schema status is the central activation hub: 3-section card list (AI SEO, Content, Market) with inline SchemaBase config modals
- Dependency lock: ProductMerchant/ProductReview disabled until Product is enabled
- App uninstall modal uses fear-first retention: schema loss banner + before/after SERP preview + support CTAs before showing uninstall button
- Theme extension status card tracks webrexSeoEmbed Active/Inactive state
- GetStartedSection is an atomic inline CalloutCard CTA → /schema-markup
- AIReadyNextSteps, QuickActions, AIBenefits components exist in folder but are NOT currently rendered

---

## 2026-06-24 - Documented /pricing

**Trigger:** continue atlas
**Tier:** Critical
**Edge cases captured:** Shopify-plan-dependent pricing addons, downgrade interception logic, trial extension eligibility (≤2 days + not already extended), retention discount tiers (20% monthly / 50% yearly), grace period banner
**Open questions:** none

### Notes

- Revenue engine of the app: primary conversion + retention surface
- 6 features documented: route-hub, plan-cards, comparison-table, plan-cancel-modal, downgrade-offer-modal, buy-credit-modal
- 5 sub-feature folders created
- Multi-step cancel flow is the most complex retention mechanism: schema loss SERP preview + cancel reason form + optional trial extension + risk summary
- Downgrade interception with 50% lifetime discount counter-offer
- Card grid view (default) vs. IndexTable comparison view (toggled)
- Billing interval toggle (Monthly/Annually) with segmented button
- Promo code system with per-plan validation
- One-time AI token purchase via Shopify one-time charge
- All retention actions send Slack notifications to pricing channel
- FreePricing, OnboardingPricing, PricingGate are sibling components NOT part of /pricing route

---

## 2026-06-24 - Documented /content-schema/productFAQ

**Trigger:** continue atlas
**Tier:** Critical
**Edge cases captured:** plan limits (Pro=3/Plus=10/Ultimate=unlimited FAQ sets), CSV validation errors, AI token consumption, resource search failures, empty states per tab
**Open questions:** none

### Notes

- Most complex screen in the app: 7 tabs, 4 modals, AI generation, CSV import/export
- 7 features documented: route-hub, faq-snippet-table, faq-form-modal, csv-import-modal, static-faq-tab, storefront-setup-tab, bulk-operations-tab
- 6 sub-feature folders created
- CommonSnippet.jsx shared component analyzed (reused by Video/Recipe editors)
- Static FAQ display rules documented (homepage, all products, specific collections, etc.)
- Storefront setup tab with 5-template progress tracker documented
- Bulk operations history table with detail drilldown documented

---

## 2026-06-24 - Documented /content-schema

**Trigger:** continue atlas
**Tier:** Critical
**Edge cases captured:** none (thin hub)
**Open questions:** none

### Notes

- Thin navigation hub routing to FAQ, Video, and Recipe snippet editors
- Reuses SchemaSetUp.jsx with mode="content"
- 2 inline features: schema-type-cards, tab-navigation
- No standalone sub-feature folders needed

---

## 2026-06-24 - Documented /schema-markup

**Trigger:** continue atlas
**Tier:** Critical
**Edge cases captured:** key categories (plan gating, dependency locking, form validation, save failure)
**Open questions:** 2 (readiness score display, review modal trigger)

### Notes

- Main control center for all structured data types
- 4 features documented: route-hub, schema-card-list, schema-preview-panel, schema-config-modal
- Info cards (educational) documented inline in schema-config-modal
- 10 schema types enumerated with plan gating details
- 7 actions documented across all features
- 4 form configurations documented (Organization, LocalBusiness, ProductMerchant, Article)

---

## 2026-06-24 - Atlas foundation built

**Trigger:** start atlas
**Generated from commit:** ac840606e
**Routes detected:** 30+
**Screens identified:** 15 (active, schema-related)
**Excluded:** 15 (inactive boilerplate features)

### Tiers locked

- Critical: 5
- Important: 6
- Standard: 4
- Skip: 15 (excluded)

### Files initialized

- OVERVIEW.md, EXCLUSIONS.md, COMMON-COMPONENTS.md, ATLAS-RULES.md, SURFACE-MAP.md, STATUS.md, README.md, STYLE.md, GLOSSARY.md, OPEN-QUESTIONS.md, CHANGELOG.md, screens/README.md
- 0 screens documented yet

### Next steps

- Run `continue atlas` to document screens (start with Critical tier)
- Run `atlas status` anytime to check state
