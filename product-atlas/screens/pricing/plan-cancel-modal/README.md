# Plan Cancel Popup

[Pricing](../README.md)

## What is this?

A multi-step modal that walks a merchant through cancelling their subscription. The flow is designed for retention: it shows what the merchant will lose, asks why they're leaving, optionally offers a trial extension, and presents a final risk summary before the irreversible cancel action. The number of steps varies: 2 steps for paid merchants (reason → confirm), 3 steps for trial merchants in their last 2 days who haven't already extended (reason → trial extension → confirm).

## How this helps your business

This is the most important churn defense in the app. Every cancelled subscription passes through this flow. The step-by-step approach gives multiple retention opportunities: the schema loss SERP preview shows concrete visual proof of what disappears, the cancel reason form helps you understand why merchants leave, the trial extension offer gives schema more time to prove value (Google needs 2-4 weeks to index), and the retention discount (20% monthly / 50% yearly) offers an immediate financial incentive to stay. Each step also sends a Slack notification so the team can intervene if needed.

## What you see here

**Modal header:**
- Back arrow (steps 2+)
- Step title (varies by step and trial/paid status)
- Progress indicator: 2 or 3 horizontal pill segments showing current step

### Step 1: Cancel reason + Schema loss warning

**Schema loss section (top):**
- Critical-tone banner: "Cancelling your plan disables the rich results you've built in Google" (paid) or "Cancelling disables your schema and your rich results in Google" (trial)
- Detailed paragraph explaining 2-4 week re-indexing cost
- Retention CTAs: "Start live chat", "Schedule a demo call", "Visit help center"
- SERP preview: Before/After comparison showing a product listing with schema (stars, price, availability) vs. without schema (plain blue link). Uses the merchant's own product data fetched via GraphQL.

**Cancel reason form (below):**
- CommonForm with radio button group
- Reasons: No longer needed, Doesn't work as expected, Cost concerns, Technical issues, Found alternative, Too complex, Lacks features, Poor customer support, Business closure, Temporary pause, Performance issues, Other
- Optional text field for additional details
- Validation: must select a reason before proceeding

**Footer actions:**
- Primary: "Keep my plan" (closes modal)
- Secondary: "Continue to cancel" (validates reason, goes to next step)

### Step 2 (conditional): Trial extension offer

Only shown when the merchant is on an active trial with ≤2 days remaining AND hasn't already used their one-time extension.

- Info banner explaining why extension helps: "Schema takes 2-4 weeks for Google and AI engines to fully index"
- "Extend Trial - One Time Offer" badge
- Confetti explosion animation
- "You've been granted 7 days extra free trial!" headline
- Explanation: clicking "Extend Trial" cancels the current plan and creates a new one with the extended trial
- Benefits list: full access, cancel anytime, priority support
- Inline actions: "Continue to cancel" / "Extend 7-day Free Trial"
- No modal footer actions (buttons are inline)

### Step 3 (or Step 2 for non-trial): Confirm cancellation

- Critical-tone banner: "Here's what happens if you cancel"
- 6 risk rows, each with icon + bold headline + detailed explanation:
  1. Lose 35%+ CTR on every product page (rich snippets → plain blue links)
  2. Disappear from AI search (ChatGPT, Perplexity, Google AI Overviews)
  3. Star ratings, prices, trust signals vanish (mobile shoppers scroll past)
  4. Exit voice & shopping search (Google Shopping, Alexa, Pinterest)
  5. Competitors take your spots immediately
  6. Coming back costs weeks of lost traffic (30-day data retention, 2-4 week re-index)

**Footer actions:**
- Primary: "Keep my plan & protect my SEO" (closes modal)
- Secondary (destructive): "Cancel plan" (executes cancellation)

## What you can do from here

### Keep my plan

- **What this does**: Closes the modal without cancelling
- **Why you'd use this**: Changed your mind after seeing the risks
- **When you click this**: Modal closes, subscription unchanged

### Continue to cancel

- **What this does**: Advances to the next step after submitting cancel reason
- **Why you'd use this**: To proceed with cancellation
- **When you click this**: Validates that a cancel reason is selected. If not, shows "Please Select One Option" error. If valid, advances to step 2 or 3.

### Start live chat

- **What this does**: Opens the Crisp chat widget
- **Why you'd use this**: To get help with the issue causing you to cancel
- **When you click this**: Closes the cancel modal and opens the support chat

### Schedule a demo call

- **What this does**: Opens the Cal.com booking page
- **Why you'd use this**: To get a walkthrough or help resolving your concern

### Extend trial (conditional)

- **What this does**: Cancels the current plan and creates a new one with 7 additional trial days
- **Why you'd use this**: To give schema more time to show results in Google
- **When you click this**: Closes the modal, initiates the plan change via Shopify billing with a special trial extension code, sends Slack notification
- **Conditions**: One-time offer. Only available on active trial with ≤2 days remaining.

### Upgrade with discount

- **What this does**: Applies a lifetime discount (20% monthly / 50% yearly) and re-subscribes
- **Why you'd use this**: If cost was your concern, the discount makes the plan more affordable
- **When you click this**: Closes the modal, initiates Shopify billing with the discounted price, sends Slack notification with cancel reason and discount details

### Cancel plan (final)

- **What this does**: Cancels the subscription
- **Why you'd use this**: After reviewing all risks, you still want to cancel
- **When you click this**: Sends cancel request to server with reason + optional message, shows "Plan cancelled successfully" toast, refreshes plan data, sends Slack notification

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Cancel reason | Radio button group (CommonForm) | Selects the reason for cancellation — required before proceeding |
| Additional details | Text field | Optional free-text elaboration on the cancel reason |
| Step progress pills | Visual indicator | Shows current step out of total (2 or 3 segments) |

## States

- **Step 1 with trial context**: Title says "Cancel your trial?" and schema loss copy is trial-framed
- **Step 1 with paid context**: Title says "Cancel [Plan Name]?" and copy is loss-framed
- **Reason validation error**: Inline error "Please Select One Option" below the form
- **SERP preview loading**: Preview data fetched lazily when modal opens; may show brief load state
- **Trial extension eligible**: 3-step flow (reason → extend → confirm)
- **Trial extension ineligible**: 2-step flow (reason → confirm)

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth, Pro, Plus, Ultimate (only paid plans can cancel)
- **Conditions**: Only accessible from the "Cancel plan" button on the current plan card or table heading

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Crisp chat | Live support | Opens chat widget |
| Cal.com | Demo booking | External (Cal.com) |
| Help center | Support articles | External (Customerly) |
| Shopify Billing | Approve discounted re-subscription | External (Shopify admin) |

## How this connects to other parts of the app

- **Plan Cards / Comparison Table**: The "Cancel plan" button on the current plan triggers this modal
- **Downgrade Offer Popup**: Separate retention flow for downgrades — this modal handles cancellations only
- **Slack pricing channel**: Every action (keep, extend, discount upgrade, cancel) sends a notification for team monitoring
- **SERP Preview (BreadcrumbListPreview)**: Reuses the schema preview component from the Schema Markup screen to show the before/after comparison

## Common questions about this screen

**Q: Can I extend my trial more than once?**
A: No. The trial extension is a one-time offer available only in the last 2 days of your trial.

**Q: What discount do I get if I stay?**
A: 20% lifetime discount on monthly plans, 50% lifetime discount on annual plans. The discount is applied to your current plan and persists for all future billing cycles.

**Q: Will I lose my data immediately after cancelling?**
A: No. Your schemas, FAQs, and configurations are preserved for 30 days. Resubscribe within that window and everything is restored.
