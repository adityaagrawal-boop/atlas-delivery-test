# Market Schema

## What is this?

The configuration screen for market-based shipping and return policy structured data. Merchants add Shopify Markets, then configure per-country shipping rates (cost, currency, handling time, transit time) and return policies (return window, refund type, return method, fees) that Google displays in search results. The screen has two tabs: Markets (per-market cards with per-country detail tables) and Default Settings (fallback policies for countries without specific configuration).

## How this helps your business

International stores compete on trust. When a shopper in Germany sees "Free shipping, 3-5 days delivery, 30-day returns" directly in Google Search, they're more likely to click. Market-based schema lets merchants show country-specific shipping and return details as structured data, giving Google the information it needs to display these details in product rich results. Without this, Google shows generic or no shipping/return info.

## What you see here

**Page header:**
- Title: "Market-based ship & return"
- Primary action: "Add market" button (opens [Add Market Popup](./add-market-modal/README.md))
- Secondary action: "Sync shipping rates" button (opens sync confirmation popup)
- Title metadata badge: market usage count (e.g., "2/5 markets used") — only on Markets tab

**Market limit banner (Markets tab only):**
When the merchant has a plan with a finite market limit (not Ultimate), a banner shows:
- Current usage vs. limit (e.g., "2/5 markets used")
- Tone: info (under limit), warning (at or over limit)
- "Upgrade Plan" or "View Plans" button → /pricing

**Tabs (2):**

1. **Markets** - [Markets Tab](./markets-tab/README.md): per-market cards with shipping/return tables
2. **Default Settings** - [Default Settings Tab](./default-settings-tab/README.md): fallback policies

**Sync shipping rates popup:**
When you click "Sync shipping rates" in the page header:
- Title: "Sync shipping rates"
- Explains what sync does (3 bullet points):
  - Existing overrides will be replaced with latest rates
  - Countries without overrides continue using defaults
  - Changes are staged — confirm with Save in the top bar
- Primary action: "Sync now" — fetches latest Shopify shipping rates for all added countries
- If no markets added: shows "Please add a market first" message, no sync button
- Changes are **staged** (not saved immediately) — the Shopify SaveBar appears for confirmation

**Shipping edit popup (inline via SchemaTable):**
When you click the edit icon on a shipping row in any market card:
- Title: "Edit Shipping — [Country name] ([code])"
- CommonForm with fields:
  - Shipping charge (number, required, min 0)
  - Shipping currency (searchable select, required — options limited to market currency + store currency)
  - Handling time: min days + max days (numbers, required, min 1)
  - Transit time: min days + max days (numbers, required, min 1)
- Save immediately updates the country's shipping data

**Return policy edit popup (inline via SchemaTable):**
When you click the edit icon on a return policy row:
- Title: "Edit Return Policy — [Country name] ([code])"
- CommonForm with conditional fields:
  - Applicable country (select, pre-set to the row's country)
  - Returns ship to (searchable select from location countries, required)
  - Return policy type (select: No returns / Unlimited window / Limited window)
  - Refund type (select: Exchange / Full / Store Credit — hidden when "No returns")
  - Return method (select: By mail / At kiosk / In store — hidden when "No returns")
  - Return window in days (number — only shown for "Limited window")
  - Return fees (select: Free / Paid / Customer responsibility — hidden when "No returns")
  - Return fee amount + currency (number + searchable select — only shown when fees = "Paid")
- When "No returns" is selected, the `fees` field auto-sets to "free" and conditional fields hide
- Save immediately updates the country's return policy

**Save bar (Shopify):**
The SaveBar appears when:
- Markets are added via Add Market (staged, not saved until Save)
- Shipping rates are synced (staged, not saved until Save)
- A shipping/return edit modal has unsaved changes
Discard reverts to the original state before any staged changes.

## What you can do from here

### Add market

- **What this does**: Opens the [Add Market Popup](./add-market-modal/README.md)
- **Why you'd use this**: To configure schema for a new Shopify Market
- **When you click this**: "Add market" button in the page header

### Sync shipping rates

- **What this does**: Re-fetches shipping rates from Shopify for all added countries
- **Why you'd use this**: After updating shipping rates in Shopify admin
- **When you click this**: "Sync shipping rates" in the page header secondary actions. Only on Markets tab.

### Edit country shipping

- **What this does**: Opens the shipping edit popup for a specific country
- **Why you'd use this**: To manually set or adjust shipping rate, currency, handling, and transit times
- **When you click this**: Edit icon on a shipping row in any market card

### Edit country return policy

- **What this does**: Opens the return policy edit popup for a specific country
- **Why you'd use this**: To configure return window, fees, method, and refund type for a country
- **When you click this**: Edit icon on a return policy row in any market card

### Remove a market

- **What this does**: Removes the market and all its per-country overrides (countries fall back to defaults)
- **Why you'd use this**: To stop showing market-specific schema for this market's countries
- **When you click this**: Delete icon on a market card header. Opens destructive confirmation.

### Configure Product / Review schema

- **What this does**: Opens the SchemaBase config modal for Product or ProductReview schema
- **Why you'd use this**: Market schema depends on Product schema being enabled
- **When you click this**: "Set up" or "Config" button on the Product/Review rows in the schema toggle card

### Switch tab

- **What this does**: Switches between Markets and Default Settings tabs
- **When you click this**: Tab labels

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Tabs | Tabs (2) | Switches between Markets and Default Settings |
| Add market | Button (primary) | Opens Add Market popup |
| Sync shipping rates | Button (secondary) | Opens sync confirmation popup |
| Market card expand/collapse | Collapsible button | Toggles market card sections |
| Section expand/collapse | Collapsible button | Toggles Languages/Shipping/Return sections within a card |
| Edit shipping | Icon button (pencil) | Opens shipping edit popup for a country |
| Edit return policy | Icon button (pencil) | Opens return policy edit popup for a country |
| Remove market | Icon button (trash, destructive) | Opens remove market confirmation |
| Save (SaveBar) | Shopify SaveBar | Commits staged changes |
| Discard (SaveBar) | Shopify SaveBar | Reverts staged changes |

## States

- **Feature locked (Free plan)**: `marketSchema` feature not available. Markets tab shows empty state with PremiumButton to unlock. Add Market popup shows upgrade banner.
- **No markets added**: Markets tab shows empty state with "Add market" CTA.
- **Markets added, under limit**: Market cards shown with Active badge. Limit banner shows remaining slots.
- **At limit**: Limit banner changes to warning tone. "Add market" button in popup shows PremiumButton upgrade with tier-specific messaging.
- **Over limit**: Markets beyond the limit show "Paused" badge (warning tone). Limit banner shows inactive count.
- **Staged changes pending**: SaveBar visible. Navigation triggers leave-confirmation dialog. Edit actions blocked until Save/Discard.
- **Product schema disabled**: Product Review row disabled with "Enable product Schema first" tooltip. ProductMerchant config button disabled on Default Settings tab.
- **Tab URL persistence**: Selected tab persisted in `?tabindex=N`.

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ can use (1 market). Pro (2 markets), Plus (5), Ultimate (unlimited). Free merchants see the screen but can't add markets.
- **Plan limits**: Growth=1, Pro=2, Plus=5, Ultimate=unlimited (10000)

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Add Market Popup | Select and add Shopify Markets | [Add Market Popup](./add-market-modal/README.md) |
| Schema Config Popup | Configure Product/Review/ProductMerchant | SchemaBase modal (inline) |
| Pricing | Upgrade for more markets | /pricing |

## How this connects to other parts of the app

- **ProductMerchant schema**: The Default Settings tab's shipping/return data comes from the ProductMerchant schema configuration. The SchemaBase modal for ProductMerchant is opened from this screen.
- **Product schema**: Must be enabled before ProductReview and ProductMerchant can be configured. Dependency is enforced with disabled buttons and tooltips.
- **Shopify Markets**: Market list and shipping rates are fetched from Shopify via `/market-setting/markets` and `/market-setting/sync-shipping`. The app reads Shopify's market configuration.
- **Private metafield**: All market settings (per-country shipping/return, market groups) are stored in a single private metafield (`privateMetafield.value`). Changes save via `POST /private-metafield/post`.
- **Dashboard schema status**: The "Market-based ship & return" row under "Market-based schema" links to this screen.

## Common questions about this screen

**Q: What happens to countries I don't configure individually?**
A: They use the Default Settings. The default shipping and return policies apply to any country that doesn't have its own override in the Markets tab.

**Q: Why does syncing stage changes instead of saving immediately?**
A: Sync replaces existing per-country overrides with Shopify's latest rates. The staging step (SaveBar) lets you review changes before committing, preventing accidental data loss.

**Q: What does "Paused" mean on a market card?**
A: Your plan's market limit has been exceeded. Markets beyond your limit are paused and their schema data is not active. Upgrade your plan to reactivate them.

**Q: Why can't I configure ProductMerchant on the Default Settings tab?**
A: ProductMerchant depends on Product schema being enabled. Enable Product schema first (via the "Set up" button on the Product row), then ProductMerchant becomes available.
