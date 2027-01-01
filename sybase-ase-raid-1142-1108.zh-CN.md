# ASE 报错 1142 和 1108，怎样对照排查？

[案例目录](README.zh-CN.md) · [English](sybase-ase-raid-1142-1108.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

Windows 环境下，一套 36 GB 的 Sybase ASE 12.5.1 数据库在 RAID 故障后受损。医院的医保接口库 `interfaces` 无法联机，启动日志中先后出现错误 1142 和 1108。

## 1142 指向哪类页面？

```text
Error: 1142, Severity: 22, State: 1
Invalid OAM Page 0. Found pstat=0x0, object=0, database=0, indid=0.
```

OAM 是对象分配映射。ASE 通过这类页面跟踪对象使用的存储空间。日志显示，读到的页面未通过 OAM 页检查。这里的 `Page 0` 是报错中的页面信息，不能据此认定磁盘的第一个扇区损坏。

## 1108 提供了哪组对照？

```text
Error: 1108, Severity: 21, State: 4
Cannot deallocate extent 17562432, database 4.
```

接下来的日志把两组对象信息列在了一起。

- 分配区记录的对象 ID 为 `1072058905`，索引 ID 为 `0`。
- 当前释放操作对应的对象 ID 为 `1345439867`，索引 ID 为 `6`。

两组编号不一致，ASE 报告无法释放该分配区。日志末尾还给出了 `Run DBCC CHECKALLOC` 提示。这是引擎给出的检查建议，不能据此认定现场执行过该命令。

## 把报错和恢复结果分开核对

图 1 展示了这次涉及的数据库设备文件。文件清单可以帮助核对现有材料，但看不到分配区与对象之间的对应关系。

![医保接口库的设备文件列表](sybase-ase-raid-1142-1108-fig1.png)

*图 1　医保接口库的设备文件列表*

工程师使用自研的 Sybase 数据库恢复工具修复了受损的数据库文件。图 2 展示了恢复工具中可见的对象和记录。

![恢复工具中的对象树与记录预览](sybase-ase-raid-1142-1108-fig2.png)

*图 2　恢复工具中的对象树与记录预览*

对于类似故障，核查时可以分别记录数据库能否联机、目标对象能否读取、业务客户端能否完成原有查询。三个问题分别对应数据库、业务表和应用。

本次项目记录的数据恢复率为 100%，医保客户端可以正常使用。这个结果仅适用于本次故障，不能由两个错误号或一张记录预览图推算。
