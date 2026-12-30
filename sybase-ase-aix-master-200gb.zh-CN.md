# ASE 启动日志里的 master 恢复失败怎么看？

[案例目录](README.zh-CN.md) · [English](sybase-ase-aix-master-200gb.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

启动日志出现了 `Opening Master Database`，后面却又写着 `Cannot recover the master database, exiting.`。两行记录分别对应启动过程中的不同阶段。

本次环境为 AIX 小型机，数据库版本为 Sybase ASE 12.5.2，数据库规模为 200 GB。服务器异常掉电后，实例无法启动。

![Sybase ASE 启动日志中的 master 库错误](sybase-ase-aix-master-200gb-fig1.png)

*图 1　Sybase ASE 启动日志中的 master 库错误*

## 第一行线索，恢复的对象是 master

启动窗口先显示正在打开 master 库，随后出现：

```text
Started estimating recovery log boundaries for database 'master'.
```

这条消息说明 ASE 已开始估算 master 库恢复所需的日志范围。此时，还不能判断该库能否完成恢复。

## 第二行线索，检查点信息读取失败

红框中间的报错包含三个关键词：

- `Rec_logbounds`，对应前面确定恢复日志范围的阶段。
- `last checkpoint`，指向上一个检查点。
- `sysdatabases`，指出了报错涉及的系统表。

把这几个词放回同一行，可以看到 ASE 在获取上一个检查点的相关信息时遇到了错误。仅凭这段日志，还不能确认具体哪些业务表受到了影响。

## 第三行线索，实例为何退出

```text
Cannot recover the master database, exiting.
```

这句话明确说明，ASE 未能恢复 master 库，随后退出。回看类似故障时，建议把这条退出信息和前面的检查点报错一起保留。只截取最后一行，就会丢掉失败发生在哪个阶段的线索。

## 日志与现场结论如何对应

现场检测确认，服务器异常掉电造成 master 数据库损坏。工程师手工处理受损数据库后完成恢复，客户确认可以直接使用。

本案记录的数据恢复率为 100%。截图展示的是故障发生时的启动过程，恢复结果来自后续处理与客户反馈。
