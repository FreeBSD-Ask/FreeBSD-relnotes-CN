# FreeBSD 7.4-RELEASE 自述文件

**FreeBSD 项目**

版权 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007 FreeBSD 文档项目

```ini
$FreeBSD: stable/7/release/doc/en_US.ISO8859-1/readme/article.sgml 171891 2007-08-18 17:11:14Z bmah $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国及其他国家的注册商标，IT DialTone 和 The Open Group 是 The Open Group 的商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。SPARC International, Inc 拥有所有 SPARC 商标，并通过许可协议允许其成员正确使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

本文简要介绍 FreeBSD 7.4-RELEASE，包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 7.4-RELEASE，位于 7.4-STABLE 分支的最新节点。

### 1.1 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，适用于 AMD64 和 Intel EM64T 架构的 PC 硬件（amd64）、Intel、AMD、Cyrix 或 NexGen“x86”架构的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列个人电脑及兼容机（pc98）以及 UltraSPARC® 机器（sparc64）。面向 PowerPC®（powerpc）和 MIPS®（mips）架构的版本目前也在开发中。FreeBSD 可搭配多种外设和配置，适用范围从软件开发、游戏一直延伸到互联网服务提供。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核和基本发行版中所有工具的完整源代码。安装源代码发行版后，你确实可以用一条命令从头重新编译整个系统，因此它非常适合学生、研究人员，或单纯想了解系统运作方式的用户。

此外还提供大量第三方移植软件（“Ports 集合”），让你能方便地获取并安装自己喜爱的各种传统 UNIX® 工具。每个“Port”由一组脚本组成，用于获取、配置、构建和安装某个软件，只需一条命令即可完成。从编辑器到编程语言再到图形应用程序，超过 20,000 个 Port 使 FreeBSD 成为一个强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译的“软件包”形式提供，可通过安装程序快速安装。

### 1.2 目标受众

本 FreeBSD 发行版适合所有用户。它经过一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 2 获取 FreeBSD

FreeBSD 有多种获取方式。本节重点介绍主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。对于全新安装而言，这往往是最便捷的获取方式，因为它提供了一种在需要时快速重装系统的便利手段。部分发行版还包含 FreeBSD Ports 集合中可选的预编译“软件包”或其他附加材料。

项目已知的 CDROM 和 DVD 出版商列表见手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

### 2.2 FTP

你可以使用 FTP 从 <ftp://ftp.FreeBSD.org/>（FreeBSD 官方发行站点）或其任一“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

FreeBSD 镜像站点的列表见手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分，或 <http://mirrorlist.FreeBSD.org/> 网页。强烈建议从（就网络而言）距离较近的镜像站点下载发行版。

我们始终欢迎新增镜像站点。如需了解成为官方镜像站的详细信息，请联系 <freebsd-admin@FreeBSD.org>。你也可在[镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相应平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一套软件包。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持问题，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟进 7.4-STABLE 的开发工作，就**必须**加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新开发和变更。

作为一个主要由志愿者推动的项目，FreeBSD 项目始终欢迎愿意伸出援手的人——待实现的增强功能早已远超实现它们所需的时间。如需就技术问题联系开发者，或表示愿意提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的邮件量可能**很大**。如果你的邮件访问速度较慢或费用较高，或者只关心 FreeBSD 的重大事件，那么订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce) 可能更适合你。

所有邮件列表都可由任何有意愿的人自由加入。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。那里有关于加入各类列表、访问归档等更多信息。还有许多面向特定兴趣小组的邮件列表未在此处提及；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取。

> **重要：** 请**不要**向邮件列表发送要求订阅的邮件，改用 Mailman 界面。

### 3.2 提交问题报告

建议、错误报告和代码贡献始终受到重视——请不要犹豫，把你发现的任何问题报告出来。附带修复方案的错误报告当然更受欢迎。

从具有互联网邮件连接的机器提交错误报告的首选方法是使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+7.4-RELEASE) 命令。以这种方式提交的“问题报告”（PR）会被归档并跟踪处理进度；FreeBSD 开发者会尽最大努力尽快响应所有报告的错误。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上查阅；借助该列表，你可以了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+7.4-RELEASE) 本身是一个 shell 脚本，应该很容易搬到非 FreeBSD 系统上运行。强烈推荐使用这一接口。如果由于某种原因，你无法使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+7.4-RELEASE) 提交错误报告，也可以尝试把它发送到 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中有许多关于撰写和提交有效问题报告的有用提示。

## 4 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，有些则是在线或印刷版本。

### 4.1 发行版文档

还有一些其他文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时提供 ASCII 文本（`.TXT`）和 HTML（`.HTM`）两种形式。部分发行版还可能包含其他格式，如便携文档格式（`.PDF`）。

- `README.TXT`：本文件，介绍 FreeBSD 的一些总体信息，并简要说明如何获取发行版。

- `RELNOTES.TXT`：发行说明，展示 FreeBSD 7.4-RELEASE 相比上一发行版（FreeBSD 7.3-RELEASE）新增和变化的内容。

- `HARDWARE.TXT`：硬件兼容列表，展示 FreeBSD 已测试并已知可用的设备。

- `ERRATA.TXT`：发行勘误。发行后的最新信息可在此文件中找到，它主要适用于正式发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版生成以来发现并修复的问题的最新信息。

在支持 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+7.4-RELEASE) 的平台（目前为 amd64、i386、ia64、pc98 和 sparc64）上，这些文档通常可在安装过程中通过文档菜单查阅。系统安装完成后，你可以重新运行 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+7.4-RELEASE) 工具再次访问该菜单。

> **注意：** 在安装任何发行版之前阅读其勘误极为重要，以便了解任何“最新消息”或发行后的问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <http://www.FreeBSD.org/releases/>（以及任何对该位置保持最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套联机手册页，可通过 [man(1)](http://www.FreeBSD.org/cgi/man.cgi?query=man&sektion=1&manpath=FreeBSD+7.4-RELEASE) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般来说，手册页介绍 FreeBSD 用户可用的各种命令和 API。

有些手册页是针对特定主题编写的。这类手册页的典型例子有 [tuning(7)](http://www.FreeBSD.org/cgi/man.cgi?query=tuning&sektion=7&manpath=FreeBSD+7.4-RELEASE)（性能调优指南）、[security(7)](http://www.FreeBSD.org/cgi/man.cgi?query=security&sektion=7&manpath=FreeBSD+7.4-RELEASE)（FreeBSD 安全简介）和 [style(9)](http://www.FreeBSD.org/cgi/man.cgi?query=style&sektion=9&manpath=FreeBSD+7.4-RELEASE)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两套极其实用的 FreeBSD 相关资料是 FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行版集，便可用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册中包含逐步安装 FreeBSD 的指南。

由 FreeBSD 项目维护的许多在线书籍和文章还涵盖更专业的 FreeBSD 相关主题。这些材料涉及面很广，从如何有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的准则。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面获取，或包含在 `doc` 发行版集中。

关于 FreeBSD 的其他书籍和文档列表见 FreeBSD 手册的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)。由于 FreeBSD 有着深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 凝聚了来自世界各地的数百名乃至数千名个人的心血，他们为推出此发行版投入了无数小时。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任一镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

同时特别感谢全球成千上万的 FreeBSD 用户和测试者，没有他们，此发行版根本无法实现。

---

此文件及其他与发行版相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

所有 FreeBSD 7.4-STABLE 的用户都应订阅 <stable@FreeBSD.org> 邮件列表。

关于本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
