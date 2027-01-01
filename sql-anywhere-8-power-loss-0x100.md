# What does 0x100 mean in a SQL Anywhere error?

[Case index](README.md) · [简体中文](sql-anywhere-8-power-loss-0x100.zh-CN.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

A SQL Anywhere 8.0 database would not open after the server lost power. The startup window showed three numbers together, `200601`, `8.0.3.5594` and `0x100`. To understand what the error refers to, start by reading the text immediately before each number.

![SQL Anywhere 8 startup error after a power loss](sql-anywhere-8-power-loss-0x100-fig1.png)

*Figure 1. SQL Anywhere 8 startup error after a power loss*

## Three numbers with different meanings

- In `Assertion failed: 200601`, 200601 is the assertion number.
- The number in parentheses, `8.0.3.5594`, is the engine version shown in this error.
- In `page = 0x100`, 0x100 is the page number in hexadecimal. Its decimal equivalent is 256.

The page number identifies the page involved in the error. It does not mean that 256 pages were damaged, and it cannot tell us how many records were lost.

## Which two possibilities does “or” connect?

The dialog gives two possibilities. The page containing the requested record is not a table data page, or the engine cannot find the requested record on the specified page. The final words, `transaction rolled back`, indicate that the transaction was rolled back.

In this case, the on-site investigation confirmed that the loss of power to the server had damaged the 10 MB database. Our engineers repaired the damaged file using our in-house SQL Anywhere recovery tool.

## From the application menu to the summary report

Three screens in the sales management system after the repair are worth examining separately.

![Functions available in the application](sql-anywhere-8-power-loss-0x100-fig2.png)

*Figure 2. Functions available in the application*

Figure 2 shows menu entries for inventory queries, accounts receivable and product sales summaries. The next two screenshots help check whether these functions return records.

![Business records with multiple columns of detail](sql-anywhere-8-power-loss-0x100-fig3.png)

*Figure 3. Business records with multiple columns of detail*

Figure 3 shows multiple rows returned by an accounts receivable query. When checking a similar report, select a sample by trading partner and compare the records with the business ledger for the same cutoff date.

![Summary of business data](sql-anywhere-8-power-loss-0x100-fig4.png)

*Figure 4. Summary of business data*

In Figure 4, product names and model numbers distinguish the items being summarized. When verifying sales quantities by product, include the model number in the comparison if several models share a name. This keeps products with different specifications separate.

## Outcome of this case

The project record reports a 100% data recovery rate for this case. The customer confirmed that the database was ready to use. The startup screenshot helps locate the error, and the application screenshots show query results. Neither type of screenshot alone establishes the recovery rate for the entire database.
