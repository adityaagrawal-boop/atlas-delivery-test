# FAQ Form Popup

[FAQ Snippet Editor](../README.md)

## What is this?

The popup window where you create or edit FAQ content entries. You pick a product (or collection, article, or page), give your FAQ section a title, then add question-and-answer pairs. An AI generation feature can create FAQ content automatically based on the product. This popup is shared across all resource tabs.

## How this helps your business

This is where FAQ content is actually created. Each entry you save becomes structured data on the selected resource's page, making it eligible for FAQ rich results in Google. The AI generation saves significant time: instead of writing questions and answers manually, the AI analyzes the product and generates relevant FAQs instantly. You can edit the AI output before saving.

## What you see here

**Popup header:**
- Title: "Add AI FAQ schema" or "Edit AI FAQ schema" (depending on action)
- AI token indicator showing remaining AI credits (for AI generation)

**Popup body:**

1. **AI FAQ Generator** (FAQ-only feature, appears above the form):
   - A collapsible section for generating FAQs with AI
   - Input fields for customizing the AI prompt: language, special instructions, extra product info
   - "Generate" button that calls the AI and populates the FAQ pairs below

2. **Resource picker** (SearchAutocomplete):
   - Search and select a product, collection, article, or page
   - Shows results from your Shopify store
   - Required field

3. **FAQ title** (text input):
   - Title for the FAQ section
   - Help text: "Add a title for your FAQ section"

4. **FAQ pairs** (dynamic array, minimum 1):
   - Each pair has a "Question" text field and an "Answer" text field
   - Add more pairs with a "+" button
   - Remove pairs with a "-" button
   - Displayed in a 2-column grid

**Popup footer:**
- Primary action: "Save" button (wrapped in PremiumButton if plan-locked)
- Secondary action: "Cancel" button

**Shopify Save Bar** (when form has changes):
- "Save" button (submits the form)
- "Discard" button (resets to last saved values)

## What you can do from here

### Select a resource

- **What this does**: Links this FAQ entry to a specific product, collection, article, or page
- **Why you'd use this**: The FAQ structured data will appear on this resource's page on your store
- **When you click this**: A search autocomplete field lets you type and filter your Shopify resources. Select one from the dropdown results.
- **What this changes behind the scenes**: Sets the target resource for the FAQ metafield
- **Business value**: Attaches FAQ rich results to the right page

### Generate FAQs with AI

- **What this does**: AI analyzes the selected product and generates question-answer pairs
- **Why you'd use this**: To create FAQ content instantly without manual writing
- **When you click this**:
  1. Select a product first (required)
  2. Optionally customize: language, special instructions, extra product info
  3. Click "Generate"
  4. AI generates FAQ pairs and populates them in the form below
  5. Review and edit the generated content
  6. Click "Save" when satisfied
- **What this changes behind the scenes**: Calls the AI generation endpoint, which consumes AI tokens from your plan allowance
- **Business value**: Create FAQ content in seconds instead of minutes. AI generates relevant questions based on the product's actual data.

### Add question-answer pairs manually

- **What this does**: Adds a new empty Q&A row to the form
- **Why you'd use this**: To manually write custom questions and answers, or to add more after AI generation
- **When you click this**: Click the "+" button below the existing pairs. A new empty Question/Answer row appears.
- **Business value**: Full control over FAQ content

### Remove a question-answer pair

- **What this does**: Removes a Q&A row from the form
- **Why you'd use this**: To delete an unwanted or irrelevant question
- **When you click this**: Click the "-" button next to the pair you want to remove. Minimum 1 pair must remain.

### Save

- **What this does**: Saves the FAQ entry and creates/updates the structured data on the selected resource
- **Why you'd use this**: To publish your FAQ content
- **When you click this**:
  1. Form validates (resource required, at least 1 Q&A pair)
  2. FAQ data is saved to the database
  3. FAQ structured data is written to a Shopify metafield on the selected resource
  4. Success toast appears
  5. Popup closes
  6. Table refreshes to show the new/updated entry
- **What this changes behind the scenes**: Creates/updates a MongoDB document and writes a Shopify metafield with the FAQ JSON-LD data. The theme app block reads this metafield and injects the structured data into the page.
- **Business value**: FAQ rich results become eligible once Google crawls the page

### Cancel

- **What this does**: Closes the popup without saving
- **When you click this**: Popup closes. Any unsaved changes are discarded.

## Controls on this screen

### Resource picker (SearchAutocomplete)

- **What it controls**: Which product/collection/article/page this FAQ attaches to
- **Default**: Empty (create) or pre-filled (edit)
- **Options**: Search across products, collections, articles, pages from your Shopify store
- **Recommendation**: Select the resource before generating AI FAQs, as the AI uses the product data

### FAQ title

- **What it controls**: The heading text for the FAQ section
- **Default**: Empty
- **Recommendation**: Use descriptive titles like "Common questions about [Product Name]"

### FAQ pairs (dynamic array)

- **What it controls**: The actual FAQ content (questions and answers)
- **Default**: 1 empty pair (create) or existing pairs (edit)
- **Minimum**: 1 pair required
- **Recommendation**: 3-8 FAQ pairs per resource is optimal for rich results

## States

- **Loading state**: Form loads with existing values when editing; empty form when creating
- **Empty state**: Fresh form with one empty Q&A pair
- **Error states**:
  - Missing resource: validation error on the resource picker field
  - Empty Q&A pair: validation error on the question/answer fields
  - Save failure: toast error message, form retains values for retry
  - Plan locked: PremiumButton appears instead of Save, prompting upgrade

## Who sees this

- **Roles**: All merchants
- **Plans**: Growth+ can save. Free plan sees PremiumButton "Unlock advanced features!" instead of Save.
- **Conditions**: Opens from "Create FAQ schema" button or Edit row action

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| FAQ Snippet Table | Back to FAQ list (on save or cancel) | Popup closes, returns to table |
| Pricing | Upgrade plan (if locked) | /pricing via PremiumButton |

## How this connects to other parts of the app

- **FAQ Snippet Table**: Save adds/updates a row in the table. Cancel returns to the table unchanged.
- **AI Token System**: AI generation consumes tokens from the plan's AI token allowance. Token usage is shown in the popup header.
- **Shopify Metafields**: Saved FAQ data is written to metafields on the target resource, which the theme app block reads.
- **Google Search**: FAQ structured data generates expandable Q&A in search results once Google crawls the page.

## Common questions about this screen

**Q: Can I attach FAQs to a resource that already has an FAQ entry?**
A: The system updates the existing entry. One FAQ entry per resource.

**Q: How many question-answer pairs can I add?**
A: There is no upper limit. Minimum is 1 pair. For best results, use 3-8 pairs per resource.

**Q: Does AI generation overwrite my existing FAQs?**
A: AI generation populates the form fields, but nothing is saved until you click Save. You can review and edit the AI output before saving.
