# Why did two sets of ASE device files involve three business databases?

[Case index](README.md) · [简体中文](sybase-ase-eking-goldtop.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

Start with the two file lists. The first shows 12 entries and the second shows 5. Yet the incident report says that three business databases could not come online. To reconcile those numbers, we need to distinguish the files, the databases and the application.

## What can we count in the file lists?

![First set of device files encrypted by .eking](sybase-ase-eking-goldtop-fig1.png)

*Figure 1. First set of device files encrypted by .eking*

In Figure 1, the entries with `data` in their names run from 1 to 11, followed by one entry with `log` in its name. The filenames retain clues to the original numbering, while the Type column lists them as EKING files.

![Second set of device files encrypted by .eking](sybase-ase-eking-goldtop-fig2.png)

*Figure 2. Second set of device files encrypted by .eking*

Figure 2 shows a different filename prefix. There are 4 entries with `data` in their names and 1 with `log`.

The two screenshots show 17 entries in total. That count tells us only how many files appear on screen. A single ASE database can use multiple devices, and filenames alone cannot tell us exactly which database was allocated space on each device. Where reliable records exist, compare the device inventory with the database space allocations to confirm the mapping.

## What did the team confirm on site?

The customer ran Sybase ASE 12.5.4 on Windows with 38 GB of databases. The team confirmed that .eking ransomware had affected both the database files and the backups. Three business databases could not come online.

Our engineers used our in-house Sybase database recovery tool to extract data from the affected device files and rebuild the databases. The two lists do not show the full device allocation or how much data was recovered from each database.

## What can we check on each of the four ERP screens?

![GOLDTOP ERP login screen](sybase-ase-eking-goldtop-fig3.png)

*Figure 3. GOLDTOP ERP login screen*

The login window is the entry point to the application. Seeing it alone does not tell us whether subsequent queries will return records.

![GOLDTOP ERP main screen](sybase-ase-eking-goldtop-fig4.png)

*Figure 4. GOLDTOP ERP main screen*

The main screen lists the business functions. When planning acceptance checks, start with frequently used functions for which you have supporting documents.

![Shipping notice details](sybase-ase-eking-goldtop-fig5.png)

*Figure 5. Shipping notice details*

The shipping notice and its line items appear on the same screen. To count notices, count distinct document numbers. To verify quantities shipped, check the item number, unit and quantity on each line. Counting detail rows as notices would count a single notice with multiple lines more than once.

![Item lookup and update list](sybase-ase-eking-goldtop-fig6.png)

*Figure 6. Item lookup and update list*

The item list offers another check. Pick an item number from a shipping notice, look up its name and specifications, and compare them with the documents on file. This checks whether the two records agree.

The project records show a data recovery rate of at least 99.99% for this incident. The customer confirmed that the software ran normally. The recovery rate cannot be inferred from the number of device files or the row counts in the ERP screenshots.
