# Feature Comparison Table

[Pricing](../README.md)

## What is this?

A full feature-by-feature comparison table toggled via "Compare all features" on the pricing page. Each plan gets a column with its price, promo code input, and action buttons in the header. The body lists every feature grouped into collapsible categories, with check marks, dashes, or numeric values per plan.

## How this helps your business

When merchants are unsure which plan to choose, the card view's short bullet lists may not be enough. The comparison table shows every single feature side by side, removing guesswork. The per-plan promo code input also lives here, so merchants who arrive with a discount code can apply it and see the adjusted price before upgrading.

## What you see here

**Column headers (one per visible plan — SinglePlanHeading component):**

| Element | What it shows |
| ------- | ------------- |
| Special offer badge | Extended trial offer badge (if applicable) |
| Plan name | "Growth", "Pro", "Plus", "Ultimate" |
| Price | "$29.99/Month" with interval label |
| Discount display | Struck-through original price + discount percentage badge |
| Action buttons | Current plan: "Cancel plan" + "Buy credit". Other plans: "X Day free trial" or "Subscribe" |
| Get instant credit | Tooltip link to skip trial |
| Promo code input | CommonForm with text field + submit arrow button (hidden on current plan and Free) |
| Promo code feedback | "X% Discount applied" (green) or "Invalid code" (with alert icon) |
| Trial remaining | "X days trial left" badge with clock icon (current plan only) |

**First column:**
"Compare plans" label. Each row shows the feature name with optional "NEW" badge for recently released features.

**Feature rows (collapsible by category):**

| Category | Features |
| -------- | -------- |
| Access & credit | AI token, Homepage & reusable FAQs set limit, Market schema limit |
| Schema Optimizations | AI product schema, Local business, Organization, Breadcrumbs, Article, 38+ review app integration, AI product review, AI product merchant, FAQ, Recipe, Video, Market-based ship & return, FAQ bulk import, AI FAQ section in theme, Video section in theme, Homepage & reusable FAQs, Fix errors & duplicates, Done-for-you GSC error fixing, Rich result monitoring, Multilingual product schema |
| Unstoppable support | 24*7 support, Live chat, Email support |

**Cell values:**
- Green checkmark SVG = feature included
- Dash SVG = feature not included
- Numeric/text value = specific limit (e.g., "200K", "3", "Unlimited")

**Category rows** are clickable — chevron toggles expand/collapse the feature list under each category. All categories start expanded.

## What you can do from here

### Apply promo code

- **What this does**: Validates a discount code and applies it to the plan's price
- **Why you'd use this**: When you have a promo code from marketing, email, or a partner
- **When you click this**: Type the code into the promo field under a plan column and click the arrow button. If valid, the plan's price updates with a discount badge and "X% Discount applied" message. If invalid, shows "Invalid code" with an alert icon.
- **What this changes behind the scenes**: Updates the local plan price calculation. The code is sent to the server during upgrade to validate and attach to the Shopify charge.

### Start free trial / Subscribe

- **What this does**: Same as the card view — initiates Shopify billing
- **Why you'd use this**: After comparing features, upgrade directly from this view
- **When you click this**: Redirects to Shopify billing confirmation

### Cancel plan

- **What this does**: Opens the plan cancel flow
- **When you click this**: Opens the [Plan Cancel Popup](../plan-cancel-modal/README.md)

### Buy credit

- **What this does**: Opens the AI token purchase popup
- **When you click this**: Opens the [Buy Credit Popup](../buy-credit-modal/README.md)

### Expand / collapse feature category

- **What this does**: Toggles visibility of features within a category
- **Why you'd use this**: To focus on the feature categories you care about
- **When you click this**: Click the category row. Chevron rotates and child rows show/hide.

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Category row | Clickable row with chevron | Expands/collapses feature list within that category |
| Promo code input | Text field + arrow button | Validates and applies a discount code to a specific plan |

## States

- **Loading**: Skeleton page while plan data is fetched
- **All categories expanded**: Default state on load
- **Promo applied**: Discount badge + "Discount applied" text under the promo input
- **Invalid promo**: Alert icon + "Invalid code" text under the promo input
- **Current plan column**: Highlighted with `selectedPlanColumn` ID for CSS styling

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view. Promo code input hidden on the Free plan and the current active plan.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Card grid view | Visual plan cards | "Back to plans" link in page header |
| Shopify Billing | Approve subscription charge | External (Shopify admin) |
| Plan Cancel Popup | Multi-step cancel flow | [Plan Cancel Popup](../plan-cancel-modal/README.md) |
| Buy Credit Popup | Purchase AI tokens | [Buy Credit Popup](../buy-credit-modal/README.md) |

## How this connects to other parts of the app

- **Plan Cards**: Same plan data, different display format. Switching between views preserves all state (selected plan, promo codes, trial days).
- **CommonPricing.mock.jsx**: The `pricingPlanFeatureList` array defines all feature rows and their per-plan keys. Adding a new feature to the comparison table requires adding it to this mock.

## Common questions about this screen

**Q: Why can't I enter a promo code on some plans?**
A: The promo code input is hidden on the Free plan (no billing) and on your current active plan (already subscribed). Switch to a different billing interval to see plans where promo codes can be applied.

**Q: A feature shows a dash but I thought my plan included it?**
A: The table shows the default plan features. Some features may be enabled via your specific subscription configuration (e.g., legacy plans). Check your actual access in the relevant feature screen.
