# Schema Config Popup

[Schema Markup](../README.md)

## What is this?

A popup window that opens when you click "Set up" or "Config" on a non-snippet schema card. This is where you turn a schema type on or off, fill in its configuration form (if it has one), and see a live preview of the structured data. The popup adapts its content based on which schema type you opened it for.

## How this helps your business

This is where the one-time setup happens. For schemas like Organization and LocalBusiness, you fill in your business details once and the app generates structured data on every page of your store automatically. For Product and Breadcrumb, you just hit "Turn on" and the app pulls everything it needs from your Shopify storefront. The popup also shows educational cards explaining what each schema type unlocks and how it helps with AI-powered search engines, so you understand the value before committing.

## What you see here

The popup has a header, a body, and action buttons at the bottom.

**Header:**
- Schema type title (for example: "Local business schema")
- Status badge next to the title: "On" (green) if currently enabled, "Off" (yellow/warning) if disabled

**Body (varies by schema type):**

**For schemas WITHOUT a form (Product, Breadcrumb):**
- Educational info cards only (see Info Cards section below)
- No form fields needed because the app pulls data directly from your Shopify storefront

**For schemas WITH a form (Organization, LocalBusiness, ProductMerchant, Article):**
- A two-column layout inside the popup:
  - Left side (3fr): Configuration form built with CommonForm
  - Right side (2fr): Live preview that updates as you fill in the form
- Form fields vary by schema type (see Controls section below)

**Info Cards (appear for all schema types, inside the popup body):**
Three optional educational cards in a 3-column grid:

1. "What this unlocks" card (purple/magic background, left border accent):
   - Bulleted list of benefits this schema enables
   - Optional note text at the bottom

2. "How this helps AI search" card (blue/info background, left border accent):
   - Description of how the schema improves visibility in AI-powered search
   - Bulleted list of specific AI search benefits

3. "Safety & Control" card (gray/secondary background):
   - Bulleted list of safety assurances (what the app will not do, what the merchant controls)

Not all schema types show all three cards. The cards appear based on the schema type's configuration.

**Rich Results Validation section (conditional):**
If the theme app block is enabled on your store, a card appears at the bottom:
- Heading: "Validate with Google (Optional)" with a green "Live" badge
- Text explaining you can test your structured data with Google's tool
- A link to Google's Rich Results Test with your store URL pre-filled

**Case Study section:**
A results preview showing example store performance improvements from enabling this schema type.

**Action buttons at the bottom of the popup:**

The buttons change based on your plan and the schema state:

| Scenario | Primary button | Secondary buttons |
| -------- | -------------- | ----------------- |
| Free schema, currently off, no form | "Turn on" | "Cancel" |
| Free schema, currently on, no form | "Turn off" | "Cancel" |
| Free schema, currently off, has form | "Turn on" (submits form + enables) | "Cancel" |
| Free schema, currently on, has form | "Turn off", "Save" | "Cancel" |
| Paid schema, plan too low (locked) | "Unlock Paid Feature" (upgrade button) | "Cancel" |
| Paid schema, unlocked, currently off | "Turn on" (submits form + enables) | "Cancel" |
| Paid schema, unlocked, currently on | "Turn off", "Save" | "Cancel" |
| Dependency locked (Product not enabled) | Disabled button with tooltip | "Cancel" |

**Shopify Save Bar:**
When you change any form field, a save bar appears at the top of the Shopify admin frame with "Save" and "Discard" buttons. This is the standard Shopify unsaved-changes indicator.

## What you can do from here

### Turn on a schema

- **What this does**: Enables the schema type for your store. Structured data starts appearing on your store pages via the theme app block.
- **Why you'd use this**: To start getting rich results in Google for this schema type
- **When you click this**: 
  1. If the schema has a form: your form values are saved first, then the schema is turned on
  2. If the schema has no form: the schema is turned on immediately
  3. A success toast message appears
  4. The popup closes
  5. The schema card in the list updates to show "Live" status
- **What this changes behind the scenes**: Saves the on/off state to your Shopify private metafield. The theme app block reads this state and starts injecting the structured data into your store pages.
- **Business value**: Your store pages become eligible for Google rich results for this schema type

### Turn off a schema

- **What this does**: Disables the schema type. Structured data is removed from your store pages.
- **Why you'd use this**: If you no longer want this schema type active, or if you want to reconfigure before re-enabling
- **When you click this**:
  1. The schema is turned off
  2. A success toast message appears
  3. The popup closes
  4. The schema card updates to show "Off" status
- **What this changes behind the scenes**: Updates the on/off state in the private metafield. Theme app block stops injecting this schema type.
- **Business value**: Clean removal without affecting other schema types

### Save configuration changes

- **What this does**: Saves your form field changes without changing the on/off state
- **Why you'd use this**: When you need to update business details (address, hours, social links) on a schema that is already live
- **When you click this**:
  1. Form values are validated
  2. Values are saved to the Shopify private metafield
  3. A success toast appears
  4. The save bar disappears
  5. The live preview in the popup updates to reflect saved values
- **What this changes behind the scenes**: Updates the configuration values stored in the private metafield. The theme app block uses these values next time it renders the structured data.
- **Business value**: Keep your structured data accurate as your business evolves

### Discard form changes

- **What this does**: Reverts all form fields to their last saved values
- **Why you'd use this**: If you started editing but changed your mind
- **When you click this**:
  1. All form fields reset to their previously saved values
  2. The save bar disappears
  3. The live preview reverts
- **What this changes behind the scenes**: Nothing. No data is saved or changed.

### Upgrade plan (locked schemas)

- **What this does**: Navigates to the pricing page to upgrade your plan
- **Why you'd use this**: When you want to access ProductMerchant, ProductReview, or snippet schemas and you are on the Free plan
- **When you click this**:
  1. The popup closes
  2. You are taken to the /pricing page
- **What this changes behind the scenes**: Nothing until you complete the plan upgrade on the pricing page
- **Business value**: Direct path to unlocking advanced schema types

### Open Google Rich Results Test

- **What this does**: Opens Google's validation tool in a new browser tab
- **Why you'd use this**: To confirm Google can parse your structured data correctly
- **When you click this**: A new tab opens at Google's Rich Results Test with your store URL pre-filled
- **What this changes behind the scenes**: Nothing in the app
- **Business value**: Definitive third-party validation that your setup is correct

### Cancel

- **What this does**: Closes the popup without saving
- **Why you'd use this**: If you opened the popup by accident or decided not to make changes
- **When you click this**: The popup closes. Any unsaved form changes are discarded.

## Controls on this screen

Controls vary by schema type. Here are the form fields for each:

### Organization schema form fields

- **Business name**: Text input. Your company or brand name as it should appear in Google's knowledge panel. Default: empty.
- **Logo**: Image URL input. Your brand logo. Default: empty.
- **Website URL**: Text input. Your main website URL. Default: your Shopify store URL.
- **Social profiles**: Multiple URL inputs for Facebook, Instagram, Twitter/X, LinkedIn, Pinterest, Google. Each is optional. These appear as social links in your Google knowledge panel.
- **Description**: Text area. Brief description of your organization. Default: empty.

### LocalBusiness schema form fields

- **Business name**: Text input. Your physical business name. Default: empty.
- **Business type**: Dropdown. The type of business (Restaurant, Store, Professional Service, etc.). Default: empty.
- **Street address**: Text input. Default: empty.
- **City**: Text input. Default: empty.
- **State/Province**: Text input. Default: empty.
- **Postal code**: Text input. Default: empty.
- **Country**: Text input. Default: empty.
- **Phone number**: Text input. Default: empty.
- **Price range**: Dropdown or text. Indicator of price level. Default: empty.
- **Business hours**: Structured input for opening/closing times per day. Default: empty.
- **Rating**: Number input for aggregate rating. Default: empty.
- **Review count**: Number input. Default: empty.

### ProductMerchant schema form fields

- **Shipping policy details**: Configuration for shipping structured data
- **Return policy details**: Configuration for return/refund structured data
- Uses market-based default settings from the Market Schema configuration

### Article schema form fields

- **Article metadata**: Configuration for blog article structured data

## States

- **Loading state**: Form fields show loading placeholders while existing configuration loads from the private metafield
- **Empty state**: Form fields are empty (first-time setup). Info cards and preview still appear.
- **Error states**:
  - Form validation error: Individual field error messages appear below invalid fields
  - Save failure: Toast error message appears. Form retains the attempted values so you can retry.
  - Dependency lock: "Enable product Schema first" tooltip appears on the action button. The entire popup form is effectively read-only.

## Who sees this

- **Roles**: All merchants
- **Plans**: 
  - Free plan: Can configure Product, Organization, LocalBusiness, Breadcrumb, Article schemas
  - Growth plan and above: Can also configure ProductMerchant and ProductReview schemas
  - Free plan merchants see a "Unlock Paid Feature" button instead of "Turn on" for paid schemas
- **Conditions**: Opens only when clicking "Set up" or "Config" on a non-snippet schema card. Does not open for snippet schemas (those navigate to /content-schema instead).

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Schema Markup (back) | Return to schema list | Closes popup, stays on /schema-markup |
| Pricing | Upgrade plan to unlock paid schemas | /pricing (via PremiumButton) |
| Google Rich Results Test | Validate structured data | External link (new tab) |

## How this connects to other parts of the app

- **Schema Card List**: The card list determines which schema type this popup configures. After saving, the card's status badge updates.
- **Schema Preview Panel**: After saving configuration, the preview panel on the main screen reflects the new values.
- **Theme App Block**: Configuration saved here is read by the theme app block on the storefront. Changes appear on the live store once Google re-crawls.
- **Market Schema (/market-schema)**: ProductMerchant schema uses default shipping/return settings from Market Schema configuration. If you set up markets, those defaults pre-fill here.
- **Pricing (/pricing)**: The upgrade button navigates here for plan-locked schemas.

## Common questions about this screen

**Q: I filled in the Organization form but the preview still looks empty. What is wrong?**
A: The preview inside the popup updates as you type. If you do not see changes, try saving first and re-opening the popup. The preview on the main screen (right column) updates after you save and close.

**Q: I turned on a schema but the "Live" badge on the card shows "Off". What happened?**
A: This can happen if the save failed silently. Try opening the popup again and clicking "Turn on" once more. Check for any error toast messages.

**Q: Can I configure a schema without turning it on?**
A: Yes. You can fill in form fields and save without enabling the schema. The "Save" button stores your configuration. The "Turn on" button both saves and enables. This is useful if you want to prepare your configuration before going live.

**Q: What happens to my configuration if I turn a schema off?**
A: Your configuration is preserved. Turning a schema off only stops the structured data from appearing on your store. When you turn it back on, your previous settings are still there.
