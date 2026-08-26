# Recipe Snippet Table

[Recipe Snippet Editor](../README.md)

## What is this?

The main content area on each of the three resource tabs (Products, Collections, Articles). It lists all recipe snippets attached to resources of the selected type in a paginated, searchable IndexTable. Each row shows the resource name, recipe name, ingredient count, instruction count, and action buttons for editing and deleting.

## How this helps your business

This table gives merchants a clear overview of which resources have recipe structured data attached. The ingredient and instruction counts provide a quick quality signal — recipes with more detail tend to produce richer search results.

## What you see here

**Table columns:**

| Column | What it shows |
| ------ | ------------- |
| Title | Resource name (product/collection/article) with a clickable link that opens the edit popup. External link icon opens the resource's storefront page in a new tab. |
| For | Recipe name (`name` field) — the name of the recipe |
| Ingredients | Count of ingredients in the `recipeIngredient` array |
| Instructions | Count of steps in the `recipeInstructions` array |
| Actions | Edit (pencil icon) and Delete (trash icon) buttons |

**Search filter:**
- Searches by product title, product GID, or recipe name
- Placeholder: "Search by [resource type] title, GID, or FAQ title"

**Pagination:**
- Inherited from CommonTable. Standard Polaris pagination controls.

**Empty state:**
- When no recipe snippets exist for the current resource tab, CommonTable shows its default empty state.

## What you can do from here

### Search for a recipe snippet

- **What this does**: Filters the table to rows matching the search query
- **Why you'd use this**: To find a specific recipe snippet by resource name, ID, or recipe name
- **When you use this**: Type in the search field above the table

### Edit a recipe snippet

- **What this does**: Opens the [Recipe Form Popup](../recipe-form-modal/README.md) in "Edit" mode
- **Why you'd use this**: To update recipe details (ingredients, instructions, times, etc.)
- **When you click this**: Click the resource name link in the Title column, or the Edit (pencil) icon in the Actions column

### Delete a recipe snippet

- **What this does**: Opens a destructive confirmation popup
- **Why you'd use this**: To remove a recipe snippet from a resource
- **When you click this**: Delete (trash) icon in the Actions column

### Visit resource on storefront

- **What this does**: Opens the resource's storefront page in a new tab
- **Why you'd use this**: To verify that the recipe snippet appears correctly on the live page
- **When you click this**: External link icon next to the resource name in the Title column

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Search field | Text input | Filters table rows by resource title, GID, or recipe name |
| Edit button | Icon button (pencil) | Opens the edit popup for that row |
| Delete button | Icon button (trash) | Opens the delete confirmation popup |
| External link (Title) | Icon link | Opens the resource's storefront page |
| Pagination | CommonTable pagination | Navigates between pages of results |

## States

- **No results**: Search query matches nothing. CommonTable shows empty state.
- **Loading**: CommonTable shows loading skeleton while fetching data.
- **Populated**: Table shows rows with recipe snippets for the current resource type. Ingredient and instruction counts give a quick quality overview.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view the table. Creating/editing requires Growth+ (enforced by the form popup's plan gate).

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Recipe Form Popup | Edit a recipe snippet | [Recipe Form Popup](../recipe-form-modal/README.md) |
| Storefront page | View resource on live store | External (storefront URL) |

## How this connects to other parts of the app

- **CommonTable**: Wraps the IndexTable with pagination, sorting, and search. The table fetches data from `GET /list/recipe-snippet/{resource}` where `{resource}` is `product`, `collection`, or `article`.
- **Recipe Form Popup**: Row clicks and edit buttons open the form popup.
- **Delete confirmation**: Delete buttons trigger the BannerModal in the parent route-hub.
- **Video Snippet Table**: Same pattern but with different columns (Content URL instead of Ingredients/Instructions).
