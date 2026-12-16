# FreeBSD 9.0-RELEASE 自述文件

**FreeBSD 项目**

版权 © 2012 FreeBSD 文档项目

```ini
$FreeBSD: stable/9/release/doc/en_US.ISO8859-1/readme/article.sgml 229686 2012-01-06 05:17:43Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 及其子公司在美国和其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 在美国和其他国家的注册商标，IT DialTone 和 The Open Group 是 The Open Group 的商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

本文简要介绍 FreeBSD 9.0-RELEASE。其中包含一些关于如何获取 FreeBSD 的信息、联系 FreeBSD 项目的各种方式列表，以及一些其他信息来源的指引。

## 引言

本发行版是 FreeBSD 9.0-RELEASE 的一个发行版本，即 9.0-STABLE 分支上的最新节点。

### 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，支持基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen “x86” 的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC® 机器（sparc64）。面向 ARM®（arm）、MIPS®（mips）和 PowerPC®（powerpc）架构的版本目前也在开发中。FreeBSD 可与种类繁多的外围设备和配置配合工作，可用于从软件开发到游戏再到互联网服务提供的一切用途。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核和基本发行版中所有工具的完整源代码。安装源代码发行版后，你确实可以用一条命令从零开始重新编译整个系统，这使其非常适合学生、研究人员，或只是想了解其工作原理的用户。

还提供了大量第三方移植软件（“Ports Collection”），以便轻松获取并安装你喜爱的各种传统 UNIX® 工具到 FreeBSD 上。每个“Port”由一组脚本组成，用于通过一条命令获取、配置、构建和安装某个软件。从编辑器到编程语言再到图形应用，超过 20,000 个 Port 使 FreeBSD 成为一个强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可通过安装程序快速安装。

### 目标读者

本 FreeBSD 发行版适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。对于新安装而言，这通常是最方便的获取 FreeBSD 的方式，因为它提供了一种在需要时快速重装系统的便捷途径。某些发行版还包含 FreeBSD Ports Collection 中一些可选的预编译“软件包”或其他附加材料。

项目中已知的 CDROM 和 DVD 出版商列表见手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

### FTP

你可以使用 FTP 从 <ftp://ftp.FreeBSD.org/>（FreeBSD 官方发行站点）或其任何“镜像站”获取 FreeBSD 及其任意或全部可选软件包。

FreeBSD 镜像位置的列表见手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分。强烈建议找一个（从网络角度）较近的镜像站来下载发行版。

始终欢迎更多镜像站点。有关成为官方镜像站的更多细节，请联系 <freebsd-admin@FreeBSD.org>。你还可以在[镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站有用的信息。

镜像站通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相应平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含针对最新发行版的一组软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你正在跟进 9.0-STABLE 的开发工作，则*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的近期开发和更改。

FreeBSD 项目在很大程度上是一个志愿者项目，始终欢迎愿意伸出援手的人——人们期望的改进远多于有时间实现它们的人。如需就技术问题联系开发者，或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*相当*大。如果你的邮件访问速度慢或费用高，或者你只关心 FreeBSD 的重大事件，那么订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)可能更适合你。

所有邮件列表均可由任何有意愿的人自由加入。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。该页面提供关于加入各个列表、访问归档等更多信息。还有许多面向此处未提及的特殊兴趣小组的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取。

> **重要**：请*不要*向邮件列表发送要求订阅的电子邮件。请改用 Mailman 界面。

### 提交问题报告

建议、错误报告和代码贡献始终受到重视——请不要犹豫，报告你发现的任何问题。附带修复的错误报告当然更受欢迎。

从具备互联网邮件连接的机器提交错误报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。“问题报告”（PR）以这种方式提交后将被归档并跟踪进展；FreeBSD 开发者将尽快尽力回复所有报告的错误。FreeBSD 网站上提供了[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，即使移到非 FreeBSD 系统上也应很容易使用。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息，请参阅 FreeBSD 网站上提供的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中包含许多关于编写和提交有效问题报告的有用提示。

## 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，另一些可在线或通过印刷版获取。

### 发行文档

还有一些其他文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版将同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如便携文档格式（`.PDF`）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一些一般性信息以及关于获取发行版的一些初步说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 9.0-RELEASE 与前一版本（FreeBSD 8.2-RELEASE）相比有哪些新内容和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出已经测试并已知可与 FreeBSD 配合工作的设备。
- `ERRATA.TXT`：发行勘误。发布后的最新突发信息可在此文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**：在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发行后问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <http://www.FreeBSD.org/releases/>（以及任何保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一组在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供关于 FreeBSD 用户可用的不同命令和 API 的信息。

在某些情况下，手册页是为提供特定主题的信息而编写的。此类手册页的著名例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息集合是 FreeBSD 手册和 FreeBSD 常见问题解答（FAQ）文档。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像站获取。如果你安装了 `doc` 发行版集，可以使用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册包含安装 FreeBSD 的分步指南。

FreeBSD 项目还维护着一些在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的准则。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集中获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 具有深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍也同样适用，其中一些也列在参考书目中。

## 致谢

FreeBSD 代表了来自世界各地数百甚至数千名个人的累积工作成果，他们付出了无数小时来促成这个发行版。FreeBSD 开发者和贡献者的完整列表，请参阅 FreeBSD 网站或其任何镜像站上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本无法实现。

---

本文档及其他与发行相关的文档可从 <http://www.FreeBSD.org/releases/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 9.0-STABLE 用户应订阅 <stable@FreeBSD.org> 邮件列表。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
