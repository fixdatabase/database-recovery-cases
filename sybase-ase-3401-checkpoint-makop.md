# ASE error 3401: What does the checkpoint message tell us?

[Case index](README.md) · [简体中文](sybase-ase-3401-checkpoint-makop.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

Sybase ASE 12.5.2 on a Windows server could not bring the databases online. The incident involved three application databases totaling about 20 GB. Users still could not access the original databases after the team tried bypass mode.

## Start with the line after the error number

The startup log contained the following message.

```text
Error: 3401, Severity: 21, State: 1
Rec_logbounds: getnext SCAN_RID of last checkpoint failed on Rid from sysdatabases.
Rid pageid = 0x72f90; row num = 0x7.
```

The first line gives the error number, severity and state. The second identifies the search for the last checkpoint as the step that failed and refers to the record location supplied by the system table `sysdatabases`. The last line gives the page and row numbers.

Keep these lines together when troubleshooting. The page and row numbers identify a record’s location. They cannot tell you how many pages were damaged or how many application records were lost.

## From the log to the device files

The on-site investigation confirmed that .makop ransomware had attacked the server and that encryption had affected the database device files. Error 3401 alone cannot identify the ransomware family.

Our engineers used our in-house Sybase recovery tool to rebuild the databases from the affected device files. Successful reconstruction does not mean that every file on the server was decrypted.

## What can we check on each screen?

![Selecting a set of books when signing in to Qixiang software](sybase-ase-3401-checkpoint-makop-fig1.png)

*Figure 1. Selecting a set of books when signing in to Qixiang software*

The drop-down list in the sign-in window lets you check whether the required set of books is available for selection.

![Qixiang software’s list of sets of books](sybase-ase-3401-checkpoint-makop-fig2.png)

*Figure 2. Qixiang software’s list of sets of books*

The management screen also lists the ID, database name and display name for each set of books. Figure 1 shows the names available to the user. Figure 2 helps match each name to its database.

To verify the underlying data, open the relevant set of books, look up details using known document numbers and compare them with reports retained for the same period. Counting sets of books and checking the completeness of records measure different things.

The project record reports a recovery rate of at least 99.99% for this case. The customer confirmed that the software ran normally. The two screenshots alone cannot establish that percentage.
