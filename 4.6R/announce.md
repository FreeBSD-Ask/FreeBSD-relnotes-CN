# FreeBSD 4.6-RELEASE 发行公告

**日期：** 2002 年 6 月 15 日（星期六）16:34:26 -0700

**发件人：** “Bruce A. Mah” <bmah@FreeBSD.org>

**收件人：** <freebsd-announce@FreeBSD.org>

**主题：** FreeBSD 4.6-RELEASE 现已发布

我非常高兴地宣布 FreeBSD 4.6-RELEASE 发布，这是 FreeBSD -STABLE 开发分支上的最新发行版。自 2002 年 1 月的 FreeBSD 4.5-RELEASE 以来，我们完成了数百项修复，更新了许多系统组件，并处理了各种各样的安全问题。

FreeBSD 4.6 中最重要的变更之一，是将 XFree86 4.2.0 定为 X Window System 的默认版本。我们鼓励用户（尤其是从旧版 XFree86 安装升级的用户）查阅《FreeBSD 手册》的相关章节，以了解安装和配置 XFree86 4.2.0 的信息。该信息可在以下网址在线阅读：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/x11.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/x11.html)

在安装了 doc 发行版的系统上，也可在以下位置找到该信息：

**/usr/share/doc/en_US.ISO8859-1/books/handbook/x11.html**

网络设备驱动进行了多项增强，ATA 存储子系统也已更新。

一些基本系统第三方软件已更新，例如 sendmail（更新至 8.12.3）和 ISC DHCP 客户端（更新至 3.0.1RC8）。

有关此 FreeBSD 发行版最重要变更的更多信息，请参阅发行说明：

[http://www.FreeBSD.org/releases/4.6R/relnotes.html](http://www.FreeBSD.org/releases/4.6R/relnotes.html)

浏览勘误文件也很有帮助，因为它包含有关此发行版的最新消息：

[http://www.FreeBSD.org/releases/4.6R/errata.html](http://www.FreeBSD.org/releases/4.6R/errata.html)

有关 FreeBSD 发布工程活动（包括即将发布的发行版计划）的更多信息，请参阅：

[http://www.FreeBSD.org/releng/](http://www.FreeBSD.org/releng/)

## 获取途径

FreeBSD 4.6-RELEASE 支持 i386 和 alpha 架构，可以使用引导软盘直接从网络安装，也可复制到本地 NFS/FTP 服务器。i386 的发行版现已提供。截至本文撰写时，alpha 架构的最终构建正在进行，不久即可提供。

我们无法保证所有镜像站点都会提供较大的 ISO 映像，但至少可以从以下站点获取：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.au.freebsd.org/pub/FreeBSD/](ftp://ftp.au.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.lt.FreeBSD.org/pub/FreeBSD/](ftp://ftp.lt.FreeBSD.org/pub/FreeBSD/)
- [ftp://freebsd.nctu.edu.tw/FreeBSD/](ftp://freebsd.nctu.edu.tw/FreeBSD/)

如果你无力购买 FreeBSD 介质、等不及，或者只是想用它来宣传，那就尽管下载 ISO 映像；否则，请继续从我们的支持厂商处购买介质，以支持 FreeBSD 项目。以下公司为 FreeBSD 的开发做出了重大贡献：

| 公司 | 网址 |
| :--: | :--: |
| FreeBSD Mall, Inc. | [http://www.freebsdmall.com/](http://www.freebsdmall.com/) |
| FreeBSD Services Ltd. | [http://www.freebsd-services.com/](http://www.freebsd-services.com/) |
| Daemon News | [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html) |

每套 CD 或 DVD 都包含适用于 i386（“PC”）架构的 FreeBSD 安装程序与应用程序软件包。如需用于构建 Ports 中 Port 的一套 distfiles，请参见 FreeBSD Toolkit（一套 6 张 CD，包含再也无法容纳于 4 张 CD 套装中的额外内容），或 FreeBSD Services Ltd. 的 DVD 发行版。

FreeBSD 还可通过匿名 FTP 从以下国家的镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、以色列、日本、韩国、立陶宛、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、Trantor、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你所在地区的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3，依此类推。

有关 FreeBSD 镜像站点的更多信息，可在以下地址查阅：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参阅《FreeBSD 手册》第 2 章。该章为 FreeBSD 新用户提供了完整的安装过程演练，可在以下网址在线阅读：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络接入或工时，为 FreeBSD 4.6 的发布工程活动提供资助，包括 Compaq、Yahoo! 和 The FreeBSD Mall。

除我本人外，4.6-RELEASE 的发布工程团队还包括：

| 成员 | 职责 |
| :--: | :--: |
| Murray Stokely [murray@FreeBSD.org](mailto:murray@FreeBSD.org) | 发布工程负责人，i386 构建 |
| Robert Watson [rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org) | 发布工程 |
| John Baldwin [jhb@FreeBSD.org](mailto:jhb@FreeBSD.org) | 发布工程，alpha 构建 |
| Brian Somers [brian@FreeBSD.org](mailto:brian@FreeBSD.org) | 发布工程 |
| Steve Price [steve@FreeBSD.org](mailto:steve@FreeBSD.org) | 软件包拆分 |
| Will Andrews [will@FreeBSD.org](mailto:will@FreeBSD.org) | 软件包拆分 |
| Kris Kennaway [kris@FreeBSD.org](mailto:kris@FreeBSD.org) | 软件包构建 |
| David O'Brien [obrien@FreeBSD.org](mailto:obrien@FreeBSD.org) | XFree86 集成 |

请和我一起感谢他们为制作此发行版所付出的辛勤努力。还要衷心感谢 FreeBSD 提交者（<committers@FreeBSD.org>），没有他们就没有可发布的成果；同时感谢全球数以千计贡献了缺陷修复、功能和建议的 FreeBSD 用户。

尽情享受吧！

Bruce A. Mah

（代表 FreeBSD 发布工程团队）
