# FAQ Snippet Editor

[FAQs & Content Schema](../content-schema/README.md)

## What is this?

The full-featured editor for FAQ structured data. You create question-and-answer pairs, attach them to products, collections, articles, or pages, and they appear as expandable FAQ dropdowns in Google Search results. This screen also manages homepage/reusable FAQ sets, storefront display, CSV import/export, and bulk operations.

## How this helps your business

FAQ rich results are one of the most visible types of structured data in Google. They show expandable question-and-answer dropdowns directly in search results, which take up significant screen space and answer customer questions before they even visit your store. This drives higher click-through rates and builds trust. The AI generation feature lets you create FAQs instantly without writing them manually. CSV import lets you manage FAQs at scale across hundreds of products. Reusable FAQ sets let you display common questions (shipping, returns, sizing) across your entire store.

## What you see here

**Page header:**
- Title: "AI FAQ schema" with optional video tutorial link
- Primary action button: "Create FAQ schema" (opens the create popup)
- Secondary action: "Import CSV" button (opens CSV import popup; only visible on Products/Collections/Articles/Pages tabs)
- Badge on "Homepage & reusable FAQs" tab showing usage count vs limit (for example: "2/3")

**Theme block status banner (dismissible):**
On the Products, Collections, Articles, and Pages tabs, a banner appears at the top:
- Shows whether the FAQ theme block is active or inactive on your store
- Actions: "Sync status" (refresh detection), "Add FAQ to store" (navigate to storefront setup tab)
- Preview thumbnail showing what the FAQ section looks like on the storefront
- Tone: warning (if active but needs attention) or critical (if not active)

**Tabs (7 total):**

1. **Homepage & reusable FAQs** - Manage FAQ sets that display on multiple pages based on rules
2. **Products** - FAQ entries attached to individual products
3. **Collections** - FAQ entries attached to collections
4. **Articles** - FAQ entries attached to blog articles
5. **Pages** - FAQ entries attached to static pages
6. **Show FAQs on store** - Step-by-step guide to add FAQ blocks to your theme
7. **Bulk operation** - CSV import history and status tracking

**Tab content:**
- Tabs 1-5: Show a data table listing FAQ entries for that resource type (see sub-feature docs)
- Tab 6: Shows the storefront setup guide (see sub-feature docs)
- Tab 7: Shows bulk operation history (see sub-feature docs)

## What you can do from here

### Create a new FAQ snippet

- **What this does**: Opens a popup to create FAQ question-answer pairs for a product, collection, article, or page
- **Why you'd use this**: To add FAQ structured data that generates rich results in Google
- **When you click this**: The "Create FAQ schema" button opens the form popup. See [FAQ Form Popup](./faq-form-modal/README.md).
- **Business value**: Each FAQ entry you create becomes an expandable Q&A in Google results

### Import FAQs from CSV

- **What this does**: Opens a popup to bulk-upload FAQ entries from a CSV file
- **Why you'd use this**: To add FAQs to many products at once instead of one by one
- **When you click this**: The "Import CSV" button opens the import popup. See [CSV Import Popup](./csv-import-modal/README.md).
- **Business value**: Scale FAQ creation across your entire catalog

### Create a reusable FAQ set

- **What this does**: Opens a popup to create an FAQ set with display rules (homepage, all products, specific collections, etc.)
- **Why you'd use this**: To show common questions (shipping policy, return policy, sizing guide) across multiple pages without duplicating content
- **When you click this**: On the "Homepage & reusable FAQs" tab, click "Create homepage & reusable FAQs". See [Static FAQ Tab](./static-faq-tab/README.md).
- **Business value**: One FAQ set displayed everywhere relevant, maintained in one place

### Set up FAQ display on your storefront

- **What this does**: Shows a step-by-step guide to add the FAQ block to each page type in your Shopify theme
- **Why you'd use this**: To make your FAQ content visible to visitors on your store pages (not just in Google results)
- **When you click this**: Navigate to the "Show FAQs on store" tab. See [Storefront Setup Tab](./storefront-setup-tab/README.md).
- **Business value**: FAQ content serves double duty: structured data for Google AND visible FAQ section for store visitors

### View bulk operation history

- **What this does**: Shows the history and status of CSV imports
- **Why you'd use this**: To check if a bulk import completed successfully, see errors, and review results
- **When you click this**: Navigate to the "Bulk operation" tab. See [Bulk Operations Tab](./bulk-operations-tab/README.md).
- **Business value**: Track and troubleshoot bulk imports

## Controls on this screen

### Resource tabs

- **What it controls**: Which resource type's FAQ entries are displayed in the table
- **Options**: Homepage & reusable FAQs, Products, Collections, Articles, Pages, Show FAQs on store, Bulk operation
- **Default**: Set by URL parameter `tabindex` (defaults to 0, which is "Homepage & reusable FAQs")
- **Recommendation**: Start with the Products tab to add FAQs to your best-selling products first

## States

- **Loading state**: Table shows loading skeleton while fetching FAQ entries from the server
- **Empty state**: Table shows an empty state message when no FAQ entries exist for the selected resource type
- **Error state**: Toast error message if data fetch fails

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth plan and above can create and save FAQs. Free plan merchants see the page but cannot save (PremiumButton upgrade prompt on Save).
- **Conditions**: Navigated from /content-schema hub or /schema-markup card list

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| FAQ Snippet Table | View and manage FAQ entries per resource type | [FAQ Snippet Table](./faq-snippet-table/README.md) |
| FAQ Form Popup | Create or edit FAQ entries | [FAQ Form Popup](./faq-form-modal/README.md) |
| CSV Import Popup | Bulk import FAQs from CSV | [CSV Import Popup](./csv-import-modal/README.md) |
| Static FAQ Tab | Manage reusable FAQ sets | [Static FAQ Tab](./static-faq-tab/README.md) |
| Storefront Setup | Add FAQ blocks to theme | [Storefront Setup](./storefront-setup-tab/README.md) |
| Bulk Operations | CSV import history | [Bulk Operations](./bulk-operations-tab/README.md) |
| Content Schema Hub | Back to snippet type selection | [/content-schema](../content-schema/README.md) |
| Pricing | Upgrade plan | /pricing |

## How this connects to other parts of the app

- **Content Schema Hub (/content-schema)**: The hub links here via the "Create" button on the FAQ card.
- **Schema Markup (/schema-markup)**: The FAQ card on that page also links here.
- **Pricing (/pricing)**: Free plan merchants are directed to upgrade. Growth plan unlocks FAQ creation. Pro plan unlocks CSV bulk import, static FAQ sets, and FAQ theme sections.
- **Theme App Block**: FAQ structured data is injected via the theme app block. The "Show FAQs on store" tab helps merchants add the visible FAQ section to their theme.
- **Storefront**: FAQ content serves dual purpose: JSON-LD for Google (invisible) and a visible FAQ section on store pages (if the theme block is added).

## Common questions about this screen

**Q: What is the difference between regular FAQ entries and reusable FAQ sets?**
A: Regular FAQ entries are attached to a specific product, collection, article, or page. Reusable FAQ sets can be displayed on multiple pages based on rules you define (homepage, all products, specific collections, etc.). Use regular entries for product-specific questions and reusable sets for store-wide questions like shipping or returns.

**Q: Do I need to set up the FAQ theme block for structured data to work?**
A: No. The FAQ structured data (JSON-LD for Google) works automatically via the main theme app block. The FAQ theme block on the "Show FAQs on store" tab is for displaying a visible FAQ section on your store pages. They are separate.

**Q: How many FAQs can I create?**
A: There is no hard limit on individual FAQ entries. Reusable FAQ sets have plan-based limits: 3 sets on Pro, 10 on Plus, unlimited on Ultimate.
