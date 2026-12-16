# FreeBSD 6.1-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.37 2005/04/19 09:43:53 hrs Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家的注册商标，IT DialTone 和 The Open Group 是其商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

制造商和销售商用于区分其产品的许多名称都被声明为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标声明时，这些名称之后会带有“™”或“®”符号。

> 本文档简要介绍 FreeBSD 6.1-RELEASE，包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 6.1-RELEASE 的快照，即 6.1-STABLE 分支上的最新节点。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。针对 PowerPC（powerpc）和 MIPS（mips）架构的版本目前也在开发之中。FreeBSD 支持种类繁多的外设和配置，可用于从软件开发到游戏再到互联网服务提供的一切用途。

本 FreeBSD 发行版包含运行这样一个系统所需的一切，包括内核的完整源代码以及基本发行版中所有工具的源代码。安装源码发行版后，你确实可以用一条命令从零开始重新编译整个系统，因此它非常适合学生、研究人员，或只是想知道这一切如何运作的用户。

此外还提供大量第三方移植软件（“Ports Collection”），使你能够轻松获取并安装自己喜爱的各种传统 UNIX 工具。每个“Port”都由一组脚本组成，只需一条命令即可获取、配置、构建并安装一款软件。从编辑器到编程语言再到图形应用，超过 13,300 个 Port 使 FreeBSD 成为一个强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还可作为预编译的“软件包”获取，可从安装程序快速安装。

### 1.2 目标读者

本 FreeBSD 快照适合所有用户。它经历了一段时期的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版，而非更新现有安装的方式。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。对于全新安装而言，这往往是最方便的 FreeBSD 获取方式，因为必要时它可以方便地快速重装系统。一些发行版还包含 FreeBSD Ports Collection 中部分可选的预编译“软件包”。

FreeBSD 项目已知的 CDROM 和 DVD 出版商列于手册的[“获取 FreeBSD”](https://docs.freebsd.org/en/books/handbook/mirrors/)附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（官方 FreeBSD 发行站点）或其任一“镜像站点”获取 FreeBSD 及其任意或全部可选软件包。

可镜像 FreeBSD 的站点列表见手册的 FTP 站点部分，或 [http://mirrorlist.FreeBSD.org/](https://docs.freebsd.org/en/books/handbook/mirrors/) 网页。强烈建议选择一个网络距离较近的镜像站点来下载发行版。

更多镜像站点总是受欢迎的。有关成为官方镜像站点的详细信息，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。你也可以在[《镜像 FreeBSD》](https://docs.freebsd.org/en/articles/hubs/)一文中找到对镜像站点有用的信息。

镜像站点通常包含启动安装所需的软盘映像，以及安装过程本身所需的发行文件。许多镜像站点还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 映像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何疑问或一般技术支持问题，请发送邮件至 [FreeBSD 一般问题邮件列表](https://lists.freebsd.org/subscription/freebsd-questions)。

如果你在跟踪 6.1-STABLE 的开发工作，**必须**加入 [FreeBSD-CURRENT 邮件列表](https://lists.freebsd.org/subscription/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新开发和更改。

FreeBSD 项目主要依靠志愿者，因此总是乐于有更多人伸出援手——人们期望的改进远远多于实现它们所需的时间。如需就技术问题联系开发者，或表示愿意提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](https://lists.freebsd.org/subscription/freebsd-hackers)。

请注意，这些邮件列表的流量可能**非常**大。如果你的邮件访问缓慢或费用高昂，或者你只关心 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](https://lists.freebsd.org/subscription/freebsd-announce) 更为合适。

任何人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页面](https://lists.freebsd.org/)。其中提供了关于加入各个列表、访问存档等的更多信息。还有许多面向此处未提及的特殊兴趣小组的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/)获取。

> **重要**
>
> **不要**向邮件列表发送要求订阅的邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、错误报告和代码贡献总是受欢迎的——请不要犹豫，报告你发现的任何问题。当然，附带修复补丁的错误报告更受欢迎。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+6.1-RELEASE) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪处理进度；FreeBSD 开发者会尽力尽快回复所有报告的错误。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上找到；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+6.1-RELEASE) 本身是一个 shell 脚本，即使移到非 FreeBSD 系统上也应该很容易使用。强烈建议使用此界面。如果出于某种原因你无法使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+6.1-RELEASE) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](https://lists.freebsd.org/subscription/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上的[《撰写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中提供了许多关于撰写和提交有效问题报告的有用提示。

## 4 延伸阅读

关于 FreeBSD 的信息来源有很多；有些随本发行版提供，另一些则可在网上或印刷版中获得。

### 4.1 发行文档

还有许多其他文件提供关于本快照发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如 PostScript（`.PS`）或便携式文档格式（`.PDF`）。

- `README.TXT`：此文件给出关于 FreeBSD 的一些一般信息，以及获取发行版的一些简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 6.1-RELEASE 相较于上一发行版（FreeBSD 6.0-RELEASE）的新增内容和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出已用 FreeBSD 测试并已知可正常工作的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。最新的、发行后的信息可在此文件中找到，它主要适用于正式发行版（而非快照）。在安装某个 FreeBSD 发行版之前查阅此文件非常重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**
>
> 其中几份文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定硬件架构专属的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构都会在该文档的标题中列出。

在支持 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.1-RELEASE) 的平台（目前为 alpha、i386、ia64、pc98 和 Sparc64）上，这些文档通常可在安装期间通过 Documentation 菜单获取。系统安装完成后，你可以通过重新运行 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.1-RELEASE) 工具回到此菜单。

> **注意**
>
> 在安装任何发行版之前，务必阅读其勘误，以了解任何“最新消息”或发行后的问题。每个发行版附带的勘误文件（很可能就在本文件旁边）从定义上说就已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误的其他副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何对该位置保持最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](http://www.FreeBSD.org/cgi/man.cgi?query=man&sektion=1&manpath=FreeBSD+6.1-RELEASE) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供关于 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是为提供特定主题的信息而编写的。此类手册页的著名例子有 [tuning(7)](http://www.FreeBSD.org/cgi/man.cgi?query=tuning&sektion=7&manpath=FreeBSD+6.1-RELEASE)（性能调优指南）、[security(7)](http://www.FreeBSD.org/cgi/man.cgi?query=security&sektion=7&manpath=FreeBSD+6.1-RELEASE)（FreeBSD 安全简介）和 [style(9)](http://www.FreeBSD.org/cgi/man.cgi?query=style&sektion=9&manpath=FreeBSD+6.1-RELEASE)（内核编码风格指南）。

### 4.3 书籍与文章

由 FreeBSD 项目维护的两套非常有用的 FreeBSD 相关信息集是 FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](https://www.freebsd.org/docs/)或其镜像获取。如果你安装了 `doc` 发行版集，就可以使用 Web 浏览器在本地阅读手册和 FAQ。

由 FreeBSD 项目维护的许多在线书籍和文章还涵盖更专门的 FreeBSD 相关主题。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统双重引导，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考书目](https://docs.freebsd.org/en/books/handbook/bibliography/)中找到。由于 FreeBSD 具有深厚的 UNIX 渊源，许多为 UNIX 系统撰写的其他文章和书籍也同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 凝聚了世界各地成百上千（乃至成千上万）个人无数小时的工作，才成就了本快照。完整的 FreeBSD 开发者和贡献者名单请见 FreeBSD 网站或其任一镜像上的[《FreeBSD 贡献者》](https://docs.freebsd.org/en/articles/contributors/)。

还要特别感谢世界各地数以万计的 FreeBSD 用户和测试者，没有他们，本快照根本不可能实现。

本文件及其他发行相关文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](https://www.freebsd.org/docs/)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
