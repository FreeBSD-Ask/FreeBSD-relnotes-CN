# FreeBSD 5.1-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.26 2003/05/06 20:01:07 bmah Exp $
```

本文简要介绍 FreeBSD 5.1-RELEASE，包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及指向其他信息源的指针。

## 1 引言

本发行版是 FreeBSD 5.1-RELEASE，即 5-CURRENT 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 Intel、AMD、Cyrix 或 NexGen“x86”架构 PC 硬件（i386）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）、DEC/Compaq/HP Alpha 计算机（alpha）和 UltraSPARC 机器（sparc64）。适用于 IA64（ia64）、PowerPC（powerpc）和 AMD“Hammer”（amd64）架构的版本目前也在开发中。FreeBSD 兼容各种外设和配置，可用于从软件开发到游戏，再到互联网服务提供的各种用途。

此 FreeBSD 发行版包含运行此类系统所需的所有内容，包括内核和基本发行版中所有工具的完整源代码。安装源代码发行版后，你只需一条命令即可从零开始重新编译整个系统，使其非常适合学生、研究人员或仅想了解其工作原理的用户。

还提供了大型第三方移植软件集合（“Ports 集合”），使你能轻松获取并安装所有喜爱的传统 UNIX® 工具到 FreeBSD。每个“port”由一组脚本组成，可通过一条命令检索、配置、编译和安装软件。超过 8,500 个 Ports，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为一个强大而全面的操作系统环境，远超许多商业 UNIX® 版本所提供的功能。大多数 Ports 还提供预编译的“软件包”，可从安装程序快速安装。

### 1.2 目标受众

此 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和可信度。

## 2 获取 FreeBSD

可通过多种方式获取 FreeBSD。本节重点介绍那些主要用于获取完整 FreeBSD 发行版、而非更新现有安装的方式。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。这通常是进行全新安装时获取 FreeBSD 最方便的方式，因为它提供了在需要时快速重装系统的便捷途径。某些发行版还包含 FreeBSD Ports 集合中一些可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 出版商列表列于手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（官方 FreeBSD 发行站点）或其任何“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节中找到，也可在 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上找到。强烈建议找一个（从网络角度）较近的镜像来下载发行版。

始终欢迎更多镜像站点。如要了解成为官方镜像站点的更多详情，请联系 <[freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)>。你还可以在[镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行文件。许多镜像还包含创建 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持问题，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你正在跟进 5-CURRENT 的开发工作，你*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新发展和更改。

作为一个主要依靠志愿者的项目，FreeBSD 项目总是乐于有额外的人手帮忙——期望的增强功能早已远远多于实现它们的时间。如需就技术问题联系开发者，或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*相当*大。如果你的邮件访问速度慢或费用高，或只关心 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce) 更合适。

所有邮件列表均可由任何有意者自由加入。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。它将提供有关加入各种列表、访问存档等的更多信息。还有许多针对此处未提及的特殊兴趣小组的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取。

> **重要：** 请*不要*向列表发送要求订阅的电子邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、缺陷报告和代码贡献始终受到重视——请不要犹豫，报告你发现的任何问题。附带修复的缺陷报告当然更受欢迎。

在具有互联网邮件连接的机器上提交缺陷报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪进展；FreeBSD 开发者将尽快回复所有报告的缺陷。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上找到；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，即使移到非 FreeBSD 系统上也很容易。强烈建议使用此界面。如果由于某种原因，你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交缺陷报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参见 FreeBSD 网站上提供的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中包含许多有关编写和提交有效问题报告的有用提示。

## 4 进一步阅读

有关 FreeBSD 的信息来源很多；有些随本发行版提供，另一些则可在线获取或以印刷版本提供。

### 4.1 发行文档

还有许多其他文件提供有关本发行版的更具体信息。这些文件以各种格式提供。大多数发行版将包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）两种形式。某些发行版还可能包含其他格式，例如 PostScript（`.PS`）或便携式文档格式（`.PDF`）。

- `README.TXT`：本文件，提供有关 FreeBSD 的一些一般信息以及获取发行版的一些简要说明。
- `EARLY.TXT`：FreeBSD 5.1-RELEASE 早期采用者指南。强烈推荐初次接触 FreeBSD 5-CURRENT 和/或 5.X 系列发行版的用户阅读。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 5.1-RELEASE 与上一发行版（FreeBSD 5.0-RELEASE）相比的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，展示 FreeBSD 已测试并已知可用的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。最新的、发布后的信息可在此文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意：** 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每个文档适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台（目前为 alpha、i386、ia64、pc98 和 sparc64）上，这些文档通常可在安装期间通过 Documentation 菜单获取。系统安装完成后，你可以重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具再次访问该菜单。

> **注意：** 在安装任何发行版之前，阅读其勘误极为重要，以了解任何“最新消息”或发布后的问题。每个发行版附带的勘误文件（很可能就在本文件旁边）从定义上说已经过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何保持该位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX® 操作系统一样，FreeBSD 随附一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般来说，手册页提供有关 FreeBSD 用户可用的不同命令和 API 的信息。

在某些情况下，手册页是为了提供特定主题的信息而编写的。此类手册页中值得注意的例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息集合是 FreeBSD 手册和 FreeBSD 常见问题解答（FAQ）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行版集合，可以使用网页浏览器在本地阅读手册和 FAQ。

同样由 FreeBSD 项目维护的许多在线书籍和文章，涵盖更专业的 FreeBSD 相关主题。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双重引导，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集合中获取。

有关 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 有着深厚的 UNIX® 渊源，许多为 UNIX® 系统撰写的其他文章和书籍也同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 代表着来自世界各地成百上千（甚至数千）个人累计的工作成果，他们付出了无数小时来促成此发行版。完整的 FreeBSD 开发者和贡献者列表，请参见 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢遍布全球的数千名 FreeBSD 用户和测试者，没有他们，此发行版根本不可能实现。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-CURRENT 用户都应订阅 <[current@FreeBSD.org](mailto:current@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
