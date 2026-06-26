# Grid Craft Support

Product: Grid Craft

Contact: This page is the public support entry point for Grid Craft. A dedicated contact method may be added later if required by Microsoft Store submission or support operations.

## What Grid Craft Does

Grid Craft is a Windows desktop app for local CSV, Excel, SQL, pivot-style summary, and export workflows.

It helps users import spreadsheet-like files, preview tables, run SQL analysis, create summaries, and export results to CSV or Excel.

## Supported Environment

Draft support scope:

- Windows desktop environment.
- Microsoft Store version after public release.
- Local files selected by the user.

Final minimum Windows version and Store availability must be confirmed before publication.

## Import CSV Or Excel Files

1. Open Grid Craft.
2. Choose the import action.
3. Select one or more CSV files or Excel workbooks.
4. Review the imported tables in the app.

Tips:

- Use files with clear headers.
- Confirm you are authorized to process the selected files.
- If you use Grid Craft Free, check row limits before importing very large files.

## Preview Tables

After import, select a table to preview rows and inspect column names.

Use preview to confirm:

- The expected table was imported.
- Column names are readable.
- Dates, text, and numeric values look reasonable.

## Run SQL

Use SQL mode to join, filter, group, and summarize imported tables.

Example workflows:

- Join orders with an item master.
- Summarize sales by region and channel.
- Filter records by date or status.
- Prepare an export-ready result table.

## Create Pivot-Style Summaries

Use Pivot mode to summarize values by selected row, column, and value fields.

Good pivot fields include:

- Region
- Channel
- Category
- Month
- Customer segment

## Export Results

Export results to CSV or Excel when the current result is ready for reporting or sharing.

Export locations may include:

- A user-selected folder.
- Downloads.
- An AppData exports fallback folder if Downloads cannot be resolved.

## Free And Pro Row Limits

Grid Craft Free:

- SQL mode row limit: 2,000,000 rows
- Pivot mode row limit: 1,500,000 rows

Grid Craft Pro:

- No configured Grid Craft row limits for SQL and Pivot workflows.

Device memory, disk speed, Windows file permissions, and input file quality may still affect performance.

## Local Data Storage

Grid Craft is local-first. Runtime data may be stored on the user's device in project folders, AppData, Downloads, or user-selected export folders.

The current version does not intentionally upload imported CSV or Excel files to a hosted Grid Craft cloud service.

## Troubleshooting

If import fails:

- Confirm the file exists.
- Confirm the file is not open exclusively in another application.
- Confirm the file is CSV or Excel format.
- For Grid Craft Free, check whether the input exceeds row limits.

If SQL fails:

- Check table and column names.
- Confirm the query is valid DuckDB SQL.
- Reduce result size if Free edition row limits are reached.

If export fails:

- Confirm the output folder is writable.
- Try exporting to Downloads or another user-writable folder.
- Confirm the result does not exceed Free edition row limits.

If the app does not start:

- Restart Windows and try again.
- Reinstall the Store version.
- Check whether security software or organization policy blocks local app execution.

## Known Limitations

- Very large files can still be limited by device resources.
- Microsoft Store licensing or in-app purchase behavior may change in future versions.
- Store availability, pricing, and supported markets are subject to the final Store listing.

## Contact

Support contact:

Use this support page as the public support entry point. A dedicated contact method may be added later if required.

When requesting support, include:

- Grid Craft edition: Free or Pro.
- Windows version.
- A brief description of the action that failed.
- Error message text if available.

Do not send private or sensitive data files unless an agreed support process is in place.
