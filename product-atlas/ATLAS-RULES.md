# Atlas Rules - Webrex: AI SEO Schema, JSON-LD

> Per-repo rules and overrides that the product-atlas skill respects.
> Skill loads this file every session alongside OVERVIEW.md.
> Add rules as you discover preferences. Skill never modifies itself - all repo-specific behavior lives here.

---

## Vocabulary

Use these terms throughout the atlas. Override skill defaults.

- Use "merchant" not "user" or "store owner" when referring to the person using the app
- Use "store" not "shop" when referring to the Shopify store
- Use "schema" or "structured data" not "markup" when referring to JSON-LD output
- Use "snippet" when referring to FAQ/Video/Recipe content entries
- Use "theme app block" not "embed" when referring to how schema is delivered to the storefront

---

## Skip patterns

- All routes/pages for excluded features (see EXCLUSIONS.md): MetaTags, ImageOptimizer, BlogPost, BrokenLink, PageSpeedOptimizer, GoogleIndex, GoogleSearchConsole, GoogleSearchReport, GoogleAds, TechnicalSEO, SeoBooster, SpeedBooster, HtmlSitemap, Automation, Admin
- Any controller/route file not related to Schema, Pricing, Home, Settings, Support, Feedback, Review, or Onboarding

---

## Documentation rules

- This is a single-feature app (Schema/Structured Data). The codebase contains many features but only Schema is active. Never reference inactive features in screen documentation.
- Pricing is Shopify-plan-dependent (base price + addon for Advanced/Plus). Always mention this when documenting pricing screens.
- AI features use both OpenAI and Anthropic Claude. Document as "AI" without specifying provider.

---

## Pattern shortcuts

- All auth is Shopify OAuth. Do not ask about auth per screen.
- All forms use CommonForm component from the boilerplate. Treat as standard.
- All tables use CommonTable component. Treat as standard.
- All UI uses Shopify Polaris components. Treat as standard.
- All routes are authenticated (Shopify session). No public routes except app proxy.
- Translation uses i18next with t("common.Key") pattern. Do not flag this.

---

## Custom checklist items

(none yet)

---

## Aggregation overrides

- PLANS.md should include the Shopify-plan-based pricing addon table
- PLANS.md should include credit allocations (AI tokens, market schemas, FAQ sets) per plan

---

## Other custom directives

- Currency display always USD with $ prefix, 2 decimals
- Screen titles match UI labels exactly (no rephrasing)
- When documenting plan-gated features, always state which plan unlocks the feature
