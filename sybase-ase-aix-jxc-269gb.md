# Does “online” in the ASE log mean the application database is ready?

[Case index](README.md) · [简体中文](sybase-ase-aix-jxc-269gb.zh-CN.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice)

A Sybase ASE startup log showed two `online` messages followed by `Bypassing recovery`. To decide whether these messages contradict each other, look at what each line describes.

The log came from a Sybase ASE 12.5.4 installation on a midrange server running AIX. A disk array failure damaged the database. The 269 GB JXC application database could not come online.

![ASE startup and recovery log on AIX](sybase-ase-aix-jxc-269gb-fig1.png)

*Figure 1. ASE startup and recovery log on AIX*

## First, check what came online

In the screenshot, `online` appears after both `engine 1` and `engine 2`. These lines confirm that the two engines came online. They say nothing about whether the JXC application database came online.

## Second, check the action preceding recovery

The next line reads

```text
*** Bypassing recovery of database id 4
```

The key word is `Bypassing`. The log records that ASE skipped recovery for the specified database. The number 4 is the database ID in this message. This line alone does not give the database name.

The on-site team confirmed that JXC remained inaccessible after they tried bypass mode. In other environments, check the mapping between database names and IDs on the instance in question.

## Third, distinguish SQL text from the execution result

Near the bottom of the screenshot, `SQL Text: use master` records the SQL text at that moment. This line alone cannot establish whether the database switch succeeded or whether the master database was damaged.

During troubleshooting, record engine status, database recovery actions and application access results separately. When reviewing the log later, this helps prevent a single status message from being mistaken for proof that the entire service has recovered.

## Where did the recovered data come from?

Our engineers used our in-house Sybase database recovery tool to extract data from the database files on the midrange server. The project records show a recovery rate of at least 99.99% for this case. The customer reported that the data was ready to use. The startup log does not give a count of recovered records.
