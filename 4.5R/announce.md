# FreeBSD 4.5-RELEASE 发行公告

**日期：** 2002 年 1 月 29 日（星期二）20:00:00 -0800
**发件人：** “Murray Stokely” <murray@FreeBSD.org>
**收件人：** <announce@FreeBSD.org>
**主题：** 4.5-RELEASE 现已发布

我非常高兴地宣布 FreeBSD 4.5-RELEASE 发布，这是 FreeBSD -STABLE 开发分支上的最新版本。自 2001 年 9 月 FreeBSD 4.4 发布以来，我们完成了数百项修复，更新了许多系统组件，做出了若干重大性能改进，并处理了各种各样的安全问题。

尤其是在网络通信和文件系统方面有显著增强。FreeBSD 4.5 包含对 TCP 协议栈的改进，以提供更好的吞吐量。此外，更大的默认缓冲区大小也有助于提升 TCP 性能。最后，FreeBSD 4.5 包含减轻 TCP 拒绝服务攻击影响的新机制。

FFS 文件系统受益于新的目录布局策略，在遍历大型目录结构的操作中表现出显著更好的性能。在 Apple Computer, Inc. 最初开发的文件系统测试程序的帮助下，FFS 和 NFS 代码中的各种错误被定位并修复。

全新安装 FreeBSD 的用户应注意新建文件系统的一些变化，这些变化旨在改善 FreeBSD 的“开箱即用”性能。具体而言，**sysinstall(8)** 现在为其新建的文件系统启用 Soft Updates（一种同时提高磁盘数据结构性能与可靠性的策略），而 **newfs(8)** 程序现在默认以更大的块大小创建文件系统。

有关此版本 FreeBSD 最重要变更的更多信息，请参阅我们网站的发行版块：

[http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)

在那里你可以找到[发行说明](http://www.FreeBSD.org/releases/4.5R/notes.html)、[硬件兼容列表](http://www.FreeBSD.org/releases/4.5R/hardware.html)以及[勘误](http://www.FreeBSD.org/releases/4.5R/errata.html)列表。

## 获取途径

4.5-RELEASE 现已支持 i386 和 alpha 架构，可以使用启动软盘直接从网络安装，也可以复制到本地 NFS/FTP 服务器。

我们无法保证所有镜像站点都会提供较大的 ISO 镜像，但至少可以从以下地址获取：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [http://ftp.au.freebsd.org/pub/FreeBSD/](http://ftp.au.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.dk.FreeBSD.org/pub/FreeBSD/](ftp://ftp.dk.FreeBSD.org/pub/FreeBSD/)
- [ftp://freebsd.nctu.edu.tw/pub/FreeBSD/](ftp://freebsd.nctu.edu.tw/pub/FreeBSD/)

如果你买不起 CD、等不及，或者只是想用它来宣传，那么尽管下载 ISO；否则，请继续通过从我们的支持厂商处购买介质来支持 FreeBSD 项目。以下公司为 FreeBSD 的开发做出了重大贡献：

| FreeBSD Mall, Inc. | [http://www.freebsdmall.com](http://www.freebsdmall.com) |
| :----------------: | :------------------------------------------------------: |
| FreeBSD Services Ltd. | [http://www.freebsd-services.com](http://www.freebsd-services.com) |
| Daemon News | [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html) |

每套 CD 都包含 i386（“PC”）架构的 FreeBSD 安装程序与应用程序软件包。若要获取用于构建 Ports 集合中 Port 的 distfiles 集合，另请参阅 FreeBSD Toolkit，这是一套 6 张 CD，包含再也放不进 4 张 CD 的额外内容。

FreeBSD 还可通过匿名 FTP 从下列国家的镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、以色列、日本、韩国、立陶宛、拉脱维亚、荷兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址查看你所在地区的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3，依此类推。

有关 FreeBSD 镜像站点的更多信息，请参阅 [FreeBSD 手册](http://www.freebsd.org/handbook/mirrors-ftp.html)。

FreeBSD 的安装说明最近已显著增强。可[在线](http://www.freebsd.org/handbook/install.html)获取的《FreeBSD 手册》第 2 章为 FreeBSD 新用户提供了完整的安装过程演练。

## 致谢

许多公司捐赠了设备、网络接入或工时，以资助 FreeBSD 4.5 的发布工程活动，包括 Compaq、Yahoo! 和 FreeBSD Mall。

除了我本人，4.5-RELEASE 的发布工程团队还包括：

| 成员 | 职责 |
| :--- | :--- |
| Robert Watson [rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org) | 发布工程 |
| John Baldwin [jhb@FreeBSD.org](mailto:jhb@FreeBSD.org) | 发布工程 |
| Bruce A. Mah [bmah@FreeBSD.org](mailto:bmah@FreeBSD.org) | 发行文档 |
| Steve Price [steve@FreeBSD.org](mailto:steve@FreeBSD.org) | 软件包构建 |
| Wilko Bulte [wilko@FreeBSD.org](mailto:wilko@FreeBSD.org) | Alpha 平台发布工程 |
| Peter Wemm [peter@FreeBSD.org](mailto:peter@FreeBSD.org) | Ports 集群系统管理 |

请和我一起感谢他们为此次发行所付出的辛勤努力。我还要感谢 FreeBSD 提交者（<committers@FreeBSD.org>），没有他们就没有可发布的成果，也要感谢全世界成千上万贡献了错误修复、功能和改进建议的 FreeBSD 用户。

谢谢！

- Murray
