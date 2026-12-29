# Database recovery cases

**English** · [简体中文](README.zh-CN.md) · [Technical guides](https://github.com/fixdatabase/database-recovery-guide)

FixDatabase case notes document the failure, the files available to engineers, the recovery work and the checks the customer performed. Results apply to the individual incident.

## Sybase ASE

### [Recovering a telecom operator’s damaged 1.2 TB Sybase ASE database for Xiaoxuntong](sybase-ase-xiaoxuntong.md)

**Sybase ASE 12.5** · 1.2 TB · 2026-12-29

The restore stopped at 98%. Engineers used a 32 GiB sample to verify the teacher table’s columns and indexes before extracting core tables from the damaged compressed backup.

[Read in English](sybase-ase-xiaoxuntong.md) · [中文版](sybase-ase-xiaoxuntong.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

## Reporting a similar incident

Include the exact database build, the file size and a redacted error message. Keep customer records, database files and credentials out of public issues.

[More cases](https://www.fixdatabase.com/news/type/22) · [Technical support](mailto:fixdatabase@163.com)
