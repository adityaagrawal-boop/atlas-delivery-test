# Bulk Operations

[FAQ Snippet Editor](../README.md)

## What is this?

The history and status tracker for CSV bulk imports. Every time you import FAQs via CSV, a record appears here with the status, error count, success count, and creation date. You can drill into each import to see row-by-row results.

## How this helps your business

When you import hundreds of FAQ entries via CSV, some rows may fail due to formatting issues or invalid resource IDs. This tab lets you monitor the import progress, identify failures, and understand what went wrong. Without this, you would have no way to know whether a bulk import completed successfully.

## What you see here

A data table with import history:

| Column | What it shows |
| ------ | ------------- |
| Type | Always "FAQ CSV Import" |
| Status | PARTIAL SUCCESS, SUCCESS, or FAILED |
| Errors | Count of failed rows (with tooltip showing details) |
| Updated data | Count of successfully imported rows |
| Failed updates | Count of rows that could not be processed |
| Created on | Date the import was started |
| Actions | "View details" button, Delete button |

## What you can do from here

### View import details

- **What this does**: Opens a popup showing row-by-row results of the import
- **Why you'd use this**: To see which specific rows failed and why
- **When you click this**: Click "View details" on a row. A popup opens showing each row's status, the resource it targeted, and any error messages.
- **Business value**: Identify and fix specific CSV issues for re-import

### Delete import record

- **What this does**: Removes the import history entry
- **Why you'd use this**: To clean up old import records
- **When you click this**: The row is removed from the history table. This does not undo the imported FAQ entries.

## Controls on this screen

No toggles or inputs. Read-only history table.

## States

- **Loading state**: Table skeleton while fetching import history
- **Empty state**: No import history message. Prompts to use "Import CSV" to get started.
- **Error state**: Toast error if history fetch fails

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view history. Pro+ required to perform imports.
- **Conditions**: Visible on the "Bulk operation" tab

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| CSV Import Popup | Start a new import | [CSV Import Popup](../csv-import-modal/README.md) |

## How this connects to other parts of the app

- **CSV Import Popup**: Every import creates a new entry in this history table
- **FAQ Snippet Table**: Successfully imported entries appear as rows in the resource tabs

## Common questions about this screen

**Q: Can I undo a bulk import?**
A: No. Deleting the import record only removes the history entry. The FAQ entries created by the import remain. To remove them, delete them individually from the resource tabs.

**Q: Why does my import show "PARTIAL SUCCESS"?**
A: Some rows were imported successfully but others failed. Click "View details" to see which rows failed and why. Common causes: invalid Shopify resource ID, missing question or answer fields, resource type mismatch.
