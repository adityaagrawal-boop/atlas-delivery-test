# Pricing

## What is this?

The subscription management page. Merchants come here to compare plans, upgrade or downgrade, cancel their subscription, apply promo codes, and purchase additional AI token credits. The page has two view modes: a card grid (default) and a full feature comparison table.

## How this helps your business

This is the revenue engine of the app. Every paid conversion flows through this page. The billing interval toggle (monthly vs. annually) lets merchants choose their commitment level, with annual plans showing a 30%+ discount to incentivize longer-term subscriptions. When a merchant tries to cancel or downgrade, multi-step retention flows present schema loss previews, discount offers, and trial extensions — all designed to minimize churn. Since "too costly" is the #1 uninstall reason, the retention mechanics on this page directly protect recurring revenue.

## What you see here

**Page header:**
- Title: "Pricing"
- Billing interval toggle: "Billed monthly" / "Billed annually" segmented button with discount badges
- "Compare all features" link (switches to comparison table view)

**Grace period banner** (conditional):
When a merchant has downgraded to Free but still has access to their previous plan's features, a banner shows which plan's features they retain and until when.

**Card grid view** (default):
Horizontal row of plan cards (Free, Growth, Pro, Plus, Ultimate). Each card shows gradient header, plan name, tagline, price, original price with discount badge, feature bullets, and CTA button. See [Plan Cards](./plan-cards/README.md).

**Comparison table view** (toggled):
Full feature comparison across all visible plans with collapsible feature categories. See [Comparison Table](./comparison-table/README.md).

**Below the plans:**
- Client reviews section (social proof, hidden on mobile)
- "Learn more" footer link to pricing help article

## What you can do from here

### Start a free trial or subscribe

- **What this does**: Initiates a Shopify billing approval flow for the selected plan
- **Why you'd use this**: To upgrade from Free to a paid plan or switch plans
- **When you click this**: The button label shows trial days remaining (e.g., "14 Day free trial") or "Subscribe" if trial is exhausted. Redirects to Shopify's billing confirmation page.
- **What this changes behind the scenes**: Creates a Shopify recurring charge. On return, the app activates the plan and updates feature access.
- **Business value**: Core conversion action

### Cancel plan

- **What this does**: Opens the multi-step cancellation flow
- **Why you'd use this**: To cancel your current paid subscription
- **When you click this**: Opens the [Plan Cancel Popup](./plan-cancel-modal/README.md) with schema loss warning, cancel reason form, and optional retention offers
- **Business value**: Retention flow reduces involuntary churn

### Buy more AI credits

- **What this does**: Opens a one-time token purchase popup
- **Why you'd use this**: When you've used all your monthly AI tokens and need more before the next billing cycle
- **When you click this**: Opens the [Buy Credit Popup](./buy-credit-modal/README.md) with a token amount form and calculated price
- **Business value**: Incremental revenue from power users

### Switch billing interval

- **What this does**: Toggles between monthly and annual plan views
- **Why you'd use this**: To compare monthly vs. annual pricing
- **When you click this**: The segmented button filters visible plans. Annual plans show per-month price with the full annual price context.

### Compare all features

- **What this does**: Switches from card grid to the full feature comparison table
- **Why you'd use this**: To see exactly which features are included in each plan before deciding
- **When you click this**: The card grid is replaced by the [Comparison Table](./comparison-table/README.md). A "Back to plans" link returns to cards.

### Get instant credit (skip trial)

- **What this does**: Subscribes immediately without a trial period
- **Why you'd use this**: To get AI tokens and premium features right away instead of waiting through a trial
- **When you click this**: Tooltip explains the skip-trial option. Clicking initiates the Shopify billing flow with zero trial days.

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Billed monthly / Billed annually | Segmented button | Filters which plan variants are visible (monthly vs. yearly) |
| Compare all features / Back to plans | Plain link toggle | Switches between card grid view and comparison table view |

## States

- **Loading state**: Skeleton page while fetching plan data from the server
- **Plan data loaded**: Cards or table rendered with current plan highlighted
- **Grace period**: Banner shown when merchant has downgraded but retains previous plan access until billing cycle ends
- **No trial remaining**: Trial buttons change to "Subscribe" (no trial days shown)
- **Special offer active**: Plans with manual offer trial days show extended trial badge

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view. Actions are contextual — Free plan merchants see upgrade buttons, paid plan merchants see cancel/buy-credit buttons on their current plan.
- **Conditions**: Accessible from the navigation menu. Also reachable via PremiumButton redirects from plan-gated features throughout the app.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shopify Billing | Approve subscription charge | External (Shopify admin) |
| Settings (Credits tab) | View credit balances | [Settings](/settings?tabindex=1) |

## How this connects to other parts of the app

- **PremiumButton (across all screens)**: Plan-gated features redirect merchants here when they need to upgrade
- **PricingGate**: A non-dismissible modal version of this page, shown inline when merchants access gated features without navigating away
- **OnboardingPricing**: During first-run onboarding, a separate component auto-activates a free trial for new merchants — not part of this page
- **Settings (Credits tab)**: After purchasing credits, the merchant is directed to Settings to verify their balance
- **Slack notifications**: Every upgrade, downgrade, cancel, and trial extension sends a message to the internal Slack pricing channel for monitoring

## Common questions about this screen

**Q: Why does my price show higher than the listed price?**
A: Pricing adjusts based on your Shopify plan. Advanced Shopify stores pay a per-tier addon ($5–$50), and Shopify Plus stores pay a higher addon ($10–$100). The price shown on the card is your actual price including the addon.

**Q: What happens to my data if I cancel?**
A: Your schemas, FAQs, and configurations are preserved for 30 days after cancellation. Resubscribe within that window and everything is restored. After 30 days, data is deleted permanently.

**Q: Can I switch from monthly to annual mid-subscription?**
A: Yes. Select the annual plan from the "Billed annually" view and start a new subscription. Your current monthly plan will be replaced.

**Q: What is "Get instant credit"?**
A: It lets you skip the free trial period and subscribe immediately, so you receive your AI tokens and full feature access right away instead of waiting for the trial to end.
