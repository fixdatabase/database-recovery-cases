# Database recovery cases

**English** · [简体中文](README.zh-CN.md) · [Technical guides](https://github.com/fixdatabase/database-recovery-guide)

FixDatabase case notes document the failure, the files available to engineers, the recovery work and the checks the customer performed. Results apply to the individual incident.

## Sybase ASE

### [Recovering a telecom operator’s damaged 1.2 TB Sybase ASE database for Xiaoxuntong](sybase-ase-xiaoxuntong.md)

**Sybase ASE 12.5** · 1.2 TB · 2026-12-29

The restore stopped at 98%. Engineers used a 32 GiB sample to verify the teacher table’s columns and indexes before extracting core tables from the damaged compressed backup.

[中文版](sybase-ase-xiaoxuntong.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

### [Does “online” in the ASE log mean the application database is ready?](sybase-ase-aix-jxc-269gb.md)

**Sybase ASE 12.5.4** · AIX · 269 GB · JXC

![ASE startup and recovery log on AIX](sybase-ase-aix-jxc-269gb-fig1.png)

[中文版](sybase-ase-aix-jxc-269gb.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

### [How to read a master database recovery failure in the ASE startup log](sybase-ase-aix-master-200gb.md)

**Sybase ASE 12.5.2** · AIX · 200 GB

![Master database error in the Sybase ASE startup log](sybase-ase-aix-master-200gb-cover.png)

[中文版](sybase-ase-aix-master-200gb.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

### [Are ASE device files of the same size copies of each other?](sybase-ase-windows-his-raid.md)

**Sybase ASE 12.5.2** · Windows · 60 GB · HIS · RAID

![Device file sizes](sybase-ase-windows-his-raid-cover.png)

[中文版](sybase-ase-windows-his-raid.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

### [ASE error 3401: What does the checkpoint message tell us?](sybase-ase-3401-checkpoint-makop.md)

**Sybase ASE 12.5.2** · Windows · About 20 GB · Three application databases

![Selecting a set of books in Qixiang software](sybase-ase-3401-checkpoint-makop-cover.png)

[中文版](sybase-ase-3401-checkpoint-makop.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

### [How to investigate ASE errors 1142 and 1108 together](sybase-ase-raid-1142-1108.md)

**Sybase ASE 12.5.1** · Windows · 36 GB · RAID · `interfaces`

![Device files for the health insurance interface database](sybase-ase-raid-1142-1108-cover.png)

[中文版](sybase-ase-raid-1142-1108.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

### [Why did two sets of ASE device files involve three business databases?](sybase-ase-eking-goldtop.md)

**Sybase ASE 12.5.4** · Windows · 38 GB · `.eking` · GOLDTOP ERP

![GOLDTOP ERP login screen](sybase-ase-eking-goldtop-cover.png)

[中文版](sybase-ase-eking-goldtop.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

## SQL Anywhere

### [SQL Anywhere 12.0 recovery case: From the HARMA file listing to business records](sql-anywhere-12-harma-500mb.md)

**SQL Anywhere 12.0** · 500 MB · `.harma` · 2021-01-27

[中文版](sql-anywhere-12-harma-500mb.zh-CN.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

### [Understanding SQL Anywhere 8 assertion 200601](sql-anywhere-8-200601.md)

**SQL Anywhere 8.0** · 175 MB · 2021-03-07

![Assertion 200601 at startup](sql-anywhere-8-200601-fig1.png)

[中文版](sql-anywhere-8-200601.zh-CN.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

### [What does 0x100 mean in a SQL Anywhere error?](sql-anywhere-8-power-loss-0x100.md)

**SQL Anywhere 8.0** · 10 MB · `page = 0x100`

![SQL Anywhere 8 startup error after a power loss](sql-anywhere-8-power-loss-0x100-fig1.png)

[中文版](sql-anywhere-8-power-loss-0x100.zh-CN.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

### [How to read SQL Anywhere assertion 101412](sql-anywhere-8-101412.md)

**SQL Anywhere 8.0** · 198 MB · `Assertion failed: 101412`

![Main administration screen in Jindiantong](sql-anywhere-8-101412-fig2.png)

[中文版](sql-anywhere-8-101412.zh-CN.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB)

## Reporting a similar incident

Include the exact database build, the file size and a redacted error message. Keep customer records, database files and credentials out of public issues.

[More cases](https://www.fixdatabase.com/news/type/22) · [Technical support](mailto:fixdatabase@163.com)
