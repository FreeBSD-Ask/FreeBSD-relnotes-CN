# FreeBSD 10.3-RELEASE 自述文件

## 摘要

本文档简要介绍 FreeBSD 10.3-RELEASE，包含如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 目录

- [引言](https://www.freebsd.org/releases/10.3R/readme.html#intro)
  - [关于 FreeBSD](https://www.freebsd.org/releases/10.3R/readme.html#about)
  - [目标读者](https://www.freebsd.org/releases/10.3R/readme.html#audience)
- [获取 FreeBSD](https://www.freebsd.org/releases/10.3R/readme.html#obtain)
  - [CDROM 和 DVD](https://www.freebsd.org/releases/10.3R/readme.html#cdromdvd)
  - [FTP](https://www.freebsd.org/releases/10.3R/readme.html#ftp)
- [联系 FreeBSD 项目](https://www.freebsd.org/releases/10.3R/readme.html#contacting)
  - [电子邮件和邮件列表](https://www.freebsd.org/releases/10.3R/readme.html#emailmailinglists)
  - [提交问题报告](https://www.freebsd.org/releases/10.3R/readme.html#pr)
- [进一步阅读](https://www.freebsd.org/releases/10.3R/readme.html#seealso)
  - [发行文档](https://www.freebsd.org/releases/10.3R/readme.html#release-docs)
  - [手册页](https://www.freebsd.org/releases/10.3R/readme.html#manpages)
  - [书籍和文章](https://www.freebsd.org/releases/10.3R/readme.html#booksarticles)
- [致谢](https://www.freebsd.org/releases/10.3R/readme.html#acknowledgements)

## 引言

本发行版是 FreeBSD 10.3-RELEASE 的快照，即 10.3-STABLE 分支上的最新时间点。

## 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，支持基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98），以及 UltraSPARC 机器（sparc64）。面向 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发中。FreeBSD 可配合多种外设和配置使用，适用于从软件开发到游戏再到互联网服务提供的各种用途。

本发行版包含运行此类系统所需的一切，包括内核和基本发行版中所有工具的完整源代码。安装源码发行版后，你只需一条命令即可从头重新编译整个系统，因此非常适合学生、研究人员，或只想了解系统运作方式的用户。

此外还提供大量第三方移植软件（“Ports 集合”），便于为 FreeBSD 获取并安装你喜爱的各种传统 UNIX 工具。每个“Port”由一组脚本组成，用一条命令即可完成某款软件的获取、配置、构建和安装。超过 24,000 个 Port，涵盖编辑器、编程语言和图形应用，使 FreeBSD 成为强大而全面的操作环境，远超许多商业 UNIX 版本所提供的内容。大多数 Port 也以预编译“软件包”的形式提供，可通过安装程序快速安装。

## 目标读者

本快照主要面向早期采用者以及其他希望参与 FreeBSD 持续开发的用户。虽然 FreeBSD 开发团队尽力确保每个快照都如宣传般工作，但 10.3-STABLE 在很大程度上仍是进行中的工作。

使用本快照的基本要求是具备 FreeBSD 技术能力，并了解 FreeBSD 10.3-STABLE 的持续开发过程（如 [FreeBSD-STABLE 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-stable)中所讨论的）。

对于那些更希望将 FreeBSD 用于业务而非试验 FreeBSD 新技术的用户，正式发行版（如 10.1-RELEASE）往往更合适。发行版会经过一段时间的测试和质量保证检查，以确保高可靠性和稳定性。

## 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而非更新现有安装。

### CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。对于新安装而言，这通常是最方便的 FreeBSD 获取方式，因为必要时可方便地快速重装系统。部分发行版还包含 FreeBSD Ports 中一些可选的预编译“软件包”或其他附加材料。

已知的 CDROM 和 DVD 出版商列表见 Handbook 的[获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/#mirrors) 附录。

### FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（FreeBSD 官方发行站点）或其任何“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的站点列表见 Handbook 的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp)一节。强烈建议寻找一个（从网络角度）较近的镜像站点来下载发行版。

我们始终欢迎更多镜像站点。有关成为官方镜像站点的详情，请联系 `<freebsd-admin@FreeBSD.org>`。你还可以在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相关平台），以及通过网络安装所需的文件。最后，镜像站点通常包含最新发行版的一组软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你正在跟踪 10.3-STABLE 的开发工作，**必须**加入 [FreeBSD-STABLE 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-stable)，以便及时了解可能影响你使用和维护系统的最新开发和变更。

FreeBSD 项目主要由志愿者推动，始终乐于接受额外的帮助——需要实现的改进远超现有时间所能完成的数量。若需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**非常大**。如果你的邮件访问缓慢或费用高昂，或者只关心 FreeBSD 重大事件，不妨改订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)。

所有邮件列表均可自由加入。请访问 [FreeBSD Mailman 信息页](https://lists.freebsd.org/mailman/listinfo)。该页面提供有关加入各种列表、访问存档等的更多信息。还有许多面向特殊兴趣小组的邮件列表未在此提及；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/#mailing-list)获取。

> **重要**
>
> **不要**向邮件列表发邮件请求订阅，请改用 Mailman 界面。

### 提交问题报告

我们始终重视建议、缺陷报告和代码贡献——请随时报告你发现的任何问题。附有修复补丁的缺陷报告当然更受欢迎。

在有互联网连接的机器上提交缺陷报告的首选方法是使用 Bugzilla 缺陷跟踪器。以这种方式提交的“问题报告”（PR）将被归档并跟踪进度；FreeBSD 开发者将尽力尽快回复所有报告的缺陷。FreeBSD 网站上提供[所有活跃 PR 的列表](https://bugs.FreeBSD.org/search/)；该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 已弃用。

更多信息请参阅 FreeBSD 网站上的[“编写 FreeBSD 问题报告”](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含许多有关撰写和提交有效问题报告的实用提示。

## 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，有些可在线获取或购买印刷版。

### 发行文档

本发行版还提供若干更具体的文档，格式各异。大多数发行版同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本，部分发行版还可能包含可移植文档格式（`.PDF`）等其他格式。

- `README.TXT`：本文件，介绍 FreeBSD 的一些一般信息以及获取发行版的简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 10.0-RELEASE 相较上一发行版（FreeBSD 9.2-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，列出经测试已知可正常工作的设备。
- `ERRATA.TXT`：发行勘误。后期发布的消息可在本文件中找到，主要适用于发行版（而非快照）。安装 FreeBSD 发行版前务必查阅此文件，因为它包含自发行版创建以来已发现并修复的问题的最新信息。

对于支持 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的平台（目前为 amd64、i386、ia64、pc98 和 sparc64），这些文档通常可在安装期间通过文档菜单获取。系统安装完成后，可重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具再次访问该菜单。

> **注意**
>
> 安装任何发行版前，务必阅读其勘误，以了解任何“最新消息”或发行后问题。每个发行版随附的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>（以及所有保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org/)访问。一般而言，手册页提供 FreeBSD 用户可用的各种命令和 API 的信息。

某些手册页针对特定主题编写。值得一提的例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全介绍）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

由 FreeBSD 项目维护、极有用的两个 FreeBSD 信息集合是 FreeBSD Handbook 和 FreeBSD FAQ（常见问题解答）。[Handbook](https://docs.freebsd.org/en/books/handbook/) 和 [FAQ](https://docs.freebsd.org/en/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/)或其镜像获取。若安装 `doc` 发行版，可用 Web 浏览器在本地阅读 Handbook 和 FAQ。特别提示，Handbook 包含逐步安装 FreeBSD 的指南。

还有许多由 FreeBSD 项目维护的在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料范围广泛，从有效使用邮件列表，到与其他操作系统双启动 FreeBSD，再到新提交者的准则。与 Handbook 和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版获取。

其他关于 FreeBSD 的书籍和文档列表见 FreeBSD Handbook 的[参考书目](https://docs.freebsd.org/en/books/handbook/#bibliography)。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统撰写的文章和书籍同样适用，其中一些也列在参考书目中。

## 致谢

FreeBSD 代表了来自世界各地数百甚至数千人无数小时工作的累积成果，他们共同促成了本发行版。完整的 FreeBSD 开发者与贡献者列表，请参阅 FreeBSD 网站或其镜像上的[“FreeBSD 贡献者”](https://www.freebsd.org/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，本发行版根本无法实现。
