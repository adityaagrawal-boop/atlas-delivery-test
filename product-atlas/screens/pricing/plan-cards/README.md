# Plan Cards

[Pricing](../README.md)

## What is this?

The default view of the pricing page: a horizontal grid of plan cards. Each card represents one plan tier (Free, Growth, Pro, Plus, Ultimate) with its price, feature highlights, and action button. The merchant's current plan is visually elevated with a thicker border, accent background, and a "Current" corner ribbon. The best upgrade option shows a "Most Popular" ribbon.

## How this helps your business

This is where most plan conversions happen. The card layout lets merchants scan all options at a glance: gradient-colored headers create visual hierarchy from lowest to highest tier, feature bullets highlight what each plan unlocks, and the CTA button is always visible. Discount badges and crossed-out original prices create urgency. The "Most Popular" badge nudges merchants toward the recommended upgrade without being pushy.

## What you see here

**Per card (one for each visible plan):**

| Element | What it shows |
| ------- | ------------- |
| Corner ribbon | "Current" (accent gradient) on active plan, "Most Popular" (pink-purple gradient) on recommended upgrade |
| Gradient header | Plan name + one-line tagline (e.g., "All schemas + reviews & merchants") |
| Price block | Big discounted price with interval label (e.g., "$29.99/Month"), struck-through original price + discount badge if applicable |
| Feature bullets | Plan-specific highlights with bold token values (e.g., "**200K** AI tokens", "**3** reusable FAQ sets"). Free plan omits the "Everything in X, plus:" line. |
| Trial remaining indicator | Yellow banner with clock icon showing "X days trial left" (only on current plan during active trial) |
| CTA button | "14 Day free trial" / "Subscribe" / "Cancel plan" + "Buy credit" (depends on plan state) |
| Get instant credit | Tooltip link to skip trial and subscribe immediately (non-current recurring plans) |

**Card layout:**
- Responsive CSS grid: `repeat(auto-fit, minmax(200px, 1fr))`
- All cards stretch to equal height so feature lists and CTAs align across the row
- Current plan card has stronger box shadow and accent-tinted background

**Plan visibility:**
- Monthly plans show when "Billed monthly" is active; annual plans show when "Billed annually" is active
- The Exclusive (Premium100) plan card only appears if the merchant is currently on that legacy plan
- Free plan card never shows a CTA button — the "Current" ribbon is sufficient

## What you can do from here

### Start free trial

- **What this does**: Initiates a Shopify billing flow for the selected plan with trial days
- **Why you'd use this**: To try a paid plan before committing
- **When you click this**: Button label shows remaining trial days (e.g., "14 Day free trial") or a special offer label (e.g., "6 month free trial"). For plans with a manual offer (`upgradeManual` flag), clicking opens the free trial offer popup first. Otherwise, redirects directly to Shopify billing.
- **What this changes behind the scenes**: Creates a Shopify recurring charge with trial period. On return from Shopify, the app activates the plan.
- **Business value**: Low-friction entry to paid plans

### Free trial offer popup

- **What this does**: A modal confirming a special extended trial offer (for plans with `offerTrialDays > 0` and `upgradeManual`)
- **Why you'd use this**: Automatically triggered for eligible plans — no manual decision needed
- **When you click this**: Modal shows "Exclusive Limited-Time Offer" with 3 benefits (no Shopify plan upgrade required, no charges during trial, auto-cancellation). Primary action: "Get X days free trial." Sends a Slack notification to the pricing channel.
- **What this changes behind the scenes**: Activates the plan manually (not through Shopify billing) with the extended trial period.

### Cancel plan

- **What this does**: Opens the plan cancellation flow
- **Why you'd use this**: To cancel your current paid subscription
- **When you click this**: Opens the [Plan Cancel Popup](../plan-cancel-modal/README.md)

### Buy credit

- **What this does**: Opens the AI token purchase popup
- **Why you'd use this**: To buy additional AI tokens mid-billing-cycle
- **When you click this**: Opens the [Buy Credit Popup](../buy-credit-modal/README.md)
- **Conditions**: Only visible on the current plan card for annual plans or legacy Premium100 plan, and only if `showBuyCreditButton` is enabled in the merchant profile

### Get instant credit (skip trial)

- **What this does**: Subscribes to the plan immediately with zero trial days
- **Why you'd use this**: To receive AI tokens and premium access right away instead of waiting through the trial
- **When you click this**: Tooltip explains the benefit. Clicking initiates the Shopify billing flow with `skipTrial=true`.

## Controls on this screen

No toggles or inputs on the cards themselves. The billing interval toggle and view switcher are on the parent pricing page.

## States

- **Loading**: Skeleton page while plan data is fetched
- **Current plan highlighted**: Thicker border, accent background, "Current" ribbon, elevated shadow
- **Trial active**: Yellow "X days trial left" indicator with clock icon on the current plan card
- **Discount active**: Struck-through original price with discount percentage badge
- **Special offer**: Extended trial badge on eligible non-current plans

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans visible. CTAs are contextual: Free plan shows no button, current paid plan shows Cancel + Buy Credit, other plans show trial/subscribe button.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shopify Billing | Approve subscription charge | External (Shopify admin) |
| Plan Cancel Popup | Multi-step cancel flow | [Plan Cancel Popup](../plan-cancel-modal/README.md) |
| Buy Credit Popup | Purchase AI tokens | [Buy Credit Popup](../buy-credit-modal/README.md) |

## How this connects to other parts of the app

- **Comparison Table**: Same plan data, different display format. Both views share the same state (plan selection, promo codes, trial days).
- **Plan Cancel Popup**: Opened from the "Cancel plan" button on the current plan card
- **Buy Credit Popup**: Opened from the "Buy credit" button on the current plan card

## Common questions about this screen

**Q: Why don't I see all 5 plans?**
A: Only plans matching the current billing interval (monthly or annually) are shown. Toggle the billing interval to see the other set. The Exclusive plan only appears if you're currently on it.

**Q: Why is the "Most Popular" badge on a different plan than I expected?**
A: The badge only shows on plans that are a genuine upgrade from your current plan. If you're already on Pro, the badge won't appear on Growth — it shows on Plus or Ultimate instead.
