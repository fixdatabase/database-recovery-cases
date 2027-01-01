# How to investigate ASE errors 1142 and 1108 together

[Case index](README.md) · [简体中文](sybase-ase-raid-1142-1108.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

A RAID failure damaged a 36 GB Sybase ASE 12.5.1 database on Windows. The hospital’s health insurance interface database, `interfaces`, could not come online. The startup log showed error 1142 followed by error 1108.

## What kind of page does error 1142 refer to?

```text
Error: 1142, Severity: 22, State: 1
Invalid OAM Page 0. Found pstat=0x0, object=0, database=0, indid=0.
```

OAM stands for Object Allocation Map. ASE uses these pages to track the storage space an object uses. The log shows that the page ASE read failed the OAM page check. The reference to `Page 0` identifies a page in the error message. It does not establish that the first sector of the disk was damaged.

## What does error 1108 tell us to compare?

```text
Error: 1108, Severity: 21, State: 4
Cannot deallocate extent 17562432, database 4.
```

The next part of the log lists two sets of object details side by side.

- The extent recorded object ID `1072058905` and index ID `0`.
- The current deallocation operation referred to object ID `1345439867` and index ID `6`.

The IDs did not match, and ASE reported that it could not deallocate the extent. The log ended with the message `Run DBCC CHECKALLOC`. The engine recommended this check. The message alone cannot establish whether anyone ran the command on site.

## Check the errors and the recovery outcome separately

Figure 1 shows the database device files involved in this case. The file list helps identify the available files, but it does not show which extents belong to which objects.

![Device files for the health insurance interface database](sybase-ase-raid-1142-1108-fig1.png)

*Figure 1. Device files for the health insurance interface database*

Our engineers repaired the damaged database files using our in-house Sybase database recovery tool. Figure 2 shows the objects and records visible in the tool.

![Object tree and record preview in the recovery tool](sybase-ase-raid-1142-1108-fig2.png)

*Figure 2. Object tree and record preview in the recovery tool*

For similar incidents, record three results separately. Can the database come online? Can the target objects be read? Can the client application run its usual queries? These checks cover the database, the application tables and the application itself, respectively.

The project record reports a 100% data recovery rate for this incident. The health insurance client application worked normally. This outcome applies only to this case. Neither the two error numbers nor a single screenshot of a record preview can establish the recovery rate.
