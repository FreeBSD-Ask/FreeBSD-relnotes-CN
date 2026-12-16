# FreeBSD 5.0-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.19.2.2 2003/01/14 18:12:51 roam Exp $
```

> 本文档简要介绍 FreeBSD 5.0-RELEASE，包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 5.0-RELEASE，即 5-CURRENT 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于采用 Intel、AMD、Cyrix 或 NexGen“x86”架构的 PC 硬件、Compaq（原 DEC）Alpha 计算机和 UltraSPARC 机器。面向 IA64 和 PowerPC 架构的版本目前也在开发中。FreeBSD 可配合种类繁多的外设和配置使用，用途覆盖从软件开发、游戏到互联网服务提供的各种场景。

本版 FreeBSD 包含运行此类系统所需的一切，包括内核的完整源代码以及基本发行版中所有工具的源代码。安装源代码发行版后，你确实可以用一条命令从头重新编译整个系统，因此它非常适合学生、研究人员，或只是想弄清楚这一切如何运作的用户。

此外还提供了大量第三方移植软件（即“Ports Collection”），使你能够方便地为 FreeBSD 获取并安装你喜爱的各种传统 UNIX 工具。每个“Port”都由一组脚本组成，只需一条命令即可获取、配置、构建并安装相应软件。从编辑器到编程语言再到图形应用程序，超过 7,800 个 Port 使 FreeBSD 成为强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可从安装程序快速安装。

### 1.2 目标受众

本版 FreeBSD 适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可以从多家发行商处订购 CDROM 或 DVD。对于全新安装，这往往是最便捷的获取方式，因为需要时可借它快速重装系统。某些发行版还包含 FreeBSD Ports 中部分可选的预编译“软件包”。

项目中已知的 CDROM 和 DVD 发行商列在《手册》的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（官方 FreeBSD 发行站点）或其任意“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的站点列表可在《手册》的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节中找到，也可在 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上找到。强烈建议选择一个（从网络角度讲）距离较近的镜像来下载发行版。

我们始终欢迎更多镜像站点。有关成为官方镜像站点的详情，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。你还可以在 [Mirroring FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何疑问或一般技术支持事项，请发送邮件至 FreeBSD 一般问题邮件列表 [freebsd-questions@FreeBSD.org](mailto:freebsd-questions@FreeBSD.org)。

如果你在跟踪 5-CURRENT 的开发进展，则 **必须** 加入 FreeBSD-CURRENT 邮件列表 [freebsd-current@FreeBSD.org](mailto:freebsd-current@FreeBSD.org)，以便及时了解可能影响你使用和维护系统方式的近期开发和变更。

FreeBSD 项目主要由志愿者推动，因此总是乐于有更多人伸出援手——有待实现的改进项目远多于可用于实现它们的时间。如需就技术问题联系开发者，或表示愿意提供帮助，请发送邮件至 FreeBSD 技术讨论邮件列表 [freebsd-hackers@FreeBSD.org](mailto:freebsd-hackers@FreeBSD.org)。

请注意，这些邮件列表的流量可能 **相当大**。如果你的邮件访问速度慢或费用高昂，或者只关心 FreeBSD 的重大事件，那么订阅 FreeBSD 公告邮件列表 [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org) 可能更合适。

任何有意愿的人都可以自由加入所有邮件列表。请发送邮件至 [majordomo@FreeBSD.org](mailto:majordomo@FreeBSD.org)，并在邮件正文的某一行单独包含关键词 `help`。你将由此获得有关加入各个列表、访问存档等更多信息。还有许多面向此处未提及的特殊兴趣群体的邮件列表；更多信息可通过 majordomo 或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取。

> **重要**
>
> **不要** 向邮件列表发送要求订阅的电子邮件，请改用 [majordomo@FreeBSD.org](mailto:majordomo@FreeBSD.org) 地址。

### 3.2 提交问题报告

我们始终重视建议、错误报告和代码贡献——请不要犹豫，报告你发现的任何问题。附带修复补丁的错误报告当然更受欢迎。

在可连接互联网邮件的机器上提交错误报告的首选方法是使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+5.0-RELEASE) 命令，或使用 [http://www.FreeBSD.org/send-pr.html](http://www.FreeBSD.org/send-pr.html) 上的 Web 表单。FreeBSD 项目会归档以这种方式提交的“问题报告”（PR），并跟踪其进展；FreeBSD 开发者将尽力尽快响应所有报告的错误。FreeBSD 网站上提供[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)；该列表有助于了解其他用户遇到过哪些潜在问题。

请注意，[send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+5.0-RELEASE) 本身是一个 shell 脚本，应当很容易迁移，甚至可迁移到非 FreeBSD 系统上。强烈建议使用此接口。如果由于某种原因无法使用 [send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+5.0-RELEASE) 提交错误报告，你可以尝试将报告发送至 FreeBSD 问题报告邮件列表 [freebsd-bugs@FreeBSD.org](mailto:freebsd-bugs@FreeBSD.org)。

更多信息请参阅 FreeBSD 网站上提供的[“撰写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中给出了许多关于撰写和提交有效问题报告的实用提示。

## 4 延伸阅读

关于 FreeBSD 的信息来源很多；有些包含在本发行版中，有些可在线获取，还有些有印刷版本。

### 4.1 发行文档

许多其他文件提供了关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时提供 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，如 PostScript（`.PS`）或便携文档格式（`.PDF`）。

- `README.TXT`：本文件介绍 FreeBSD 的一些一般信息，以及获取发行版的一些简要说明。
- `EARLY.TXT`：面向 FreeBSD 5.0-RELEASE 早期采用者的指南。强烈推荐刚接触 FreeBSD 5-CURRENT 和（或）5.X 系列发行版的用户阅读。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 5.0-RELEASE 相比上一版本（FreeBSD 4.0-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出经过测试并已知可与 FreeBSD 正常工作的设备。
- `INSTALL.TXT`：从发行版媒体安装 FreeBSD 的安装说明。
- `ERRATA.TXT`：发行勘误。本文件包含最新的发行后信息，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅本文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**
>
> 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定于某个硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+5.0-RELEASE) 的平台（目前为 i386 和 alpha）上，这些文档通常可通过安装期间的文档菜单获取。系统安装后，你可以重新运行 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+5.0-RELEASE) 实用程序来再次访问该菜单。

> **注意**
>
> 在安装任何给定发行版之前，务必阅读其勘误，以了解任何“最新消息”或发行后问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何保持此位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套联机手册页，可通过 [man(1)](http://www.FreeBSD.org/cgi/man.cgi?query=man&sektion=1&manpath=FreeBSD+5.0-RELEASE) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。通常，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页用于提供特定主题的信息。此类手册页的著名示例包括 [tuning(7)](http://www.FreeBSD.org/cgi/man.cgi?query=tuning&sektion=7&manpath=FreeBSD+5.0-RELEASE)（性能调优指南）、[security(7)](http://www.FreeBSD.org/cgi/man.cgi?query=security&sektion=7&manpath=FreeBSD+5.0-RELEASE)（FreeBSD 安全简介）和 [style(9)](http://www.FreeBSD.org/cgi/man.cgi?query=style&sektion=9&manpath=FreeBSD+5.0-RELEASE)（内核编码风格指南）。

### 4.3 书籍和文章

FreeBSD 项目维护的两套非常有用的 FreeBSD 相关信息集合是《FreeBSD 手册》和《FreeBSD FAQ》（常见问题文档）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果安装 `doc` 发行集，你可以使用 Web 浏览器在本地阅读手册和 FAQ。

FreeBSD 项目还维护着许多在线书籍和文章，涵盖更专业的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行集中获取。

其他关于 FreeBSD 的书籍和文档列表可在《FreeBSD 手册》的[参考文献](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 具有深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍也适用，其中一些也列在参考文献中。

## 5 致谢

FreeBSD 凝聚了世界各地数百甚至数千人的累计工作，他们投入了无数小时来完成本发行版。有关 FreeBSD 开发者和贡献者的完整列表，请参阅 FreeBSD 网站或其任意镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，本发行版根本不可能实现。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
