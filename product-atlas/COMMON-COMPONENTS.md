# Common Components

> Shared infrastructure components from the boilerplate codebase.
> Treat these as documented black boxes. Do NOT dive into their source when documenting screens that use them.
> Document what each SCREEN does, not what the wrapper component does.

---

## CommonForm

- **What it does**: Generic form wrapper used across all screens for create/edit forms
- **Provides**: Field rendering, validation, submission, error display, loading states
- **Code location**: client/CommonComponents/CommonFormFolder/
- **When you see this in a screen**: Document the FIELDS the form contains, the submit BEHAVIOR (where data goes after save), and any custom validation. Do NOT document CommonForm itself.
- **Common props to ignore**: schema, defaultValues, onError, loadingState
- **Props worth documenting**: submitLabel (the actual button text user sees)

## CommonTable

- **What it does**: Generic table wrapper with pagination, sorting, row actions
- **Provides**: Column rendering, sort handlers, pagination controls, bulk selection
- **Code location**: client/CommonComponents/
- **When you see this in a screen**: Document the COLUMNS displayed, the ROW ACTIONS available, and the BULK ACTIONS. Do NOT document pagination/sorting mechanics.
- **Common props to ignore**: onSortChange, onPageChange, paginationConfig
- **Props worth documenting**: columns (defines what user sees), rowActions (per-row buttons), bulkActions (multi-select actions)

## VideoTitle

- **What it does**: Page title component with optional video tutorial link
- **Provides**: Page heading with embedded video help
- **Code location**: client/CommonComponents/
- **When you see this in a screen**: Note the page title and whether a video tutorial is available. Do not document the component itself.

## DismissibleBanner

- **What it does**: Dismissible notification banner
- **Provides**: Contextual messages that can be dismissed by the user
- **Code location**: client/CommonComponents/DismissibleBanner/
- **When you see this in a screen**: Note what the banner says and when it appears. Do not document the dismiss mechanism.

## PremiumButton

- **What it does**: Upgrade/paywall button for plan-gated features
- **Provides**: Plan gate check + redirect to pricing page
- **Code location**: client/CommonComponents/
- **When you see this in a screen**: Note which feature is locked and which plan unlocks it. Do not document the button component itself.

## LearnMore

- **What it does**: Footer section with help/learning resource links
- **Provides**: Links to documentation, guides, support
- **Code location**: client/CommonComponents/
- **When you see this in a screen**: Note the learning resources linked. Do not document the component itself.

## AIToken

- **What it does**: AI credit usage display and management
- **Provides**: Shows remaining AI tokens, usage tracking
- **Code location**: client/CommonComponents/
- **When you see this in a screen**: Note that AI credits are shown and what they apply to. Do not document the component itself.

## Navigation Menu

- **What it does**: Global app navigation sidebar
- **Provides**: Links to all active app sections
- **Code location**: client/ (App-level)
- **When you see this in a screen**: Skip entirely. Navigation is structural, not screen content.
