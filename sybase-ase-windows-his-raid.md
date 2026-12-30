# Are ASE device files of the same size copies of each other?

[Case index](README.md) · [简体中文](sybase-ase-windows-his-raid.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

A RAID failure prevented a hospital’s 60 GB HIS database from coming online. Several entries in the device file listing for this project show the same size. During recovery, can we treat those files as a single item on that basis?

Let’s start with the file listing.

## File size tells us only the length

![List of reconstructed Sybase device files](sybase-ase-windows-his-raid-fig1.png)

*Figure 1. List of reconstructed Sybase device files*

The Size column shows `8,192,000 KB` for both `dev01.dat` and `dev03.dat`. The files have different names. The size alone cannot tell us whether their contents are identical or which application data each file holds.

An ASE database device provides space for database pages. To match a range of data to an application database, we need to know which device contains it, where it sits on that device and which ranges of the device the database uses.

When device files have the same size, keep a separate record of each file’s name, origin and size. If reliable records of the original device allocations are available, use them to check which files belong to which database.

## What did the team do when the application database could not come online?

The system ran Sybase ASE 12.5.2 on Windows. After the array failure, the team tried bypass mode but still could not access the application database. Engineers used their in-house Sybase database recovery tool to reassemble device file fragments and recover the application data.

Figures 2 and 3 show the application’s main screen and the query results, respectively.

![Main screen of the hospital management system](sybase-ase-windows-his-raid-fig2.png)

*Figure 2. Main screen of the hospital management system*

The main screen lists the application modules. To check outpatient functionality, the next step is to see whether a query in that module returns detailed records.

![Query results in the outpatient management module](sybase-ase-windows-his-raid-fig3.png)

*Figure 3. Query results in the outpatient management module*

## What does each screenshot show?

- The device file listing lets us check names and sizes. File length alone cannot establish whether all pages are present.
- The main screen shows which modules are available. A specific query is still needed to check the data.
- The outpatient screen shows that this query returned detailed records. Checking other periods requires the relevant query criteria and records for comparison.

The project records show a data recovery rate of at least 99.99% for this case. The customer confirmed that the recovered data was usable. This figure comes from the project records. It cannot be calculated from the number of files in the listing or the number of rows on screen.
