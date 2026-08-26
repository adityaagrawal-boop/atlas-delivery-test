# Schema Card List

[Schema Markup](../README.md)

## What is this?

The left column of the Schema Markup screen. A scrollable list of cards, one per schema type. Each card shows the schema name, a short description, a status badge, and an action button. You select a card to preview it, or click its button to configure or create content.

## How this helps your business

This is your at-a-glance dashboard for all structured data. The "Live"/"Off" badges let you instantly see which schema types are active on your store and which are not yet set up. The cards are organized so free schemas appear first (so you can get started immediately) and paid schemas appear below (so you know what upgrading unlocks). For snippet-based schemas like FAQ, the "Create" button takes you directly to the editor without extra navigation.

## What you see here

A vertical stack of cards inside the left column (43% width). Each card contains:

- **Schema icon** (45x45 pixels) on the left
- **Schema title** (localized text, for example "AI product schema")
- **Schema subtitle** (short description of what it generates)
- **Status badge** in the top-right corner:
  - "Live" with green background when the schema is enabled
  - "Off" with gray background when disabled
  - Badge only appears for non-snippet schemas (snippet schemas do not have a global on/off toggle)
- **Action button** on the right side of the card (see "What you can do from here")

The cards are filtered by mode. On the `/schema-markup` page (mode="main"), you see non-snippet schemas only:

**Free schemas (available on all plans):**
1. AI product schema - auto-generates Product structured data from your storefront
2. Local business schema - adds your physical location, hours, and contact info
3. Organization schema - adds your brand logo, social profiles, and company details
4. Breadcrumb schema - auto-generates navigation breadcrumb structured data
5. Article schema - adds structured data to your blog articles

**Paid schemas (Growth plan and above):**
6. AI product merchant schema - adds shipping policies, return policies, and merchant trust signals (requires Product schema to be enabled first)
7. AI product review schema - adds star ratings and review aggregation (requires Product schema to be enabled first)

**Snippet schemas (Growth plan and above):**
8. AI FAQ schema - create FAQ question-answer pairs attached to products, collections, articles, or pages
9. Video schema - attach video structured data to products
10. Recipe schema - attach recipe structured data to products

## What you can do from here

### Select a schema card

- **What this does**: Highlights the card and updates the preview panel on the right to show that schema type
- **Why you'd use this**: To see what the structured data looks like in Google before enabling it
- **When you click this**: The card gets a selected state and the right preview panel loads the preview for that schema type. For Product, Breadcrumb, and ProductReview, it fetches live data from your store.
- **What this changes behind the scenes**: Only updates local display state. No data is saved.
- **Business value**: Lets you understand what each schema type produces before committing

### Click "Set up" on a disabled free schema

- **What this does**: Opens the configuration popup for that schema type
- **Why you'd use this**: To enable a schema type for the first time and configure its settings
- **When you click this**: A popup opens with the schema title, an on/off badge, configuration form (if applicable), and a "Turn on" button. See [Schema Config Popup](../schema-config-modal/README.md) for full details.
- **What this changes behind the scenes**: Nothing until you complete the setup in the popup
- **Business value**: Start generating structured data for your store

### Click "Config" on an enabled schema

- **What this does**: Opens the configuration popup showing current settings
- **Why you'd use this**: To update settings (like business address, organization logo) or to turn the schema off
- **When you click this**: Same popup as "Set up" but with existing values loaded in the form and a "Turn off" option available
- **What this changes behind the scenes**: Nothing until you save in the popup
- **Business value**: Keep your structured data accurate as your business info changes

### Click "Set up" / "Config" on a paid schema (when locked)

- **What this does**: Shows a disabled button with a tooltip
- **Why you'd use this**: You cannot use this until you meet the prerequisites
- **When you click this**: The button is disabled. A tooltip appears saying "Enable product Schema first" (for dependency-locked schemas) or you see a PremiumButton prompting upgrade (for plan-locked schemas)
- **What this changes behind the scenes**: Nothing
- **Business value**: Clearly communicates what you need to do to unlock this feature

### Click "Create" on a snippet schema

- **What this does**: Navigates to the Content Schema editor for that snippet type
- **Why you'd use this**: To start creating FAQ, Video, or Recipe content entries attached to your products
- **When you click this**: You leave the Schema Markup page and arrive at:
  - `/content-schema/productFAQ` for FAQ
  - `/content-schema/video` for Video
  - `/content-schema/recipe` for Recipe
- **What this changes behind the scenes**: Navigation only. No data changes.
- **Business value**: Direct path to creating rich content that generates FAQ dropdowns, video thumbnails, or recipe cards in Google results

## Controls on this screen

No toggles, sliders, or input controls on the card list itself. The action buttons are documented above. The status badges are read-only indicators.

## States

- **Loading state**: Cards render with skeleton text while profile data loads
- **Empty state**: n/a (card list is always populated from the schema type configuration)
- **Error state**: If profile data fails to load, cards appear without status badges and action buttons may not respond

## Who sees this

- **Roles**: All merchants
- **Plans**: All merchants see all cards. Paid schema cards show a lock/upgrade prompt for merchants on the Free plan. Snippet schema "Create" buttons show a plan gate for Free plan merchants.
- **Conditions**: Always visible

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Schema Config Popup | Configure and toggle a schema | [Schema Config Popup](../schema-config-modal/README.md) |
| Schema Preview Panel | Preview selected schema in Google format | [Schema Preview Panel](../schema-preview-panel/README.md) |
| FAQ Snippet Editor | Create FAQ entries | /content-schema/productFAQ |
| Video Snippet Editor | Create Video entries | /content-schema/video |
| Recipe Snippet Editor | Create Recipe entries | /content-schema/recipe |
| Pricing | Upgrade plan | /pricing |

## How this connects to other parts of the app

- **Schema Config Popup**: Every non-snippet card's action button opens the config popup. The card list drives what appears in the popup.
- **Schema Preview Panel**: Selecting a card updates the preview. The two columns work as a pair.
- **Content Schema**: Snippet schema "Create" buttons are the main entry point to the content schema editor.
- **Pricing**: Plan-locked schemas show upgrade prompts that lead to the pricing page.

## Common questions about this screen

**Q: Why do some cards not have a status badge?**
A: Snippet schemas (FAQ, Video, Recipe) do not have a global on/off toggle. Instead, you create individual content entries that each have their own status. The badge only appears on schemas that have a single store-wide on/off state.

**Q: Why is the "Set up" button disabled on ProductMerchant or ProductReview?**
A: These schemas depend on the Product schema being enabled first. Enable "AI product schema" first, then come back to set up ProductMerchant or ProductReview.

**Q: Can I reorder the schema cards?**
A: No. The cards are in a fixed order defined by the app. Free schemas appear first, followed by paid schemas, then snippet schemas.
