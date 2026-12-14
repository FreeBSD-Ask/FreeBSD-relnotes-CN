# FreeBSD 5.2.1-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.27.2.1 2004/01/25 18:50:50 bmah Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计此情况将很快改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家的注册商标，IT DialTone 和 The Open Group 是其商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标主张，就会在名称后附上“™”或“®”符号。

本文档简要介绍 FreeBSD 5.2.1-RELEASE。其中包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

此发行版是 FreeBSD 5.2.1-RELEASE。这是一个“点版本”，主要用于解决 FreeBSD 5.2-RELEASE 发行版中事后发现的某些特定问题。此点版本所做的变更在发行说明中有所描述。一般来说，此发行版的功能与 FreeBSD 5.2-RELEASE 相比没有变化。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 Intel、AMD、Cyrix 或 NexGen“x86”架构的 PC 硬件（i386™）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）、DEC/Compaq/HP Alpha 计算机（alpha）和 UltraSPARC® 机器（Sparc64®）。面向 IA64（ia64）、PowerPC®（PowerPC）和 AMD“Hammer”（amd64）架构的版本目前也在开发中。FreeBSD 可搭配各种外设和配置工作，可用于从软件开发、游戏到互联网服务提供的各种用途。

此 FreeBSD 发行版包含运行这样一个系统所需的一切，包括基本发行版中内核和所有工具的完整源代码。安装源码发行版后，你可以真正地用一条命令从头重新编译整个系统，这使它非常适合学生、研究人员，或只是想了解其工作原理的用户。

还提供了大量第三方移植软件（“Ports Collection”），以便轻松获取并安装你喜爱的传统 UNIX® 工具。每个“Port”由一组脚本组成，用一条命令即可获取、配置、构建和安装某个软件。超过 10,000 个 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为一个强大而全面的操作环境，远超许多商业版 UNIX 所提供的内容。大多数 Port 也以预编译“软件包”的形式提供，可以从安装程序快速安装。

### 1.2 目标读者

此 FreeBSD 发行版适合所有用户。它经过了测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 2 获取 FreeBSD

可以通过多种方式获取 FreeBSD。本节着重介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### 2.1 CDROM 和 DVD

可从多家出版商订购 CDROM 或 DVD 形式的 FreeBSD -RELEASE 发行版。这通常是新安装获取 FreeBSD 最便捷的方式，因为在必要时可以方便快捷地重新安装系统。某些发行版还包含 FreeBSD Ports 中一些可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 出版商列表列于手册的[“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/)（官方 FreeBSD 发行站点）或其任何“镜像”站点检索 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的位置列表可在手册的 [FTP 站点](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.freebsd.org/) 网页上找到。强烈建议找一个（从网络角度来说）较近的镜像来下载发行版。

我们始终欢迎额外的镜像站点。如需了解成为官方镜像站点的更多详情，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。你还可以在[镜像 FreeBSD](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/hubs/) 文章中找到对镜像站点有用的信息。

镜像通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行版文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何疑问或一般技术支持问题，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你正在跟踪 5-CURRENT 的开发工作，你**必须**加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统的最新开发与变更。

FreeBSD 项目很大程度上由志愿者推动，因此始终乐于接受愿意帮忙的额外人手——期望的改进早已远超可用于实现它们的时间。要就技术事项联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**非常**大。如果你的邮件访问速度慢或费用高昂，或者只关心主要的 FreeBSD 事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)更为合适。

所有邮件列表都可由任何愿意加入的人自由订阅。请访问 [FreeBSD Mailman 信息页](http://www.freebsd.org/mailman/listinfo)。那里提供有关加入各种列表、访问归档等的更多信息。还有许多面向此处未提及的特殊兴趣小组的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.freebsd.org/support.html#mailing-list)获得。

> **重要**
>
> **不要**向列表发送订阅邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、错误报告和代码贡献始终受到重视——请随时报告你发现的任何问题。附带修复的错误报告当然更受欢迎。

从具有互联网邮件连接的机器提交错误报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪其处理进度；FreeBSD 开发者将尽力尽快回复所有报告的错误。FreeBSD 网站上提供了[所有活动 PR 的列表](http://www.freebsd.org/cgi/query-pr-summary.cgi)；借助此列表可以了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身就是一个 shell 脚本，应该很容易移植到非 FreeBSD 系统上。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

如需更多信息，FreeBSD 网站上的[“撰写 FreeBSD 问题报告”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/problem-reports/)提供了许多关于撰写和提交有效问题报告的有用提示。

## 4 延伸阅读

关于 FreeBSD 的信息来源很多；有些随此发行版提供，另一些可在线获取或见于印刷版本。

### 4.1 发行文档

还有许多其他文件提供关于此发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，例如 PostScript（`.PS`）或便携文档格式（`.PDF`）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一些一般信息以及对获取发行版的简要说明。
- `EARLY.TXT`：面向 FreeBSD 5.2.1-RELEASE 早期采用者的指南。强烈推荐刚接触 FreeBSD 5-CURRENT 和/或 5.*X* 系列发行版的用户阅读。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 5.2.1-RELEASE 与上一个发行版（FreeBSD 5.1-RELEASE）相比的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出已测试并已知可与 FreeBSD 一起工作的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。此文件包含发布后的最新信息，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**
>
> 其中一些文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定于某个硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台（目前为 alpha、i386、ia64、pc98 和 Sparc64）上，这些文档通常可在安装期间通过“文档”菜单获取。系统安装完成后，你可以通过重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 实用程序再次访问此菜单。

> **注意**
>
> 在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发布后的问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)（以及任何对此位置保持最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一组联机手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.freebsd.org/cgi/man.cgi)访问。通常，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页用于介绍特定主题。此类手册页的著名示例包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

FreeBSD 项目维护了两个非常有用的 FreeBSD 相关信息集合：FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.freebsd.org/docs.html)或其镜像获取。如果安装了 `doc` 发行版集，你可以使用 Web 浏览器在本地阅读手册和 FAQ。

FreeBSD 项目还维护了许多在线书籍和文章，涵盖更专业的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集中获取。

其他关于 FreeBSD 的书籍和文档列表可在 FreeBSD 手册的[参考文献](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 具有深厚的 UNIX 血统，许多为 UNIX 系统编写的其他文章和书籍也同样适用，其中一些也列在参考文献中。

## 5 致谢

FreeBSD 凝聚了世界各地数百甚至数千人的心血，他们投入了无数小时来完成此发行版。有关 FreeBSD 开发者和贡献者的完整列表，请参阅 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，此发行版根本无法实现。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
