# 数据库恢复客户案例

[English](README.md) · **简体中文** · [技术指南](https://github.com/fixdatabase/database-recovery-guide/blob/main/README.zh-CN.md)

北京雨翰数据恢复按故障现象、现存文件、处理过程和客户验证结果整理案例。每篇记录仅说明该次故障的处理情况。

## Sybase ASE

### [某运营商校讯通 1.2TB Sybase ASE 数据库损坏恢复案例](sybase-ase-xiaoxuntong.zh-CN.md)

**Sybase ASE 12.5** · 1.2 TB · 2026-12-29

压缩备份还原到 98% 时中断。工程师用 32 GiB 样本核对教师表的字段和索引，再从受损压缩备份中提取核心业务表。

[English](sybase-ase-xiaoxuntong.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

### [ASE 日志里有 online，业务库就能用了吗？](sybase-ase-aix-jxc-269gb.zh-CN.md)

**Sybase ASE 12.5.4** · AIX · 269 GB · JXC

![AIX 上 ASE 的启动和恢复日志](sybase-ase-aix-jxc-269gb-fig1.png)

[English](sybase-ase-aix-jxc-269gb.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

### [ASE 启动日志里的 master 恢复失败怎么看？](sybase-ase-aix-master-200gb.zh-CN.md)

**Sybase ASE 12.5.2** · AIX · 200 GB

![Sybase ASE 启动日志中的 master 库错误](sybase-ase-aix-master-200gb-cover.png)

[English](sybase-ase-aix-master-200gb.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

### [ASE 设备文件大小相同，能当成副本吗？](sybase-ase-windows-his-raid.zh-CN.md)

**Sybase ASE 12.5.2** · Windows · 60 GB · HIS · RAID

![设备文件大小对照](sybase-ase-windows-his-raid-cover.png)

[English](sybase-ase-windows-his-raid.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

### [ASE 报错 3401，检查点提示说明了什么？](sybase-ase-3401-checkpoint-makop.zh-CN.md)

**Sybase ASE 12.5.2** · Windows · 约 20 GB · 三个业务库

![启翔软件登录时选择账套](sybase-ase-3401-checkpoint-makop-cover.png)

[English](sybase-ase-3401-checkpoint-makop.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

### [ASE 报错 1142 和 1108，怎样对照排查？](sybase-ase-raid-1142-1108.zh-CN.md)

**Sybase ASE 12.5.1** · Windows · 36 GB · RAID · `interfaces`

![医保接口库的设备文件列表](sybase-ase-raid-1142-1108-cover.png)

[English](sybase-ase-raid-1142-1108.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

### [两组 ASE 设备文件，为什么涉及三个业务库？](sybase-ase-eking-goldtop.zh-CN.md)

**Sybase ASE 12.5.4** · Windows · 38 GB · `.eking` · GOLDTOP ERP

![GOLDTOP ERP 登录界面](sybase-ase-eking-goldtop-cover.png)

[English](sybase-ase-eking-goldtop.md) · [ReadSybDevice](https://github.com/fixdatabase/ReadSybDevice/blob/main/README.zh-CN.md)

## SQL Anywhere

### [SQL Anywhere 12.0 恢复案例：从 HARMA 文件清单到业务表记录](sql-anywhere-12-harma-500mb.zh-CN.md)

**SQL Anywhere 12.0** · 500 MB · `.harma` · 2021-01-27

[English](sql-anywhere-12-harma-500mb.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB/blob/main/README.zh-CN.md)

### [如何读懂 SQL Anywhere 8 断言 200601](sql-anywhere-8-200601.zh-CN.md)

**SQL Anywhere 8.0** · 175 MB · 2021-03-07

![断言 200601 错误截图](sql-anywhere-8-200601-fig1.png)

[English](sql-anywhere-8-200601.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB/blob/main/README.zh-CN.md)

### [SQL Anywhere 报错中的 0x100 是什么？](sql-anywhere-8-power-loss-0x100.zh-CN.md)

**SQL Anywhere 8.0** · 10 MB · `page = 0x100`

![掉电后 SQL Anywhere 8 启动报错](sql-anywhere-8-power-loss-0x100-fig1.png)

[English](sql-anywhere-8-power-loss-0x100.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB/blob/main/README.zh-CN.md)

### [SQL Anywhere 断言 101412 怎么读？](sql-anywhere-8-101412.zh-CN.md)

**SQL Anywhere 8.0** · 198 MB · `Assertion failed: 101412`

![金店通后台管理主界面](sql-anywhere-8-101412-fig2.png)

[English](sql-anywhere-8-101412.md) · [ReadASADB](https://github.com/fixdatabase/ReadASADB/blob/main/README.zh-CN.md)

## 遇到相似故障

咨询时请提供数据库完整版本号、文件大小和脱敏后的报错信息。请勿在公开讨论中上传客户记录、数据库文件或账号凭据。

[更多案例](https://www.fixdatabase.com/news/type/22) · [技术咨询](mailto:fixdatabase@163.com)
