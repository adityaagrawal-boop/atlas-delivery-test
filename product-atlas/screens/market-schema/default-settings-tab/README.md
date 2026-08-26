# Default Settings Tab

[Market Schema](../README.md)

## What is this?

The fallback configuration tab. It shows the default shipping and return policy values that apply to any country without its own per-country override in the Markets tab. The tab displays a read-only summary of the current default shipping details and return policy, plus an inline SchemaBase modal to configure the ProductMerchant schema (which controls these defaults).

## How this helps your business

Not every country needs custom shipping and return data. The Default Settings provide a baseline that applies globally unless overridden. This means merchants only need to configure exceptions per-country — the rest automatically gets sensible defaults. The tab also serves as the entry point for enabling ProductMerchant schema, which is required for any shipping/return structured data to appear.

## What you see here

**Header:**
- "Default Settings" heading with "Fallback for all markets" subtitle

**Schema toggle card:**
Same as the Markets tab — two rows showing Product and ProductReview schema status with "Set up" or "Config" buttons that open SchemaBase modals.

**ProductMerchant schema card (collapsible):**
- Icon with Live/Off status chip (same visual pattern as Dashboard schema status)
- Title: "AI product merchant schema (Default)"
- Subtitle: "Shipping & return policies"
- "Set up" (primary, when Off) or "Config" (default, when Live) button → opens SchemaBase modal for ProductMerchant
- Disabled with "Enable product Schema first" tooltip if Product schema is off

**Collapsed sections within the card:**

1. **Shipping Details** (read-only)
   - Columns: Shipping destination, Currency, Rate, Handling, Transit
   - Single row showing the default shipping configuration
   - No edit button (read-only — configure via SchemaBase modal)

2. **Return Policy Details** (read-only)
   - Columns: Applicable to, Returns to, Return type, Currency, Return Fees, Window
   - Single row showing the default return policy
   - "Applicable to" shows the countries list or "All other markets"
   - No edit button (read-only)

**Info banner:**
"These shipping and return policies will apply to all markets that don't have their own specific configuration in the Markets tab."

## What you can do from here

### Configure ProductMerchant schema

- **What this does**: Opens the SchemaBase config modal for ProductMerchant
- **Why you'd use this**: To set up or modify the default shipping and return policy data
- **When you click this**: "Set up" or "Config" button on the ProductMerchant card
- **Disabled when**: Product schema is not enabled

### Configure Product / Review schema

- **What this does**: Opens SchemaBase modal for Product or ProductReview
- **Why you'd use this**: Product must be enabled before ProductMerchant can be configured
- **When you click this**: "Set up" or "Config" on the schema toggle card rows

### Expand/collapse ProductMerchant card

- **What this does**: Shows or hides the shipping and return policy detail tables
- **When you click this**: Card header or chevron icon

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| ProductMerchant expand | Collapsible button | Toggles shipping/return tables |
| "Set up"/"Config" (ProductMerchant) | Button | Opens SchemaBase modal for ProductMerchant |
| Product "Set up"/"Config" | Button | Opens Product SchemaBase modal |
| Review "Set up"/"Config" | Button (may be disabled) | Opens ProductReview SchemaBase modal |

## States

- **ProductMerchant enabled**: Card shows "Live" chip, "Config" button, shipping/return data populated.
- **ProductMerchant disabled**: Card shows "Off" chip, "Set up" (primary) button. Shipping/return show "—" for unconfigured values.
- **Product schema disabled**: ProductMerchant "Set up" button disabled with tooltip. ProductReview also disabled.
- **Default collapsed/expanded**: ProductMerchant card defaults to expanded.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view. Configuring ProductMerchant requires Growth+ (plan-gated by SchemaBase modal).

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Schema Config Popup | ProductMerchant / Product / Review config | SchemaBase modal (inline) |

## How this connects to other parts of the app

- **Markets tab**: Countries without per-country overrides use the default settings shown here.
- **SchemaBase**: The ProductMerchant config modal is the same component used on /schema-markup and the Dashboard.
- **Schema Markup page**: ProductMerchant can also be configured from /schema-markup. Changes are reflected here.
