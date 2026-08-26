# FAQs & Content Schema

[Home](../README.md)

## What is this?

The hub page for snippet-based structured data types: FAQ, Video, and Recipe. You come here to pick which type of content schema you want to create, then navigate to its dedicated editor. This is a selection screen, not a configuration screen.

## How this helps your business

FAQ dropdowns, video thumbnails, and recipe cards in Google Search results are some of the most visually compelling rich results. They take up more space in search results and directly answer searcher questions, which drives higher click-through rates. This hub gives you a clear overview of the three content schema types available and helps you understand what each one produces before you start creating content.

## What you see here

A two-column layout (same structure as the Schema Markup page):

**Left column (43% width):** Three schema cards stacked vertically:

1. **AI FAQ schema** - "Expandable Q&A directly in search results"
   - Icon: FAQ structured data illustration
   - Button: "Create" (navigates to FAQ editor)
   - Plan: Growth and above

2. **Video schema** - "Video thumbnails, duration & rich previews"
   - Icon: Video structured data illustration
   - Button: "Create" (navigates to Video editor)
   - Plan: Growth and above

3. **Recipe schema** - "Ingredients, cook time & recipe rich cards"
   - Icon: Recipe structured data illustration
   - Button: "Create" (navigates to Recipe editor)
   - Plan: Growth and above

Each card highlights when selected (blue background). No "Live"/"Off" badges appear on snippet schema cards because snippets do not have a store-wide on/off toggle. Individual content entries are managed on the dedicated editor pages.

**Right column (57% width, sticky):** A preview panel showing:
- A static image of what the selected schema type looks like in Google Search results (60% width box)
- Below the image, a "How this helps AI search" card (if the selected type has AI benefits):
  - Purple/magic background
  - Title with green "Results" badge
  - Description and bulleted list of benefits

## What you can do from here

### Select a snippet card

- **What this does**: Highlights the card and updates the preview panel to show that snippet type's Google result preview
- **Why you'd use this**: To compare what FAQ, Video, and Recipe results look like in Google before deciding which to create
- **When you click this**: The card gets a highlighted background and the preview panel updates with the matching static image and AI benefits
- **What this changes behind the scenes**: Nothing. Display-only.
- **Business value**: Helps you prioritize which content schema type to set up first

### Click "Create" on a snippet card

- **What this does**: Navigates to the dedicated editor page for that snippet type
- **Why you'd use this**: To start creating FAQ, Video, or Recipe content entries for your products, collections, articles, or pages
- **When you click this**:
  - FAQ: Navigates to `/content-schema/productFAQ?tabindex=0`
  - Video: Navigates to `/content-schema/video?tabindex=0`
  - Recipe: Navigates to `/content-schema/recipe?tabindex=0`
- **What this changes behind the scenes**: Navigation only. No data changes.
- **Business value**: Direct path to creating rich content for Google Search

### "Create" button on Free plan (plan gate)

- **What this does**: If you are on the Free plan, the "Create" button shows an upgrade prompt instead of navigating
- **Why you'd use this**: All snippet schemas require the Growth plan or above
- **When you click this**: An upgrade prompt appears directing you to the pricing page
- **What this changes behind the scenes**: Nothing until you upgrade
- **Business value**: Clear path to unlock content schema features

## Controls on this screen

No toggles, inputs, or configuration controls. This is a navigation hub only.

## States

- **Loading state**: Skeleton text while profile data loads
- **Empty state**: n/a (the three cards are always shown regardless of data)
- **Error state**: If profile data fails to load, plan gating may not work correctly

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans see this page. "Create" buttons are gated for Free plan merchants. Growth plan and above can navigate to snippet editors.
- **Conditions**: Always visible after app install

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| FAQ Snippet Editor | Create and manage FAQ content entries | /content-schema/productFAQ |
| Video Snippet Editor | Create and manage Video content entries | /content-schema/video |
| Recipe Snippet Editor | Create and manage Recipe content entries | /content-schema/recipe |
| Schema Markup | Main schema setup page | [/schema-markup](../schema-markup/README.md) |
| Pricing | Upgrade plan to unlock snippet schemas | /pricing |

## How this connects to other parts of the app

- **Schema Markup (/schema-markup)**: The Schema Markup page also shows snippet schema cards. Clicking "Create" there brings you to the same snippet editors. Both pages serve as entry points.
- **FAQ Snippet Editor (/content-schema/productFAQ)**: The most feature-rich snippet editor. Includes AI generation, CSV import/export, static FAQ sets, storefront setup, and bulk operations.
- **Video Snippet Editor (/content-schema/video)**: Editor for video structured data with product/collection/article/page resource tabs.
- **Recipe Snippet Editor (/content-schema/recipe)**: Editor for recipe structured data with product/collection/article resource tabs.
- **Pricing (/pricing)**: Plan upgrade path for Free plan merchants who want snippet schemas.

## Common questions about this screen

**Q: Why do I not see "Live" or "Off" badges on these cards?**
A: Snippet schemas work differently from the core schemas on the Schema Markup page. Instead of a single store-wide toggle, you create individual content entries (FAQ sets, video records, recipe records) attached to specific products, collections, articles, or pages. There is no global on/off state to display.

**Q: I am on the Free plan. Can I preview what these schemas produce?**
A: Yes. You can select any card to see the preview panel, regardless of your plan. You only need the Growth plan to actually create snippet content.

**Q: Which snippet type should I start with?**
A: FAQ is the most popular and produces the most visible results in Google (expandable Q&A dropdowns). Start with FAQ if your products have common questions. Use Video if you have product videos. Use Recipe if you sell food products or publish recipe content.
