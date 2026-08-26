# Video Snippet Table

[Video Snippet Editor](../README.md)

## What is this?

The main content area on each of the four resource tabs (Products, Collections, Articles, Pages). It lists all video snippets attached to resources of the selected type in a paginated, searchable IndexTable. Each row shows the product/resource name, video title, content URL, and action buttons for editing and deleting.

## How this helps your business

This table gives merchants a clear overview of which resources have video structured data attached. The search filter helps find specific entries across large catalogs. External storefront links let merchants verify their pages directly.

## What you see here

**Table columns:**

| Column | What it shows |
| ------ | ------------- |
| Title | Resource name (product/collection/article/page) with a clickable link that opens the edit popup. External link icon opens the resource's storefront page in a new tab. |
| For | Video title (`name` field) — the title of the video snippet |
| Content Url | The video URL with a clickable external link to open it in a new tab |
| Actions | Edit (pencil icon) and Delete (trash icon) buttons |

**Search filter:**
- Searches by product title, product GID, or video title
- Placeholder: "Search by [resource type] title, GID, or FAQ title"

**Pagination:**
- Inherited from CommonTable. Standard Polaris pagination controls.

**Empty state:**
- When no video snippets exist for the current resource tab, CommonTable shows its default empty state.

## What you can do from here

### Search for a video snippet

- **What this does**: Filters the table to rows matching the search query
- **Why you'd use this**: To find a specific video snippet by resource name, ID, or video title
- **When you use this**: Type in the search field above the table

### Edit a video snippet

- **What this does**: Opens the [Video Form Popup](../video-form-modal/README.md) in "Edit" mode
- **Why you'd use this**: To update video details
- **When you click this**: Click the resource name link in the Title column, or the Edit (pencil) icon in the Actions column

### Delete a video snippet

- **What this does**: Opens a destructive confirmation popup
- **Why you'd use this**: To remove a video snippet from a resource
- **When you click this**: Delete (trash) icon in the Actions column

### Visit resource on storefront

- **What this does**: Opens the resource's storefront page in a new tab
- **Why you'd use this**: To verify that the video snippet appears correctly on the live page
- **When you click this**: External link icon next to the resource name in the Title column. Only visible when the store domain is known and the resource has a handle.

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Search field | Text input | Filters table rows by resource title, GID, or video title |
| Edit button | Icon button (pencil) | Opens the edit popup for that row |
| Delete button | Icon button (trash) | Opens the delete confirmation popup |
| External link (Title) | Icon link | Opens the resource's storefront page |
| External link (Content URL) | Icon link | Opens the video URL in a new tab |
| Pagination | CommonTable pagination | Navigates between pages of results |

## States

- **No results**: Search query matches nothing. CommonTable shows empty state.
- **Loading**: CommonTable shows loading skeleton while fetching data.
- **Populated**: Table shows rows with video snippets for the current resource type.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view the table. Creating/editing requires Growth+ (enforced by the form popup's plan gate, not the table itself).

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Video Form Popup | Edit a video snippet | [Video Form Popup](../video-form-modal/README.md) |
| Storefront page | View resource on live store | External (storefront URL) |
| Video URL | View the video | External (content URL) |

## How this connects to other parts of the app

- **CommonTable**: Wraps the IndexTable with pagination, sorting, and search. The table fetches data from `GET /list/video-snippet/{resource}` where `{resource}` is `product`, `collection`, `article`, or `page`.
- **Video Form Popup**: Row clicks and edit buttons open the form popup.
- **Delete confirmation**: Delete buttons trigger the BannerModal in the parent route-hub.
