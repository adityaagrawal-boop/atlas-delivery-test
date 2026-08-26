# Homepage & Reusable FAQs

[FAQ Snippet Editor](../README.md)

## What is this?

The first tab on the FAQ Snippet Editor. Manages reusable FAQ sets that can be displayed on multiple page types across your store based on display rules. Unlike regular FAQ entries (which attach to a single resource), reusable FAQ sets can appear on your homepage, all product pages, specific collections, or any combination you define.

## How this helps your business

Most stores have FAQ content that applies broadly: shipping policies, return policies, sizing guides, warranty information. Without reusable FAQ sets, you would need to create the same FAQ entry on every product individually. Reusable sets let you write the content once and display it everywhere relevant. When you update the FAQ set, it updates on all pages automatically.

## What you see here

**Education banner (dismissible):**
A prominent banner explaining what reusable FAQs are and how to use them. Includes:
- Explanation of the feature
- Common use cases: Homepage FAQ, All Products FAQ, Specific Collection FAQ
- Action buttons: "Sync status", "Add FAQ to store"

**Limit banner (conditional):**
When your plan has a reusable FAQ set limit, a banner shows your current usage:
- "FAQ Set Limit: 2/3" (example for Pro plan)
- Warning tone if approaching limit
- "Upgrade Plan" button linking to pricing

**Data table:**

| Column | What it shows |
| ------ | ------------- |
| Title | The name of the FAQ set |
| No. of FAQs | Count of question-answer pairs |
| Display rules | Summary of where this FAQ set appears (for example: "Homepage, 3 Products, All Collections") |
| Actions | Edit and Delete buttons |

**Primary action button:** "Create homepage & reusable FAQs" (opens the form popup)

## What you can do from here

### Create a reusable FAQ set

- **What this does**: Opens a form popup to create a new FAQ set with display rules
- **Why you'd use this**: To add FAQ content that appears on multiple pages
- **When you click this**: The "Create homepage & reusable FAQs" button opens a form popup with:
  1. **Title** (required): Name for this FAQ set
  2. **Display rules** (required):
     - "Show on Homepage" toggle
     - "Show on Product pages" with options: All products, or select specific products
     - "Show on Collection pages" with options: All collections, or select specific collections
     - "Show on Pages" with options: All pages, or select specific pages
     - "Show on Articles" with options: All articles, or select specific articles
  3. **FAQ pairs** (minimum 1): Question and answer fields, same as regular FAQ form
- **What this changes behind the scenes**: Creates a static FAQ set in the database and writes the data to a Shopify app metafield. The theme app block reads this and injects the FAQs on matching pages.
- **Business value**: One FAQ set maintained in one place, displayed everywhere relevant

### Edit a reusable FAQ set

- **What this does**: Opens the form popup with existing values loaded
- **Why you'd use this**: To update questions, change display rules, or add new Q&A pairs
- **When you click this**: Click Edit on a row. Popup opens with all values pre-filled.

### Delete a reusable FAQ set

- **What this does**: Removes the FAQ set from all pages where it was displayed
- **Why you'd use this**: To remove outdated store-wide FAQ content
- **When you click this**: Confirmation popup appears. On confirm, the set is deleted and removed from all matching pages.

## Controls on this screen

### Display rule toggles (inside form popup)

**Show on Homepage:**
- **When ON**: FAQ set appears on your store's homepage
- **When OFF**: FAQ set does not appear on homepage
- **Default**: OFF

**Show on Product/Collection/Page/Article pages:**
- **Options**: "All" (appears on every resource of that type) or "Selected" (pick specific resources)
- **Default**: not selected
- **Recommendation**: Use "All Products" for universal questions (shipping, returns). Use "Selected" for category-specific questions.

## States

- **Loading state**: Table skeleton while fetching FAQ sets
- **Empty state**: Education banner is the primary content. Prompts to create your first reusable FAQ set.
- **Limit reached**: Create button is disabled. Upgrade prompt shown.
- **Error state**: Toast error on save/delete failure

## Who sees this

- **Roles**: All merchants
- **Plans**: Pro plan and above (staticFaqSet feature flag). Limits: 3 sets (Pro), 10 (Plus), unlimited (Ultimate).
- **Conditions**: Visible on the "Homepage & reusable FAQs" tab

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Storefront Setup | Add FAQ blocks to your theme | [Storefront Setup](../storefront-setup-tab/README.md) |
| Pricing | Upgrade for more FAQ set slots | /pricing |

## How this connects to other parts of the app

- **Storefront Setup Tab**: After creating reusable FAQ sets, you need to add the FAQ block to your theme for the content to be visible to store visitors. The education banner links directly to the storefront setup tab.
- **Theme App Block**: Reusable FAQ sets are delivered via a separate theme block (Homepage FAQ section) distinct from the per-resource FAQ structured data.
- **Pricing**: Plan limits on FAQ set count drive upgrades from Pro to Plus or Ultimate.

## Common questions about this screen

**Q: What is the difference between reusable FAQ sets and regular FAQ entries?**
A: Regular FAQ entries are attached to one specific product/collection/article/page. Reusable FAQ sets can be displayed on multiple pages based on display rules you define. Use regular entries for product-specific questions and reusable sets for store-wide questions.

**Q: Can I have a reusable FAQ set appear on specific products AND all collections?**
A: Yes. Display rules are mix-and-match. You can select specific products, all collections, and the homepage in a single FAQ set.

**Q: I reached my FAQ set limit. What are my options?**
A: Upgrade your plan. Pro allows 3 sets, Plus allows 10, Ultimate allows unlimited.
