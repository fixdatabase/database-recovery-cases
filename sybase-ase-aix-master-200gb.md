# How to read a master database recovery failure in the ASE startup log

[Case index](README.md) · [简体中文](sybase-ase-aix-master-200gb.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

The startup log shows `Opening Master Database` followed by `Cannot recover the master database, exiting.` The two messages describe different stages of startup.

The system ran Sybase ASE 12.5.2 on an AIX midrange server. The database size was 200 GB. After an unexpected power loss, the instance could no longer start.

![Master database error in the Sybase ASE startup log](sybase-ase-aix-master-200gb-fig1.png)

*Figure 1. Master database error in the Sybase ASE startup log*

## First clue: ASE was recovering master

The startup window first showed that ASE was opening the master database. The following message appeared next.

```text
Started estimating recovery log boundaries for database 'master'.
```

ASE had started estimating the range of log records needed to recover master. At that point, it was still too early to tell whether recovery would succeed.

## Second clue: ASE failed to read checkpoint information

Three terms stand out in the error message in the middle of the red box.

- `Rec_logbounds` refers to the preceding stage of determining the recovery log boundaries.
- `last checkpoint` refers to the most recent checkpoint.
- `sysdatabases` identifies the system table involved in the error.

Read together, these terms show that ASE encountered an error while retrieving information about the last checkpoint. This excerpt alone cannot establish which application tables were affected.

## Third clue: Why the instance exited

```text
Cannot recover the master database, exiting.
```

ASE failed to recover the master database and then exited. When investigating a similar incident, keep this message together with the preceding checkpoint error. Capturing only the last line loses the clue that identifies the stage at which recovery failed.

## How the log relates to the on-site findings

The on-site investigation confirmed that the unexpected power loss had damaged the master database. Engineers carried out the recovery manually. The customer confirmed that the recovered database was ready to use.

The recorded data recovery rate for this case was 100%. The screenshot shows the startup sequence at the time of the failure. The recovery outcome comes from the subsequent work and the customer’s feedback.
