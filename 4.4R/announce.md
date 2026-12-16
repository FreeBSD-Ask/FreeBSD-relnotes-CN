# FreeBSD 4.4-RELEASE 发行公告

**日期：** 2001 年 9 月 20 日（星期四）18:00:00 -0800

**发件人：** “Jordan K. Hubbard” <jkh@freebsd.org>

**收件人：** <announce@FreeBSD.org>

**主题：** 4.4-RELEASE 现已发布

我非常高兴地宣布 FreeBSD 4.4-RELEASE 发布，这是 4.x-STABLE 分支技术的最新成果。自 2001 年 4 月 FreeBSD 4.3 发布以来，我们完成了数百项修复，更新了许多不同的组件，并处理了各种各样的安全问题。我们还大幅修订了文档，提供了全面得多的发行说明。更多信息请参阅发行目录中的各种 HTML（或按你选择使用的文本）文件。

4.4-RELEASE 现已支持 [i386](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/i386/4.4-RELEASE) 和 [alpha](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/alpha/4.4-RELEASE) 架构，可以使用启动软盘直接从网络安装，也可以复制到本地 NFS/ftp 服务器。

## ISO（CD）映像

我们无法保证所有镜像站点都会提供较大的 ISO 镜像，但至少可以从以下地址获取：

[ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/i386/ISO-IMAGES/4.4/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/i386/ISO-IMAGES/4.4/) 和
[ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/alpha/ISO-IMAGES/4.4/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/alpha/ISO-IMAGES/4.4/)

其中 ${arch} 目前为“i386”或“alpha”。如果你买不起 CD、等不及，或者只是想用它来宣传，那么尽管下载 ISO；否则，请继续通过从 [FreeBSD Mall](http://www.freebsdmall.com) 购买官方 CD 发行版来支持 FreeBSD 项目。每套 CD 都包含 x86（“PC”）架构的 FreeBSD 安装程序与应用程序软件包。若要获取用于构建 Ports 集合中 Port 的 distfiles 集合，另请参阅 FreeBSD Toolkit，这是一套 6 张 CD，包含再也放不进 4 张 ISO 套装的额外内容。

FreeBSD 还可通过匿名 FTP 从下列国家的镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、以色列、日本、韩国、拉脱维亚、马来西亚、Mordor、荷兰、波兰、葡萄牙、罗马尼亚、俄罗斯、斯洛文尼亚、南非、西班牙、瑞典、台湾、泰国、乌克兰和英国（很可能还有其他一些我从未听说过的国家 :)。

在尝试中央 FTP 站点之前，请先访问以下地址查看你所在地区的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3，依此类推。

4.4-RELEASE 之前的大多数发行版都是团队努力的结果，全赖许多不同人士的协作才得以实现。不过仍值得注意的是，4.4-RELEASE 完全是由一个“发布工程团队”而非“一位发布工程师”完成的，我认为可以说，随着 4.4-RELEASE 的发布，我们已经完成了从由一个人主要负责发行，到由许多人（[re@FreeBSD.org](mailto:re@FreeBSD.org)）负责发行的转变。从任何角度看，这都是明显的进步，我认为这也是 FreeBSD 发展中的一个重要里程碑。

除了我本人，4.4-RELEASE 的发布工程团队还有：

- Murray Stokely [murray@freebsd.org](mailto:murray@FreeBSD.org)：发布工程
- Steve Price [steve@FreeBSD.org](mailto:steve@FreeBSD.org)：软件包集合
- Satoshi Asami [asami@FreeBSD.org](mailto:asami@FreeBSD.org)：软件包集合
- Bruce A. Mah [bmah@FreeBSD.org](mailto:bmah@FreeBSD.org)：发行说明

请和我一起感谢他们为此次发行所付出的辛勤努力。我还要感谢 FreeBSD 提交者（[committers@FreeBSD.org](mailto:committers@FreeBSD.org)），没有他们就没有可发布的成果，也要感谢全世界成千上万贡献了错误修复、功能和改进建议的 FreeBSD 用户。

谢谢！

- Jordan
