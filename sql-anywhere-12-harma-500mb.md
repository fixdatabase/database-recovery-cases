# SQL Anywhere 12.0 recovery case: From the HARMA file listing to business records

[Case index](README.md) · [简体中文](sql-anywhere-12-harma-500mb.zh-CN.md) · [Original WeChat article](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483760&idx=1&sn=d0357d1b80f55eeaf1e13699fbb7a605&chksm=f46a4f47c31dc65127c2008221903b266eacb2a92b365d1d8bfab823b18d1e695cfbcd46bfdb#rd) · 2026-12-29 · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

![SQL Anywhere 12.0 case cover](sql-anywhere-12-harma-500mb-cover.png)

A SQL Anywhere 12.0 database of about 500 MB was affected by `.harma` ransomware. Two screenshots survive from this case. One shows the affected files, and the other shows business records extracted from the database.

## Why do both files in Figure 1 show the same file type?

![File names and the HARMA file type](sql-anywhere-12-harma-500mb-fig1.png)

*Figure 1. The file names still contain .log and .db. The Type column shows HARMA for both files.*

The file manager displays the file type based on the last extension in the name. After the ransomware attack on the server, `.harma` was appended to the original file names. As a result, the database and log files appeared as the same type.

The screenshot helps identify the affected files. The listing does not tell us which tables still contained records that could be extracted.

## What recovery results can we see in Figure 2?

Engineers manually processed the affected database file, extracted data and restored it to a new database. The following screenshot shows part of a recovered business table.

![Fields and rows from a recovered business table](sql-anywhere-12-harma-500mb-fig2.png)

*Figure 2. A sample of business records. The fields on the right include creation and edit times.*

Reading from left to right, `line_no` identifies the line number, `ap_amt` and `paid_amt` are amount fields, and `create_time` and `edit_time` record timestamps. Some cells show numbers and others display `(null)`.

Counting every `(null)` as lost data would be misleading. Check the field definition and the corresponding business document to determine whether the original transaction required a value in that field.

## Where did the 99% figure come from?

**The project record reports a 99% data recovery rate for this case.** Figure 2 shows only a sample of the records. It gives no complete counts from before and after recovery, so the visible rows cannot establish that percentage. The customer was satisfied with the result and confirmed that the new database was ready to use.

Source: [SQL Anywhere 12.0 recovery case published by Beijing Yuhan Data Technology Co., Ltd. on January 27, 2021](https://www.fixdatabase.com/news/26).
