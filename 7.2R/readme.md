# FreeBSD 7.2-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007 FreeBSD 文档项目

```ini
$FreeBSD: releng/7.2/release/doc/en_US.ISO8859-1/readme/article.sgml 171891 2007-08-18 17:11:14Z bmah $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是注册商标，IT DialTone 和 The Open Group 是 The Open Group 在美国及其他国家的商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的标识被声明为商标。当这些标识出现在本文档中，且 FreeBSD 项目已知悉该商标声明时，这些标识后会加上“™”或“®”符号。

## 摘要

本文简要介绍 FreeBSD 7.2-RELEASE。内容包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及指向其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 7.2-RELEASE，即 7.2-STABLE 分支的最新节点。

### 1.1 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，适用于 AMD64 与 Intel EM64T 架构的 PC 硬件（amd64）、Intel、AMD、Cyrix 或 NexGen“x86”架构的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC® 机器（sparc64）。PowerPC®（powerpc）和 MIPS®（mips）架构的版本目前也在开发中。FreeBSD 支持各种外设和配置，可用于从软件开发、游戏到互联网服务提供的各类用途。

本 FreeBSD 发行版包含运行此类系统所需的全部内容，包括内核和基本发行版中所有工具的完整源代码。安装源代码发行版后，你确实只需一条命令就能从头重新编译整个系统，这使其成为学生、研究人员或单纯想了解系统工作原理的用户的理想选择。

此外还提供大量第三方移植软件（即“Ports 集合”），使你能够轻松获取并安装喜爱的传统 UNIX® 工具。每个“Port”由一组脚本组成，只需一条命令即可完成某个软件的获取、配置、构建与安装。从编辑器到编程语言再到图形应用程序，超过 20,000 个 Port 使 FreeBSD 成为强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可从安装程序快速安装。

### 1.2 目标受众

本 FreeBSD 发行版适合所有用户。它经过了一段时间的测试与质量保证检查，以确保最高的可靠性与可信赖性。

## 2 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍主要用于获取完整 FreeBSD 发行版的方式，而非更新现有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商订购 CDROM 或 DVD。对于全新安装而言，这通常是获取 FreeBSD 最方便的方式，因为它提供了一种在需要时快速重装系统的便捷途径。某些发行版还包含 FreeBSD Ports 集合中的一些可选预编译“软件包”或其他附加材料。

项目已知的 CDROM 与 DVD 出版商列表见手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（FreeBSD 官方发行站点）或其任一“镜像”站点获取 FreeBSD 及其任一或全部可选软件包。

镜像 FreeBSD 的站点列表见手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页。强烈建议选择一个（按网络距离）较近的镜像站点下载发行版。

欢迎增设镜像站点。如需了解成为官方镜像站点的更多细节，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。你还可以在[镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/)文章中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相关平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 7.2-STABLE 的开发工作，你**必须**加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便了解可能影响你使用和维护系统的最新开发与变更。

FreeBSD 项目在很大程度上依靠志愿者，始终欢迎愿意伸出援手的人——期望的增强功能早已远超实现它们所需的时间。如需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表可能会有**大量**邮件。如果你的邮件访问速度较慢或费用较高，或仅希望了解 FreeBSD 的重大事件，你可能更愿意订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)。

所有邮件列表均欢迎任何愿意加入的人自由加入。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。你可以在那里获得关于加入各种列表、访问归档等更多信息。还有许多面向特殊兴趣小组的邮件列表未在此处提及；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取。

> **重要**：请**不要**向邮件列表发送要求订阅的邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、错误报告和代码贡献始终受到重视——请不要犹豫，报告你发现的任何问题。附带修复的错误报告当然更受欢迎。

从具有互联网邮件连接的机器提交错误报告的首选方法是使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+7.2-RELEASE) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪进度；FreeBSD 开发者会尽最大努力尽快响应所有报告的错误。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上查阅；此列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+7.2-RELEASE) 本身是一个 shell 脚本，应该很容易移植到非 FreeBSD 系统。强烈推荐使用此接口。如果由于某种原因你无法使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+7.2-RELEASE) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中包含许多关于编写和提交有效问题报告的有用提示。

## 4 进一步阅读

关于 FreeBSD 的信息来源很多；有些包含在本发行版中，有些则可在线获取或以印刷版本提供。

### 4.1 发行版文档

还有许多其他文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）与 HTML（`.HTM`）两种呈现形式。部分发行版还可能包含可移植文档格式（`.PDF`）等其他格式。

- `README.TXT`：本文件，提供关于 FreeBSD 的一般信息以及获取发行版的简要说明。

- `RELNOTES.TXT`：发行说明，展示 FreeBSD 7.2-RELEASE 相对上一版本（FreeBSD 7.1-RELEASE）的新增与变更内容。

- `HARDWARE.TXT`：硬件兼容列表，列出 FreeBSD 已测试并确认可正常工作的设备。

- `ERRATA.TXT`：发行版勘误。本文件包含发行后才发现的最新信息，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前，务必查阅此文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

在支持 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+7.2-RELEASE) 的平台（目前为 amd64、i386、ia64、pc98 和 sparc64）上，这些文档通常可在安装期间通过文档菜单查阅。系统安装完成后，你可以重新运行 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+7.2-RELEASE) 工具再次访问此菜单。

> **注意**：在安装任何发行版之前，阅读其勘误极其重要，以便了解任何“最新消息”或发行后的问题。随各发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何保持该位置最新镜像的站点）。

### 4.2 手册页

与几乎所有 UNIX 类操作系统一样，FreeBSD 附带一套联机手册页，可通过 [man(1)](http://www.FreeBSD.org/cgi/man.cgi?query=man&sektion=1&manpath=FreeBSD+7.2-RELEASE) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。通常，手册页提供关于 FreeBSD 用户可用的各种命令与 API 的信息。

在某些情况下，手册页专门针对特定主题提供信息。此类手册页的典型示例包括 [tuning(7)](http://www.FreeBSD.org/cgi/man.cgi?query=tuning&sektion=7&manpath=FreeBSD+7.2-RELEASE)（性能调优指南）、[security(7)](http://www.FreeBSD.org/cgi/man.cgi?query=security&sektion=7&manpath=FreeBSD+7.2-RELEASE)（FreeBSD 安全简介）和 [style(9)](http://www.FreeBSD.org/cgi/man.cgi?query=style&sektion=9&manpath=FreeBSD+7.2-RELEASE)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两套极具实用价值的 FreeBSD 相关信息合集是 FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)与 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行版，你可以使用 Web 浏览器在本地阅读手册和 FAQ。特别地，请注意手册包含 FreeBSD 安装的逐步指南。

FreeBSD 项目还维护许多在线书籍和文章，涵盖更专业的 FreeBSD 相关主题。这些材料涉及广泛的主题，从邮件列表的有效使用，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版中获取。

关于 FreeBSD 的其他书籍和文档列表见 FreeBSD 手册的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)。由于 FreeBSD 拥有深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 凝聚了来自世界各地数百甚至数千名个人的心血，他们投入了无数小时才促成此发行版。完整的 FreeBSD 开发者与贡献者列表，请参阅 FreeBSD 网站或其任一镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

同时特别感谢全球数以千计的 FreeBSD 用户与测试者，没有他们，此发行版根本无法实现。

---

此文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

关于 FreeBSD 的问题，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
