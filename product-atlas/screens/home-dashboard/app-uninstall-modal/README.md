# App Uninstall Popup

[Dashboard](../README.md)

## What is this?

A multi-step modal triggered by the "Uninstall app" button in the dashboard header. It shows the merchant exactly what they'll lose (structured data, rich results, star ratings), provides a before/after SERP preview using their own product data, asks for an uninstall reason, offers support options, and finally links to Shopify's app removal page.

## How this helps your business

This is the last line of defense against uninstalls. The modal follows a fear-first strategy: before seeing the uninstall button, the merchant sees a critical-tone banner explaining that schema markup will be removed, four specific loss bullets, and a live before/after SERP comparison showing their own product listing stripped of rich results. Support CTAs (live chat, demo call, help center) are positioned prominently because "most merchants uninstall over something our team resolves in minutes." The uninstall reason form captures data for post-churn analysis.

## What you see here

**Modal title:** "Before you uninstall — your SEO progress is at risk"

**Critical warning banner (top):**
- "Uninstalling deletes the rich-result setup on all your listings"
- Paragraph explaining that structured data (ratings, prices, FAQs) will be removed
- "Before you go — let us try to fix it first" with support CTAs:
  - "Start live chat" (primary button)
  - "Schedule a demo call" (Cal.com booking)
  - "Visit help center" (external link)

**Loss bullets (4 items):**
1. All rich results stripped from Google within days
2. Star ratings & prices disappear from listings
3. Search visibility erodes as competitors take your spots
4. Schema setup & settings deleted permanently — reinstalling rebuilds from scratch

**Before/After SERP preview:**
- "Look at what disappears from your listings" heading with warning icon
- Subtitle: "The same listing — today (Before) versus after you uninstall (After)"
- BreadcrumbListPreview showing the merchant's actual product with and without schema
- Colored blocks highlight which elements (stars, price, availability) disappear

**Uninstall reason form (CommonForm):**
- Radio button group with predefined reasons (loaded from `App.mock.jsx`)
- Optional text field for additional details (shown when "Other" is selected)
- Optional "need support" checkbox that reveals additional support CTAs

**Modal footer:**
- Primary action (destructive): "Uninstall" — submits the reason form and opens Shopify's app removal page
- Secondary action: "Cancel" — closes the modal

**Support availability popup (secondary modal):**
If the merchant clicks "Start live chat" outside business hours (India timezone, IST office hours), a secondary modal explains support availability with timezone-adjusted hours and offers "Leave a message" and "Schedule meeting" options.

## What you can do from here

### Start live chat

- **What this does**: Opens Crisp chat widget for immediate support
- **Why you'd use this**: To get help with the issue causing you to consider uninstalling
- **When you click this**: If during business hours (4:00-14:00 GMT, weekdays), opens chat directly. Outside hours, shows a support availability popup with timezone-adjusted hours and alternative options.

### Schedule a demo call

- **What this does**: Opens Cal.com booking page for a Webrex team demo/support call
- **Why you'd use this**: To get a walkthrough or hands-on help

### Visit help center

- **What this does**: Opens the Customerly help center in a new tab
- **Why you'd use this**: To browse support articles for self-service troubleshooting

### Uninstall

- **What this does**: Saves the uninstall reason, logs to Sentry, and opens Shopify's app uninstall page
- **Why you'd use this**: To remove the app from your store
- **When you click this**: Submits the reason form → saves reason to the merchant profile → logs the uninstall event to Sentry error tracking → opens Shopify admin's app removal page in the current window
- **What this changes behind the scenes**: Updates `uninstallReason` on the merchant's profile. The actual app removal happens on Shopify's side.

### Cancel

- **What this does**: Closes the modal without uninstalling
- **When you click this**: Modal closes, no changes made

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Uninstall reason | Radio button group (CommonForm) | Selects why the merchant is uninstalling |
| Additional details | Text field | Free-text elaboration (shown when "Other" is selected) |
| Need support checkbox | Checkbox | Reveals additional support CTAs within the form |

## States

- **SERP preview loading**: Preview data is fetched lazily when the modal opens. Loss bullets and form are shown immediately; preview appears when data arrives.
- **SERP preview loaded**: Before/After comparison shown with merchant's actual product data
- **Support form visible**: "Need support" checkbox expands to show Schedule meeting and Contact Support buttons
- **Outside business hours**: "Start live chat" opens a secondary modal with timezone-adjusted availability message instead of the chat widget

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans (uninstall is always available)

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Shopify App Removal | Uninstall the app | External (Shopify admin) |
| Crisp Chat | Live support | Opens chat widget |
| Cal.com | Demo/support booking | External (Cal.com) |
| Help Center | Support articles | External (Customerly) |

## How this connects to other parts of the app

- **Plan Cancel Popup**: Shares the same SERP preview pattern (BreadcrumbListPreview with before/after labels) and support CTA layout. Both modals use a fear-first retention strategy.
- **Dashboard header**: "Uninstall app" destructive button triggers this modal via a ref
- **Sentry**: Uninstall events are logged as errors for monitoring and post-churn analysis

## Common questions about this screen

**Q: Does clicking "Uninstall" in this modal immediately remove the app?**
A: No. The modal opens Shopify's app management page where you complete the uninstall. The modal itself only saves your reason and opens the link.

**Q: Can I reinstall the app later?**
A: Yes, but your schema setup and settings are deleted permanently. You'll need to configure everything from scratch.

**Q: Why do I see a "support unavailable" popup instead of the chat?**
A: The support team operates from India (IST business hours). Outside those hours, you'll see timezone-adjusted availability and can leave a message or schedule a meeting instead.
