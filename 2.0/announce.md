# FreeBSD 2.0-RELEASE 发行公告

**收件人**：<announce@freefall.cdrom.com>

**主题**：2.0 RELEASE 现已在 ftp.freebsd.org 上提供！

**日期**：1994 年 11 月 22 日（星期二）06:35:37 -0800

**发件人**：“Jordan K. Hubbard” <[jkh@freefall.cdrom.com](mailto:jkh@freefall.cdrom.com)>

FreeBSD 项目团队非常高兴地宣布发布 FreeBSD 2.0：一款面向 Intel PC（i386、i486 和 Pentium 级别）的完整 32 位操作系统，基于 4.4 BSD Lite。

自约 18 个月前首次发布 FreeBSD 1.0 以来，FreeBSD 几乎完全变了个样。我们基于 Berkeley 4.4 代码库完成了全新的移植，在 Novell（USL 和 UNIX 的新所有者）的支持下，使系统的法律地位走出了阴影。移植到 4.4 还带来了大量新特性、文件系统和增强的驱动支持。凭借全新的、无法律负担的代码库，我们完全有理由期望在未来一段时间内继续发布高质量的操作系统，而不再受法律问题的拖累！

FreeBSD 2.0 凝聚了近两年的工作，以及一支国际化开发团队投入的数千个工时。希望你喜欢它！

FreeBSD 2.0 还配备了先进的安装程序，支持从磁带、CD、NFS 或通过 SLIP、以太网或并口的 FTP 安装，也支持从 DOS 软盘或硬盘分区安装。我们认为，这是迄今最易用的安装程序！我们采纳了此前 2.0 ALPHA 版本中的大量建议，如今 RELEASE 版比 ALPHA 版安全得多[希望如此 :-)]！

FreeBSD 2.0 还支持与其他操作系统更友好地共存：你无需退出安装工具，即可轻松挂载 DOS 文件系统并安装多操作系统启动管理器。所有计划中的安装方式现在也都已支持。对于遇到麻烦（呃，真的遇到麻烦）的人，启动软盘上还附有故障排查指南，或许能帮上忙。

想了解更多 FreeBSD 的新变化或它所提供的一般特性，我们强烈建议你直接下载我们的启动软盘并从中启动。你可以通过简单的菜单轻松阅读其中的发行说明，而且不会危及硬盘上的内容（除非你故意选择“继续安装”，那样的话命运就掌握在你自己手里了！:-)）。

我们也将很快提供从 ALPHA 到 RELEASE 的升级路径，以惠及那些热心帮助我们测试 2.0 早期快照的用户。请关注 announce 邮件列表以获取其发布消息，或者干脆心急一点，直接把 2.0R 的 bindist 解压覆盖到你的 ALPHA 版本上！:-)

希望以 CD-ROM 形式获取此版本 2.0 的用户，请联系我们的赞助商 Walnut Creek CDROM（[info@cdrom.com](mailto:info@cdrom.com)），或任何其他 CD 供应商，他们无疑也会推出自己的发行版。

如果你当前运行的是 1.x，正在寻找升级路径，很遗憾，目前仅支持全新安装。只需在从 2.0 介质重新安装之前备份好密码文件和用户文件，然后再恢复即可。如果公众需求足够大，且我们能找到简便的实现方法，我们会提供相应方案；但应当理解，1.x 与 2.0 之间的差异**很大**，我们并不确定能否实现。

无法或不愿下载启动软盘的用户，也可以通过邮件获取发行说明：向 <info@FreeBSD.org> 发送邮件，即可收到自动回复。我们还会在网页上持续（或多或少地）提供最新信息：

<http://www.freebsd.org>

FreeBSD 2.0 RELEASE 现在或即将在以下站点提供 FTP 下载：

- 主站点 [ftp://ftp.freebsd.org/pub/FreeBSD/2.0-RELEASE](ftp://ftp.freebsd.org/pub/FreeBSD/2.0-RELEASE)
- 美国 2 [ftp://ftp.dataplex.net/pub/FreeBSD/2.0-RELEASE](ftp://ftp.dataplex.net/pub/FreeBSD/2.0-RELEASE)
- 美国 3 [ftp://kryten.atinc.com/pub/FreeBSD/2.0-RELEASE](ftp://kryten.atinc.com/pub/FreeBSD/2.0-RELEASE)
- 美国 4 [ftp://ref.tfs.com/pub/FreeBSD/2.0-RELEASE](ftp://ref.tfs.com/pub/FreeBSD/2.0-RELEASE)
- 中国台湾 [ftp://netbsd.csie.nctu.edu.tw/pub/FreeBSD/2.0-RELEASE](ftp://netbsd.csie.nctu.edu.tw/pub/FreeBSD/2.0-RELEASE)
- 澳大利亚 [ftp://ftp.physics.usyd.edu.au/FreeBSD/2.0-RELEASE](ftp://ftp.physics.usyd.edu.au/FreeBSD/2.0-RELEASE)
- 法国 [ftp://ftp.ibp.fr/pub/freeBSD/2.0-RELEASE](ftp://ftp.ibp.fr/pub/freeBSD/2.0-RELEASE)
- 芬兰 [ftp://nic.funet.fi:/pub/unix/FreeBSD/2.0-RELEASE](ftp://nic.funet.fi:/pub/unix/FreeBSD/2.0-RELEASE)
- 俄罗斯 [ftp://ftp.kiae.su/FreeBSD/2.0-RELEASE](ftp://ftp.kiae.su/FreeBSD/2.0-RELEASE)

（为不熟悉 URL 的用户解释：FreeBSD 可通过匿名 FTP 从 ftp.freebsd.org 的 **pub/FreeBSD/2.0-RELEASE** 目录获取）

毫无疑问，各镜像站点一旦同步也会提供此版本。不过，ftp.freebsd.org 接入了 T3 专线，支持 300 个并发用户（它本身就是一台 FreeBSD 机器 :-)），因此在镜像站点同步之前，你从该站点获取应该不会太困难。

如果你的机器直接接入互联网，也同样无需从该站点下载 bindist！只需下载两张启动软盘，开始安装并选择 FTP 安装方式，剩下的它会透明地为你完成。

最后，我们要公开**感谢** Walnut Creek CDROM，没有他们持续的支持和极大的慷慨，我们可能早已不复存在！他们给了我们极大的帮助。

还要感谢 Poul-Henning Kamp，我们无畏而长期任劳任怨的 2.0 发布工程师。我们所有人都为此牺牲了大量睡眠，而他刚结婚不久，却依然设法做到了这一切！:-)

同样感谢我们所有的用户（这听起来可能开始有点像奥斯卡颁奖典礼了 :-)）！没有你们源源不断的评论、补丁、代码捐赠和精神支持，我们无法做到这一切。虽然听起来很老套，但我们做这一切都是为了你们！[当然，满足一下虚荣心也不错 :-)]

感谢所有人，我们真诚地希望你喜欢这个版本！

一如既往，意见请发送至 [hackers@FreeBSD.org](mailto:hackers@FreeBSD.org)。

Jordan（代表 FreeBSD 项目团队）

[发行版首页](https://www.freebsd.org/releases/)
