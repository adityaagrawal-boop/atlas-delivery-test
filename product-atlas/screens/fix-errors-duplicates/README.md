# Fix Errors & Duplicates

## What is this?

A single-page tool for automatically fixing schema markup errors and removing duplicate structured data from your store. Outdated or conflicting schema from themes and other apps can fail Google's Rich Results Test and prevent rich results from appearing. This page lets merchants enable a 24/7 background process that silently removes errors and duplicates while keeping Webrex schema active.

## How this helps your business

Around 30-40% of Shopify stores have schema errors from themes or other apps — conflicting Product, Review, or Breadcrumb markup that confuses Google and prevents rich results. This feature scans and cleans up the store's markup continuously in the background. One click enables it, and the cleanup runs 24/7 without any manual intervention. Merchants who enable this see their pages pass Google's Rich Results Test and become eligible for rich snippets.

## What you see here

**Page header:**
- Title: "Fix errors & duplicates" with optional video tutorial link
- Back button to previous page

**Warning banner (dismissible, always shown):**
- Title: "Fix schema errors and remove duplicates automatically"
- Explanation: Outdated or duplicate schema from themes and apps can fail Google's Rich Results Test and confuse search engines. 30-40% of stores are affected.
- Note: "Our cleanup keeps Webrex schema active and silently removes conflicting or duplicated markup 24/7 in the background."
- Action button:
  - **When off**: "Fix errors now" (primary button)
  - **When on**: "Stop fixing" (primary button, magic tone — purple)
  - **Plan-gated**: Pro+ required (`removeErrorSchema`). PremiumButton shows upgrade prompt on lower plans.
  - **Tooltip warning**: When Product, ProductMerchant, or ProductReview schemas are not all enabled, shows: "Before starting cleanup, we recommend adding product, merchant, and review schemas from our app."

**Education cards (2-column grid):**

| Card | Title | Button | Links to |
| ---- | ----- | ------ | -------- |
| 1 | "How themes and apps create schema issues?" | "See examples" | Help center article |
| 2 | "Why we rebuild schemas from scratch?" | "Our process" | Help center article |

**Learn more footer:**
- Link to the Shopify schema guide on the help center

## What you can do from here

### Fix errors now / Stop fixing

- **What this does**: Toggles the automated schema cleanup process on or off
- **Why you'd use this**: To enable 24/7 background cleanup of schema errors and duplicates
- **When you click this**: The "Fix errors now" / "Stop fixing" button in the warning banner
- **What this changes behind the scenes**: Sets both `removeScript` and `removeDuplicateScript` flags to true/false via `POST /private-metafield/post`. The cleanup process runs in the background via theme app blocks.
- **What happens after**: Toast "Update successfully". The button label and tone change to reflect the new state.
- **Plan gate**: Pro+ (`removeErrorSchema`). Lower plans see a PremiumButton upgrade prompt.

### See examples / Our process

- **What this does**: Opens a help center article in a new tab
- **Why you'd use this**: To understand why schema errors happen and how Webrex fixes them
- **When you click this**: Button on either education card

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Fix errors now / Stop fixing | Toggle button (plan-gated) | Enables/disables 24/7 schema cleanup |
| See examples | Link button | Opens help center article |
| Our process | Link button | Opens help center article |
| Learn more | Footer link | Opens schema guide |

## States

- **Cleanup off**: Button shows "Fix errors now" (primary). Default state.
- **Cleanup on**: Button shows "Stop fixing" (primary, magic tone — purple highlight).
- **Plan locked (Free/Growth)**: PremiumButton shows upgrade prompt instead of enabling. The button label shows "Fix errors now" but clicking opens the pricing modal.
- **Core schemas not enabled**: Tooltip warning on the button recommending merchants enable Product, ProductMerchant, and ProductReview first. The button still works — it's a recommendation, not a hard block.
- **Loading**: Full-screen Loading spinner while profile data loads.

## Who sees this

- **Roles**: All merchants
- **Plans**: Pro+ can enable cleanup. Free/Growth merchants see the page but the button shows an upgrade prompt.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Help Center (errors) | How themes create schema issues | External (support.webrexstudio.com) |
| Help Center (process) | Why schemas are rebuilt from scratch | External (support.webrexstudio.com) |
| Schema Guide | Full schema documentation | External (support.webrexstudio.com) |
| Pricing | Upgrade to enable cleanup | /pricing (via PremiumButton) |

## How this connects to other parts of the app

- **Private metafield**: The `removeScript` and `removeDuplicateScript` flags are stored in the same private metafield used by Market Schema and other features. Changes save via `POST /private-metafield/post`.
- **Theme app blocks**: The cleanup runs via theme app blocks that detect and remove conflicting schema markup from the storefront.
- **Dashboard schema status**: The "Fix Errors & Duplicates" row is not directly on the dashboard's schema status list, but the feature affects the overall schema health of the store.
- **SchemaDuplicate.jsx**: A separate file exists at `client/Pages/Schema/SchemaDuplicate.jsx` but is NOT routed or imported. Dead code. The `/fix-errors-duplicates` route uses only `SchemaError.jsx`, which handles both errors and duplicates with a combined toggle.

## Common questions about this screen

**Q: Does enabling this affect my store's performance?**
A: No. The cleanup runs in the background via theme app blocks. It doesn't add page load time or affect checkout.

**Q: What happens if I stop fixing?**
A: The cleanup process stops. Existing schema errors and duplicates from other apps/themes will no longer be removed. Webrex's own schema remains unaffected.

**Q: Why does the tooltip recommend enabling Product, Merchant, and Review schemas first?**
A: The cleanup removes conflicting markup from other sources. If you haven't added Webrex's own schemas first, removing other markup could temporarily leave your pages without any structured data. Enabling Webrex schemas first ensures there's clean markup to replace the removed code.

**Q: Is this the same as the duplicate removal feature?**
A: Yes. The toggle enables both `removeScript` (error fixing) and `removeDuplicateScript` (duplicate removal) simultaneously. They're a single feature activated together.
