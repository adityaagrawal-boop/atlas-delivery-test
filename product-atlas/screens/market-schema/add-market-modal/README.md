# Add Market Popup

[Market Schema](../README.md)

## What is this?

A modal for adding Shopify Markets to the market schema configuration. It shows a multi-select choice list of available markets (those not already added), with plan-aware limit enforcement. When markets are added, the app fetches shipping rates from Shopify for the new countries and stages the changes (SaveBar confirms).

## How this helps your business

This is the entry point for configuring market-specific structured data. Merchants pick which Shopify Markets they want to activate schema for. The plan-aware limit system ensures merchants understand their allocation and see a clear upgrade path when they need more markets.

## What you see here

**Modal title:** "Add market"

**Limit/lock banners (conditional):**
- **Feature locked (Free plan)**: Info banner: "Upgrade to Growth or higher to configure schema for specific markets and countries."
- **Limit reached**: Warning banner with tier-specific upsell messaging:
  - Plus plan: "Upgrade to Ultimate for unlimited markets."
  - Pro plan: "Upgrade to Plus for 5 markets or Ultimate for unlimited markets."
  - Growth plan: "Upgrade to Pro for 2 markets, Plus for 5 markets, or Ultimate for unlimited markets."
- **Under limit**: Info banner: "You can add up to [remaining] more on your current plan."
- **Exceeds limit (too many selected)**: Critical banner: "You can only add [remaining] more on your current plan. Deselect [excess] to continue."

**Market choice list (CommonForm):**
- Multi-select checkboxes
- Each option: "[Market name] ([X] countries)" — e.g., "International (15 countries)"
- Only shows markets not already added
- If all markets already added: "All markets have been added." text

**Modal footer:**
- Primary action: "Add" — submits selection. Disabled when nothing selected or selection exceeds limit.
  - If feature locked: PremiumButton upgrade prompt (shows pricing modal for Growth+)
  - If limit reached: PremiumButton upgrade prompt (shows pricing modal for next tier up)
- Secondary action: "Cancel" — closes popup

**After adding:**
- App calls `POST /market-setting/sync-shipping` for the newly added country codes
- Changes are **staged** — SaveBar appears on the main page for confirmation
- Only newly-added codes are synced; existing per-country entries are preserved

## What you can do from here

### Select markets

- **What this does**: Checks/unchecks markets in the choice list
- **Why you'd use this**: To choose which markets to add
- **When you click this**: Checkbox next to each market name

### Add

- **What this does**: Adds the selected markets, fetches their shipping data, stages changes
- **When you click this**: "Add" button in the modal footer
- **Disabled when**: Nothing selected, or selection exceeds remaining plan slots

### Upgrade (when locked or at limit)

- **What this does**: Opens the pricing modal to upgrade for more markets
- **When you click this**: "Add" button (which is a PremiumButton in locked/limited state)

### Cancel

- **What this does**: Closes the popup without adding
- **When you click this**: "Cancel" button

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Market checkboxes | ChoiceList (multi-select) | Select markets to add |
| Add | Button (primary) or PremiumButton | Submits selection or shows upgrade |
| Cancel | Button (secondary) | Closes popup |

## States

- **Feature locked (Free)**: Banner explains upgrade needed. Add button is PremiumButton.
- **Limit reached**: Warning banner with tier-specific upsell. Add button is PremiumButton.
- **Under limit**: Info banner showing remaining slots. Add button enabled when selections valid.
- **Over-selected**: Critical banner. Add button disabled until merchant deselects excess.
- **All markets added**: "All markets have been added." text, no choice list.
- **Nothing selected**: Add button disabled.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can open the popup. Free sees feature-locked state. Growth+ can add markets up to their limit.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Pricing | Upgrade for more markets | /pricing (via PremiumButton) |

## How this connects to other parts of the app

- **Shopify Markets**: The available markets list is fetched from `GET /market-setting/markets` and reflects the merchant's Shopify Markets configuration.
- **Sync shipping**: After adding markets, `POST /market-setting/sync-shipping` fetches Shopify's latest shipping rates for the new countries.
- **SaveBar**: Changes are staged, not saved immediately. The merchant must confirm with Save on the main page.
- **Plan limits**: Growth=1, Pro=2, Plus=5, Ultimate=unlimited. The upgrade tier in the banner is computed per-plan.
