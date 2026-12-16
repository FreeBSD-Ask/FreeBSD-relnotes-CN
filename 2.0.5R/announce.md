# FreeBSD 2.0.5-ALPHA 发行公告

**日期：** 1995 年 6 月 10 日（星期六）13:01:12 -0700

**发件人：** “Jordan K. Hubbard” [jkh@freefall.cdrom.com](mailto:jkh@freefall.cdrom.com)

**收件人：** <announce@freefall.cdrom.com>、<hackers@freefall.cdrom.com>

**主题：** 宣布 FreeBSD 2.0.5 RELEASE！

我一如既往地乐于（也多少松了口气！:)）宣布 FreeBSD 2.0.5R 的发布——这是 2.0.5 系列的最终版本。

此版本既让你一窥我们为 2.1R 规划的一些新技术和方向（希望令人兴奋），又提供了比 2.0R 更稳定、更易安装的替代方案。

此版本的亮点包括：

- 多语言文档文件。
- 完全菜单驱动的安装。
- 更多安装介质类型。
- 支持多得多的 PC 硬件。
- 轻松挂载 DOS 分区，CD 设备自动挂载。
- “预制”安装类型，安装更省事。
- 便捷的安装后配置菜单。

以及许多其他新功能和缺陷修复。

Ports 和软件包集合也随 2.0.5R 一并打包，以避免同步错误。虽然这使整体发行版更大，但至少能确保安装 Ports 和软件包时结果更一致。

关于此版本的更多信息可参阅 RELNOTES 和 README 文件，因此我就留给你自己去发现了！

常规获取地址：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/2.0.5-RELEASE](ftp://ftp.FreeBSD.org/pub/FreeBSD/2.0.5-RELEASE)
- [ftp://freefall.cdrom.com/pub/FreeBSD/2.0.5-RELEASE](ftp://freefall.cdrom.com/pub/FreeBSD/2.0.5-RELEASE)

以及各镜像站点（待它们同步之后）。

Walnut Creek CDROM（本项目的主要赞助商）也提供 CD 版。订购信息请参阅发行说明。

任何反馈请发送至 <hackers@FreeBSD.org>。我很快就要出国（大约 3 小时后 :)），会尽量多查邮件，但如需更快回复，请发到邮件列表。

谢谢！

Jordan

---

**日期：** 1995 年 6 月 12 日（星期一）00:33:07 -0700

**发件人：** Gary Palmer [gpalmer@westhill.cdrom.com](mailto:gpalmer@westhill.cdrom.com)

**收件人：** <announce@FreeBSD.ORGD>

**主题：** 2.0.5-RELEASE 更新

没错，你猜对了。根据最近针对最初 2.0.5-RELEASE 的反馈，我们进行了排查，在最初的 `boot.flp` 镜像中发现了几个缺陷。现在 [ftp.cdrom.com](ftp://ftp.FreeBSD.org/pub/FreeBSD/2.0.5-RELEASE/UPDATES) 和 [freefall.cdrom.com](ftp://freefall.cdrom.com/pub/FreeBSD/2.0.5-RELEASE/UPDATES) 上已有 **/pub/FreeBSD/2.0.5-RELEASE/UPDATES** 目录，其中的 `boot.flp` 版本可修复以下问题：

- 内核太大，无法在 4Mb 内存的机器上启动。
- 可以这样指定文件系统挂载点：程序会在父文件系统挂载之前先挂载该文件系统（例如先挂载 **/usr/local**，再挂载 **/usr**）。

由于 CDROM 尚未开始复制，这个更新后的软盘镜像也会出现在 CDROM 上。

向所有因第一套启动软盘而遇到问题的人致歉——下次发布版本时，我会亲自把 Jordan 钉在椅子上，再把椅子钉在他电脑前的地板上！

Gary

[发行版首页](https://www.freebsd.org/releases/)
