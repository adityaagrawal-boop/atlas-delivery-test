# Feedback & Review

## What is this?

Two standalone pages for collecting merchant input. `/feedback` embeds a Frill widget where merchants can submit feature requests, vote on ideas, and view the product roadmap. `/review` provides a star rating (1-5) and text feedback form for submitting app reviews.

## How this helps your business

Merchant feedback directly shapes the product roadmap through the Frill widget, ensuring development effort aligns with real user needs. App reviews improve the Shopify App Store listing ranking and conversion rate. Both channels give merchants a sense of ownership and voice, which reduces churn.

## What you see here

### `/feedback` page

**Frill embedded widget (full page):**
- Third-party Frill widget rendered in an iframe
- Allows merchants to submit feature requests, vote on existing ideas, and browse the product roadmap
- Requires `frillSSOToken` from the merchant's profile to authenticate — page is blank without it
- Widget key: `5a75c18d-d063-49bd-a721-4876e1c559ca`

### `/review` page

**Review card (centered, padded):**
- Title: "Rate us!"
- Subtitle: "How would you Love this app?"
- **Star rating**: 5 clickable star images (filled/blank). Default: 5 stars. Can be pre-set via `?rate=N` URL parameter.
- **Feedback textarea**: CommonForm with a single multiline text field (3 rows). Placeholder: "Enter Your Feedback Here".
- **Submit button**: Primary button that posts the review.

## What you can do from here

### Submit feature request (Feedback page)

- **What this does**: Creates a feature request or votes on an existing idea in the Frill system
- **Why you'd use this**: To request new features or vote on ideas that matter to your store
- **When you click this**: Interact with the Frill widget (third-party UI within the iframe)
- **What this changes behind the scenes**: Managed entirely by Frill. No app-side API calls.

### Submit a review (Review page)

- **What this does**: Submits a star rating and optional text feedback
- **Why you'd use this**: To rate the app and share your experience
- **When you click this**: Set star rating by clicking a star, optionally type feedback, click "Submit"
- **What this changes behind the scenes**: Calls `POST /update/review` with `{ review: { feedBack: "...", rate: N } }`. Clears the form after submission.

## Controls on this screen

### Feedback page

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Frill widget | Embedded iframe | Feature requests, voting, roadmap browsing |

### Review page

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Star rating (×5) | Clickable images | Sets review rating 1-5 |
| Feedback textarea | Text input (multiline) | Free-text review feedback |
| Submit | Button (primary) | Posts review to server |

## States

### Feedback page
- **SSO token present**: Frill widget renders and authenticates the merchant automatically.
- **SSO token missing**: Page is blank (no fallback UI).

### Review page
- **Default**: 5 stars selected, empty textarea.
- **Pre-filled rating**: If navigated via `?rate=N` URL parameter, that rating is pre-selected (used by ReviewPopup prompts).
- **After submission**: Feedback state clears. No redirect or toast.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans. No plan gating.
- **Feedback page condition**: Only renders content if `profileData.frillSSOToken` exists.

## Where you can go from here

| Destination | What's there | How you get there |
| ----------- | ------------ | ----------------- |
| Frill (within iframe) | Feature requests, roadmap | Interact with Frill widget |

## How this connects to other parts of the app

- **ReviewPopup (global)**: A separate `ReviewPopup.jsx` component triggers review prompts automatically based on time intervals and feature adoption. It can deep-link to `/review?rate=N` with a pre-set rating.
- **ReviewContext**: Global context (`ReviewModalContext`) controls the review popup state. Not directly used by these pages.
- **Frill SSO**: The `frillSSOToken` is generated server-side and stored in the merchant profile. Without it, the feedback page has no content.
- **CreditOnReview (disabled)**: A badge component exists that would offer 40 AI meta tag credits for leaving a review, but it's currently disabled (returns early).

## Common questions about this screen

**Q: Why is the feedback page blank?**
A: The Frill widget requires a `frillSSOToken` in the merchant's profile. If the token is missing or not yet generated, the page shows nothing.

**Q: Can merchants edit or delete their reviews?**
A: The `/review` page only handles submission. There's no edit or delete UI. Review management happens on the server side.

**Q: How does the star pre-fill work?**
A: Navigating to `/review?rate=3` sets the initial star rating to 3. This is used by the automated ReviewPopup component to carry the merchant's initial sentiment into the review form.
