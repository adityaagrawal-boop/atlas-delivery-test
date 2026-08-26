# Settings

## What is this?

The app settings page where merchants can change the app's display language, view their store profile information, and see their current subscription plan. A "Sync Profile" button refreshes store data from Shopify.

## How this helps your business

Language support lets international merchants use the app in their preferred language (16 options), reducing friction and support requests. The profile and subscription cards give merchants a quick overview of their account without leaving the app.

## What you see here

**Page header:**
- Title: "Settings" with optional video tutorial link
- Primary action: "Sync Profile" button
- Back button with leave confirmation (warns if language form has unsaved changes)

**SaveBar (Shopify App Bridge):**
- Appears when the language selection changes from its saved value
- Save button (submits language form) and Discard button (reverts to saved value)
- Leave confirmation dialog if navigating away with unsaved changes

**Language selector card:**
- Title: "Select language"
- CommonForm with a single dropdown (`select` type) offering 16 languages:
  - English, Czech, Danish, German, Spanish, French, Hindi, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Swedish, Turkish, Chinese
- Default: English (`en`)

**My profile card:**
- 6 read-only info items displayed in a 2-column grid:

| Field | Icon | Data source |
| ----- | ---- | ----------- |
| Store name | StoreIcon | `profileData.storeName` |
| Store URL | LinkIcon | `profileData.shopUrl` |
| Email address | EmailIcon | `profileData.email` |
| Phone number | PhoneIcon | `profileData.phone` |
| Country | FlagIcon | `profileData.country_name` |
| Currency | FinanceIcon | `profileData.currency` |

**My subscription card:**
- 1 read-only info item:

| Field | Icon | Data source |
| ----- | ---- | ----------- |
| Subscription plan | PlanIcon | `profileData.recurringPlanName` |

## What you can do from here

### Change language

- **What this does**: Changes the app's display language for this merchant
- **Why you'd use this**: To use the app in a preferred language
- **When you click this**: Select a language from the dropdown, then click Save in the SaveBar
- **What this changes behind the scenes**: Calls `PUT /user/update` with `{ appLanguage: "<code>" }`. Updates the profile and re-renders all translated text.
- **What happens after**: Toast "Update Successfully". SaveBar hides.

### Sync Profile

- **What this does**: Refreshes the merchant's store data from Shopify
- **Why you'd use this**: After changing store details in Shopify admin (name, email, etc.) to reflect those changes in the app
- **When you click this**: The "Sync Profile" primary action button in the page header
- **What this changes behind the scenes**: Calls `GET /syncProfile`. Updates ProfileContext with fresh Shopify data.
- **What happens after**: Toast "Profile synced successfully". Profile cards update with latest data.

### Discard language change

- **What this does**: Reverts the language dropdown to its previously saved value
- **When you click this**: The "Discard" button in the SaveBar (only visible when language has been changed)
- **What happens after**: SaveBar hides. Dropdown resets.

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Select language | Dropdown (16 options) | Changes app display language |
| Sync Profile | Button (primary action) | Refreshes profile data from Shopify |
| Save | SaveBar button | Saves language change |
| Discard | SaveBar button | Reverts language change |

## States

- **Default**: Language dropdown shows current setting. Profile and subscription cards show data from ProfileContext. SaveBar hidden.
- **Language changed (unsaved)**: SaveBar appears with Save and Discard buttons. Leave confirmation triggers if navigating away.
- **Profile fields empty**: Fields show "-" when data is not available in the profile.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans. No plan gating.

## Where you can go from here

| Destination | What's there | How you get there |
| ----------- | ------------ | ----------------- |
| Previous page | Where merchant came from | Back button |

## How this connects to other parts of the app

- **ProfileContext**: All profile and subscription data comes from ProfileContext. Language change and Sync Profile both update this context.
- **Language system (i18next)**: The saved `appLanguage` value drives the i18next locale, affecting all translated text across the entire app.
- **SaveBar pattern**: Uses the same Shopify App Bridge SaveBar as Market Schema for staged-change UX.
- **PriceInfo (disabled)**: A second tab ("Credit purchase info") with a CommonTable showing AI credit purchase history exists in code but is commented out.

## Common questions about this screen

**Q: Can the merchant change their store name or email here?**
A: No. Profile fields are read-only. They reflect data from Shopify. To change them, update them in Shopify admin and then click "Sync Profile".

**Q: What happens if the merchant changes language and navigates away?**
A: The Shopify SaveBar triggers a leave confirmation dialog. The merchant can choose to stay and save, or leave and discard the change.
