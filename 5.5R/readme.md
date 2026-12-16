# FreeBSD 5.5-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.31.2.3 2005/05/29 17:32:27 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家的注册商标，IT DialTone 和 The Open Group 是 The Open Group 的商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

许多制造商和销售商用来区分其产品的名称被主张为商标。凡是在本文件中出现这些名称，并且 FreeBSD 项目知晓其商标主张时，这些名称后均标注了“™”或“®”符号。

> 本文档简要介绍 FreeBSD 5.5-RELEASE，包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 5.5-RELEASE，即 5.5-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一种基于 4.4 BSD Lite 的操作系统，适用于 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen “x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC® 机器（sparc64）。面向 PowerPC®（powerpc）和 MIPS®（mips）架构的版本目前也在开发中。FreeBSD 可配合种类繁多的外设和配置使用，用途从软件开发、游戏到互联网服务提供，无所不包。

本版 FreeBSD 包含运行这样一个系统所需的一切，包括内核的完整源代码以及基本发行版中所有工具的源代码。安装源代码发行版后，你确实可以用一条命令从头重新编译整个系统，因此它非常适合学生、研究人员，或只是想弄清楚这一切如何运作的用户。

此外还提供了大量第三方移植软件（即“Ports 集合”），使你能够方便地获取并安装你喜爱的各种传统 UNIX® 工具。每个“Port”都由一组脚本组成，只需一条命令即可获取、配置、构建并安装相应软件。超过 13,300 个 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可以从安装程序快速安装。

### 1.2 目标读者

本版 FreeBSD 适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可以从多家发行商处订购 CDROM 或 DVD。对于全新安装，这通常是最方便的获取 FreeBSD 的方式，因为它在需要时可以方便地快速重装系统。一些发行版还包含 FreeBSD Ports 集合中部分可选的预编译“软件包”。

项目中已知的 CDROM 和 DVD 发行商列在《手册》的[“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/)（FreeBSD 官方发行站点）或其任意“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

镜像站点列表可以在《手册》的 [FTP 站点](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节中找到，也可以访问 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.freebsd.org/) 网页。强烈建议选择一个（从网络角度讲）较近的镜像来下载发行版。

我们始终欢迎更多镜像站点。有关成为官方镜像站点的详细信息，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。镜像站点还可以在 [Mirroring FreeBSD](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到有用的信息。

镜像站点通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件与邮件列表

如有任何问题或一般性技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 5.5-STABLE 的开发进展，则**必须**加入 [FreeBSD-CURRENT 邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的近期开发和变更。

FreeBSD 项目主要由志愿者推动，因此总是乐于有更多人伸出援手——期望实现的改进远远多于实现它们的时间。如需就技术问题联系开发者，或表示愿意提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**相当大**。如果你的邮件访问速度慢或费用高，或者只关心 FreeBSD 的重大事件，那么订阅 [FreeBSD 公告邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-announce) 可能更合适。

任何有意愿的人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页](http://www.freebsd.org/mailman/listinfo)。在那里可以了解关于加入各个列表、访问存档等更多信息。还有许多面向此处未提及的特殊兴趣群体的邮件列表；更多信息可以从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.freebsd.org/support.html#mailing-list)获取。

> **重要**
>
> **不要**向邮件列表发送请求订阅的电子邮件。请使用 Mailman 界面。

### 3.2 提交问题报告

我们始终重视建议、错误报告和代码贡献——请不要犹豫，报告你发现的任何问题。附带修复补丁的错误报告当然更受欢迎。

在具备互联网邮件连接的机器上提交错误报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪其进展；FreeBSD 开发者会尽快尽力回复所有报告的错误。[所有活动 PR 的列表](http://www.freebsd.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上获取；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，很容易移植到非 FreeBSD 系统上。强烈推荐使用此界面。如果由于某种原因无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上的[“编写 FreeBSD 问题报告”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中有许多关于编写和提交有效问题报告的实用提示。

## 4 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，另一些可以在线获取或以印刷版形式获得。

### 4.1 发行文档

还有其他一些文件提供了关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如 PostScript（`.PS`）或便携式文档格式（`.PDF`）。

- `README.TXT`：本文件，介绍 FreeBSD 的一些一般信息，以及获取发行版的一些简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 5.5-RELEASE 相比上一版本（FreeBSD 5.4-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出已测试且已知可正常工作的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。最新的、发行后的信息可以在本文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**
>
> 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定于某个硬件架构的信息。例如，alpha 发行说明包含不适用于 i386™ 的信息，反之亦然。每个文档适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台上（目前为 alpha、i386、ia64、pc98 和 Sparc64®），这些文档通常可在安装期间通过文档菜单获得。系统安装后，可以通过重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具重新访问此菜单。

> **注意**
>
> 在安装任何发行版之前，务必阅读其勘误，以了解任何“最新消息”或发行后的问题。随各发行版提供的勘误文件（很可能就在本文件旁边）从定义上说已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)（以及任何保持该位置同步镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一组联机手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org/cgi/man.cgi)访问。一般来说，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

某些情况下，手册页是为提供特定主题的信息而编写的。此类手册页的显著例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍与文章

由 FreeBSD 项目维护的两个非常有用的 FreeBSD 信息集合是《FreeBSD 手册》和《FreeBSD FAQ》（常见问题解答文档）。[《手册》](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可以从 [FreeBSD 文档页面](http://www.freebsd.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行版，就可以使用 Web 浏览器在本地阅读《手册》和 FAQ。

FreeBSD 项目还维护着许多在线书籍和文章，涵盖更专业、与 FreeBSD 相关的主题。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双重启动，再到新提交者的准则。与《手册》和 FAQ 一样，这些文档可以从 FreeBSD 文档页面或 `doc` 发行版中获取。

其他关于 FreeBSD 的书籍和文档列表可在《FreeBSD 手册》的[参考文献](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统撰写的其他文章和书籍同样适用，其中一些也列在参考文献中。

## 5 致谢

FreeBSD 是来自世界各地成百上千（甚至数千）个人累计工作的成果，他们付出了无数小时，才促成这次发行。完整的 FreeBSD 开发者和贡献者列表，请参见 FreeBSD 网站或其任意镜像上的[“FreeBSD 贡献者”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，这次发行根本不可能实现。

此文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
