# Schema Preview Panel

[Schema Markup](../README.md)

## What is this?

The right column of the Schema Markup screen. A sticky panel that shows a simulated Google Search result for the currently selected schema type. It updates whenever you click a different schema card on the left.

## How this helps your business

Structured data is invisible on your store pages. Merchants often wonder "is this actually working?" or "what will this look like in Google?" This preview answers both questions instantly. You see exactly what Google will display: the product title with star ratings and price, your organization's knowledge panel with social links, or your local business listing with hours and a map. This builds confidence to enable schemas and reduces support questions about whether the setup is correct.

## What you see here

A card with the heading "{Schema Type} Preview" centered at the top. Below the heading, the preview content changes based on which schema card is selected on the left:

**Product schema preview (BreadcrumbListPreview):**
- A simulated Google search result showing:
  - URL breadcrumb trail
  - Product title as a clickable blue link
  - Star rating (for example: 4.9 out of 5 stars)
  - Price with currency
  - "In Stock" availability badge
  - Product image thumbnail
- A "Run Test" link that opens Google's Rich Results Test with your store URL

**Organization schema preview (OrganizationPreview):**
- Organization logo (50px)
- Organization name in heading style
- Organization category
- Website link button
- Social media links: Facebook, Google, Instagram, LinkedIn, Twitter, Pinterest (only those configured)
- Organization description text

**Local Business schema preview (LocalBusinessPreview):**
- Business images (layout: 1 large image + 2 smaller images)
- Business name and category
- Star rating and review count
- Action buttons: Call, Directions, Website
- Full address
- Business hours
- Social media links

**ProductMerchant / Article / FAQ / Video / Recipe preview (ProductMerchantPreview):**
- A static image showing what that schema type looks like in Google results
- Image varies by type (wider for article/snippet types, narrower for merchant)

**AI benefits box (conditional):**
Below the preview, if the selected schema type has AI search benefits, a highlighted card appears:
- Background: purple/magic color
- Title: "How this helps AI search" with a green "Results" badge
- Description text explaining how the schema helps AI-powered search engines
- Bulleted list of specific benefits

## What you can do from here

### View schema preview

- **What this does**: Shows what the structured data will produce in Google Search results
- **Why you'd use this**: To understand the value of each schema type before enabling it, and to verify your configuration looks correct after setup
- **When you click this**: No click needed. The preview updates automatically when you select a schema card on the left. For Product, Breadcrumb, and ProductReview types, live data is fetched from your store (your actual product title, price, and image appear).
- **What this changes behind the scenes**: Fetches preview data from your store for product-based previews. No data is saved.
- **Business value**: Visual confirmation that structured data is configured correctly

### Click "Run Test" (product preview only)

- **What this does**: Opens Google's Rich Results Test tool in a new browser tab with your store URL pre-filled
- **Why you'd use this**: To verify that Google can actually parse your structured data and show rich results
- **When you click this**: A new tab opens at `https://search.google.com/test/rich-results?url={your-store-url}`
- **What this changes behind the scenes**: Nothing in the app. Google's tool runs an independent validation.
- **Business value**: Definitive confirmation from Google itself that your structured data is valid

## Controls on this screen

No toggles, inputs, or interactive controls. The preview panel is read-only and updates based on card selection in the left column.

## States

- **Loading state**: Skeleton text (15 lines) appears while fetching product preview data from your store
- **Empty state**: When no schema is selected, the first schema in the list is auto-selected and its preview is shown
- **Error state**: If preview data fails to fetch, the skeleton loading may persist or the panel shows without product-specific data

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans. The preview is always visible regardless of whether the schema type is locked or unlocked.
- **Conditions**: Always visible when on the Schema Markup page

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Google Rich Results Test | Validate structured data with Google | External link (opens in new tab) |

## How this connects to other parts of the app

- **Schema Card List**: The card list drives what appears in the preview. They work as a paired left/right layout.
- **Schema Config Popup**: After configuring a schema in the popup (for example, filling in Organization details), the preview updates to reflect the saved values.
- **Theme App Block**: The preview shows what the theme app block will generate on your storefront. What you see in the preview matches what Google will see when it crawls your store.

## Common questions about this screen

**Q: Is the preview showing my actual store data?**
A: For Product, Breadcrumb, and ProductReview previews, yes. The app fetches your real product data (title, price, image). For Organization and LocalBusiness, it shows the values you configured in the setup popup. For other types, it shows a static example image.

**Q: The preview looks good but Google still does not show rich results. Why?**
A: The preview shows what the structured data will produce once Google processes it. Google needs to crawl your pages first, which can take days to weeks. Use the "Run Test" link to verify Google can parse your data. If the test passes, rich results will appear once Google re-indexes your pages.
