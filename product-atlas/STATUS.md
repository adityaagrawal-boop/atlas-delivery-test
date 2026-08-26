# Atlas Status

> Auto-maintained by the product-atlas skill. Do not edit directly.
> Run skill commands to update state.

**Last updated:** 2026-06-24
**Atlas version:** v1 (from commit ac840606e at start)
**Schema version:** 1.0

---

## Overall progress

- **Total screens identified:** 14
- **Documented:** 14 / 14 (100%)
- **In progress:** 0
- **Pending:** 0
- **Excluded:** 22 (see EXCLUSIONS.md)

### By tier

- Critical: 5 / 5 documented
- Important: 5 / 5 documented (Breadcrumbs excluded — no route)
- Standard: 4 / 4 documented
- Skip: 15 (in EXCLUSIONS.md)

### Quality review

- Latest run: 2026-06-25 (final pass — all screens documented)
- Outstanding gaps: 0
- Items reviewed: 4
- Items fixed: 2 (6 secondary routes excluded, quality checks passed)
- Items kept: 2 open questions (OPEN-QUESTIONS.md)
- Open questions: 2 (see OPEN-QUESTIONS.md)

---

## Currently in-progress

(none)

---

## Pending queue

(All screens documented. No pending items.)

---

## Documented

| Screen                     | Tier      | Documented | Last touched |
| -------------------------- | --------- | ---------- | ------------ |
| /schema-markup             | Critical  | 2026-06-24 | 2026-06-24   |
| /content-schema            | Critical  | 2026-06-24 | 2026-06-24   |
| /content-schema/productFAQ | Critical  | 2026-06-24 | 2026-06-24   |
| /pricing                   | Critical  | 2026-06-24 | 2026-06-24   |
| /                          | Critical  | 2026-06-24 | 2026-06-24   |
| /content-schema/video      | Important | 2026-06-24 | 2026-06-24   |
| /content-schema/recipe     | Important | 2026-06-24 | 2026-06-24   |
| /market-schema             | Important | 2026-06-24 | 2026-06-24   |
| /fix-errors-duplicates     | Important | 2026-06-24 | 2026-06-24   |
| Onboarding (modal overlay) | Important | 2026-06-25 | 2026-06-25   |
| /learn-guides              | Standard  | 2026-06-25 | 2026-06-25   |
| /settings                  | Standard  | 2026-06-25 | 2026-06-25   |
| /support                   | Standard  | 2026-06-25 | 2026-06-25   |
| /feedback, /review         | Standard  | 2026-06-25 | 2026-06-25   |

Features documented for /schema-markup:

- schema-markup (route-hub)
- schema-card-list
- schema-preview-panel
- schema-config-modal (includes info-cards inline)

Features documented for /content-schema:

- content-schema (route-hub, thin navigation)
- schema-type-cards (inline)
- tab-navigation (inline)

Features documented for /content-schema/productFAQ:

- content-schema-faq (route-hub)
- faq-snippet-table (Products/Collections/Articles/Pages tabs)
- faq-form-modal (create/edit FAQ with AI generation)
- csv-import-modal (bulk CSV import with validation)
- static-faq-tab (homepage & reusable FAQs with display rules)
- storefront-setup-tab (theme block setup guide)
- bulk-operations-tab (CSV import history)

Features documented for /pricing:

- pricing (route-hub)
- plan-cards (card grid with per-plan CTAs)
- comparison-table (IndexTable feature comparison with promo code input)
- plan-cancel-modal (multi-step retention: schema loss + reason + trial extend + confirm)
- downgrade-offer-modal (50% discount counter-offer)
- buy-credit-modal (one-time AI token purchase)

Features documented for /market-schema:

- market-schema (route-hub with inline sync-shipping + edit modals)
- markets-tab (collapsible market cards with per-country shipping/return tables)
- default-settings-tab (fallback shipping/return with ProductMerchant config)
- add-market-modal (multi-select with plan-aware limit enforcement)

Features documented for /content-schema/recipe:

- content-schema-recipe (route-hub)
- recipe-snippet-table (CommonTable with search, row actions, ingredient/instruction counts)
- recipe-form-modal (create/edit with image picker, nested time fields, dynamic arrays, rating, embedded video)

Features documented for /learn-guides:

- learn-guides (static article hub with 4 sections, 11 external links)

Features documented for /settings:

- settings (language form with SaveBar, read-only profile + subscription cards, sync profile)

Features documented for /support:

- support (email banner + 4 support channel cards: WhatsApp, Crisp, Cal.com, Help Center)

Features documented for /feedback, /review:

- feedback (Frill embedded widget with SSO)
- review (star rating + textarea form, POST /update/review)

Features documented for Onboarding:

- onboarding (modal overlay with Cal.com demo booking, schema auto-enable on finish)

Features documented for /fix-errors-duplicates:

- fix-errors-duplicates (route-hub with cleanup-banner and education-cards inline)

Features documented for /content-schema/video:

- content-schema-video (route-hub)
- video-snippet-table (CommonTable with search, row actions, external links)
- video-form-modal (create/edit with 8 video fields, plan gate, save bar)

Features documented for /:

- home-dashboard (route-hub)
- features-overview (AI-readiness score + SERP preview)
- schema-status (3-section schema list with status badges + inline config modals)
- app-uninstall-modal (multi-step uninstall with SERP preview + reason form)
- get-started-callout (atomic inline)
- theme-extension-status (atomic inline)

---

## Recent activity

- 2026-06-25: Quality review pass #1 (final) - 4 items reviewed, 6 secondary routes excluded, 2 open questions kept
- 2026-06-25: Documented /learn-guides, /settings, /support, /feedback+/review (Standard) - 4 screens, all simple
- 2026-06-25: Documented Onboarding (Important) - 1 inline feature, no sub-folders, 3 dead code variants noted
- 2026-06-25: Excluded Breadcrumbs design page - no route registered, unreachable (moved to EXCLUSIONS.md)
- 2026-06-24: Documented /fix-errors-duplicates (Important) - 2 inline features, no sub-folders
- 2026-06-24: Documented /market-schema (Important) - 5 features, 3 folders
- 2026-06-24: Documented /content-schema/recipe (Important) - 3 features, 2 folders
- 2026-06-24: Documented /content-schema/video (Important) - 3 features, 2 folders
- 2026-06-24: Documented / Home/Dashboard (Critical) - 6 features, 3 folders
- 2026-06-24: Documented /pricing (Critical) - 6 features, 5 folders
- 2026-06-24: Documented /content-schema/productFAQ (Critical) - 7 features, 6 folders
- 2026-06-24: Documented /content-schema (Critical) - thin hub, 2 inline features
- 2026-06-24: Documented /schema-markup (Critical) - 4 features, 3 folders
- 2026-06-24: Atlas foundation built (start atlas)

---

## Atlas health

- Done: OVERVIEW.md written and approved
- Done: EXCLUSIONS.md populated (15 excluded features)
- Done: COMMON-COMPONENTS.md populated (8 components)
- Done: ATLAS-RULES.md initialized with repo-specific rules
- Done: SURFACE-MAP.md with 15 screens tiered
- Done: /schema-markup documented (4 features)
- Done: /content-schema documented (thin hub)
- Done: /content-schema/productFAQ documented (7 features, 6 folders)
- Done: /pricing documented (6 features, 5 folders)
- Done: / Home/Dashboard documented (6 features, 3 folders)
- Done: /content-schema/video documented (3 features, 2 folders)
- Done: /content-schema/recipe documented (3 features, 2 folders)
- Done: /market-schema documented (5 features, 3 folders)
- Done: /fix-errors-duplicates documented (2 inline features, no sub-folders)
- Done: Onboarding documented (1 inline feature, no sub-folders)
- Done: /learn-guides documented (1 inline feature)
- Done: /settings documented (3 inline features)
- Done: /support documented (2 inline features)
- Done: /feedback+/review documented (2 inline features across 2 routes)
- Excluded: Breadcrumbs design page (no route, unreachable)
- **ALL SCREENS DOCUMENTED** - 0 screens remaining

---

## Suggested next action

Atlas v1 complete. All screens documented, quality review passed. Use `ask: <question>` for Q&A or `generate <view>` for exports.
