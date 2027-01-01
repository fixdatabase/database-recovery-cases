# ASE 报错 3401，检查点提示说明了什么？

[案例目录](README.zh-CN.md) · [English](sybase-ase-3401-checkpoint-makop.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

一台 Windows 服务器上的 Sybase ASE 12.5.2 数据库无法联机。现场涉及三个业务库，数据库规模约 20 GB。即使尝试 bypass 模式，业务人员仍然无法访问原库。

## 先读错误号后面的那一行

本次启动日志中有这样一段报错：

```text
Error: 3401, Severity: 21, State: 1
Rec_logbounds: getnext SCAN_RID of last checkpoint failed on Rid from sysdatabases.
Rid pageid = 0x72f90; row num = 0x7.
```

第一行给出错误号、严重级别和状态。第二行把问题定位到查找上一个检查点的过程，并提到系统表 `sysdatabases` 提供的记录位置。最后一行列出了页号和行号。

排查时值得把这几行一起保留。页号和行号用于描述记录位置，不能拿它们统计损坏的页面数或丢失的业务记录数。

## 从日志线索回到设备文件

本案现场检测确认，服务器遭到 .makop 勒索病毒攻击，数据库设备文件受到加密影响。错误 3401 本身不能用来识别勒索病毒的种类。

工程师使用自研的 Sybase 数据库恢复工具，从受影响的设备文件重建了数据库。数据库重建成功，并不意味着服务器上的所有文件都已解密。

## 两个界面，分别能核对什么？

![启翔软件登录时选择账套](sybase-ase-3401-checkpoint-makop-fig1.png)

*图 1　启翔软件登录时选择账套*

登录窗口里的账套下拉列表，能用来检查所需账套是否出现在可选范围内。

![启翔软件账套管理列表](sybase-ase-3401-checkpoint-makop-fig2.png)

*图 2　启翔软件账套管理列表*

账套管理列表还列出了账套号、数据库名和账套名称。第一张图里看到的是用户可选的名称，第二张图可以帮助核对名称与数据库的对应关系。

如果要进一步验证业务数据，建议在目标账套中按已知单号回查明细，并与同一期间的留存报表核对。账套数量与记录完整度是两项不同的指标。

本次恢复率达 99.99% 以上，客户确认软件运行正常。该比例来自本次项目记录，无法从两张界面截图推算。
