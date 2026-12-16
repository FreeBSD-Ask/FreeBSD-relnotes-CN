# FreeBSD 11.0-RELEASE 自述文件

## 摘要

本文档简要介绍 FreeBSD 11.0-RELEASE。内容包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 目录

- [引言](https://www.freebsd.org/releases/11.0R/readme.html#intro)
  - [关于 FreeBSD](https://www.freebsd.org/releases/11.0R/readme.html#about)
  - [目标受众](https://www.freebsd.org/releases/11.0R/readme.html#audience)
- [获取 FreeBSD](https://www.freebsd.org/releases/11.0R/readme.html#obtain)
  - [CDROM 和 DVD](https://www.freebsd.org/releases/11.0R/readme.html#cdromdvd)
  - [FTP](https://www.freebsd.org/releases/11.0R/readme.html#ftp)
- [联系 FreeBSD 项目](https://www.freebsd.org/releases/11.0R/readme.html#contacting)
  - [电子邮件和邮件列表](https://www.freebsd.org/releases/11.0R/readme.html#emailmailinglists)
  - [提交问题报告](https://www.freebsd.org/releases/11.0R/readme.html#pr)
- [进一步阅读](https://www.freebsd.org/releases/11.0R/readme.html#seealso)
  - [发行版文档](https://www.freebsd.org/releases/11.0R/readme.html#release-docs)
  - [手册页](https://www.freebsd.org/releases/11.0R/readme.html#manpages)
  - [书籍和文章](https://www.freebsd.org/releases/11.0R/readme.html#booksarticles)
- [致谢](https://www.freebsd.org/releases/11.0R/readme.html#acknowledgements)

## 引言

本发行版是 FreeBSD 11.0-RELEASE，即 11.0-STABLE 分支上的最新版本。

## 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen “x86” 的 PC 硬件（i386）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。针对 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发中。FreeBSD 支持各种各样的外设和配置，可用于从软件开发、游戏到互联网服务提供的各种用途。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核的完整源代码以及基本发行版中的所有实用程序。安装源代码发行版后，你确实可以用一条命令从头重新编译整个系统，这使其非常适合学生、研究人员或只想了解其工作原理的用户。

还提供了大量第三方移植软件（“Ports 集合”），以便轻松获取并安装你喜爱的各种传统 UNIX 实用程序的 FreeBSD 版本。每个“Port”由一组脚本组成，用一条命令即可获取、配置、构建和安装某款软件。从编辑器到编程语言再到图形应用程序，超过 24,000 个 Port 使 FreeBSD 成为强大而全面的操作环境，远远超越许多商业版 UNIX 所提供的功能。大多数 Port 还可作为预编译的“软件包”使用，可通过安装程序快速安装。

## 目标受众

本 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 获取 FreeBSD

可以通过多种方式获取 FreeBSD。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

## CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家发行商处订购 CDROM 或 DVD。对于全新安装，这通常是获取 FreeBSD 最方便的方式，因为它提供了在需要时快速重装系统的便捷途径。某些发行版还包含 FreeBSD Ports 集合中一些可选的预编译“软件包”或其他附加材料。

项目已知的 CDROM 和 DVD 发行商列表列于手册的[获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/#mirrors)附录中。

## FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（FreeBSD 官方发行站点）或其任何“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp)部分找到。强烈建议寻找一个（从网络角度）较近的镜像来下载发行版。

随时欢迎更多镜像站点。如需了解成为官方镜像站点的更多详情，请联系 `<freebsd-admin@FreeBSD.org>`。你还可以在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/)文章中找到了解镜像站点的有用信息。

镜像通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于支持平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 3. 联系 FreeBSD 项目

## 3.1. 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 11.0-STABLE 的开发工作，则*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的近期开发和变更。

作为一个主要由志愿者推动的项目，FreeBSD 项目总是乐于有更多愿意帮忙的人手——期望的改进已经远远多于实现它们的时间。如需就技术问题联系开发者，或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*相当*大。如果你的邮件访问速度慢或费用高，或者你只关心 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)更为合适。

任何希望加入的人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页面](https://lists.freebsd.org/mailman/listinfo)。其中提供了有关加入各种列表、访问存档等的更多信息。还有许多针对此处未提及的特殊兴趣小组的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/#mailing-list)获取。

> **重要**
>
> *不要*向邮件列表发送要求订阅的电子邮件。请改用 Mailman 界面。

## 提交问题报告

我们始终重视建议、bug 报告和代码贡献——请不要犹豫，报告你发现的任何问题。附带修复方案的 bug 报告当然更受欢迎。

从具有互联网连接的机器提交 bug 报告的首选方式是使用 Bugzilla 缺陷跟踪系统。以这种方式提交的“问题报告”（PR）将被归档并跟踪其进度；FreeBSD 开发者将尽力尽快响应所有报告的 bug。[所有活动 PR 的列表](https://bugs.FreeBSD.org/search/)可在 FreeBSD 网站上找到；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 已弃用。

更多信息请参阅[“编写 FreeBSD 问题报告”](https://docs.freebsd.org/en/articles/problem-reports/)，该文可在 FreeBSD 网站上找到，提供了许多有关编写和提交有效问题报告的有用提示。

## 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，有些则可在网上或印刷版中获取。

## 发行版文档

还有许多其他文件提供有关本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，例如可移植文档格式（`.PDF`）。

- `README.TXT`：本文件，提供有关 FreeBSD 的一些一般信息以及获取发行版的一些简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 10.0-RELEASE 相较于上一发行版（FreeBSD 9.2-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出经过测试并已知可正常工作的设备。
- `ERRATA.TXT`：发行勘误。可在此文件中找到最新的发行后信息，这些信息主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前，请务必查阅此文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

在支持 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的平台上（目前为 amd64、i386、ia64、pc98 和 sparc64），这些文档通常可在安装期间通过文档菜单获取。系统安装完成后，你可以重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具来再次访问该菜单。

> **注意**
>
> 在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发行后问题。每个发行版附带的勘误文件（很可能就在本文件旁边）从定义上说已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.freebsd.org/releases/>（以及任何保持该位置最新镜像的站点）。

## 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org/cgi/man.cgi)访问。一般来说，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页专门用于介绍特定主题。此类手册页的显著示例包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

## 书籍和文章

FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息集合是 FreeBSD 手册和 FreeBSD 常见问题解答（FAQ）文档。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/)或其镜像获取。如果安装了 `doc` 发行版集，你可以使用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册包含逐步安装 FreeBSD 的指南。

还有许多同样由 FreeBSD 项目维护的在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统双重启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集中获取。

有关 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考书目](https://docs.freebsd.org/en/books/handbook/#bibliography)中找到。由于 FreeBSD 具有深厚的 UNIX 传承，许多为 UNIX 系统编写的其他文章和书籍也同样适用，其中一些也列在参考书目中。

## 致谢

FreeBSD 代表了来自世界各地数百甚至数千人的累积工作，他们付出了无数小时才促成此发行版。有关 FreeBSD 开发者和贡献者的完整列表，请参阅 FreeBSD 网站或其镜像上的[“FreeBSD 贡献者”](https://www.freebsd.org/contributors/)。

还要特别感谢世界各地的成千上万 FreeBSD 用户和测试者，没有他们，此发行版根本无法实现。
