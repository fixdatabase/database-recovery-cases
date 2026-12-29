# SQL Anywhere 12.0 恢复案例：从 HARMA 文件清单到业务表记录

[案例目录](README.zh-CN.md) · [English](sql-anywhere-12-harma-500mb.md) · [微信公众号原文](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483760&idx=1&sn=d0357d1b80f55eeaf1e13699fbb7a605&chksm=f46a4f47c31dc65127c2008221903b266eacb2a92b365d1d8bfab823b18d1e695cfbcd46bfdb#rd) · 2026-12-29 · [ReadASADB](https://github.com/fixdatabase/ReadASADB/blob/main/README.zh-CN.md)

![SQL Anywhere 12.0 案例封面](sql-anywhere-12-harma-500mb-cover.png)

一套约 500 MB 的 SQL Anywhere 12.0 数据库受到 `.harma` 勒索病毒影响。这个案例留下了两张截图，一张记录文件受影响时的状态，另一张展示提取到的业务记录。

## 图 1 里，两个文件为什么显示为同一种类型？

![文件名与 HARMA 文件类型的对应关系](sql-anywhere-12-harma-500mb-fig1.png)

*图 1　文件名中仍可辨认出 .log 和 .db，类型栏均显示 HARMA 文件。*

文件管理器按文件名末尾的扩展名显示类型。服务器遭到勒索病毒攻击后，原有文件名后面又追加了 `.harma`。因此，数据库文件和日志文件在类型栏里有了相同的显示。

这张图能用来辨认受影响的文件。至于哪些表还保留着可提取的记录，文件清单没有提供这个答案。

## 图 2 里，能看到哪些恢复结果？

工程师手工处理受影响的数据库文件，从中提取数据并恢复至新库。下面是恢复出的业务表片段。

![业务表的字段和多行记录](sql-anywhere-12-harma-500mb-fig2.png)

*图 2　业务记录样本，右侧为创建时间和编辑时间等字段。*

从左往右看，`line_no` 对应行号，`ap_amt` 和 `paid_amt` 是金额相关字段，`create_time` 和 `edit_time` 则记录时间。画面中既有数值，也有显示为 `(null)` 的单元格。

核对这类表时，不能把所有 `(null)` 都算成丢失的数据。某个字段在原业务中是否需要填写，要结合字段定义和相应业务单据判断。

## 99% 这个数字从哪里来？

**99% 是这次项目记录的数据恢复率。** 图 2 只展示了部分记录，没有给出恢复前后的全量统计，无法用截图中的行数反推出这一比例。客户对交付结果表示满意，确认新库可直接使用。

案例来源为[北京雨翰数据技术有限公司，2021 年 1 月 27 日发布的 SQL Anywhere 12.0 恢复案例](https://www.fixdatabase.com/news/26)。
