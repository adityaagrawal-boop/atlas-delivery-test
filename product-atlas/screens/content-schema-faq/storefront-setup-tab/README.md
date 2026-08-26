# Show FAQs on Store

[FAQ Snippet Editor](../README.md)

## What is this?

A step-by-step guide for adding the FAQ display block to your Shopify theme. This tab walks you through enabling the visible FAQ section on each page type (Homepage, Product pages, Collection pages, Articles, Pages). It tracks your progress and shows which page types already have the FAQ block active.

## How this helps your business

FAQ structured data works behind the scenes for Google (JSON-LD). But you can also show the FAQ content visually on your store pages, so visitors can browse questions and answers directly. This doubles the value of your FAQ content: it drives Google rich results AND improves on-site customer experience. Visible FAQ sections reduce support tickets by answering common questions before customers need to contact you.

## What you see here

**Progress section:**
- Progress bar showing how many of 5 page types have the FAQ block active
- Dynamic headline:
  - 0/5: "Your FAQs aren't showing on your store yet"
  - Partial: "Your FAQs are showing on X of 5 page types"
  - 5/5: "Your FAQs are showing on every page type"

**Step-by-step guide (3 steps):**
1. Create your FAQs (links to the relevant tab)
2. Add the FAQ block (use the buttons below)
3. It shows on your store (automatic updates)

**Per-template rows (5 rows):**

| Page type | Status | Actions |
| --------- | ------ | ------- |
| Homepage | Active/Inactive badge | "Add FAQ to store", "View on store", "Sync status" |
| Product pages | Active/Inactive badge | "Add FAQ to store", "View on store", "Sync status" |
| Collection pages | Active/Inactive badge | "Add FAQ to store", "View on store", "Sync status" |
| Articles | Active/Inactive badge | "Add FAQ to store", "View on store", "Sync status" |
| Pages | Active/Inactive badge | "Add FAQ to store", "View on store", "Sync status" |

**How-to guide (collapsible):**
Expandable section with detailed instructions:
1. Click "Add FAQ to store"
2. Drag the FAQ block to your preferred position in the theme editor
3. Come back and click "Sync status"
4. Done: FAQs show automatically and update when you change content

**Preview image:**
Clickable thumbnail showing what the FAQ section looks like on the storefront. Clicking opens a full-size preview popup.

## What you can do from here

### Add FAQ block to a page type

- **What this does**: Opens the Shopify theme editor with the FAQ block ready to add
- **Why you'd use this**: To make your FAQ content visible on that page type
- **When you click this**: "Add FAQ to store" button opens the Shopify theme editor for that template (homepage, product, collection, article, or page). You drag the FAQ block into position and save.
- **What this changes behind the scenes**: Adds the FAQ theme app block to the specified template in your Shopify theme
- **Business value**: Visitors see FAQ content directly on your store pages

### Sync status

- **What this does**: Checks whether the FAQ block is currently active on each page type
- **Why you'd use this**: After adding or removing the block in the theme editor, sync status to update the badges
- **When you click this**: The app checks each template's theme block status and updates the Active/Inactive badges

### View on store

- **What this does**: Opens the relevant page on your live store to verify the FAQ section is showing
- **Why you'd use this**: To confirm the FAQ block is properly positioned and displaying content
- **When you click this**: Opens your store's homepage, a product page, or other page type in a new tab

### View full preview

- **What this does**: Opens a full-size image showing how the FAQ section renders on the storefront
- **Why you'd use this**: To see the design before adding it to your theme

## Controls on this screen

No toggles or inputs. All interactions are action buttons and the collapsible how-to guide.

## States

- **All inactive**: Progress bar at 0/5. All badges show "Inactive".
- **Partial**: Progress bar shows completion. Active page types have green badges.
- **All active**: Progress bar at 5/5. All badges show "Active".

## Who sees this

- **Roles**: All merchants
- **Plans**: "Add FAQ to store" buttons gated by plan (Pro+ for FAQ theme sections, but some page types may be available on Growth)
- **Conditions**: Visible on the "Show FAQs on store" tab

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shopify Theme Editor | Add the FAQ block to your theme | External (Shopify admin) |
| Store page | View live FAQ section | External (storefront) |

## How this connects to other parts of the app

- **Static FAQ Tab**: Reusable FAQ sets provide the content displayed by the homepage FAQ block
- **FAQ Snippet Table**: Per-resource FAQ entries provide the content for product/collection/article/page FAQ blocks
- **Theme App Block**: This tab helps merchants set up the visible FAQ block, which is separate from the invisible structured data block

## Common questions about this screen

**Q: Do I need to add the FAQ block for structured data to work?**
A: No. Structured data (JSON-LD for Google) works via the main theme app block. This setup is only for the visible FAQ section that store visitors can see and interact with.

**Q: I added the block but the status still shows "Inactive".**
A: Click "Sync status" to refresh the detection. Make sure you saved the theme after adding the block.

**Q: Can I style the FAQ section?**
A: The FAQ section uses your theme's default styling. Customize it in the Shopify theme editor where you add the block.
