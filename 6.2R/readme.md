# FreeBSD 6.2-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.37 2005/04/19 09:43:53 hrs Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家的注册商标，IT DialTone 和 The Open Group 是其商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

许多制造商和销售商用来区分其产品的名称已声明为商标。凡是在本文件中出现这些名称，并且 FreeBSD 项目知晓其商标主张时，这些名称后均标注了“™”或“®”符号。

本文档简要介绍 FreeBSD 6.2-RELEASE，包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 6.2-RELEASE，即 6.2-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC® 机器（sparc64）。针对 PowerPC®（powerpc）和 MIPS®（mips）架构的版本目前也正在开发中。FreeBSD 支持种类繁多的外设和配置，可用于从软件开发到游戏再到互联网服务提供的一切用途。

本 FreeBSD 发行版包含运行这样一个系统所需的一切，包括内核的完整源码以及基本发行版中所有工具的源码。安装了源码发行版后，你真正可以用一条命令从零开始重新编译整个系统，这使其非常适合学生、研究人员，或者只是想知道这一切如何运作的用户。

还提供了大量第三方移植软件（“Ports Collection”），方便你获取并安装自己喜爱的各种传统 UNIX® 工具到 FreeBSD 上。每个“Port”都包含一组脚本，用一条命令即可获取、配置、构建并安装一款软件。从编辑器到编程语言再到图形应用，超过 16,000 个 Port 使 FreeBSD 成为一个强大而全面的操作环境，远超许多商业版 UNIX 所提供的功能。大多数 Port 还可以作为预编译的“软件包”获取，可以从安装程序中快速安装。

### 1.2 目标读者

本 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版，而非更新现有安装的方式。

### 2.1 CDROM 和 DVD

FreeBSD 发行版可以从多家发行商处以 CDROM 或 DVD 形式订购。对于全新安装来说，这通常是最方便的 FreeBSD 获取方式，因为在需要时可以便捷地快速重装系统。一些发行版还包含 FreeBSD Ports Collection 中部分可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 发行商列表见《FreeBSD 手册》的“获取 FreeBSD”附录。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（FreeBSD 官方发行站点）或其任何“镜像站点”获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在《FreeBSD 手册》的[FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页中找到。强烈建议选择一个（从网络角度来说）较近的镜像站点来下载发行版。

我们始终欢迎新的镜像站点。有关成为官方镜像站点的更多细节，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。你还可以在[Mirroring FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行文件。许多镜像站点还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟进 6.2-STABLE 的开发工作，就*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的近期开发和变更。

作为一个主要靠志愿者运作的项目，FreeBSD 项目总是乐于有人愿意伸出援手，因为期望实现的改进远远多于实现它们所需的时间。如需就技术问题联系开发者，或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*非常大*。如果你的邮件访问速度慢或费用高，或者只关心 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)更为合适。

任何人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。那里会提供有关加入各邮件列表、访问存档等更多信息。还有许多针对此处未提及的特殊兴趣群体的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获得。

> **重要**
>
> *不要*向邮件列表发送要求订阅的邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

我们始终重视建议、缺陷报告和代码贡献，请毫不犹豫地报告你可能发现的任何问题。附带修复补丁的缺陷报告当然更受欢迎。

在可收发互联网邮件的机器上提交缺陷报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪其处理进度；FreeBSD 开发者会尽力尽快回应所有报告的缺陷。FreeBSD 网站上提供[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)，该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，即使迁移到非 FreeBSD 系统上也很容易使用。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交缺陷报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上提供的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中有许多关于撰写和提交有效问题报告的有用提示。

## 4 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，另一些则可在线获取或提供印刷版。

### 4.1 发行文档

还有其他一些文件提供了关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（.TXT）和 HTML（.HTM）版本。一些发行版还可能包含其他格式，如 PostScript（.PS）或便携文档格式（.PDF）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一些一般信息，以及有关获取发行版的简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 6.2-RELEASE 相较于上一个发行版（FreeBSD 6.1-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出 FreeBSD 已测试并已知可用的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。最新、发布后的信息可在本文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅本文件很重要，因为它包含自发行版创建以来已发现并修复的问题的最新信息。

> **注意**
>
> 其中一些文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定于某种硬件架构的信息。例如，alpha 发行说明包含不适用于 i386™ 的信息，反之亦然。每份文档适用的架构会在该文档的标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台（目前是 alpha、i386、ia64、pc98 和 Sparc64®）上，这些文档通常可在安装期间通过“文档”菜单获取。系统安装完成后，你可以通过重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具再次访问此菜单。

> **注意**
>
> 在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发布后的问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）从定义上说已经过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及对此位置保持最新镜像的任何站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是为提供特定主题的信息而编写的。这类手册页的著名例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两份非常有用的 FreeBSD 相关信息集是《FreeBSD 手册》和《FreeBSD 常见问题解答》（FAQ）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果安装了 `doc` 发行版，你可以使用网页浏览器在本地阅读手册和 FAQ。

由 FreeBSD 项目维护的许多在线书籍和文章涵盖了更专门的 FreeBSD 相关主题。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双重引导，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版中获取。

关于 FreeBSD 的其他书籍和文档列表可在《FreeBSD 手册》的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 深厚的 UNIX 渊源，许多为 UNIX 系统撰写的其他文章和书籍同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 代表着世界各地成百上千（甚至数以千计）个人累积的工作成果，他们付出了无数个小时才促成此次发行。FreeBSD 开发者和贡献者的完整列表请见 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，这次发行根本不可能实现。

---

此文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

FreeBSD 6.2-STABLE 的所有用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
