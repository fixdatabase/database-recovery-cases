# ASE 日志里有 online，业务库就能用了吗？

[案例目录](README.zh-CN.md) · [English](sybase-ase-aix-jxc-269gb.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

一份 Sybase ASE 启动日志里，先出现了两条 `online`，接下来却出现了 `Bypassing recovery`。判断这几行是否矛盾，关键在于看清每一行描述的对象。

这份日志来自一套运行在 AIX 小型机上的 Sybase ASE 12.5.4 环境。磁盘阵列故障造成数据库损坏，269 GB 的 JXC 业务库无法联机。

![AIX 上 ASE 的启动和恢复日志](sybase-ase-aix-jxc-269gb-fig1.png)

*图 1　AIX 上 ASE 的启动和恢复日志*

## 第一处，看 online 前面的对象

图中，`engine 1` 和 `engine 2` 后面分别出现了 `online`。这两行说明相应引擎已上线。它们没有给出 JXC 业务库的联机结果。

## 第二处，看 recovery 前面的动作

接下来的一行写着：

```text
*** Bypassing recovery of database id 4
```

这里的关键是 `Bypassing`。日志记录了跳过对指定数据库的恢复过程。数字 4 是这条消息里的数据库 ID。单看这一行，读不到数据库名称。

结合现场情况可以确认，尝试 bypass 模式后，JXC 库仍然无法访问。若要核对其他环境中的数据库 ID，应以相应实例的库名与编号对应关系为准。

## 第三处，区分 SQL 文本与执行结果

截图下方还能看到 `SQL Text: use master`。它记录了当时的 SQL 文本。仅凭这一行，既不能断定切库成功，也不能把这次故障归为 master 库损坏。

排查时，可以把引擎状态、数据库恢复动作和业务访问结果分开记录。这样再回看日志，就不会把某一条状态消息当作整套业务恢复的证明。

## 本次数据是从哪里找回的？

工程师使用自研的 Sybase 数据库恢复工具，从小型机上的数据库文件中提取数据。本次恢复率达 99.99% 以上，客户反馈数据可直接使用。这个比例来自本次项目记录，启动日志没有统计恢复的记录数。
