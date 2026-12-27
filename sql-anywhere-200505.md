# SQL Anywhere 12 startup failure with assertion 200505 on page 6

[Case index](README.md) · [简体中文](sql-anywhere-200505.zh-CN.md)

After a disk failure, a trading company could no longer start its database. The server reported a checksum failure on page 6. Did that mean the records on later pages were lost?

**A page number alone cannot establish the extent of data loss.** In this incident, engineers extracted records and object definitions from the damaged file, rebuilt them in a new database and asked the customer to check the data.

## Incident details

| Item | Observation |
| --- | --- |
| Database | SQL Anywhere 12.0.1.3457 |
| File | entusr.db, 643 MB |
| Failure stage | Database startup |
| Preceding event | Disk failure |

~~~text
Internal database error *** ERROR *** Assertion failed: 200505 (12.0.1.3457)
Checksum failure on page 6
~~~

![SQL Anywhere startup window reporting a checksum failure on page 6](sql-anywhere-page-6.png)

The first line identifies the assertion and build. The second locates the page that failed validation. Neither line identifies the affected tables or establishes whether other pages are readable.

## Rebuilding the database

The engineers used [ReadASADB](https://www.fixdatabase.com/product/11) to examine the damaged entusr.db offline. They imported three groups of recovered items into a new database.

| Recovered items | Why they matter |
| --- | --- |
| User tables and records | Store business documents and line items |
| Views, triggers and stored procedures | Support application queries, writes and processing logic |
| Foreign keys, users and groups | Maintain relationships and control access |

For example, a document might be present in a table while a report that depends on a view still cannot display it. This is why the team rebuilt object definitions alongside the data.

## What the customer verified

The customer connected remotely, checked the recovered data and accepted the result. The original case reports **100% recovery** for this project. It does not give a table-by-table calculation. A matching assertion in another database requires a separate assessment.

## What to record if you see this error

- Capture the full message, build and page number. Note whether startup or a specific query triggered the error.
- Inventory the database files, transaction logs and backup dates. Preserve originals and examine copies.
- Pick key documents, date ranges and reports to check during acceptance testing.

---

Adapted from the customer case in FixDatabase’s WeChat article on ReadASADB. The checklist is guidance for similar incidents.

[Original case in Chinese](https://www.fixdatabase.com/news/111) · [Technical support](mailto:fixdatabase@163.com)
