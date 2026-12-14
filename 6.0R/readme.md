# FreeBSD 6.0-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

`$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.37 2005/04/19 09:43:53 hrs Exp $`

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家的注册商标，IT DialTone 和 The Open Group 是 The Open Group 的商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被声明为商标。当这些名称出现在本文档中，且 FreeBSD 项目已知晓该商标声明时，名称之后会附上“™”或“®”符号。

本文档简要介绍 FreeBSD 6.0-RELEASE，包括获取 FreeBSD 的方法、联系 FreeBSD 项目的各种途径，以及一些其他信息来源。

## 1 引言

本发行版是 FreeBSD 6.0-RELEASE，即 6-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，支持 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen “x86” 的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98），以及 UltraSPARC 机器（sparc64）。面向 PowerPC（powerpc）和 MIPS（mips）架构的版本目前也在开发之中。FreeBSD 可与多种外设和配置配合工作，适用于从软件开发、游戏到互联网服务提供的各种用途。

本 FreeBSD 发行版包含运行这样一套系统所需的一切，包括内核的完整源代码以及基本发行版中的所有实用程序。安装源代码发行版后，你只需一条命令就能从零开始重新编译整个系统，因此它非常适合学生、研究人员，或只是想了解其工作原理的用户。

此外还提供了大量第三方移植软件（“Ports Collection”），使你能够方便地获取并安装你喜爱的各种传统 UNIX 工具。每个“Port”由一组脚本组成，用一条命令即可完成软件的获取、配置、构建和安装。从编辑器到编程语言再到图形应用，超过 13,300 个 Port 使 FreeBSD 成为一个强大而全面的操作环境，远超许多商业 UNIX 版本所提供的范围。大多数 Port 也以预编译“软件包”的形式提供，可通过安装程序快速安装。

### 1.2 目标受众

本 FreeBSD 发行版适合所有用户。它经过了为期不短的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 2 获取 FreeBSD

获取 FreeBSD 的方式多种多样。本节着重介绍那些主要用于获取完整 FreeBSD 发行版的方式，而非更新既有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可向多家出版商订购 CDROM 或 DVD。对于全新安装而言，这通常是最方便的获取方式，因为必要时可以便捷地快速重装系统。部分发行版还包含 FreeBSD Ports Collection 中一些可选的预编译“软件包”。

项目中已知的 CDROM 和 DVD 出版商列表见手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（FreeBSD 官方发行站点）或其任何“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

FreeBSD 镜像站点的列表可见手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页。强烈建议选择一个（从网络角度而言）较近的镜像站点来下载发行版。

我们始终欢迎新的镜像站点。有关成为官方镜像站点的详情，请联系 <[freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)>。你还可以在[镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含开始安装所需的软盘映像，以及安装过程本身所需的发行文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 映像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你正在跟进 6-STABLE 的开发工作，为了及时了解可能影响你使用和维护系统的最新开发和变更，你必须加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)。

FreeBSD 项目主要由志愿者推动，始终欢迎愿意伸出援手的人加入——期望实现的功能早已远远多于实现它们的时间。如需就技术问题联系开发者，或表示愿意提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能非常大。如果你的邮件访问速度较慢或费用较高，或者只关心 FreeBSD 的重大事件，你也许更愿意订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)。

所有邮件列表都可由任何有意愿的人自由加入。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。该页面提供有关加入各个列表、访问存档等的更多信息。此外还有许多面向此处未提及的特定兴趣群体的邮件列表；你可以从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取更多信息。

> **重要：** 请勿向邮件列表发送要求订阅的电子邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、缺陷报告和代码贡献始终受到重视——请不必犹豫，报告你发现的任何问题。附带修复补丁的缺陷报告当然更受欢迎。

在具有互联网邮件连接的机器上提交缺陷报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以此方式提交的“问题报告”（PR）会被归档并跟踪其进展；FreeBSD 开发者会尽快尽力回复所有报告的缺陷。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上找到；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，即使迁移到非 FreeBSD 系统上也应很容易。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交缺陷报告，可以尝试将其发送到 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参见 FreeBSD 网站上的[“撰写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中提供了许多关于撰写和提交有效问题报告的有用提示。

## 4 延伸阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，另一些则可在网上或印刷版中获取。

### 4.1 发行文档

还有其他若干文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。部分发行版还可能包含其他格式，如 PostScript（`.PS`）或可移植文档格式（`.PDF`）。

- `README.TXT`：本文件，介绍 FreeBSD 的一些一般信息以及获取发行版的初步说明。

- `RELNOTES.TXT`：发行说明，展示 FreeBSD 6.0-RELEASE 相比上一发行版（FreeBSD 5.4-RELEASE）的新增与不同之处。

- `HARDWARE.TXT`：硬件兼容列表，列出 FreeBSD 已测试并确认可用的设备。

- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。

- `ERRATA.TXT`：发行勘误。发布后才发现的“最新消息”可在本文件中找到，它主要适用于正式发行版（而非快照）。在安装 FreeBSD 发行版之前务必查阅本文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意：** 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构会在其标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台上（目前为 alpha、i386、ia64、pc98 和 Sparc64），这些文档通常可在安装期间通过 Documentation 菜单获取。系统安装完成后，你可以重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 实用程序再次访问该菜单。

> **注意：** 在安装任何发行版之前阅读其勘误极为重要，以便了解任何“最新消息”或发布后的问题。每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何保持此位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 自带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页介绍 FreeBSD 用户可用的各种命令和 API。

有时手册页是为介绍特定主题而编写的。此类手册页的著名例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

FreeBSD 项目维护的两个极有用的 FreeBSD 信息集合是 FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行版集，就可以使用 Web 浏览器在本地阅读手册和 FAQ。

FreeBSD 项目还维护着许多涵盖更专业 FreeBSD 主题的在线书籍和文章。这些材料涉及广泛的主题，从高效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集中获取。

其他关于 FreeBSD 的书籍和文档列表可见 FreeBSD 手册的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)。由于 FreeBSD 有着深厚的 UNIX 传承，许多为 UNIX 系统撰写的其他文章和书籍同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 代表着来自世界各地成百上千（甚至数以千计）个人累计工作的成果，他们付出了无数个小时才促成了此发行版。FreeBSD 开发者和贡献者的完整列表请参见 FreeBSD 网站或其镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地数以万计的 FreeBSD 用户和测试者，没有他们，此发行版根本无法实现。

---

本文件及其他与发布相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
