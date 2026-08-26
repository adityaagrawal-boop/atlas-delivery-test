# Markets Tab

[Market Schema](../README.md)

## What is this?

The primary tab showing all markets the merchant has added. Each market appears as a collapsible card containing three sections: Languages (read-only), Shipping Details (per-country table with edit), and Return Policy Details (per-country table with edit). At the top, a schema toggle card shows Product and ProductReview schema status with inline config modals.

## How this helps your business

This is where merchants manage the actual per-country shipping and return data that appears in Google Search results. Each market card represents a Shopify Market (which may contain multiple countries). The per-country tables let merchants fine-tune shipping rates, handling/transit times, and return policies for each country individually — or let unconfigured countries fall back to the Default Settings tab.

## What you see here

**Schema toggle card (top):**
Two rows showing the current status of dependent schemas:
- **AI product schema**: Live/Off badge, "Set up" or "Config" button → opens SchemaBase modal for Product
- **AI product review schema**: Live/Off badge, "Set up" or "Config" button → opens SchemaBase modal for ProductReview. Disabled with tooltip "Enable product Schema first" if Product is off.

**Market cards:**
One collapsible card per added market. Each card shows:

**Card header:**
- Market name (e.g., "International", "North America")
- Expand/collapse chevron
- Active (green) or Paused (warning) badge — Paused means the market exceeds the plan's limit
- Remove button (trash icon, destructive tone) — opens the remove confirmation popup

**Card sections (3 collapsible):**

1. **Languages** (read-only)
   - Columns: Language, URL
   - Shows languages configured in Shopify Markets for this market
   - "Default" badge on the default language
   - Empty message if no languages configured

2. **Shipping Details**
   - Columns: Country (with currency), Shipping currency, Rate, Handling, Transit, Actions
   - One row per country in the market
   - Edit button (pencil icon) per row → opens shipping edit popup
   - Rate shown as formatted number; handling/transit as "X–Y days"

3. **Return Policy Details**
   - Columns: Country (with currency), Returns to, Return type, Currency, Return Fees, Window, Actions
   - One row per country in the market
   - Edit button (pencil icon) per row → opens return policy edit popup
   - Falls back to default return policy if no per-country override exists

**Fallback info banner:**
Below the market cards: "Countries without their own configuration will automatically use the shipping and return details from the Default Settings tab."

**Empty state (no markets added):**
Shows empty state illustration with "No markets added yet" heading and "Add market" CTA button.

**Feature locked empty state (Free plan):**
Shows "Unlock multi-market schema" heading with PremiumButton upgrade prompt.

**Remove market confirmation popup:**
- Title: "Remove this market?"
- Subtitle: "Per-country shipping and return overrides for this market will be removed. Countries will fall back to the Default Settings."
- Primary action (destructive): "Remove" — immediately deletes the market and saves
- Secondary action: "Cancel"

## What you can do from here

### Expand/collapse a market card

- **What this does**: Shows or hides the three sections (Languages, Shipping, Returns)
- **When you click this**: Market name or chevron icon

### Expand/collapse a section

- **What this does**: Shows or hides a specific section within a market card
- **When you click this**: Section header (Languages, Shipping Details, Return Policy Details)

### Edit country shipping

- **What this does**: Opens the shipping edit popup for that country
- **When you click this**: Pencil icon on a shipping row
- **What happens after**: Save immediately persists via API; toast confirms

### Edit country return policy

- **What this does**: Opens the return policy edit popup for that country
- **When you click this**: Pencil icon on a return policy row
- **What happens after**: Save immediately persists via API; toast confirms

### Remove a market

- **What this does**: Deletes the market and all per-country overrides
- **When you click this**: Trash icon on the market card header
- **What happens after**: Immediate API save; toast "Market removed successfully"; countries fall back to defaults

### Configure Product / Review schema

- **What this does**: Opens SchemaBase modal for Product or ProductReview
- **When you click this**: "Set up" or "Config" on the schema toggle card rows

### Add market (from empty state)

- **What this does**: Opens the Add Market popup
- **When you click this**: "Add market" button in the empty state

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Market card expand | Collapsible button | Toggles market card sections |
| Section expand | Collapsible button | Toggles Languages/Shipping/Return within card |
| Edit shipping | Icon button (pencil) | Opens shipping edit popup |
| Edit return policy | Icon button (pencil) | Opens return policy edit popup |
| Remove market | Icon button (trash) | Opens remove confirmation |
| Product "Set up"/"Config" | Button | Opens Product SchemaBase modal |
| Review "Set up"/"Config" | Button (may be disabled) | Opens ProductReview SchemaBase modal |

## States

- **Feature locked**: Free plan. Empty state with PremiumButton.
- **No markets**: Empty state with "Add market" CTA.
- **Markets active**: Cards shown with Active badge and all sections.
- **Markets paused**: Cards beyond plan limit show "Paused" badge (warning tone).
- **Product disabled**: Review row disabled with tooltip. Shipping/return data still viewable.

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ (Free sees locked empty state)

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shipping edit popup | Configure country shipping | Inline modal (SchemaTable) |
| Return policy edit popup | Configure country return policy | Inline modal (SchemaTable) |
| Schema Config Popup | Product/Review config | SchemaBase modal |
| Pricing | Upgrade plan | /pricing (from locked state or limit banner) |

## How this connects to other parts of the app

- **MarketCard.jsx**: Renders each market as a collapsible card with three SchemaSectionCard instances.
- **SchemaSectionCard.jsx**: Generic collapsible section with IndexTable + edit modal via SchemaTable.
- **SchemaTable.jsx**: Reusable IndexTable + edit modal that renders shipping or return policy form fields.
- **SchemaToggleCard.jsx**: Shared between Markets tab and Default Settings tab. Shows Product + Review status.
