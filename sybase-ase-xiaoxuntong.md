# Recovering a telecom operator’s damaged 1.2 TB Sybase ASE database for Xiaoxuntong

[Case index](README.md) · [简体中文](sybase-ase-xiaoxuntong.zh-CN.md) · [Original WeChat article](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483755&idx=1&sn=6dca28a8da6f11aec4798bd48f6fc81c&chksm=f46a4f5cc31dc64a1dfb48c426256535f5895bc2a3ca9eae4874dc5738cb2c0f49f27f764d1d#rd) · 2026-12-29 · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

![Xiaoxuntong database recovery case cover](public-Sybase-ASE-2013-Case-Recovery.png)

**Database version**　Sybase ASE 12.5<br>**Database size**　Approximately 1.2 TB<br>**Incident**　Storage failure, damaged database device files and a damaged compressed backup<br>**Recovery tool**　ReadSybDevice, developed by Beijing Yuhan (FixDatabase)

## 01 Case overview

In March 2013, a storage failure at a telecom operator’s data center in a municipality in China disrupted its Xiaoxuntong school communication service. The Sybase ASE 12.5 database behind the service held about 1.2 TB. Its device files and backup shared a disk array. File system damage affected both the production database and the backup.

Database recovery firms in Beijing and Shenzhen retrieved the backup file from the damaged file system, but the file itself was corrupt. The customer ran `load database`. The restore stopped at 98%. The two firms also attempted low-level database recovery, but the results fell short of the service’s requirements.

The customer brought in Beijing Yuhan. The most urgent need was to recover student, parent and teacher information. We first worked remotely with part of a device file supplied by the customer. We extracted records from system tables and core application tables for the customer to check.

Our engineers then traveled to the data center. Using ReadSybDevice, our in-house Sybase recovery tool, they extracted data page by page from the damaged compressed backup. Four workstations ran in parallel. After more than 30 hours of continuous work, the team had recovered the core tables needed to restart Xiaoxuntong. They subsequently recovered data from the remaining application tables.

## 02 Database environment

| Item | Environment |
| --- | --- |
| Customer | Telecom operator in a Chinese municipality |
| Application | Xiaoxuntong |
| Operating system | Red Hat Linux |
| Database version | Sybase Adaptive Server Enterprise 12.5 |
| Database name | `etoh2_cq` |
| Database size | Approximately 1.2 TB |
| Storage | Zhong X storage array |
| Device files | Files on a file system rather than raw devices |
| Backup | The `compress` option was enabled. The backup and database device files shared the same array. |

## 03 The outage and initial response

### Damage to both the database devices and the backup

On March 22, a storage failure caused a widespread Xiaoxuntong outage. The device files were damaged. The backup on the same array could no longer restore the production database directly.

On March 23, engineers from the Xiaoxuntong developer joined the response. They tried activating a standby platform, running DBCC checks and restoring the database backup. The service remained down.

The operator and its storage vendor, Zhong X, contacted Sybase, third-party database support provider Hua A Data and database recovery firms in Beijing and Shenzhen.

### The restore failed at 98%

The recovery firms retrieved the compressed backup from the damaged file system. When the customer loaded it with Sybase’s native restore command, the operation terminated abnormally at 98%.

Hua A Data and the operator’s engineers supplied records of the work on site. The following excerpts come from the March 25 Backup Server log.

```text
Memory allocation failed in bs_remap_runlist for a M_IO_LIST allocation.  This DUMP or LOAD session must exit.
volume not valid or not requested
Unrecoverable I/O or volume error.  This DUMP or LOAD session must exit.
```

The first message shows that Backup Server failed to allocate memory. The same log also reports an invalid or unrequested backup volume and an unrecoverable I/O or volume error. The first message alone cannot establish that insufficient physical memory caused the interruption.

The team also used the `with headeronly` option of `load database` to inspect the backup header. The March 24 logs contained other errors, including `Broken pipe` and `Multibuffering subprocesses died`.

### The database started but key tables remained unreadable

After the on-site engineers forced the database to start, some queries worked. Other large tables appeared by name, but queries could not retrieve the records. The team also encountered this logical page error.

```text
uninitialized logical page '35513705' was read while accessing object '24' in database '4'
```

Object ID `24` in database ID `4` identifies the system table `sysstatistics`. Sybase ASE read uninitialized logical page `35513705` while accessing that table.

This error concerned a system table. We still had to check each application table to find out which records were readable. The 98% restore progress figure could not tell us the proportion of records recovered across the database.

## 04 Evaluating two recovery approaches

On the afternoon of March 25, Hua A Data contacted us via QQ to ask whether we could extract all or part of the application data from a damaged backup. That evening, the operator’s engineers described the situation. On March 26, we outlined two options in an email to Hua A Data.

### Option 1. Extract one table at a time using Sybase utilities

For tables that still responded to queries, we could try copying rows to temporary tables with `select into` or exporting them to text files with `bcp out`. A single page read failure in a large table could interrupt the export.

We considered examining the `first` and `root` fields in `sysindexes` to trace page access paths for tables and indexes. We could then try to bypass faulty pages and read the rest. That approach would also omit any readable records on the skipped pages.

### Option 2. Parse the database devices and damaged backup directly

We could use ReadSybDevice offline, outside the original database environment. Engineers could match pages to tables using catalog records, index information and page structures, then interpret each row according to its column definitions.

**ReadSybDevice can recover data from Sybase backups created with the `compress` option.** Even when Backup Server cannot restore the entire database, we can analyze readable parts of the backup and extract records from identifiable pages.

Several large tables no longer responded to queries and the customer urgently needed specific tables. We chose the second approach.

## 05 Remote analysis and validation of the sample

The database held personal information about students, parents and teachers. Even a portion of a device file could contain real records. The customer required both parties to sign a confidentiality agreement before handing over the sample.

The customer provided the first 32 GiB of the first device file, `etoh2_cq_01.dat`, for remote validation. The archive listing shows a sample size of 34,359,738,368 bytes.

![Figure 1. Archive listing for the device file sample. The size shown is for the sample. The full size of the original device file was not recorded.](public-Sybase-2013-Fig1-Yuhan.png)

Figure 1. Archive listing for the device file sample. The size shown is for the sample. The full size of the original device file was not recorded.

We used the sample to find out whether we could identify the target tables in the damaged device file, verify their schemas and import the rows decoded with those schemas into a test database.

### 5.1 Recovering system tables

On the morning of March 26, we recovered some records from `syscolumns` and `sysindexes` and sent them to a representative identified as X at Zhong X’s local office for verification.

| System table | Use in the analysis |
| --- | --- |
| `sysobjects` | Verify object names, IDs and types |
| `syscolumns` | Verify column names, order, data types and lengths |
| `sysindexes` | Examine storage information for tables and indexes and locate the relevant pages |

The customer then provided a list of about 120 priority tables. The following prefixes show some of the functions they supported.

| Table prefix | Application function |
| --- | --- |
| `adc_*` | Users, schools, user account links and interface logs |
| `eb_*` | Students, teachers, parents, classes, exams and homework |
| `msg_*` | Notices, homework and messaging |
| `sms_*` | Incoming and outgoing text messages |
| `st_*` | Student cards, attendance, subscriptions and payments |
| `fee_*`, `fp_*` | Fee management and family calls |

### 5.2 Incomplete catalog records and a mismatch between columns and indexes

We first checked the teacher table’s object ID against the customer’s `sysobjects` query results.

```text
3> select * from sysobjects where name='eb_teacher'
4> go
```

The object ID for `eb_teacher` was `1408005016` and its type was `U` (user table). We then examined the columns and indexes returned by `sp_help`.

```text
1> sp_help eb_teacher
2> go
```

**Column definitions**　Excerpt in the original order

| Column | Type | Length |
| --- | --- | --- |
| id | char | 32 |
| school_id | char | 6 |
| code | varchar | 20 |
| name | varchar | 30 |
| phone | varchar | 20 |

The column list ended at the fifth column, `phone`. Of the five indexes returned in the same query, two nonclustered indexes referenced **card_number**, which was absent from the column list.

**Index definitions**　Excerpt in the original order

| Index name | Keys in order |
| --- | --- |
| PK_EB_TEACHER | id |
| idx_school_code | school_id, code |
| idx_school_card_number | school_id, **card_number** |
| idx_name | name |
| idx_card_number | **card_number** |

One index paired `school_id` with `card_number`. The other used only the card number. Both pointed to the same missing column. To read it from a row, we still needed its position, type and length.

We compared the recovered catalog records and index information with the physical layout of rows on the data pages. The screenshot below shows ReadSybDevice parsing the teacher table.

![Figure 2. ReadSybDevice in device file recovery mode. The expanded tree on the left shows the teacher table’s columns and indexes. The upper right shows the CREATE TABLE statement and the lower right shows records.](public-Sybase-2013-Fig2-Yuhan.jpg)

Figure 2. ReadSybDevice in device file recovery mode. The expanded tree on the left shows the teacher table’s columns and indexes. The upper right shows the CREATE TABLE statement and the lower right shows records.

With `dbo.eb_teacher` selected, the tree showed 16 columns and 5 indexes. The CREATE TABLE statement placed `card_number` eighth, between `duty_id` and `identity_card`, with type `varchar(20)` and a NOT NULL constraint.

In Figure 2 and the `sp_help` output, the names and order of the first five columns match. The difference starts after `phone`. ReadSybDevice shows `sex` sixth, `duty_id` seventh and `card_number` eighth.

Appending the card number to the five listed columns would have treated column eight as column six and omitted two intervening fields. To match each value to its field, we had to verify every column’s position, type and length as well as the missing names.

### 5.3 Validating the core application tables

On the afternoon of March 26, we gave the customer a subset of the student, notice and user account link records to check. At 08:00 on March 27, we delivered data extracted from the device sample for the three core tables.

- `eb_student`　Students
- `eb_teacher`　Teachers
- `eb_parent`　Parents

When we imported the three tables into the `TEST` database, we added the prefix `CQ_` to each name. We ran `select count(*)` on each table and counted **195,002 records** in total.

![Figure 3. The count query returned 16,656 rows for the student table CQ_eb_student.](public-Sybase-2013-Fig3-Yuhan.png)

Figure 3. The count query returned 16,656 rows for the student table CQ_eb_student.

![Figure 4. The count query returned 127,099 rows for the teacher table CQ_eb_teacher.](public-Sybase-2013-Fig4-Yuhan.png)

Figure 4. The count query returned 127,099 rows for the teacher table CQ_eb_teacher.

![Figure 5. The count query returned 51,247 rows for the parent table CQ_eb_parent.](public-Sybase-2013-Fig5-Yuhan.png)

Figure 5. The count query returned 51,247 rows for the parent table CQ_eb_parent.

The 4,644 rows in Figure 2 were the size of the result set displayed by ReadSybDevice when the screenshot was taken. Figure 4 shows the count query on `CQ_eb_teacher` in the test database. Use the 127,099 rows in Figure 4 to verify the number of teacher records imported.

The test confirmed that we could extract records for all three tables from the sample and import them into a test database. Field values still needed separate checks. The sample covered only the beginning of the first device file, so these counts cannot establish a recovery percentage for the entire 1.2 TB database.

## 06 Recovering the 1.2 TB database on site

After remote validation, our engineers traveled to the customer’s data center. Engineers from the operator, the Xiaoxuntong developer, Zhong X and Sybase also worked on the incident.

### 6.1 Extracting data from the damaged compressed backup

During remote validation, ReadSybDevice read database pages directly from the device file sample. At the data center, the engineers worked with the compressed backup retrieved from the damaged file system by the firms in Beijing and Shenzhen. Device files and compressed backups organize data differently. We first had to identify readable database pages in the backup before parsing records by table.

We used ReadSybDevice to identify database pages in the readable parts of the backup. We then used the system catalog and verified schemas to extract rows from each table. This let us prioritize the tables the customer needed most even though Backup Server could not restore the entire database.

### 6.2 Running four workstations in parallel

The customer needed the data from a roughly 1.2 TB database and wanted Xiaoxuntong back online as soon as possible. We assigned tasks across four workstations according to the customer’s priorities. The student, parent and teacher tables came first, followed by the other tables.

### 6.3 Adapting the recovery program on site

The remote test had covered only the first 32 GiB of one device file. The damaged compressed backup differed in both size and layout. As issues arose, our engineers modified the ReadSybDevice source code at the data center to fix defects and improve parallel processing across the workstations.

### 6.4 Restoring core services first and completing the remaining recovery

On March 28 and 29, our engineers worked for more than 30 hours straight at the data center to recover the core tables needed to restart Xiaoxuntong. They then continued extracting records from the damaged backup and completed recovery of all remaining application tables.

On the evening of March 29, the Xiaoxuntong developer completed the platform cutover and some users regained access.

## 07 Incident timeline

This timeline draws on technical discussions, emails and the on-site team’s experience.

| Date in 2013 | Progress |
| --- | --- |
| March 22 | A storage failure at the data center disrupted Xiaoxuntong. |
| March 23 | The developer tried the standby platform, DBCC checks and a backup restore. |
| March 25 | Hua A Data and then the operator contacted Beijing Yuhan. |
| March 26, morning | We extracted some system table records and checked the priority list with engineers on site. |
| March 26, afternoon | We investigated the mismatch between teacher columns and indexes and delivered the first records. |
| March 27, 08:00 | We delivered student, teacher and parent data from the device file sample. |
| March 28–29 | Four workstations processed data in parallel on site. We recovered the core tables first and then completed recovery of the remaining tables. |
| March 29, evening | The developer completed the cutover. Some users regained access. |

## 08 Key recovery techniques

### Parsing physical Sybase pages

Seeing a table name shows only that the relevant object metadata is readable. Extracting records requires locating that table’s data pages and using its schema to interpret the rows. In this case the logical page error named object 24, while the teacher table had object ID 1408005016. The error did not establish damage to the teacher table’s data pages.

### Reconstructing schemas from an incomplete catalog

The card number was the second key in a composite index but the eighth column in the table. Comparing the index definitions, recovered column metadata and actual rows revealed why a list of five columns could not describe the records correctly.

### Recovering compressed Sybase backups

We could analyze pages directly in the device sample. With the compressed backup, we first had to identify database pages within the readable content. The condition of those pages and the available schema information determined which tables we could extract and how many records we could read from each.

### Processing a large database in parallel

For the 1.2 TB database, we translated service priorities into a table-by-table work order. Four workstations extracted records in parallel while engineers adjusted the software as needed. The customer could use the core tables to resume service before we finished the rest.

## 09 Results and lessons

The production database and compressed backup suffered damage together. After the restore stopped, forcing the database to start still left key application tables unreadable.

We recovered part of the system catalog from the device sample and checked the teacher table’s columns and indexes. Importing **195,002 records** from the student, teacher and parent tables into the test database confirmed that page-level extraction from the device file was feasible.

The damaged compressed backup was the main source on site. Using ReadSybDevice and four workstations in parallel, we first recovered the core tables needed for Xiaoxuntong and then completed data recovery for all remaining application tables in the roughly 1.2 TB database.

The production database and backup shared one storage array. File system damage affected both. Keep backups on independent storage and test restores regularly. During acceptance testing, start the database, query critical application tables, and check both row counts and field values.
