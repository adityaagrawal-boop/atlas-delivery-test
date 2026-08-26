# Video Form Popup

[Video Snippet Editor](../README.md)

## What is this?

A large modal for creating or editing a video snippet. You search for a product, collection, article, or page, then fill in video details: title, alternate title, description, specific description, video URL, thumbnail URL, embed URL, duration, and upload date. The popup saves the snippet via the API and injects the Video schema JSON-LD into the selected resource's page.

## How this helps your business

This is the primary data-entry surface for Video structured data. The form captures all fields required by Google's VideoObject schema specification. Merchants fill in the details once and the app handles the JSON-LD injection — no code editing needed. The save-bar integration follows Shopify's standard unsaved-changes pattern so merchants don't accidentally lose work.

## What you see here

**Modal title:** "Add video schema" (create mode) or "Edit video schema" (edit mode)

**Form fields (CommonForm):**

| Field | Type | Required | Validation | Help text |
| ----- | ---- | -------- | ---------- | --------- |
| Search for products, collections, pages or articles | SearchAutocomplete | Yes (indicator) | Must select a resource | "Select a product, collection, page or article" |
| Video title | Text | Yes (validated) | Non-empty | "Add a title for your video." |
| Alternate title | Text | No | None | "Add an alternative title for your video." |
| Video description | Text | No | None | "Add a brief description of your video." |
| Specific description | Text | No | None | "Provide a clear and specific description of your video." |
| Video URL | URL | No | Valid URL format | "Add the video URL (e.g., YouTube link)." |
| Thumbnail URL | URL | Yes (validated) | Valid URL format | "Add the URL for the video thumbnail image." |
| Embed URL | URL | Yes (validated) | Valid URL format | "Add the video embed URL, typically found in the src attribute of an embed tag." |
| Video duration | Text (pattern) | Yes (validated) | HH:MM:SS format (`^([0-1]?[0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]$`) | "Add duration in HH:MM:SS format" |
| Upload date | Date | Yes (validated) | Valid date | "Add the video's upload date in DD/MM/YYYY format." |

**Field layout:**
- Row 1: Resource search (full width)
- Row 2: Video title + Alternate title (2-column)
- Row 3: Video description + Specific description (2-column)
- Row 4: Video URL + Thumbnail URL + Embed URL (3-column)
- Row 5: Video duration + Upload date (2-column)

**Modal footer:**
- Primary action: "Save" — plan-gated via PremiumButton. If `videoSchema` feature is locked (Free plan), shows an upgrade prompt instead of saving.
- Secondary action: "Cancel" — closes the popup

**Save bar (Shopify):**
When form values differ from the initial values, Shopify's SaveBar appears at the top of the page with Save and Discard buttons. Discard resets the form to its initial state. If the merchant tries to navigate away with unsaved changes, a leave-confirmation dialog appears.

## What you can do from here

### Search for a resource

- **What this does**: Searches products, collections, articles, and pages by title, handle, or ID
- **Why you'd use this**: To select which resource this video snippet attaches to
- **When you use this**: Type in the SearchAutocomplete field. The resource type defaults to the currently selected tab but includes all types in the dropdown.
- **In edit mode**: The resource field is disabled (you can't change which resource a snippet is attached to after creation)

### Save

- **What this does**: Submits the video snippet data to the API
- **Why you'd use this**: To create a new snippet or update an existing one
- **When you click this**: "Save" button in the modal footer
- **What this changes behind the scenes**: Creates or updates a video snippet document. The snippet data is stored and later injected as VideoObject JSON-LD into the resource's page via the theme app block.
- **What happens after**: Success toast ("Added successfully" or "Edited successfully"), table refreshes, modal closes, review feedback popup may appear.

### Cancel

- **What this does**: Closes the popup without saving
- **When you click this**: "Cancel" button or modal close icon

### Discard changes

- **What this does**: Resets the form to its initial values
- **When you click this**: "Discard" button in the Shopify save bar (only visible when form has unsaved changes)

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Resource search | SearchAutocomplete | Searches and selects a product, collection, article, or page |
| Video title | Text input | Required video title |
| Alternate title | Text input | Optional alternate title |
| Video description | Text input | Optional description |
| Specific description | Text input | Optional disambiguating description |
| Video URL | URL input | URL to the video |
| Thumbnail URL | URL input | Required URL to the video thumbnail image |
| Embed URL | URL input | Required embed URL for the video |
| Video duration | Text input (pattern) | Duration in HH:MM:SS format |
| Upload date | Date input | Date the video was uploaded |
| Save | Button (primary, plan-gated) | Submits the form |
| Cancel | Button (secondary) | Closes the popup |
| Discard | Save bar button | Resets form to initial values |

## States

- **Create mode**: All fields empty. Resource search enabled. Title shows "Add video schema".
- **Edit mode**: Fields pre-filled with existing data. Resource search disabled. Upload date converted from stored ISO format to YYYY-MM-DD for the date input. Title shows "Edit video schema".
- **Plan locked**: `videoSchema` feature not available on current plan (Free). Save button shows PremiumButton upgrade prompt. Save bar is hidden even if form changes.
- **Unsaved changes**: Form values differ from initial values. Shopify save bar appears. Navigating away triggers leave-confirmation dialog.
- **Validation errors**: CommonForm shows inline errors for required fields and pattern mismatches (e.g., invalid duration format).

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ can save. Free-plan merchants see the form but can't save (PremiumButton upgrade prompt).

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Pricing | Upgrade plan to unlock saving | /pricing (via PremiumButton) |

## How this connects to other parts of the app

- **CommonForm**: Renders all fields from `getVideoFormFields()` mock. Handles validation, submission, and change tracking.
- **VideoRichSchema.mock.jsx**: Defines the form field configuration and initial values. Any field changes require updating this mock.
- **API endpoint**: `POST /video-snippet` for create/update. Payload includes all form values plus `metaFieldType` from the selected resource.
- **Review feedback**: After successful save, `ReviewModalContext` triggers a review prompt (`ecommerce-schemas-feedback` type).
- **FAQ Form Popup**: Similar pattern using CommonSnippet but with different fields (FAQ title + dynamic Q&A pairs + AI generation). Video has no AI generation.
