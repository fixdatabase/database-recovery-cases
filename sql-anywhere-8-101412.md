# How to read SQL Anywhere assertion 101412

[Case index](README.md) · [简体中文](sql-anywhere-8-101412.zh-CN.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

A 198 MB SQL Anywhere 8.0 database opened successfully, but an inventory query in Jindiantong returned `transaction rolled back`. Recording only those last few words would leave out the most useful clues earlier in the message.

## Read the error dialog from top to bottom

![Transaction rollback message during an inventory query in Jindiantong](sql-anywhere-8-101412-fig1.png)

*Figure 1. Transaction rollback message during an inventory query in Jindiantong*

**Start with the operation.** The dialog shows `Select error: SQLSTATE = S1000`. The application was querying data when the error occurred. S1000 alone cannot tell us whether the fault originated in the hard drive or within the database.

**Next, check the engine message.** The screenshot shows `Assertion failed: 101412`, followed by `8.0.1.2600` on the next line. The first number identifies the assertion. The second is the engine version. Do not interpret 101412 as the number of a damaged data page.

**Finally, read the text just before the rollback message.** The page number stored on the page the engine read did not match the page number it requested. The rollback message describes the outcome of this transaction. It does not establish that inventory records were deleted.

## Why rerun the inventory query if the database opens?

Opening the database and running the inventory query involve reading different ranges of data. The most direct way to check whether the original problem has cleared is to return to the function that failed and repeat the query with the same criteria.

On-site diagnostics confirmed that a server hard drive failure had damaged the database. Our engineers repaired the file using our in-house SQL Anywhere database recovery tool.

![Main administration screen in Jindiantong](sql-anywhere-8-101412-fig2.png)

*Figure 2. Main administration screen in Jindiantong*

The main screen helps locate the relevant function. The next step is to open the inventory view and check whether it displays both the summary and the item details.

![Real-time product inventory in Jindiantong](sql-anywhere-8-101412-fig3.png)

*Figure 3. Real-time product inventory in Jindiantong*

The report on the left shows inventory by category. The right pane lists the corresponding items. The figures on the two sides cannot be compared directly if the selected categories or query scopes differ.

![Item list in the real-time inventory report](sql-anywhere-8-101412-fig4.png)

*Figure 4. Item list in the real-time inventory report*

## Check the time of each query

Figures 3 and 4 show real-time inventory reports from the same day. The first shows 09:03 and the second 10:36, a gap of 93 minutes. To cross-check these reports, first use the same branch, storage location, category and reporting time. Then compare item identifiers, piece counts and weights. Compare piece counts with piece counts and verify the units used for weight.

The project records show a 100% data recovery rate for this incident. The customer confirmed that the database was working normally. The screenshots show inventory query results. On their own, they cannot establish how complete the other business tables are.
