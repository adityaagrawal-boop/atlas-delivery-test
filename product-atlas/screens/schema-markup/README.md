# Schema Markup

[Home](../README.md)

## What is this?

This is the main control center for all structured data in your store. You come here to see every available type of structured data, check which ones are active, configure them, and preview how they look in Google Search results.

## How this helps your business

Structured data is what makes your products, business info, and content show up as rich results in Google: star ratings, prices, FAQ dropdowns, recipe cards, and more. Without it, your store pages appear as plain blue links in search results, competing only on title and description. This screen lets you turn on each type of structured data with a one-time setup. The preview panel shows you exactly what Google will display, so you know the setup is working before you wait for Google to crawl your store. Stores that enable structured data typically see higher click-through rates from search results because their listings stand out visually.

## What you see here

A two-column layout:

**Left column (43% width):** A scrollable list of schema type cards. Each card shows:
- A schema icon (45x45px)
- The schema type name (for example: "AI product schema", "Local business schema")
- A short description of what it does
- A status badge in the top-right corner showing "Live" (green) or "Off" (gray)
- An action button on the right: "Set up" (if not yet enabled), "Config" (if already enabled), or "Create" (for snippet-based schemas)

The cards are grouped by type:
- Free schemas: Product, Organization, LocalBusiness, Breadcrumb, Article
- Paid schemas (Growth plan and above): ProductMerchant, ProductReview
- Snippet schemas (Growth plan and above): FAQ, Video, Recipe

**Right column (57% width):** A sticky preview panel that stays visible as you scroll the left column. It shows a simulated Google Search result for whichever schema card you have selected. The preview changes based on the schema type.

## What you can do from here

See the per-feature documentation for detailed action traces:

- [Schema Card List](./schema-card-list/README.md): Select schemas, view status, trigger setup or configuration
- [Schema Preview Panel](./schema-preview-panel/README.md): Preview how each schema type appears in Google results
- [Schema Config Popup](./schema-config-modal/README.md): Turn schemas on/off, fill in configuration forms, upgrade plan

## Controls on this screen

No controls on the route-hub itself. All controls live inside the per-feature surfaces (card list actions, config popup toggles and forms).

## States

- **Loading state**: Skeleton text placeholders appear while profile data and schema status load
- **Empty state**: n/a (the schema list is always populated from the app's schema configuration)
- **Error state**: If profile data fails to load, the schema cards may show without status badges

## Who sees this

- **Roles**: All merchants (store owner/admin who installed the app)
- **Plans**: All plans see this screen. Individual schema types are gated by plan (see Schema Card List documentation)
- **Conditions**: Always visible after app install

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Schema Card List | Select and manage schema types | [Schema Card List](./schema-card-list/README.md) |
| Schema Preview Panel | Preview structured data in Google format | [Schema Preview Panel](./schema-preview-panel/README.md) |
| Schema Config Popup | Configure and toggle individual schemas | [Schema Config Popup](./schema-config-modal/README.md) |
| Content Schema (FAQ) | Create and manage FAQ snippets | [/content-schema](../content-schema/README.md) |
| Content Schema (Video) | Create and manage Video snippets | [/content-schema](../content-schema/README.md) |
| Content Schema (Recipe) | Create and manage Recipe snippets | [/content-schema](../content-schema/README.md) |
| Pricing | Upgrade plan to unlock paid schemas | [/pricing](../pricing/README.md) |

## How this connects to other parts of the app

- **Content Schema (/content-schema)**: Snippet-based schemas (FAQ, Video, Recipe) navigate to the content schema editor when you click "Create". The schema markup screen is the entry point; the content schema screen is where you manage individual snippets.
- **Pricing (/pricing)**: Plan-locked schemas show an upgrade button that takes you to the pricing page. Upgrading unlocks ProductMerchant, ProductReview, FAQ, Video, Recipe, and Market schemas.
- **Theme App Block**: After enabling schemas here, the structured data is automatically injected into your store via the theme app block. You need to enable the block once in your Shopify theme editor.
- **Google Search**: The preview panel simulates Google results. The "Run Test" link inside the config popup opens Google's actual Rich Results Test tool with your store URL pre-filled.

## Common questions about this screen

**Q: Do I need to set up every schema type?**
A: No. Product and Breadcrumb schemas activate automatically on install. The others are optional and depend on your store type. Local Business is useful if you have a physical location. Organization is useful for brand visibility. FAQ, Video, and Recipe are for stores that have that type of content.

**Q: Why is ProductMerchant/ProductReview showing as locked?**
A: Two possible reasons: (1) You need the Growth plan or above to access these schema types. (2) You need to enable the Product schema first, because these schemas build on top of product data.

**Q: Will enabling a schema immediately show rich results in Google?**
A: Not immediately. After you enable a schema, the structured data is injected into your store pages. Google needs to crawl those pages and validate the structured data before showing rich results. This can take days to weeks. You can speed up validation by using the "Run Test" link in the config popup.

**Q: What happens if I turn off a schema that was live?**
A: The structured data is removed from your store pages. Google will eventually stop showing rich results for that schema type as it re-crawls your pages.
