# Recipe Snippet Editor

[FAQs & Content Schema](../content-schema/README.md)

## What is this?

The editor for Recipe structured data. You create recipe snippets — each containing a name, description, dish images, preparation/cook/total time, ingredients, step-by-step instructions, rating, and optional video — and attach them to products, collections, or articles. Google uses this structured data to show recipe cards with ingredients, cooking time, ratings, and images in search results.

## How this helps your business

Recipe rich results are among the most visually prominent in Google Search. They show a card with the recipe image, cook time, ratings, and ingredient count directly in the results. This is especially valuable for food, beauty, and DIY stores where step-by-step content drives engagement. Merchants fill in recipe details once and the app handles the JSON-LD injection into the page via a theme app block.

## What you see here

**Page header:**
- Title: "Recipe schema" with optional video tutorial link
- Primary action button: "Create recipe schema" (opens the create popup)

**Tabs (3):**

1. **Products** - Recipe snippets attached to products
2. **Collections** - Recipe snippets attached to collections
3. **Articles** - Recipe snippets attached to articles

Note: Unlike FAQ (7 tabs) and Video (4 tabs), Recipe has no Pages tab, no theme block banner, no static sets, no storefront setup, and no bulk operations.

Each tab shows a [Recipe Snippet Table](./recipe-snippet-table/README.md) filtered to that resource type.

**Delete confirmation popup:**
When you click the delete icon on any row, a BannerModal appears:
- Title: "Are you sure you want to delete this file?"
- Subtitle: "This action is not reversible. you will loose all the data related to this item."
- Primary action (destructive): "Delete" — calls `DELETE /delete/recipe-snippet` and refreshes the table
- Secondary action: "Cancel" — closes the popup

## What you can do from here

### Create recipe schema

- **What this does**: Opens the [Recipe Form Popup](./recipe-form-modal/README.md) in "Add" mode
- **Why you'd use this**: To attach a new recipe snippet to a product, collection, or article
- **When you click this**: "Create recipe schema" button in the page header

### Edit a recipe snippet

- **What this does**: Opens the [Recipe Form Popup](./recipe-form-modal/README.md) in "Edit" mode with existing data pre-filled
- **Why you'd use this**: To update recipe details (ingredients, instructions, times, etc.)
- **When you click this**: Edit icon button on any table row, or click the product name link

### Delete a recipe snippet

- **What this does**: Shows a destructive confirmation popup, then deletes the snippet
- **Why you'd use this**: To remove a recipe snippet from a resource
- **When you click this**: Delete icon button on any table row

### Switch resource tab

- **What this does**: Filters the table to show recipe snippets for a different resource type
- **Why you'd use this**: To manage recipes attached to products, collections, or articles
- **When you click this**: Any of the three tab labels

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Resource tabs | Tabs (3) | Switches between Products, Collections, Articles |
| Create recipe schema | Button (primary) | Opens the create popup |

## States

- **Feature locked**: Merchant on Free plan. Recipe schema requires Growth+. The "Save" button in the form popup shows a PremiumButton upgrade prompt instead of saving.
- **Empty table**: No recipe snippets for the current resource tab. CommonTable shows its default empty state.
- **Tab URL persistence**: Selected tab index persisted in `?tabindex=N` query string.

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ can create recipe snippets. Free-plan merchants can view the screen but the Save button shows an upgrade prompt.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Recipe Form Popup | Create or edit a recipe snippet | [Recipe Form Popup](./recipe-form-modal/README.md) |
| Pricing | Upgrade plan for locked features | /pricing |

## How this connects to other parts of the app

- **CommonSnippet.jsx**: This screen is a thin wrapper around the shared `CommonSnippet` component, which also powers FAQ and Video. Recipe passes `featureName="recipeSchema"`, `apiUrl="recipe-snippet"`, and no `liquidBlockName` (no theme section redirect).
- **FAQ Snippet Editor**: Uses CommonSnippet with 7 tabs, AI generation, CSV import/export, static FAQ sets, storefront setup, and bulk operations — none of which apply to Recipe.
- **Video Snippet Editor**: Uses CommonSnippet with 4 tabs and a theme block banner. Recipe has fewer tabs and no banner.
- **Content Schema hub**: Parent navigation. The "Recipe" card on /content-schema links here.
- **Dashboard schema status**: The "Recipe" row under "Content schema" links here with a "Create" button.

## Common questions about this screen

**Q: Why is there no Pages tab like FAQ and Video have?**
A: Recipe schema is designed for products, collections, and articles. The Pages resource type is excluded from recipe snippets in the CommonSnippet configuration.

**Q: Why is there no theme block banner like FAQ and Video?**
A: The theme block status banner only shows for FAQ (`faqSchema`) and Video (`videoSchema`). Recipe structured data is injected as JSON-LD only — there is no visual Recipe section block for the storefront.

**Q: Can I add a video to my recipe?**
A: Yes. The recipe form has a "Video details" section at the bottom where you can add a video title, description, thumbnail URL, video URL, embed URL, and upload date. This embeds a VideoObject within the Recipe schema.
