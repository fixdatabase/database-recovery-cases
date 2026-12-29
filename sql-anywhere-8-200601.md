# Understanding SQL Anywhere 8 assertion 200601

[Case index](README.md) · [简体中文](sql-anywhere-8-200601.zh-CN.md) · [Original WeChat article](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483765&idx=1&sn=6682645a674e9950eefd4275e09492c6&chksm=f46a4f42c31dc654a58f48e644fde72c6816a236c3e3129cd8716e9edeab375fd198278c5e24#rd) · 2026-12-29 · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

A 175 MB SQL Anywhere 8.0 database would not open. The startup dialog showed an assertion number and a message about a page and a record. Reading that message helps distinguish the symptoms the engine reported from the cause the team identified on site.

## Two possibilities in Figure 1

![Database startup window and assertion 200601](sql-anywhere-8-200601-fig1.png)

*Figure 1. An internal database error appeared at startup with assertion number 200601.*

The word `or` in the dialog is important. The message lists two possibilities.

- The page the engine requested while reading a record was not a table data page.
- The requested record could not be found on that page.

The words `transaction rolled back` at the end mean that the engine rolled back this transaction. The message alone cannot tell us how many business records were affected.

In this case, an on-site investigation confirmed that a disk failure had damaged database pages. Engineers manually processed the damaged database file and recovered the data.

## What can we verify from Figure 2?

![Purchase line items retrieved in the application](sql-anywhere-8-200601-fig2.png)

*Figure 2. The purchase detail report after recovery shows fields including contract status, quantity and amount.*

The screenshot shows that the application could list purchase details. When checking a report, look at the query filters first, then the rows returned. A single purchase contract can have several material line items, so the number of rows may differ from the number of contracts.

To check whether the purchases for a given period are complete, compare the report with the purchase documents retained for the same date range. Check each material line item under each contract.

## Recovery outcome for this case

The original case report records a **100%** data recovery rate for this incident. The customer confirmed that the recovered database was ready to use. The row count in the report applies only to that query and cannot establish the recovery rate for the entire database.

[Beijing Yuhan Data Technology Co., Ltd. · SQL Anywhere 8.0 database recovery case (March 7, 2021)](https://www.fixdatabase.com/news/43)
