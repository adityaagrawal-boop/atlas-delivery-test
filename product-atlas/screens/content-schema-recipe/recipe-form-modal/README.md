# Recipe Form Popup

[Recipe Snippet Editor](../README.md)

## What is this?

A large modal for creating or editing a recipe snippet. This is the most complex form in the content snippet editors. You upload dish images, search for a resource, fill in recipe metadata (name, author, description), set preparation/cook/total times, add categorization fields, build dynamic ingredient and instruction lists, optionally add rating and video details, and save. The popup saves the snippet via the API and injects the Recipe schema JSON-LD into the selected resource's page.

## How this helps your business

This form captures all fields required by Google's Recipe schema specification. Complete recipes with images, times, ingredients, instructions, and ratings produce the richest search result cards. The dynamic ingredient and instruction arrays let merchants add as many items as needed. The embedded video object lets merchants enhance recipes with video content — all in a single form.

## What you see here

**Modal title:** "Add recipe schema" (create mode) or "Edit recipe schema" (edit mode)

**Form fields (CommonForm):**

### Image

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| Dish image | imagePicker | No | Multi-image upload. Accepts image files. |

### Resource selection

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| Search for products, collections, pages, or articles | SearchAutocomplete | Yes (indicator) | Searches products, collections, and articles (no pages). Disabled in edit mode. |

### Recipe details (3-column row)

| Field | Type | Required | Validation |
| ----- | ---- | -------- | ---------- |
| Recipe name | Text | Yes (validated) | Non-empty |
| Author name | Text | No | None |
| Recipe description | Text | No | None |

### Time fields (nested objects, 2-column row with 3 sub-fields each)

| Field | Sub-fields | Type | Notes |
| ----- | ---------- | ---- | ----- |
| Preparation time | Days, Hours, Minutes | Number (min: 0) | Nested object with day/hours/minutes |
| Cook time | Days, Hours, Minutes | Number (min: 0) | Nested object with day/hours/minutes |
| Total time | Days, Hours, Minutes | Number (min: 0) | Nested object with day/hours/minutes |

### Categorization (2-column row, 5 fields)

| Field | Type | Required | Help text |
| ----- | ---- | -------- | --------- |
| Keywords | Text | No | "Add relevant keywords for the recipe." |
| Recipe yield | Text | No | "Add the number of servings or portions." |
| Recipe category | Text | No | "Add the category (e.g., dessert, main course)." |
| Recipe cuisine | Text | No | "Add the cuisine type (e.g., Italian, Mexican)." |
| Nutritional information | Text | No | "Add nutritional details (e.g., calories, fat)." |

### Ingredients (dynamic array, min 1)

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| Ingredient name | Text | No | One field per ingredient. Add/remove rows dynamically. Minimum 1 row. |

### Instructions (dynamic array, min 1, 4 fields per step)

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| Step name | Text | No | Name/title for this instruction step |
| Step instructions | Text | No | Detailed instructions for this step |
| Step URL | URL | No | Optional link (e.g., video for this step) |
| Step image | Text | No | Optional image URL for this step |

### Rating (2-column row)

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| Rating value | Number | No | Average rating (e.g., 4.5) |
| Rating count | Number | No | Total number of ratings |

### Video details (nested object, 3-column row)

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| Video title | Text | No | Title of the recipe video |
| Video description | Text | No | Description of the video |
| Thumbnail URL | URL | No | Video thumbnail image URL |
| Video URL | URL | No | Direct video URL |
| Embed URL | URL | No | Video embed URL |
| Upload date | Date | No | Video upload date |

**Modal footer:**
- Primary action: "Save" — plan-gated via PremiumButton. If `recipeSchema` feature is locked (Free plan), shows an upgrade prompt instead of saving.
- Secondary action: "Cancel" — closes the popup

**Save bar (Shopify):**
When form values differ from initial values, Shopify's SaveBar appears with Save and Discard buttons. Discard resets the form. Navigating away with unsaved changes triggers a leave-confirmation dialog.

## What you can do from here

### Search for a resource

- **What this does**: Searches products, collections, and articles by title, handle, or ID
- **Why you'd use this**: To select which resource this recipe snippet attaches to
- **When you use this**: Type in the SearchAutocomplete field
- **In edit mode**: The resource field is disabled

### Upload dish images

- **What this does**: Opens an image picker for uploading one or more dish photos
- **Why you'd use this**: To add images that appear in the recipe rich result card
- **When you use this**: Click the image picker area at the top of the form

### Add ingredient

- **What this does**: Adds a new row to the ingredients array
- **Why you'd use this**: To add another ingredient to the recipe
- **When you click this**: Add button on the ingredients section

### Remove ingredient

- **What this does**: Removes a row from the ingredients array
- **Why you'd use this**: To remove an ingredient
- **When you click this**: Remove button on an ingredient row (minimum 1 row must remain)

### Add instruction step

- **What this does**: Adds a new row to the instructions array with name, text, URL, and image fields
- **Why you'd use this**: To add another step to the recipe instructions
- **When you click this**: Add button on the instructions section

### Remove instruction step

- **What this does**: Removes a row from the instructions array
- **Why you'd use this**: To remove a step
- **When you click this**: Remove button on an instruction row (minimum 1 row must remain)

### Save

- **What this does**: Submits the recipe snippet data to the API
- **Why you'd use this**: To create a new snippet or update an existing one
- **When you click this**: "Save" button in the modal footer
- **What this changes behind the scenes**: Creates or updates a recipe snippet document. The snippet data is stored and later injected as Recipe JSON-LD into the resource's page.
- **What happens after**: Success toast ("Added successfully" or "Edited successfully"), table refreshes, modal closes, review feedback popup may appear.

### Cancel

- **What this does**: Closes the popup without saving
- **When you click this**: "Cancel" button or modal close icon

### Discard changes

- **What this does**: Resets the form to its initial values
- **When you click this**: "Discard" button in the Shopify save bar

## Controls on this screen

| Control | Type | What it does |
| ------- | ---- | ------------ |
| Dish image | Image picker (multi) | Uploads dish photos |
| Resource search | SearchAutocomplete | Selects a product, collection, or article |
| Recipe name | Text input | Required recipe name |
| Author name | Text input | Optional author |
| Recipe description | Text input | Optional description |
| Prep/Cook/Total time | 3x nested number inputs (day/hours/minutes) | Time breakdown |
| Keywords | Text input | Optional SEO keywords |
| Recipe yield | Text input | Servings/portions |
| Recipe category | Text input | Category (dessert, main course, etc.) |
| Recipe cuisine | Text input | Cuisine type (Italian, Mexican, etc.) |
| Nutritional information | Text input | Calories, fat, etc. |
| Ingredients | Dynamic array of text inputs | Add/remove ingredient rows (min 1) |
| Instructions | Dynamic array of 4-field rows | Add/remove step rows (min 1) |
| Rating value | Number input | Average rating |
| Rating count | Number input | Number of ratings |
| Video title | Text input | Optional video title |
| Video description | Text input | Optional video description |
| Thumbnail URL | URL input | Optional video thumbnail |
| Video URL | URL input | Optional video URL |
| Embed URL | URL input | Optional video embed URL |
| Upload date | Date input | Optional video upload date |
| Save | Button (primary, plan-gated) | Submits the form |
| Cancel | Button (secondary) | Closes the popup |
| Discard | Save bar button | Resets form to initial values |

## States

- **Create mode**: All fields empty. Ingredients array has 1 empty row. Instructions array has 1 empty row. Resource search enabled. Title shows "Add recipe schema".
- **Edit mode**: All fields pre-filled. Resource search disabled. Title shows "Edit recipe schema".
- **Plan locked**: `recipeSchema` feature not available on current plan (Free). Save button shows PremiumButton upgrade prompt. Save bar hidden.
- **Unsaved changes**: Form values differ from initial values. Shopify save bar appears.
- **Validation errors**: CommonForm shows inline errors for required fields (recipe name).

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ can save. Free-plan merchants see the form but can't save.

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Pricing | Upgrade plan to unlock saving | /pricing (via PremiumButton) |

## How this connects to other parts of the app

- **CommonForm**: Renders all fields from `getRecipeFormFields()` mock. Handles validation, dynamic arrays, nested objects, and change tracking.
- **RecipeRichSchema.mock.jsx**: Defines the form field configuration and initial values. The most complex mock among the three content snippet types.
- **API endpoint**: `POST /recipe-snippet` for create/update. Payload includes all form values plus `metaFieldType` from the selected resource.
- **Review feedback**: After successful save, `ReviewModalContext` triggers a review prompt.
- **Video Form Popup**: Simpler version using CommonSnippet. Video has 8 flat fields; Recipe has nested times, dynamic arrays, image picker, rating, and embedded video.
- **FAQ Form Popup**: Medium complexity. FAQ has dynamic Q&A pairs and AI generation; Recipe has richer metadata but no AI.

## Common questions about this screen

**Q: What's the minimum I need to fill in for a valid recipe?**
A: Recipe name is the only strictly required field. However, for Google to show a rich recipe card, you should include at least an image, description, ingredients, and instructions.

**Q: Can I add multiple images?**
A: Yes. The image picker supports multiple images (`allowMultiple: true`). Google recommends multiple high-quality images of the finished dish.

**Q: Why are there separate prep time, cook time, and total time fields?**
A: Google's Recipe schema supports all three as distinct properties. Total time should equal prep time plus cook time. Each is broken into days, hours, and minutes for flexibility.
