# FreeBSD 10.0-RELEASE 自述文件

## 摘要

本文简要介绍 FreeBSD 10.0-RELEASE，内容包括如何获取 FreeBSD、联系 FreeBSD 项目的各种方式，以及其他信息来源的指引。

## 目录

- [引言](#引言)
- [获取 FreeBSD](#获取-freebsd)
- [联系 FreeBSD 项目](#联系-freebsd-项目)
- [进一步阅读](#进一步阅读)
- [致谢](#致谢)

## 引言

本发行版是 FreeBSD 10.0-RELEASE，即 10.0-STABLE 分支上的最新版本。

## 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，运行于基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。面向 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发中。FreeBSD 兼容多种外设和配置，可用于从软件开发、游戏到互联网服务提供等各类场景。

本发行版包含运行此类系统所需的全部内容，包括内核及基本发行版中所有实用程序的完整源代码。安装源代码发行版后，你只需一条命令即可从零开始重新编译整个系统，因此非常适合学生、研究人员，或只想了解系统运作原理的用户。

FreeBSD 还提供大量第三方移植软件（“Ports Collection”），便于为 FreeBSD 获取并安装你喜爱的各种传统 UNIX 实用程序。每个 Port 由一组脚本组成，通过一条命令即可完成某款软件的获取、配置、编译和安装。从编辑器到编程语言再到图形应用，超过 24,000 个 Port 使 FreeBSD 成为功能强大且全面的操作环境，远超许多商业版 UNIX 所提供的内容。多数 Port 还以预编译“软件包”的形式提供，可通过安装程序快速安装。

## 目标受众

本发行版适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 获取 FreeBSD

获取 FreeBSD 的方式多种多样。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而非更新现有安装。

### CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。对于全新安装而言，这通常是最方便的 FreeBSD 获取方式，因为必要时可以方便地快速重装系统。部分发行版还包含 FreeBSD Ports Collection 中一些可选的预编译“软件包”或其他附加材料。

已知的 CDROM 和 DVD 出版商列表见 FreeBSD 手册的[获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/#mirrors)附录。

### FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（FreeBSD 官方发行站点）或其任何“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的站点列表见 FreeBSD 手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp)一节。强烈建议选择一个（从网络角度看）较近的镜像站点来下载发行版。

我们始终欢迎更多镜像站点。有关成为官方镜像站点的详情，请联系 `<freebsd-admin@FreeBSD.org>`。你还可以在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像，一般还包含软盘镜像（适用于相关平台）以及通过网络安装所需的文件。最后，镜像站点通常还提供最新发行版的一组软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何疑问或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你正在跟踪 10.0-STABLE 的开发工作，**必须**加入 [FreeBSD-STABLE 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-stable)，以便及时了解可能影响你使用和维护系统方式的最新开发动态和变更。

FreeBSD 项目主要由志愿者推动，始终乐于接受额外的帮助——待实现的改进需求远超现有时间所能完成的数量。若需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**非常大**。如果你的邮件访问速度较慢或费用较高，或者只关心 FreeBSD 的重大事件，不妨改订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)。

所有邮件列表均可自由加入。请访问 [FreeBSD Mailman 信息页](https://lists.freebsd.org/mailman/listinfo)。该页面提供有关加入各种列表、访问存档等的更多信息。还有许多面向特殊兴趣小组的邮件列表未在此提及；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/#mailing-list)获取。

> **重要**：
>
> **不要**向邮件列表发送请求订阅的邮件，而应使用 Mailman 界面。

### 提交问题报告

我们始终重视建议、缺陷报告和代码贡献——请随时报告你发现的任何问题。附带修复补丁的缺陷报告当然更受欢迎。

在具备互联网邮件连接的机器上，提交缺陷报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以此方式提交的“问题报告”（PR）将被归档并跟踪进度；FreeBSD 开发者会尽力尽快回复所有报告的缺陷。FreeBSD 网站上提供[所有活跃 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，即使迁移到非 FreeBSD 系统也应很容易。强烈建议使用此界面。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交缺陷报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上提供的[《编写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含许多有关撰写和提交有效问题报告的实用提示。

## 进一步阅读

关于 FreeBSD 的信息来源众多；有些随本发行版提供，有些可在线获取或购买印刷版。

### 发行文档

另有若干文件提供关于本发行版的更具体信息。这些文件以多种格式提供。多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。部分发行版还可能包含便携式文档格式（`.PDF`）等其他格式。

- `README.TXT`：本文件，提供 FreeBSD 的一些一般信息以及获取发行版的简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 10.0-RELEASE 相较于上一发行版（FreeBSD 9.2-RELEASE）的新增内容和差异。
- `HARDWARE.TXT`：硬件兼容列表，展示经测试并确认可在 FreeBSD 上正常工作的设备。
- `ERRATA.TXT`：发行勘误。发行后的最新信息可在本文件中找到，它主要适用于发行版（而非快照）。安装 FreeBSD 发行版前务必查阅此文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

对于支持 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的平台（目前为 amd64、i386、ia64、pc98 和 sparc64），这些文档通常可在安装期间通过文档菜单获取。系统安装完成后，可重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 实用程序再次访问该菜单。

> **注意**：
>
> 安装任何发行版前，务必阅读其勘误，以了解任何“最新消息”或发行后问题。每个发行版随附的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误的其他副本位于 <https://www.freebsd.org/releases/>（以及所有保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org/cgi/man.cgi)访问。一般而言，手册页提供 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页针对特定主题编写。此类手册页的显著例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

由 FreeBSD 项目维护、极有用的两个 FreeBSD 信息集合是 FreeBSD 手册和 FreeBSD FAQ（常见问题解答）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/)或其镜像获取。若安装 `doc` 发行版集，可用 Web 浏览器在本地阅读手册和 FAQ。特别提示，手册包含逐步安装 FreeBSD 的指南。

还有许多由 FreeBSD 项目维护的在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料范围广泛，从有效使用邮件列表，到与其他操作系统双启动 FreeBSD，再到新提交者的准则。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集获取。

其他关于 FreeBSD 的书籍和文档列表见 FreeBSD 手册的[参考书目](https://docs.freebsd.org/en/books/handbook/#bibliography)。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统撰写的文章和书籍同样适用，其中一些也列在参考书目中。

## 致谢

FreeBSD 代表着来自世界各地数百甚至数千名个人累积的工作成果，他们花费了无数小时才促成这一发行版。FreeBSD 开发者和贡献者的完整列表，请参阅 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](https://www.freebsd.org/contributors/)。

同样特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，本发行版根本不可能实现。
