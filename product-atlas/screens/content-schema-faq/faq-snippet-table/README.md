# FAQ Snippet Table

[FAQ Snippet Editor](../README.md)

## What is this?

The data table that appears on the Products, Collections, Articles, and Pages tabs. It lists all FAQ entries you have created for the selected resource type. Each row shows the resource name, FAQ title, number of questions, and action buttons.

## How this helps your business

This is your at-a-glance view of all FAQ content across your store. You can quickly see which products have FAQs, how many questions each has, and jump to editing or deleting entries. The search filter helps you find specific entries in large catalogs. Bulk selection with CSV export lets you back up your FAQ content or move it to another system.

## What you see here

A data table with the following columns:

| Column | What it shows |
| ------ | ------------- |
| Title | The product, collection, article, or page name (linked to the resource in Shopify) |
| FAQ Title | The title you gave to this FAQ section |
| No. of FAQs | Count of question-answer pairs in this entry |
| Actions | Edit and Delete buttons |

Above the table:
- Search input: filter by product title, product ID, or FAQ title
- Filter controls inherited from CommonTable

When rows are selected via checkboxes:
- Bulk action bar appears with "Export CSV" button

Below the table:
- Pagination controls (inherited from CommonTable)

## What you can do from here

### Search for FAQ entries

- **What this does**: Filters the table to show only entries matching your search text
- **Why you'd use this**: To find a specific product's FAQ in a large list
- **When you type**: The table filters in real-time by product title, product ID, or FAQ title
- **Business value**: Quick access to specific entries without scrolling

### Edit an FAQ entry

- **What this does**: Opens the FAQ form popup with existing values loaded
- **Why you'd use this**: To update questions, add new Q&A pairs, or change the FAQ title
- **When you click this**: Click the Edit button (pencil icon) on a row. The form popup opens with all existing values pre-filled. See [FAQ Form Popup](../faq-form-modal/README.md).
- **What this changes behind the scenes**: Nothing until you save in the popup
- **Business value**: Keep your FAQ content accurate and up to date

### Delete an FAQ entry

- **What this does**: Removes the FAQ entry and its structured data from the resource
- **Why you'd use this**: To remove outdated or incorrect FAQ content
- **When you click this**: Click the Delete button (trash icon) on a row. A confirmation popup appears: "Are you sure you want to delete this file?" with a red "Delete" button and a cancel option.
- **What this changes behind the scenes**: Deletes the FAQ entry from the database and removes the FAQ structured data from the Shopify metafield on that resource. Google will stop showing the FAQ rich result once it re-crawls the page.
- **Business value**: Clean removal of outdated content

### Select rows and export CSV

- **What this does**: Exports selected FAQ entries to a CSV file
- **Why you'd use this**: To back up FAQ content, share it, or use it for bulk operations
- **When you click this**: 
  1. Check the checkbox on one or more rows
  2. The bulk action bar appears with "Export CSV"
  3. Click "Export CSV"
  4. A CSV file downloads with columns: resource ID, title, FAQ section title, questions, answers
- **What this changes behind the scenes**: Nothing. Export is read-only.
- **Business value**: Data backup and portability

## Controls on this screen

### Search input

- **What it controls**: Which rows are visible in the table
- **Default**: Empty (all entries shown)
- **Options**: Free text search across product title, product ID, FAQ title

### Row checkboxes

- **What it controls**: Which rows are selected for bulk actions
- **Default**: None selected
- **When checked**: Row is highlighted, bulk action bar appears when 1+ rows selected
- **When unchecked**: Row deselected, bulk action bar hides when 0 rows selected

### Pagination

- **What it controls**: Which page of results is displayed
- **Default**: Page 1
- **Recommendation**: Inherited from CommonTable. Standard next/previous navigation.

## States

- **Loading state**: Table skeleton while fetching entries from the server
- **Empty state**: Message indicating no FAQ entries exist for this resource type, with a prompt to create your first one
- **Error state**: Toast error message if data fetch fails

## Who sees this

- **Roles**: All merchants
- **Plans**: All plans can view the table. Growth+ required to create/edit. CSV export available on all plans.
- **Conditions**: Visible on Products, Collections, Articles, and Pages tabs

## Where you can go from here

| Destination | What's there | Go to |
| ----------- | ------------ | ----- |
| FAQ Form Popup | Edit an existing FAQ entry | [FAQ Form Popup](../faq-form-modal/README.md) |
| Resource in Shopify | View the product/collection/article/page | External link to Shopify admin |

## How this connects to other parts of the app

- **FAQ Form Popup**: Edit button opens the form popup with existing data loaded
- **CSV Import Popup**: Imported CSV data appears as new rows in this table
- **Theme App Block**: Each row's FAQ data is injected into the corresponding store page via structured data

## Common questions about this screen

**Q: Why is the table empty even though I created FAQs?**
A: Check that you are on the correct resource tab. FAQs attached to products appear on the Products tab, FAQs attached to collections appear on the Collections tab, and so on.

**Q: Can I sort the table?**
A: The table supports sorting by the column headers. Click a column header to sort ascending/descending.
