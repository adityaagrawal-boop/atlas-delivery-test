# Exclusions

> Features and routes that exist in code but are NOT live in this app.
> Atlas does not document anything listed here.
> The codebase is a boilerplate that contains many features, but only Schema/Structured Data is active.

---

## Meta Tags

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/MetaTags/, server/backend/controllers/metaTags/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Image Optimizer

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/ImageOptimizer/, server/backend/controllers/imageOptimizer/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Blog Post Automation

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/BlogPost/, server/backend/controllers/blogPost/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Broken Link Detection

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/BrokenLink/, server/backend/controllers/brokenLink/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Page Speed Optimizer

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/PageSpeedOptimizer/, server/backend/controllers/pageSpeed/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Google Index Status

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/GoogleIndex/, server/backend/controllers/googleIndex/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Google Search Console

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/GoogleSearchConsole/, server/backend/controllers/googleSearchConsole/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Google Search Report

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/GoogleSearchReport/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Google Ads

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/GoogleAds/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Technical SEO

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/TechnicalSEO/, server/backend/controllers/technicalSeo/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## SEO Booster

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/SeoBooster/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Speed Booster

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/SpeedBooster/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Sitemap (HTML/XML)

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/HtmlSitemap/, server/backend/controllers/htmlSitemap/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Automation Rules

- **Status**: Disabled
- **Type**: Feature
- **Reason**: Part of boilerplate codebase, not active in this product
- **Code location**: client/Pages/Automation/, server/backend/controllers/automation/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Admin Panel

- **Status**: Disabled
- **Type**: Route
- **Reason**: Internal Webrex staff admin panel, not merchant-facing
- **Code location**: client/Pages/Admin/
- **Affected screens**: n/a
- **Added**: 2026-06-24
- **Action**: Skip entirely. Do not document.

## Breadcrumbs Design Page

- **Status**: Inaccessible
- **Type**: Screen
- **Reason**: No route registered in Routes.jsx, no import, not in main navigation. Only reachable via excluded SeoBooster hub (`/seo-booster/breadcrumbs`). The breadcrumb schema toggle (enable/disable structured data) IS active on the Schema Markup page, but the design/configuration page is dead code.
- **Code location**: client/Pages/Breadcrumbs/
- **Affected screens**: n/a (breadcrumb schema toggle already documented in schema-markup/schema-config-modal)
- **Added**: 2026-06-25
- **Action**: Skip entirely. Do not document.

## Partner Apps

- **Status**: Active but non-core
- **Type**: Route
- **Reason**: Secondary utility route (`/partner-apps`). Showcases recommended partner apps in a tabbed card layout. Not part of the core schema product — promotional/cross-sell page.
- **Code location**: client/CommonComponents/PartnerApp/PartnerApp.jsx
- **Affected screens**: n/a
- **Added**: 2026-06-25 (quality review)
- **Action**: Skip. Not schema-related.

## E-commerce Growth Plan

- **Status**: Active but non-core
- **Type**: Route
- **Reason**: Secondary utility route (`/seo-plan`). PDF viewer for an ecommerce growth plan document with Cal.com meeting booking. Marketing/upsell content, not a schema feature.
- **Code location**: client/Pages/AppBranding/EcommerceGrowth.jsx
- **Affected screens**: n/a
- **Added**: 2026-06-25 (quality review)
- **Action**: Skip. Marketing content.

## One-Time Service Price

- **Status**: Active but non-core
- **Type**: Route
- **Reason**: Secondary utility route (`/pricing/one-time-plan`). Manages one-time charge purchases for custom services. Part of billing infrastructure but not a merchant-facing pricing screen — accessed via deep links.
- **Code location**: client/Pages/Pricing/OneTimeServicePrice.jsx
- **Affected screens**: n/a
- **Added**: 2026-06-25 (quality review)
- **Action**: Skip. Billing utility.

## Custom Plan Modal

- **Status**: Active but non-core
- **Type**: Route
- **Reason**: Secondary utility route (`/pricing/custom-plan/:type`). Custom plan configuration modal accessed via deep link. Internal billing infrastructure.
- **Code location**: client/CommonComponents/CustomizeServiceButton/CustomPlanModal.jsx
- **Affected screens**: n/a
- **Added**: 2026-06-25 (quality review)
- **Action**: Skip. Billing utility.

## One-Time Fix (Technical SEO)

- **Status**: Active but non-core
- **Type**: Route
- **Reason**: Secondary utility route (`/oneTimeCharge`). One-time technical SEO fix purchase. Part of excluded Technical SEO feature set.
- **Code location**: client/Pages/TechnicalSEO/OneTimeFix.jsx
- **Affected screens**: n/a
- **Added**: 2026-06-25 (quality review)
- **Action**: Skip. Part of excluded feature set.

## Core Web Vitals Fix

- **Status**: Active but non-core
- **Type**: Route
- **Reason**: Secondary utility route (`/core-web-vitals`). One-time core web vitals fix purchase. Part of excluded Page Speed feature set.
- **Code location**: client/Pages/PageSpeedOptimizer/OneTimeFixCoreWebVitals.jsx
- **Affected screens**: n/a
- **Added**: 2026-06-25 (quality review)
- **Action**: Skip. Part of excluded feature set.
