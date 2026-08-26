# Onboarding

## What is this?

A first-run modal overlay that appears when a merchant installs the app. It shows a single step — a Cal.com scheduling embed for booking a free store schema audit demo. When the merchant finishes, the app auto-enables Product and Breadcrumb schemas and marks onboarding as complete.

## How this helps your business

New merchants often install the app and don't know where to start. This onboarding modal removes that friction by immediately connecting them with the support team via a demo booking, ensuring they get hands-on guidance. Auto-enabling Product and Breadcrumb schemas on finish means the store starts generating structured data immediately — even if the merchant doesn't explore the app further right away. Early support contact also reduces churn by building a relationship before the trial expires.

## What you see here

**Modal overlay (full-screen, unclosable):**
- The modal covers the entire app. The close button and tertiary buttons are hidden via CSS injection.
- Title is hidden (`titleHidden={true}`), modal size is "large".

**Progress bar (top):**
- Horizontal step indicator showing one step: "Book Onboarding Demo". Rendered by OnBoardingSteps component.

**Cal.com scheduling embed (main content):**
- Inline Cal.com widget for `webrex-studio/free-store-schema-audit`.
- Pre-fills the merchant's store name and email from their profile.
- Takes up the full scrollable area (min-height: `calc(100vh - 250px)`).

**Footer buttons:**
- **Finish** button (primary) — visible since there's only one step. Completes onboarding.
- **Prev** button — hidden on step 1 (replaced with empty span).

## What you can do from here

### Book a demo

- **What this does**: Lets the merchant schedule a free schema audit demo with the Webrex support team
- **Why you'd use this**: To get hands-on guidance setting up structured data for your store
- **When you click this**: Select a time slot in the Cal.com embed (this is an embedded third-party scheduling widget — interactions happen within the Cal.com iframe)
- **What this changes behind the scenes**: Creates a Cal.com booking. No app-side data changes until "Finish" is clicked.

### Finish onboarding

- **What this does**: Completes the onboarding flow and redirects to the dashboard
- **Why you'd use this**: After booking a demo (or choosing to skip it) to enter the main app
- **When you click this**: The "Finish" button in the modal footer
- **What this changes behind the scenes**: Calls `PUT /user/update` with `{ isOnBoardingDone: true, schemaData: { product: true, breadcrumb: true } }`. This marks onboarding as complete (modal won't show again) and auto-enables Product and Breadcrumb schemas for the store.
- **What happens after**: Modal closes, merchant lands on the Dashboard.

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Finish | Button (primary) | Completes onboarding, enables schemas, navigates to dashboard |
| Prev | Button (primary, hidden on step 1) | Goes to previous step (not visible in current single-step flow) |

## States

- **First visit (default)**: Modal opens automatically over the app. Cal.com embed loads inline. Merchant can browse the scheduling widget and click "Finish" at any time.
- **Returning (incomplete)**: If the merchant navigated away without finishing (e.g., browser refresh), the modal reappears. The `stepCount` from the profile determines which step to resume on (currently always step 1).
- **Completed**: Once `isOnBoardingDone` is true in the profile, the modal never appears again. The merchant sees the normal dashboard.

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans (Free through Ultimate). No plan gating — every new install sees this.
- **Condition**: Only shown when `profileData.isOnBoardingDone === false` (checked in Routes.jsx line 189).

## Where you can go from here

| Destination | What's there | How you get there |
| ----------- | ------------ | ----------------- |
| Dashboard | Main app homepage | Click "Finish" |
| Cal.com booking | External scheduling (within embed) | Select time slot in the embedded widget |

## How this connects to other parts of the app

- **Profile data**: The `isOnBoardingDone` flag in the merchant's profile controls whether this modal shows. Set to `true` via `PUT /user/update` on finish.
- **Schema auto-enable**: On finish, Product (`product: true`) and Breadcrumb (`breadcrumb: true`) schemas are enabled in `schemaData`. This is the same data used by the Schema Markup page and theme app blocks.
- **OnboardingContext**: `updateOnboardingData` is called on finish to sync the onboarding state across the app. This context also powers the suggested items feature on the dashboard.
- **Routes.jsx integration**: Rendered as a conditional overlay (line 189), not as a route. When the modal is open, the app navigation is visible underneath but not interactive.

## Dead code: alternative onboarding flows

Three alternative onboarding implementations exist in the codebase but are **not used**:

| File | What it is | Why it's dead |
| ---- | ---------- | ------------- |
| `client/Pages/Home/HomeOnboarding/OnBoarding.jsx` | Multi-step flow (SEO Issues → Demo → Pricing → Discount) with 3-problem selector and conditional discount offer | Not imported anywhere |
| `client/Pages/Home/HomeOnboarding/HomeOnboarding.jsx` | Post-onboarding educational guide with 7 feature categories and step-by-step instructions | Imported only in `client/Pages/Index/Index.jsx` which is not routed |
| `client/CommonComponents/Onboarding/AIOnboardingStep.jsx` | AI-powered conversational onboarding with `/ai-onboarding/analyze` endpoint | Not used in any active flow |

These appear to be previous iterations of the onboarding experience that were replaced by the simpler single-step demo booking.

## Common questions about this screen

**Q: Can the merchant skip the demo booking and just finish?**
A: Yes. The "Finish" button is always available. The merchant doesn't need to actually book a demo — they can click "Finish" immediately and enter the app.

**Q: Why are Product and Breadcrumb schemas auto-enabled on finish?**
A: These are the most universally beneficial schema types. Enabling them automatically ensures the store starts generating structured data right away, reducing the "time to value" for new merchants.

**Q: What happens if the merchant refreshes during onboarding?**
A: The modal reappears because `isOnBoardingDone` is still false. The `stepCount` from the profile determines the current step, so progress is preserved.

**Q: Is the Cal.com embed a specific meeting link?**
A: Yes — `webrex-studio/free-store-schema-audit`. It's a specific Cal.com event type for store schema audits.
