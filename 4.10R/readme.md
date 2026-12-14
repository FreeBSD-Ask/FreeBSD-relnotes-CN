# FreeBSD 4.10-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.1.2.17.4.1 2004/04/24 13:37:53 hrs Exp $
```

本文档简要介绍 FreeBSD 4.10-RELEASE。包括如何获取 FreeBSD 的信息、联系 FreeBSD 项目的各种方式，以及指向其他信息源的指针。

## 1 引言

本发行版是 FreeBSD 4.10-RELEASE，即 4-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 Intel、AMD、Cyrix 或 NexGen 的“x86”架构 PC 硬件以及 Compaq（前身为 DEC）的 Alpha 计算机。面向 IA64、PowerPC 和 Sparc64 架构的版本目前也在开发中。FreeBSD 支持多种外设和配置，可用于从软件开发到游戏，再到互联网服务提供的各种用途。

此版本的 FreeBSD 包含运行此类系统所需的一切，包括内核和基本发行版中所有工具的完整源代码。安装了源代码发行版后，你实际上可以用一条命令从头重新编译整个系统，这使其非常适合学生、研究人员，或只是想知道这一切如何运作的用户。

同时还提供了大量第三方移植软件（“Ports 集合”），以便轻松获取并安装你喜爱的各种传统 UNIX 工具。每个“port”由一组脚本组成，用一条命令即可获取、配置、构建并安装某个软件。超过 10,500 个 port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为一个强大而全面的操作环境，远远超出了许多商业版 UNIX 所提供的内容。大多数 port 也以预编译的“软件包”形式提供，可通过安装程序快速安装。

### 1.2 目标读者

此版本的 FreeBSD 适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 2 获取 FreeBSD

获取 FreeBSD 有多种方式。本节重点介绍那些主要用于获取完整 FreeBSD 发行版，而非更新现有安装的方式。

### 2.1 CDROM 和 DVD

FreeBSD 的 -RELEASE 发行版可从多家发行商处订购 CDROM 或 DVD。对于新安装来说，这往往是最方便的获取方式，因为它提供了在必要时快速重装系统的便捷途径。某些发行版还包含 FreeBSD Ports 集合中部分可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 发行商列表，位于手册的[“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/)（FreeBSD 官方发行站点）或其任一“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分找到，也可在 [http://www.freebsdmirrors.org/](http://www.freebsdmirrors.org/) 网页上找到。强烈建议找一个（从网络角度来说）较近的镜像来下载发行版。

始终欢迎新增镜像站点。有关成为官方镜像站点的更多细节，请联系 <[freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)>。

镜像站点通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 -STABLE 开发工作，则**必须**加入 [FreeBSD-STABLE 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-stable)，以便及时了解可能影响你使用和维护系统方式的近期开发与变更。

作为一个主要由志愿者推动的项目，FreeBSD 项目总是乐于有愿意帮忙的额外人手加入——想要的改进早已远远多于实现它们的时间。若要在技术问题上联系开发者，或提出帮助的意愿，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**相当**大。如果你的邮件访问速度慢或费用高，或者你只想了解 FreeBSD 的重大事件，那么订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)可能更合适。

所有邮件列表都可自由加入，任何人只要有兴趣即可。请访问 [FreeBSD Mailman 信息页面](http://www.freebsd.org/mailman/listinfo)。这将为你提供关于加入各种列表、访问存档等的更多信息。还有许多面向此处未提及的特别兴趣小组的邮件列表；更多信息可通过 majordomo 或 FreeBSD 网站的[邮件列表部分](http://www.freebsd.org/support.html#mailing-list)获取。

> **重要**：
>
> **不要**向列表发送要求订阅的电子邮件。请改用 <[majordomo@FreeBSD.org](mailto:majordomo@FreeBSD.org)> 地址。

### 3.2 提交问题报告

建议、bug 报告和代码贡献始终受到重视——请毫不犹豫地报告你发现的任何问题。当然，附带修复的 bug 报告更受欢迎。

从具有互联网邮件连接的机器提交 bug 报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令，或使用 [http://www.freebsd.org/send-pr.html](http://www.freebsd.org/send-pr.html) 上的 Web 表单。以此方式提交的“问题报告”（PR）将被归档并跟踪进展；FreeBSD 开发者将尽力尽快回复所有报告的 bug。FreeBSD 网站上提供了[所有活动 PR 的列表](http://www.freebsd.org/cgi/query-pr-summary.cgi)；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，应很容易移植到非 FreeBSD 系统上。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交 bug 报告，可以尝试将其发送到 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参见 FreeBSD 网站上的[“编写 FreeBSD 问题报告”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中关于编写和提交有效问题报告有许多有用的提示。

## 4 进阶阅读

关于 FreeBSD 的信息源很多；有些随本发行版提供，另一些可在网上或印刷版本中获取。

### 4.1 发行版文档

还有若干其他文件提供有关此发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如 PostScript（`.PS`）或便携式文档格式（`.PDF`）。

- `README.TXT`：此文件给出关于 FreeBSD 的一些一般信息，以及关于获取发行版的一些简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 4.10-RELEASE 与上一版本（FreeBSD 4.9-RELEASE）相比有哪些新内容和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，展示 FreeBSD 已测试并已知可正常工作的设备。
- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。最新披露的、发布后的信息可在此文件中找到，它主要适用于正式发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**：
>
> 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定硬件架构特有的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每个文档适用的架构将在该文档的标题中列出。

这些文档通常可在安装过程中的“文档”菜单中获取。系统安装完成后，你可以通过运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具重新访问此菜单。

> **注意**：
>
> 在安装任何发行版之前，阅读其勘误非常重要，以了解任何“最新消息”或发布后的问题。每个发行版附带的勘误文件（很可能就在此文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)（以及任何保持此位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 自带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.freebsd.org/cgi/man.cgi)访问。一般来说，手册页提供关于 FreeBSD 用户可用的各种命令和 API 的信息。

某些情况下，手册页是为提供特定主题的信息而编写的。此类手册页的著名例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两个非常有用的 FreeBSD 信息集合是 FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.freebsd.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行集，就可以用 Web 浏览器在本地阅读手册和 FAQ。

FreeBSD 项目还维护若干在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料涉及广泛的话题，从高效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行集中获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考文献](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 有着深厚的 UNIX 渊源，许多为 UNIX 系统编写的其他文章和书籍也同样适用，其中一些也列在参考文献中。

## 5 致谢

FreeBSD 凝聚了来自世界各地的数百乃至数千人的累积工作，他们为完成此发行版投入了无数小时。有关 FreeBSD 开发者和贡献者的完整列表，请参见 FreeBSD 网站或其任意镜像上的[“FreeBSD 贡献者”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢全球数以千计的 FreeBSD 用户和测试者，没有他们，此发行版根本不可能实现。

本文档及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
