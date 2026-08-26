# Dashboard

## What is this?

The landing page merchants see after logging in. It provides a top-level overview of schema health: an AI-readiness score showing how many schema types are active, a live SERP preview using the merchant's own product data, a full schema status list with per-type on/off status and quick-action buttons, theme extension status, and a get-started callout for new merchants.

## How this helps your business

This is the first thing merchants see every time they open the app. The AI-readiness score (e.g., "Your store is 57% AI-ready") creates a completion drive — merchants want to reach 100%. The live SERP preview shows concrete proof of what structured data does for their listings. The schema status section makes it obvious which schema types are enabled and which aren't, with one-click setup buttons. Together, these elements drive activation: even merchants who installed the app and forgot about it get re-engaged when they see their score and the gap between current and potential.

## What you see here

**Page header:**
- Title: "Dashboard"
- Primary action: "Uninstall app" (destructive button, opens [App Uninstall Popup](./app-uninstall-modal/README.md))

**Theme extension status card:**
- "Theme extension status" heading with Active/Inactive badge
- "Sync status" button to re-check the theme block status
- "Activate embeds" button (if inactive) — opens Shopify theme editor to enable the app embed

**AI-readiness overview card:**
See [Features Overview](./features-overview/README.md) — circular progress score + SERP preview.

**Schema status section:**
See [Schema Status](./schema-status/README.md) — three grouped cards listing all schema types with status and actions.

**Get-started callout:**
- Polaris CalloutCard with illustration
- "Boost Your Store's Visibility" heading
- "Turn on schema markup to appear in Google rich results..." description
- "Configure schema markup" primary CTA → navigates to /schema-markup

## What you can do from here

### Activate theme embed

- **What this does**: Opens the Shopify theme editor with the app embed pre-selected for activation
- **Why you'd use this**: The theme app block must be active for structured data to appear on your storefront. This is required for the app to function.
- **When you click this**: "Activate embeds" button appears when the embed is inactive. Opens Shopify theme editor in a new tab.

### Sync theme status

- **What this does**: Re-checks whether the theme app block is currently active
- **Why you'd use this**: After enabling or disabling the embed in the Shopify theme editor, sync to update the badge
- **When you click this**: Fetches current app block status and updates the Active/Inactive badge

### Configure schema markup

- **What this does**: Navigates to the Schema Markup setup page
- **Why you'd use this**: To set up or modify schema types
- **When you click this**: Navigates to /schema-markup

### Uninstall app

- **What this does**: Opens the multi-step uninstall flow
- **Why you'd use this**: To remove the app from your store
- **When you click this**: Opens the [App Uninstall Popup](./app-uninstall-modal/README.md) with schema loss warning, reason form, and uninstall link

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Sync status | Button | Re-checks theme embed Active/Inactive state |
| Activate embeds | Button | Opens Shopify theme editor to enable the app embed |

## States

- **Loading**: Skeleton card while app status and profile data load
- **Theme embed active**: Green "Active" badge, no "Activate embeds" button
- **Theme embed inactive**: Yellow "Inactive" badge, "Activate embeds" button shown
- **All schemas live**: AI-readiness score at 100%, "All 7 schemas are live" message
- **Partial schemas**: Score < 100%, "X of 7 outcomes are live" message with next-step score

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans. Schema-specific features in the status section are plan-gated per type.
- **Conditions**: Only shown after onboarding is complete (`isOnBoardingDone` flag). First-run merchants see the InitialOnboarding modal instead.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Schema Markup | Configure schema types | [Schema Markup](../schema-markup/README.md) |
| Content Schema editors | Create FAQ/Video/Recipe snippets | [Content Schema](../content-schema/README.md) |
| Market Schema | Set up market-based shipping/returns | Market Schema |
| Shopify Theme Editor | Activate/deactivate theme embed | External (Shopify admin) |
| Rich Results Test | Test schema validity in Google | External (Google) |

## How this connects to other parts of the app

- **Schema Markup**: The get-started callout and schema status "Set up"/"Config" buttons link here
- **Content Schema editors**: "Create" buttons on FAQ/Video/Recipe rows navigate to the respective snippet editor
- **Market Schema**: "Set up" on the market-based schema row navigates to /market-schema
- **InitialOnboarding**: A separate modal overlay shown when `isOnBoardingDone` is false — documented separately
- **AppUninstall**: The "Uninstall app" header action opens this modal

## Common questions about this screen

**Q: What does the AI-readiness score measure?**
A: It counts how many of the 7 schema types (Product, ProductMerchant, ProductReview, Organization, LocalBusiness, Breadcrumb, Article) are currently enabled. Each enabled schema type adds to the percentage.

**Q: Why does the theme extension show "Inactive"?**
A: The app's theme embed block needs to be enabled in your Shopify theme editor. Click "Activate embeds" to open the editor and enable it. Without this, structured data won't appear on your storefront.

**Q: I just enabled a schema but the score didn't change.**
A: The score reads from your store's metafield status. It updates after you save a schema configuration on the Schema Markup page and return to the dashboard.
