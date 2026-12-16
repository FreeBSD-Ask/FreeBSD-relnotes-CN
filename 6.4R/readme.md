# FreeBSD 6.4-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

```ini
$FreeBSD: releng/6.4/release/doc/en_US.ISO8859-1/readme/article.sgml 145265 2005-04-19 09:43:53Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是注册商标，IT DialTone 和 The Open Group 是 The Open Group 在美国及其他国家的商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用来区分其产品的名称都声称是商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标声明时，名称之后会附上“™”或“®”符号。

本文档简要介绍 FreeBSD 6.4-RELEASE，内容包括如何获取 FreeBSD、联系 FreeBSD 项目的各种方式，以及指向其他信息源的指引。

## 1 引言

本发行版是 FreeBSD 6.4-RELEASE，即 6.4-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98），以及 UltraSPARC 机器（sparc64）。面向 PowerPC（powerpc）和 MIPS（mips）架构的版本目前也在开发之中。FreeBSD 可搭配各种各样的外设和配置工作，用途涵盖软件开发、游戏、互联网服务提供等方方面面。

此 FreeBSD 发行版包含运行此类系统所需的一切，包括内核的完整源代码以及基本发行版中的全部工具。安装源代码发行版之后，你只需一条命令就能从零开始重新编译整个系统，因此它非常适合学生、研究人员，或只是想了解这一切如何运作的用户。

此外还提供大量第三方移植软件（“Ports 集合”），让你可以轻松获取并安装自己喜爱的各种传统 UNIX 工具。每个“Port”由一组脚本组成，用一条命令即可完成软件的获取、配置、编译和安装。超过 19,000 个 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为一个强大而全面的操作环境，远远超出许多商业 UNIX 版本所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可从安装程序快速安装。

### 1.2 目标读者

此 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版、而非更新现有安装的方式。

### 2.1 CDROM 和 DVD

可以从多家出版商订购 CDROM 或 DVD 形式的 FreeBSD -RELEASE 发行版。对于全新安装而言，这往往是最方便的 FreeBSD 获取方式，因为必要时它提供了一种快速重装系统的便捷途径。某些发行版还包含来自 FreeBSD Ports 的一些可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 出版商列表，列于手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录中。

### 2.2 FTP

你可以使用 FTP，从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（官方 FreeBSD 发行站点）或其任何“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上找到。强烈建议从（网络意义上）较近的镜像站点下载发行版。

额外的镜像站点总是受欢迎的。如想了解成为官方镜像站点的更多细节，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。你还可以在[镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行版文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 6.4-STABLE 的开发工作，则**必须**加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新开发与更改。

FreeBSD 项目主要依靠志愿者推动，因此始终欢迎愿意伸出援手的人——期望的改进早已远超实现它们所需的时间。若要就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**相当大**。如果你的邮件访问速度慢或费用高，或者只关心主要的 FreeBSD 事件，你也许更愿意改为订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)。

所有邮件列表都可自由加入。请访问 [FreeBSD Mailman 信息页](http://www.FreeBSD.org/mailman/listinfo)。其中提供了关于加入各种列表、访问归档等的更多信息。还有许多面向此处未提及的特殊兴趣小组的邮件列表；可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取更多信息。

> **重要**
>
> **不要**向邮件列表发送要求订阅的邮件。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、错误报告和代码贡献始终受到重视——请随时报告你发现的任何问题。附带修复补丁的错误报告当然更受欢迎。

从具有互联网邮件连接的机器提交错误报告的首选方法是使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+6.4-RELEASE) 命令。以这种方式提交的“问题报告”（PR）会被归档并跟踪进度；FreeBSD 开发者会尽力尽快响应所有报告的错误。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上找到；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+6.4-RELEASE) 本身是一个 shell 脚本，应该很容易移植到非 FreeBSD 系统。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+6.4-RELEASE) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上的[“撰写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中提供了许多关于撰写和提交有效问题报告的有用提示。

## 4 延伸阅读

关于 FreeBSD 的信息来源很多；一些随此发行版提供，另一些可在线获取或见于印刷版本。

### 4.1 发行文档

许多其他文件提供了关于此发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如 PostScript（`.PS`）或便携文档格式（`.PDF`）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一些一般性信息，以及关于获取发行版的一些初步说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 6.4-RELEASE 与上一发行版（FreeBSD 6.3-RELEASE）相比的新内容和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出已通过 FreeBSD 测试并已知可正常工作的设备。
- `INSTALL.TXT`：从发行版媒体安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。发布后的最新、突发信息可在此文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**
>
> 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定于某一硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.4-RELEASE) 的平台上（目前为 alpha、i386、ia64、pc98 和 Sparc64），这些文档通常可在安装期间通过文档菜单获取。系统安装完成后，你可以通过重新运行 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.4-RELEASE) 工具再次访问此菜单。

> **注意**
>
> 在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发布后的问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上持续更新，应作为此版本的“当前勘误”查阅。这些勘误的其他副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何保持该位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一整套联机手册页，可通过 [man(1)](http://www.FreeBSD.org/cgi/man.cgi?query=man&sektion=1&manpath=FreeBSD+6.4-RELEASE) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是专为介绍特定主题而编写的。此类手册页的著名例子有 [tuning(7)](http://www.FreeBSD.org/cgi/man.cgi?query=tuning&sektion=7&manpath=FreeBSD+6.4-RELEASE)（性能调优指南）、[security(7)](http://www.FreeBSD.org/cgi/man.cgi?query=security&sektion=7&manpath=FreeBSD+6.4-RELEASE)（FreeBSD 安全简介）和 [style(9)](http://www.FreeBSD.org/cgi/man.cgi?query=style&sektion=9&manpath=FreeBSD+6.4-RELEASE)（内核编码风格指南）。

### 4.3 书籍和文章

FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息集合是 FreeBSD 手册和 FreeBSD FAQ（常见问题解答）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行集，就可以用 Web 浏览器在本地阅读手册和 FAQ。

FreeBSD 项目还维护着许多涵盖更专业的 FreeBSD 相关主题的在线书籍和文章。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双重引导，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行集中获取。

其他关于 FreeBSD 的书籍和文档列表可在 FreeBSD 手册的[参考文献](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统撰写的其他文章和书籍也同样适用，其中一些也列在参考文献中。

## 5 致谢

FreeBSD 凝聚了来自世界各地的数百乃至数千名个人累计的工作成果，他们为完成此发行版投入了无数小时。完整的 FreeBSD 开发者和贡献者列表，请参见 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，此发行版根本不可能问世。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
