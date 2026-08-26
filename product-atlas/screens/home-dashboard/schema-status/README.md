# Schema Status

[Dashboard](../README.md)

## What is this?

A three-section card listing every schema type in the app, grouped by category: AI SEO Schema (config-based schemas), Content Schema (snippet-based schemas like FAQ/Video/Recipe), and Market-based Schema. Each row shows the schema type name, its required plan tier, Live/Off status, and an action button to set up, configure, or create content for that schema.

## How this helps your business

This is the central activation hub. Instead of navigating to /schema-markup, /content-schema, or /market-schema separately, merchants can see the status of every schema type in one place and take action immediately. The Live/Off badges create visual accountability — merchants can see at a glance which schemas they haven't activated yet. The "Set up" buttons open config modals inline on the dashboard, so merchants can enable a schema type without leaving the page.

## What you see here

**Section heading:** "Schema status"

**Card 1 — AI SEO Schema** (green header):
- Header: "AI SEO Schema" with "X of Y live" counter badge
- Rows (one per configurable schema type):

| Schema | Plan | Status | Action |
| ------ | ---- | ------ | ------ |
| Product | Free | Live/Off | Set up / Config |
| Breadcrumb | Free | Live/Off | Set up / Config |
| Organization | Free | Live/Off | Set up / Config |
| Local Business | Free | Live/Off | Set up / Config |
| Article | Free | Live/Off | Set up / Config |
| Product Review | Growth | Live/Off | Set up / Config |
| Product Merchant | Growth | Live/Off | Set up / Config |

**Card 2 — Content Schema** (blue header):
- Header: "Content schema" (no counter — content schemas don't have simple on/off)
- Rows:

| Schema | Plan | Action |
| ------ | ---- | ------ |
| FAQ | Growth | Create |
| Video | Growth | Create |
| Recipe | Growth | Create |

**Card 3 — Market-based Schema** (purple header):
- Header: "Market-based schema" (no counter)
- Single row:

| Schema | Plan | Status | Action |
| ------ | ---- | ------ | ------ |
| Market-based ship & return | Growth | Live/Off | Set up / Config |

**Per row layout:**
- Icon (image or Polaris icon in a circular badge)
- Schema type name + plan tier badge (color-coded: Free=green, Growth=blue, Pro=yellow, etc.)
- Subtitle explaining what this schema does
- Status badge: "Live" (green) or "Off" (gray) — hidden for content schemas
- Action button: "Set up" (primary variant when Off), "Config" (default variant when Live), or "Create" (for content schemas)

**Dependency lock:**
- ProductMerchant and ProductReview rows are disabled with tooltip "Enable product Schema first" if Product schema is not enabled

## What you can do from here

### Set up / Configure a schema type

- **What this does**: Opens the SchemaBase config modal inline on the dashboard
- **Why you'd use this**: To enable or adjust a schema type without navigating to /schema-markup
- **When you click this**: "Set up" or "Config" button on any AI SEO Schema row. Opens a modal with the same toggle + form as the [Schema Config Popup](../schema-markup/schema-config-modal/README.md).
- **What this changes behind the scenes**: Same as the Schema Markup page — updates the metafield status for that schema type

### Create content schema

- **What this does**: Navigates to the respective snippet editor
- **Why you'd use this**: To add FAQ, Video, or Recipe structured data
- **When you click this**: "Create" button on FAQ → /content-schema/productFAQ, Video → /content-schema/video, Recipe → /content-schema/recipe

### Set up market schema

- **What this does**: Navigates to the Market Schema page
- **Why you'd use this**: To configure country-specific shipping and return policies
- **When you click this**: Navigates to /market-schema

## Controls on this screen

No toggles or inputs on the status list itself. All interactions are action buttons that either open modals or navigate.

## States

- **All schemas off**: Every row shows "Off" badge and "Set up" button (primary variant)
- **Partial activation**: Mix of "Live" and "Off" badges. Header counter shows "X of Y live".
- **All schemas live**: All rows show "Live" badge and "Config" button. Header counter shows "Y of Y live".
- **Dependency locked**: ProductMerchant and ProductReview rows are grayed out with disabled button and tooltip when Product schema is not enabled

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view. Plan badges on each row indicate which plan is required. Growth+ schemas show for Free-plan merchants but upgrading is required to enable them (handled by the SchemaBase modal's plan gate).

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Schema Config Popup | Configure individual schema type | Inline modal (SchemaBase) |
| FAQ Snippet Editor | Create FAQ content | [FAQ Snippet Editor](../content-schema-faq/README.md) |
| Video Snippet Editor | Create Video content | Video Snippet Editor |
| Recipe Snippet Editor | Create Recipe content | Recipe Snippet Editor |
| Market Schema | Set up market-based shipping/returns | Market Schema |

## How this connects to other parts of the app

- **Schema Markup page**: The SchemaBase modal opened here is the same component used on /schema-markup. Changes made here are reflected on both screens.
- **Features Overview (AI-readiness score)**: Enabling schemas from this list increases the AI-readiness score at the top of the dashboard
- **Content Schema editors**: "Create" buttons navigate to the respective snippet editor
- **Schema.mock.jsx**: The schema list and plan gating are defined in `getSchemaMock()`. Adding a new schema type requires updating this mock.

## Common questions about this screen

**Q: Why are Product Merchant and Product Review rows disabled?**
A: These schema types depend on the base Product schema. Enable Product schema first, then the dependent types become available.

**Q: I clicked "Set up" but got a plan upgrade prompt.**
A: Some schema types require a paid plan (Growth or higher). The modal will show a PremiumButton linking to the pricing page.

**Q: Does changing a schema here also update the Schema Markup page?**
A: Yes. Both screens use the same SchemaBase modal and update the same metafield. Changes are reflected everywhere.
