# CSV Import Popup

[FAQ Snippet Editor](../README.md)

## What is this?

A popup window for bulk-importing FAQ entries from a CSV file. You upload a properly formatted CSV, select the resource type, and the system creates FAQ entries for every resource in the file. A sample CSV template is available for download.

## How this helps your business

Manual FAQ creation works for a handful of products, but if you have hundreds or thousands of products that need FAQs, CSV import is the only practical option. You can prepare FAQ content in a spreadsheet (or have it generated externally), then import it all at once. This is especially useful when migrating from another app or when working with a content team that prepares FAQs in bulk.

## What you see here

**Popup content:**

1. **Resource type selector** (dropdown):
   - Options: Product, Collection, Article, Page
   - Determines which Shopify resource type the CSV targets

2. **File drop zone**:
   - Drag-and-drop area for CSV files
   - Or click to browse and select a file
   - Shows file name and size after selection
   - Validation messages appear here if the CSV format is incorrect

3. **Sample CSV download button**:
   - Downloads a template CSV for the selected resource type
   - Pre-filled with example rows showing the correct format

**Popup footer:**
- "Import" button (validates and submits the CSV)
- "Cancel" button (closes without importing)

## What you can do from here

### Select resource type

- **What this does**: Tells the system what type of Shopify resource the CSV contains
- **Why you'd use this**: The resource type must match the Shopify GIDs in your CSV file
- **When you select**: Dropdown updates. Sample CSV template updates to match.

### Upload CSV file

- **What this does**: Validates and prepares the CSV for import
- **Why you'd use this**: To bulk-create FAQ entries
- **When you drop/select a file**:
  1. File is validated for correct CSV format
  2. Required headers checked: `__webrex_sig`, `id`, `question`, `answer`
  3. Shopify GID format validated per row
  4. Resource type cross-checked against CSV content
  5. Q&A completeness verified (both question AND answer required)
  6. Validation errors shown inline if any issues found

### Download sample CSV

- **What this does**: Downloads a template CSV file with example data
- **Why you'd use this**: To see the exact format required before preparing your own CSV
- **When you click this**: A CSV file downloads with the format:
  ```
  __webrex_sig,id,title,faqSectionTitle,question,answer
  webrex-seo-v1,"gid://shopify/Product/123","Product Name","FAQ Title","Question 1","Answer 1"
  ```

### Import

- **What this does**: Submits the validated CSV for processing
- **Why you'd use this**: To create all the FAQ entries in the file
- **When you click this**:
  1. Final validation runs
  2. CSV is sent to the server
  3. Processing begins (tracked in Bulk Operations tab)
  4. Popup closes
  5. Navigate to Bulk Operations tab to monitor progress
- **What this changes behind the scenes**: Creates FAQ entries in the database and writes metafields for each resource in the CSV. Processing may take time for large files.
- **Business value**: Hundreds of FAQ entries created in one action

## Controls on this screen

### Resource type dropdown

- **What it controls**: Which Shopify resource type to validate the CSV against
- **Options**: Product, Collection, Article, Page
- **Default**: Matches the currently active resource tab (if applicable)
- **Recommendation**: Make sure this matches the GID format in your CSV

## States

- **Empty state**: Drop zone shown with "Drag and drop your CSV here" prompt
- **File selected**: File name and size shown, validation in progress
- **Validation error**: Red error messages below the drop zone explaining what is wrong
- **Importing**: Import button shows loading state

## Who sees this

- **Roles**: All merchants
- **Plans**: Pro plan and above (faqBulkImport feature flag)
- **Conditions**: Opens from "Import CSV" secondary action button

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| Bulk Operations Tab | Monitor import progress | [Bulk Operations](../bulk-operations-tab/README.md) |

## How this connects to other parts of the app

- **FAQ Snippet Table**: Successfully imported entries appear as new rows in the table
- **Bulk Operations Tab**: Import history and status tracked here
- **CSV Export**: Exported CSVs use the same format, so you can export from one resource type and re-import to another

## Common questions about this screen

**Q: What format does the CSV need to be in?**
A: Download the sample CSV to see the exact format. Required columns: `__webrex_sig` (always "webrex-seo-v1"), `id` (Shopify GID), `question`, `answer`. Optional: `title` (resource title), `faqSectionTitle` (FAQ heading).

**Q: Can I import FAQs for mixed resource types in one CSV?**
A: No. Each CSV file must contain only one resource type (all products, or all collections, etc.). The Shopify GIDs in the file must match the selected resource type.

**Q: What happens if some rows have errors?**
A: The import processes all valid rows and skips invalid ones. Check the Bulk Operations tab for a detailed breakdown of successes and failures.
