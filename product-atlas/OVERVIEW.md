# Webrex: AI SEO Schema, JSON-LD - Product Overview

## Identity

- **Name**: Webrex: AI SEO Schema, JSON-LD
- **URL**: https://apps.shopify.com/webrex-seo-schema
- **Repo**: github.com/Webrex-Studio/seo-schema
- **Category**: SEO / Structured Data
- **One-liner**: JSON-LD for SEO, Schema Markup, FAQ, Breadcrumbs, ChatGPT

## What it does

A Shopify app that automatically generates and injects JSON-LD structured data (schema markup) into store pages. The app requires only minimal input from merchants: most values are pulled directly from the Shopify storefront. Supports Product, Breadcrumb, Organization, LocalBusiness, Article, FAQ, Video, and Recipe schema types. Includes AI-powered FAQ generation, CSV bulk import/export, multi-market schema support (country-specific shipping and returns), and schema error/duplicate detection. All markup is delivered via Shopify theme app blocks: no code editing required.

### Top features

1. One-time schema setup: auto-generated Product and Breadcrumb schema that pulls data from the storefront
2. FAQ schema with AI generation, CSV bulk import, reusable FAQ sets, and theme section display
3. Video and Recipe rich snippet management
4. Multi-market schema for country-specific shipping and return policies
5. Schema error detection and duplicate removal

### Core value prop

Get rich results in Google Search by adding structured data to your Shopify store: one-time setup, no coding required.

## ICP - Who uses this

### Primary persona

Any Shopify store owner wanting better Google Search visibility through structured data.

### Pain points addressed

1. Products do not show rich results (stars, price, availability) in Google
2. Adding schema markup requires developer knowledge
3. No way to manage FAQ, Video, or Recipe structured data at scale

### Job-to-be-done

Make my store's pages eligible for Google rich results without touching code.

### Store profile

- **Size**: All sizes, from new stores to high-volume enterprise
- **Industries**: Horizontal (all store types)
- **Geography**: Global (16 languages, multi-market support)

## Pricing

### Plan structure

Freemium (free tier + 4 paid tiers)

### Plans

| Plan               | Monthly (Basic Shopify) | Advanced addon | Plus addon | Key schema features                                                                                                                    |
| ------------------ | ----------------------- | -------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Free               | $0                      | n/a            | n/a        | Product, Organization, LocalBusiness, Breadcrumb, Article                                                                              |
| Growth             | $9.99                   | +$5            | +$10       | All Free + FAQ, Video, Recipe, ProductMerchant, ProductReview, Market schema (1 market), 38+ review app integration                    |
| Pro                | $29.99                  | +$15           | +$30       | All Growth + FAQ bulk import, FAQ/Video theme sections, static FAQ sets (3), error/duplicate fixing, rich result monitoring, 2 markets |
| Plus               | $99.99                  | +$25           | +$50       | All Pro + multilingual product schema per locale, 5 markets, 10 FAQ sets                                                               |
| Ultimate           | $199.99                 | +$50           | +$100      | All Plus + unlimited markets, unlimited FAQ sets                                                                                       |
| Exclusive (legacy) | $19.99                  | n/a            | n/a        | Lifetime free for early users, hidden unless active                                                                                    |

### Free trial

14 days on all paid plans.

### Custom/Enterprise

No contact-sales tier. Ultimate ($199.99) is the top self-serve plan.

## Users & Roles

| Role              | Sees                      | Can do                                                                  |
| ----------------- | ------------------------- | ----------------------------------------------------------------------- |
| Store owner/admin | All screens gated by plan | Configure schemas, manage FAQ/Video/Recipe, set up markets, view errors |

- **Multi-user**: No (1 shop = 1 user, Shopify standard)
- **Permission model**: Plan-based feature gating only (no in-app roles)

## Positioning

### Competitors

| Competitor                     | How we differ                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------ |
| Schema Plus                    | One-time setup vs ongoing config; multi-market shipping/returns schema               |
| GP JSON-LD Schema & AI SEO     | Reusable FAQ flow + FAQ theme sections (snippet + section both); market-based schema |
| SearchPie: SEO, Speed & Schema | Dedicated schema tool vs bundled SEO suite; deeper schema feature set                |
| Ilana's JSON-LD for SEO (TM)   | AI-powered FAQ generation; multi-market schema; reusable FAQ sets                    |

### Why merchants pick this

- One-time setup convenience: configure once, schema auto-updates from storefront data
- Market-based return and shipping schema setup
- Comprehensive FAQ features: theme section + snippet + reusable sets
- AI-powered FAQ generation

### Why they don't

- Perceived as too costly: most common uninstall/rejection reason is pricing

## Technical

- **Stack**: React 18 (Vite) + Express.js + Shopify Polaris 13.9
- **Database**: MongoDB via Mongoose
- **Locales**: 16 (en, es, fr, de, it, pt, ja, ko, zh, hi, nl, pl, tr, da, sv, cs)
- **Shopify APIs**: Admin API (REST + GraphQL), App Bridge, Theme App Extensions
- **Third-party services**: AWS S3, Mailgun, OpenAI, Anthropic Claude, Sentry, GA4, Hotjar, Clarity, Crisp
- **Webhook subscriptions**: GDPR compliance (customers/data_request, customers/redact, shop/redact)
- **Background jobs**: node-cron (crawling, indexing credits, plan management, backups, email reports)

## Setup & Onboarding

- **Install flow**: One-click from Shopify App Store (OAuth)
- **First-run UX**: Onboarding checklist with suggested features
- **Time to value**: Minutes: core schemas (Product, Breadcrumb) activate automatically on install
- **Required config**: Enable theme app block in Shopify theme editor
- **Optional config**: LocalBusiness details, FAQ content, breadcrumb design, market schema setup

## Meta

- **Intake date**: 2026-06-24
- **Filled by**: Dev (via Claude atlas)
- **App version**: 0.0.6
- **Notes**: This app codebase contains code for many features (meta tags, image optimizer, blog posts, broken links, etc.) but only the Schema/Structured Data feature is active. All other features are excluded from this atlas.
