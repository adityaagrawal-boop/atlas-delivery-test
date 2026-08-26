# Video Snippet Editor

[FAQs & Content Schema](../content-schema/README.md)

## What is this?

The editor for Video structured data. You create video snippets — each containing a title, description, video URL, thumbnail, embed URL, duration, and upload date — and attach them to products, collections, articles, or pages. Google uses this structured data to show video thumbnails, duration, and descriptions in Search results, Google Images, and Discover.

## How this helps your business

Video rich results are highly visual in Google Search. When a page has Video schema, Google can show a video thumbnail with duration and description directly in the search result, making the listing stand out. This is especially valuable for product demos, tutorials, and how-to content. Merchants create video snippets here and the app injects the JSON-LD into the storefront via a theme app block, making the page eligible for video rich results without any code changes.

## What you see here

**Page header:**
- Title: "Video schema" with optional video tutorial link
- Primary action button: "Create video schema" (opens the create popup)

**Theme block status banner (dismissible):**
On all four resource tabs, a banner appears at the top:
- Shows whether the Video theme block is active or inactive on the storefront for the current resource template
- Actions: "Sync status" (refresh detection), "Add section in theme" (redirects to Shopify theme editor to add the VideoSection block)
- "Add section in theme" is plan-gated to Pro+ (`videoSchemaSection`)
- Preview thumbnail showing what the Video section looks like on the storefront (click to expand full preview in a popup)
- Tone: warning (if active) or critical (if not active)

**Tabs (4):**

1. **Products** - Video snippets attached to products
2. **Collections** - Video snippets attached to collections
3. **Articles** - Video snippets attached to articles
4. **Pages** - Video snippets attached to pages

Each tab shows a [Video Snippet Table](./video-snippet-table/README.md) filtered to that resource type.

**Delete confirmation popup:**
When you click the delete icon on any row, a BannerModal appears:
- Title: "Are you sure you want to delete this file?"
- Subtitle: "This action is not reversible. you will loose all the data related to this item."
- Primary action (destructive): "Delete" — calls `DELETE /delete/video-snippet` and refreshes the table
- Secondary action: "Cancel" — closes the popup

**Storefront preview popup:**
Clicking the preview thumbnail in the theme block banner opens a full-size preview of the Video section appearance.

## What you can do from here

### Create video schema

- **What this does**: Opens the [Video Form Popup](./video-form-modal/README.md) in "Add" mode
- **Why you'd use this**: To attach a new video snippet to a product, collection, article, or page
- **When you click this**: "Create video schema" button in the page header

### Edit a video snippet

- **What this does**: Opens the [Video Form Popup](./video-form-modal/README.md) in "Edit" mode with the existing data pre-filled
- **Why you'd use this**: To update video details (title, URL, duration, etc.)
- **When you click this**: Edit icon button on any table row, or click the product name link in the row

### Delete a video snippet

- **What this does**: Shows a destructive confirmation popup, then deletes the snippet
- **Why you'd use this**: To remove a video snippet from a resource
- **When you click this**: Delete icon button on any table row

### Sync status

- **What this does**: Re-checks whether the Video theme block is active on the storefront
- **Why you'd use this**: After adding or removing the block in the Shopify theme editor
- **When you click this**: "Sync status" button in the theme block banner

### Add section in theme

- **What this does**: Opens the Shopify theme editor with the VideoSection block pre-selected for the current resource template
- **Why you'd use this**: To add the Video section block to the storefront so video snippets display visually
- **When you click this**: "Add section in theme" button in the theme block banner. Plan-gated to Pro+ (`videoSchemaSection`). If on a lower plan, PremiumButton shows an upgrade prompt.

### Switch resource tab

- **What this does**: Filters the table to show video snippets for a different resource type
- **Why you'd use this**: To manage videos attached to a specific resource type (products, collections, articles, or pages)
- **When you click this**: Any of the four tab labels

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Resource tabs | Tabs (4) | Switches between Products, Collections, Articles, Pages |
| Create video schema | Button (primary) | Opens the create popup |
| Sync status | Button (secondary) | Re-checks theme block status |
| Add section in theme | Button (secondary, plan-gated) | Opens Shopify theme editor to add VideoSection block |
| Preview thumbnail | Clickable image | Opens full-size storefront preview popup |

## States

- **Feature locked**: Merchant on Free plan. Video schema requires Growth+. The "Save" button in the form popup shows a PremiumButton upgrade prompt instead of saving.
- **Theme block active**: Banner shows warning tone with "Active" badge. Message explains changes auto-update on the storefront.
- **Theme block inactive**: Banner shows critical tone with "Inactive" badge. Message prompts merchant to add the Video section block.
- **Theme section locked**: "Add section in theme" requires Pro+ (`videoSchemaSection`). Lower plans see an upgrade prompt.
- **Empty table**: No video snippets for the current resource tab. CommonTable shows its default empty state.
- **Tab URL persistence**: Selected tab index is persisted in the URL query string (`?tabindex=N`) so tab state survives navigation.

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ can create video snippets. Pro+ can add the Video theme section to the storefront. Free-plan merchants can view the screen but the Save button shows an upgrade prompt.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Video Form Popup | Create or edit a video snippet | [Video Form Popup](./video-form-modal/README.md) |
| Shopify Theme Editor | Add VideoSection block to storefront | External (Shopify admin) |
| Pricing | Upgrade plan for locked features | /pricing |

## How this connects to other parts of the app

- **CommonSnippet.jsx**: This screen is a thin wrapper around the shared `CommonSnippet` component, which also powers the FAQ and Recipe editors. Video passes `featureName="videoSchema"`, `apiUrl="video-snippet"`, and `liquidBlockName="VideoSection"`.
- **FAQ Snippet Editor**: Uses the same CommonSnippet but with 7 tabs, AI generation, CSV import/export, static FAQ sets, storefront setup guide, and bulk operations — none of which apply to Video.
- **Recipe Snippet Editor**: Also uses CommonSnippet with a different form and `featureName="recipeSchema"`. Recipe excludes the Pages tab.
- **Content Schema hub**: Parent navigation. The "Video" card on /content-schema links here.
- **Dashboard schema status**: The "Video" row under "Content schema" links here with a "Create" button.

## Common questions about this screen

**Q: What's the difference between Content URL, Thumbnail URL, and Embed URL?**
A: Content URL is the direct link to the video file or page (e.g., a YouTube watch URL). Thumbnail URL is the image shown as the video preview in search results. Embed URL is the URL used in an `<embed>` or `<iframe>` tag (e.g., a YouTube embed URL). Google requires at least one of Content URL or Embed URL.

**Q: Why can't I see the "Add section in theme" button?**
A: The Video theme section requires a Pro plan or higher. If you're on Growth, you can create video snippets (which inject JSON-LD for rich results) but can't display the visual Video section on your storefront.

**Q: Do I need the theme section active for video rich results?**
A: No. Video schema (JSON-LD) is injected regardless of whether the theme section is active. The theme section is a visual display of videos on your storefront — a separate feature from the structured data that powers rich results.
