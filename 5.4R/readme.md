# FreeBSD 5.4-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.31.2.2 2004/09/17 16:28:58 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家或地区的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家或地区的注册商标，IT DialTone 和 The Open Group 是其商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家或地区的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标的主张，就会在名称后附上“™”或“®”符号。

本文档简要介绍 FreeBSD 5.4-RELEASE。内容包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及指向其他信息源的指针。

## 1 引言

本发行版是 FreeBSD 5.4-RELEASE，即 5-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、AMD64 和 Intel EM64T 架构 PC 硬件（amd64）、Intel、AMD、Cyrix 或 NexGen“x86”架构 PC 硬件（i386）、Intel Itanium 处理器计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98），以及 UltraSPARC 机器（sparc64）。适用于 PowerPC（powerpc）和 MIPS（mips）架构的版本目前也在开发中。FreeBSD 兼容各种外设和配置，可用于从软件开发到游戏，再到互联网服务提供的各种用途。

此 FreeBSD 发行版包含运行此类系统所需的一切，包括内核和基本发行版中所有工具的完整源代码。安装源代码发行版后，你只需一条命令即可从零开始重新编译整个系统，非常适合学生、研究人员或只想了解其工作原理的用户。

还提供了大型第三方移植软件集合（“Ports Collection”），使你能轻松获取并安装所有喜爱的传统 UNIX 工具到 FreeBSD。每个“Port”由一组脚本组成，可通过一条命令检索、配置、编译和安装软件。超过 12,300 个 Ports，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为一个强大而全面的操作环境，远超许多商业 UNIX 版本所提供的功能。大多数 Ports 还提供预编译的“软件包”，可从安装程序快速安装。

### 1.2 目标受众

此 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和可信度。

## 2 获取 FreeBSD

获取 FreeBSD 的方式多种多样。本节重点介绍那些主要用于获取完整 FreeBSD 发行版、而不是更新现有安装的方式。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可以从多家出版商处订购 CDROM 或 DVD。对于新安装来说，这往往是最方便的获取方式，因为它在需要时可以方便地快速重装系统。某些发行版还包含 FreeBSD Ports Collection 中一些可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 出版商列表列在手册的 [“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html) 附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（FreeBSD 官方发行站点）或其任何“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html) 一节中找到，也可在 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上找到。强烈建议找一个（在网络意义上）较近的镜像来下载发行版。

我们随时欢迎更多镜像站点。有关成为官方镜像站点的详细信息，请联系 `<[freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)>`。你还可以在 [镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行版文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 5-STABLE 的开发工作，*必须* 加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新发展和变更。

作为一个主要由志愿者推动的项目，FreeBSD 项目总是乐于有更多愿意帮忙的人手——期望的改进远多于实现它们的时间。如需就技术问题联系开发者，或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能 *相当* 大。如果你的邮件访问缓慢或昂贵，或者只关心 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce) 更合适。

任何人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页](http://www.FreeBSD.org/mailman/listinfo)。那里有关于加入各种列表、访问存档等的更多信息。还有许多针对这里未提及的特殊兴趣群体的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的 [邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list) 获取。

> **重要**
>
> *不要* 向邮件列表发送要求订阅的邮件，请改用 Mailman 界面。

### 3.2 提交问题报告

我们始终重视建议、bug 报告和代码贡献——请不要犹豫，报告你发现的任何问题。附带修复补丁的 bug 报告当然更受欢迎。

从具备互联网邮件连接的机器上提交 bug 报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以此方式提交的“问题报告”（PR）会被归档并跟踪进度；FreeBSD 开发者会尽快尽力回应所有报告的 bug。FreeBSD 网站上有 [所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)；该列表有助于了解其他用户遇到过哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，很容易移到非 FreeBSD 系统上。强烈推荐使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交 bug 报告，可以尝试发送到 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 [“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，该文可在 FreeBSD 网站上找到，包含许多关于编写和提交有效问题报告的有用提示。

## 4 进一步阅读

有关 FreeBSD 的信息来源很多；有些随本发行版提供，有些可在线获取或提供印刷版。

### 4.1 发行文档

还有许多其他文件提供有关本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如 PostScript（`.PS`）或便携文档格式（`.PDF`）。

- `README.TXT`：本文件，提供有关 FreeBSD 的一些一般信息以及获取发行版的一些简要说明。
- `EARLY.TXT`：面向初次接触 FreeBSD 5.*X* 系列的 FreeBSD 4.*X* 用户的迁移指南。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 5.4-RELEASE 相较上一版本（FreeBSD 5.3-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出经过测试并已知可在 FreeBSD 上工作的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。最新消息和发行后信息可在此文件中找到，它主要适用于发行版（而非快照）。安装 FreeBSD 发行版之前务必查阅此文件，因为它包含自发行版创建以来已发现并修复的问题的最新信息。

> **注意**
>
> 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定于某一硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台上（目前为 alpha、i386、ia64、pc98 和 sparc64），这些文档通常可在安装期间通过文档菜单获得。系统安装后，可以通过重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具重新访问此菜单。

> **注意**
>
> 安装任何发行版之前查阅其勘误极其重要，以了解任何“最新消息”或发行后问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何对此位置保持最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般来说，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是为提供特定主题的信息而编写的。这类手册页的显著例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全入门）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两份非常有用的 FreeBSD 相关信息集合是《FreeBSD 手册》和《FreeBSD FAQ》（常见问题文档）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/) 和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html) 或其镜像获取。如果你安装了 `doc` 发行版集，可以使用 Web 浏览器在本地阅读手册和 FAQ。

由 FreeBSD 项目维护的许多在线书籍和文章涵盖更专门的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从有效使用邮件列表，到与其他操作系统双重启动 FreeBSD，再到新提交者的准则。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集中获取。

有关 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 代表了全世界成百上千（若非数以千计）个人的累积工作，他们付出了无数小时来促成此发行版。完整的 FreeBSD 开发者和贡献者列表请参见 FreeBSD 网站或其任何镜像上的 [“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，此发行版根本不可能实现。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读 [文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
