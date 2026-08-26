# Support

## What is this?

A multi-channel support hub where merchants can reach the Webrex team via WhatsApp, live chat, scheduled meetings, the help center, or email. Each channel is presented as a card with a single action button.

## How this helps your business

Accessible support reduces churn — merchants who can quickly get help are more likely to resolve issues and continue using the app. Offering multiple channels (chat, WhatsApp, video call, self-service docs, email) accommodates different preferences and time zones. The email copy-to-clipboard feature and pre-filled WhatsApp messages reduce friction in reaching out.

## What you see here

**Page header:**
- Title: "Support"
- Back button to previous page

**Help header card:**
- Title: "How can we help you?"
- Subtitle: "Choose from our support options below to get the help you need."
- Email banner (secondary background): Shows `webrexseosupport@webrexstudio.com` with a "Copy" button and tooltip

**Support option cards (2-column grid):**

| Card | Icon | Color | Title | Action button |
| ---- | ---- | ----- | ----- | ------------- |
| WhatsApp Chat | ChatIcon | success | WhatsApp Chat | "Chat on WhatsApp" |
| Live chat support | ChatIcon | info | Live chat support | "Live chat support" (opens Crisp) |
| Schedule a Meeting | CalendarIcon | warning | Schedule a Meeting | "Schedule Meeting" (opens Cal.com) |
| Help Center | QuestionCircleIcon | magic | Help Center | "Visit Help Center" |

WhatsApp card only shows if the `WHATSAPP_SUPPORT_NUMBER` environment variable is configured.

## What you can do from here

### Chat on WhatsApp

- **What this does**: Opens WhatsApp Web/app with a pre-filled message to the support number
- **Why you'd use this**: For quick, informal support via messaging
- **When you click this**: "Chat on WhatsApp" button
- **What this changes behind the scenes**: Nothing. Opens `wa.me` URL in new tab with message: "Hi Webrex team! Need help with your [app name]."

### Live chat support

- **What this does**: Opens the Crisp live chat widget in the app
- **Why you'd use this**: For instant real-time chat support within the app
- **When you click this**: "Live chat support" button
- **What this changes behind the scenes**: Triggers Crisp chat widget to open via `ContactCrispSupport` component.

### Schedule a Meeting

- **What this does**: Opens a Cal.com booking modal for a free store schema audit
- **Why you'd use this**: For in-depth support that requires a video call
- **When you click this**: "Schedule Meeting" button
- **What this changes behind the scenes**: Opens Cal.com modal for `webrex-studio/free-store-schema-audit`. Pre-fills merchant name and email.

### Visit Help Center

- **What this does**: Opens the Webrex help center documentation in a new tab
- **Why you'd use this**: For self-service support and browsing guides
- **When you click this**: "Visit Help Center" button
- **What this changes behind the scenes**: Nothing. Opens `support.webrexstudio.com/en/collections/8301-shopify-schema-guide` in new tab.

### Copy support email

- **What this does**: Copies the support email address to the clipboard
- **Why you'd use this**: To send a detailed support request via email
- **When you click this**: "Copy" button next to the email address
- **What happens after**: Toast "Email copied to clipboard". Button tooltip changes to "Copied!" for 2 seconds.

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Chat on WhatsApp | Button (primary) | Opens WhatsApp with pre-filled message |
| Live chat support | Button (primary) | Opens Crisp chat widget |
| Schedule Meeting | Button (primary) | Opens Cal.com booking modal |
| Visit Help Center | Button (primary) | Opens help center in new tab |
| Copy | Button (slim) | Copies support email to clipboard |

## States

- **Default (only state)**: All cards render immediately. WhatsApp card hidden if env var not set. No loading, no errors, no empty states.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans. No plan gating.

## Where you can go from here

| Destination | What's there | How you get there |
| ----------- | ------------ | ----------------- |
| WhatsApp | Support chat | "Chat on WhatsApp" button |
| Crisp chat | Real-time support | "Live chat support" button |
| Cal.com | Meeting scheduling | "Schedule Meeting" button |
| Help Center | Documentation | "Visit Help Center" button |
| Previous page | Where merchant came from | Back button |

## How this connects to other parts of the app

- **CalMeeting component**: Shared with the Onboarding modal — same `calLink` (`webrex-studio/free-store-schema-audit`).
- **ContactCrispSupport component**: Also used by the floating context help popover (`CommonComponents/Support/Support.jsx`) throughout the app.
- **ProfileContext**: Merchant name and email used to pre-fill Cal.com booking.

## Common questions about this screen

**Q: Why might the WhatsApp option not appear?**
A: It only shows if the `WHATSAPP_SUPPORT_NUMBER` environment variable is configured. If missing, the card is filtered out.

**Q: Is the live chat available 24/7?**
A: The Crisp widget is always available. Whether a live agent is online depends on support team hours.
