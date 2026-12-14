# FreeBSD 9.1-RELEASE 自述文件

## 摘要

本文简要介绍 FreeBSD 9.1-RELEASE。内容包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及其他信息来源的指引。

## 引言

本发行版是 FreeBSD 9.1-RELEASE，即 9.1-STABLE 分支上的最新节点。

### 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，支持基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。面向 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发中。FreeBSD 支持种类繁多的外设和配置，可用于从软件开发到游戏再到互联网服务提供的一切场景。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核的完整源代码以及基本发行版中的所有工具。安装源代码发行版后，你可以用一条命令从零重新编译整个系统，这使其非常适合学生、研究人员或只想弄清一切如何工作的用户。

同时提供大量第三方移植软件（“Ports 集合”），让你可以轻松获取并安装自己喜欢的各种传统 UNIX 工具。每个“Port”由一组脚本组成，用一条命令即可获取、配置、构建并安装某个软件。超过 23,000 个 Port 涵盖从编辑器到编程语言再到图形应用程序的广泛领域，使 FreeBSD 成为强大而全面的操作环境，远超许多商业 UNIX 版本所能提供的范围。大多数 Port 还提供预编译的“软件包”，可从安装程序中快速安装。

### 目标读者

本 FreeBSD 发行版适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 获取 FreeBSD

获取 FreeBSD 的方式多种多样。本节重点介绍那些主要用于获取完整 FreeBSD 发行版、而非更新现有安装的方式。

### CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。这通常是获取 FreeBSD 进行全新安装最方便的方式，因为它提供了在必要时快速重装系统的便捷途径。一些发行版还包含 FreeBSD Ports 集合中部分可选的预编译“软件包”或其他附加材料。

项目中已知的 CDROM 和 DVD 出版商列表，请参阅手册中[“获取 FreeBSD”](https://docs.freebsd.org/en/books/handbook/#mirrors)附录。

### FTP

你可以使用 FTP 从 <ftp://ftp.FreeBSD.org/>（FreeBSD 官方发行站点）或其任何“镜像站点”获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp)一节中找到。强烈建议找一个（在网络意义上）较近的镜像来下载发行版。

始终欢迎额外的镜像站点。关于成为官方镜像站点的详情，请联系 <freebsd-admin@FreeBSD.org>。你还可以在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相应平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何疑问或一般技术支持问题，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 9.1-STABLE 的开发工作，则*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的近期进展和更改。

作为一个主要依靠志愿者的项目，FreeBSD 项目总是乐于有人伸出援手——待实现的改进需求早已远超现有时间所能完成的数量。如需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*相当*大。如果你的邮件访问缓慢或费用高昂，或者你只想关注 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)更为合适。

任何人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页](http://www.FreeBSD.org/mailman/listinfo)。那里有关于加入各邮件列表、访问归档等的更多信息。还有许多面向特殊兴趣小组、未在此提及的邮件列表；你可以从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support/#mailing-list)获取更多信息。

*重要：* 请*不要*向邮件列表发送要求订阅的邮件。请改用 Mailman 界面。

### 提交问题报告

建议、错误报告和代码贡献始终受到重视——请不要犹豫，报告你发现的任何问题。带有修补程序的错误报告当然更受欢迎。

从具有互联网邮件连通性的机器上提交错误报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪其进展；FreeBSD 开发者将尽力尽快回复所有报告的错误。FreeBSD 网站上提供了[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，应该很容易迁移到非 FreeBSD 系统上。强烈建议使用此接口。如果出于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交错误报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅[“编写 FreeBSD 问题报告”](https://docs.freebsd.org/en/articles/problem-reports/)，该文可在 FreeBSD 网站上找到，其中有许多关于编写和提交有效问题报告的有用提示。

## 延伸阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，其他则可在线获取或阅读印刷版。

### 发行文档

还有其他一些文件提供了关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。一些发行版可能还包含其他格式，如便携式文档格式（`.PDF`）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一些一般信息以及获取发行版的一些简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 9.1-RELEASE 相比上一发行版（FreeBSD 9.0-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，展示经过测试并已知可与 FreeBSD 配合使用的设备。
- `ERRATA.TXT`：发行勘误。最新发布后的信息可在此文件中找到，该文件主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前务必查阅本文件，因为它包含自发行版制作以来发现并修复的问题的最新信息。

*注意：* 在安装任何发行版之前阅读其勘误极为重要，以便了解任何“最新消息”或发布后的问题。随每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <http://www.FreeBSD.org/releases/>（以及任何保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 自带一组在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供关于 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是为提供特定主题的信息而编写的。此类手册页的显著例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

由 FreeBSD 项目维护的两份极为有用的 FreeBSD 相关信息合集是 FreeBSD 手册和 FreeBSD FAQ（常见问题文档）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs)或其镜像获取。如果你安装了 `doc` 发行版集，可以使用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册中包含分步安装 FreeBSD 的指南。

同样由 FreeBSD 项目维护的一些在线书籍和文章涵盖更专业的 FreeBSD 相关主题。这些材料涉及广泛的话题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的准则。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面获取，也可在 `doc` 发行版集中找到。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考文献](https://docs.freebsd.org/en/books/handbook/bibliography/)中找到。由于 FreeBSD 有着深厚的 UNIX 渊源，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列在参考文献中。

## 致谢

FreeBSD 代表着来自世界各地数百乃至数千名个人在无数小时里累积的工作成果，正是他们促成了本发行版。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](https://docs.freebsd.org/en/articles/contributors/)。

还要特别感谢世界各地数以千计的 FreeBSD 用户和测试者，没有他们，本发行版根本无法实现。
