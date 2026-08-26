# AI-Readiness Overview

[Dashboard](../README.md)

## What is this?

A card at the top of the dashboard that shows two things side by side: a circular progress indicator displaying the merchant's "AI-readiness" percentage, and a live SERP preview of their own product showing what structured data looks like in Google search results.

## How this helps your business

The AI-readiness score creates a completion incentive. Merchants see "Your store is 57% AI-ready" and instinctively want to reach 100%. The copy below the score tells them exactly what to do next: "4 of 7 outcomes are live. One quick step lifts you to 71%." This gentle nudge drives schema activation without being pushy. The SERP preview alongside the score shows concrete, real-world proof — the merchant sees their own product with stars, prices, and rich snippets, validating that the effort is worth it.

## What you see here

**Left side — Progress score:**
- Circular progress ring (ProgressCircle component) with percentage in the center
- "Your store is X% AI-ready" heading
- Dynamic subtitle:
  - If all schemas enabled: "All 7 schemas are live. Your store is fully optimized!"
  - If partial: "X of 7 outcomes are live. One quick step lifts you to Y%."

**Right side — SERP preview:**
- BreadcrumbListPreview component showing a Google search result card
- Uses the merchant's actual first product (fetched via `/get/schema/meta/product`)
- Shows product title, URL, price, star rating, availability — all rendered from real store data
- Falls back to a placeholder example product if the fetch hasn't completed
- Compact view with colored blocks highlighting schema-powered elements
- "Run test" link to Google's Rich Results Test tool

**Layout:** Two-column grid (40% score / 60% preview) on desktop, stacked on mobile.

## What you can do from here

### Run rich results test

- **What this does**: Opens Google's Rich Results Test with the product URL
- **Why you'd use this**: To verify that Google can parse the structured data on your product page
- **When you click this**: Opens the test tool in a new tab with the product's live URL pre-filled

## Controls on this screen

No toggles or inputs. Read-only overview.

## States

- **Score at 0%**: No schemas enabled — progress ring is empty
- **Score partial**: Ring partially filled, subtitle shows next-step improvement
- **Score at 100%**: Ring fully filled, celebration subtitle
- **SERP preview loading**: Placeholder product data shown while the real product is fetched via GraphQL
- **SERP preview loaded**: Merchant's actual product with real title, price, rating, URL

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans. The score counts 7 schema types; some require paid plans to enable, but the score counts all of them regardless.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Rich Results Test | Validate schema in Google | External (Google) |

## How this connects to other parts of the app

- **Schema Markup**: Enabling more schema types on /schema-markup increases the AI-readiness score
- **FeatureUtilization.mock**: The 7 schema types counted are defined in `featureAnalysis` — Product, ProductMerchant, ProductReview, Organization, LocalBusiness, Breadcrumb, Article
- **BreadcrumbListPreview**: Reuses the same SERP preview component found on Schema Markup and Plan Cancel Popup screens

## Common questions about this screen

**Q: Why does my score show less than I expected?**
A: The score only counts the 7 core schema types (Product, ProductMerchant, ProductReview, Organization, LocalBusiness, Breadcrumb, Article). Content schemas (FAQ, Video, Recipe) and market schemas are not included in this score.

**Q: The SERP preview shows a placeholder product, not mine.**
A: The preview fetches your first product via GraphQL. If you have no products in your store yet, or the fetch is still loading, a placeholder is shown.
