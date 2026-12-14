# FreeBSD 10.0-RELEASE 自述文件

## 摘要

本文简要介绍 FreeBSD 10.0-RELEASE，包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 目录

- [引言](#引言)
  - [关于 FreeBSD](#关于-freebsd)
  - [目标受众](#目标受众)
- [获取 FreeBSD](#获取-freebsd)
  - [CDROM 和 DVD](#cdrom-和-dvd)
  - [FTP](#ftp)
- [联系 FreeBSD 项目](#联系-freebsd-项目)
  - [电子邮件和邮件列表](#电子邮件和邮件列表)
  - [提交问题报告](#提交问题报告)
- [进一步阅读](#进一步阅读)
  - [发行文档](#发行文档)
  - [手册页](#手册页)
  - [书籍和文章](#书籍和文章)
- [致谢](#致谢)

## 引言

本发行版是 FreeBSD 10.0-RELEASE 的一个发行版本，位于 10.0-STABLE 分支的最新位置。

## 关于 FreeBSD

FreeBSD 是基于 4.4 BSD Lite 的操作系统，适用于基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。针对 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发之中。FreeBSD 可配合各种各样的外设和配置工作，可用于从软件开发、游戏到互联网服务提供等一切用途。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核的完整源代码以及基本发行版中的所有工具。安装源代码发行版后，你可以真正用一条命令从零重新编译整个系统，这使其非常适合学生、研究人员，或只是想了解其工作原理的用户。

此外还提供大量第三方移植软件（“Ports 合集”），以便轻松获取并安装你喜爱的各种传统 UNIX 工具。每个“Port”都由一组脚本组成，用一条命令即可获取、配置、构建并安装某个软件。从编辑器到编程语言再到图形应用，超过 24,000 个 Port 使 FreeBSD 成为强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可从安装程序中快速安装。

## 目标受众

本 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而非更新现有安装。

### CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家发行商处订购 CDROM 或 DVD。这往往是新安装获取 FreeBSD 最便捷的方式，因为它在需要时可方便地快速重装系统。某些发行版还包含 FreeBSD Ports 合集中的一些可选预编译“软件包”或其他附加材料。

项目已知的 CDROM 和 DVD 发行商列表，见手册中的[获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/#mirrors) 附录。

### FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（官方 FreeBSD 发行站点）或其任何“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp)一节中找到。强烈建议找一个（从网络角度看）较近的镜像站点来下载发行版。

始终欢迎额外的镜像站点。有关成为官方镜像站点的更多详情，请联系 `<freebsd-admin@FreeBSD.org>`。镜像站点还可在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/) 一文中找到有用信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像，通常也包含软盘镜像（适用于相应平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一套软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何问题或一般技术支持方面的事项，请发邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 10.0-STABLE 的开发工作，则*必须*加入 [FreeBSD-STABLE 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-stable)，以便及时了解可能影响你使用和维护系统方式的近期开发与变更。

作为一个主要由志愿者推动的项目，FreeBSD 项目总是乐于有更多人愿意帮忙，毕竟期望的改进远多于实现它们的时间。如需就技术问题联系开发者，或提供帮助，请发邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*相当*大。如果你的邮件访问较慢或费用较高，或只关心 FreeBSD 的重大事件，订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)可能更合适。

所有邮件列表都可由任何愿意的人自由加入。请访问 [FreeBSD Mailman 信息页面](https://lists.freebsd.org/mailman/listinfo)。它将为你提供加入各邮件列表、访问存档等更多信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/#mailing-list)获取更多信息。

> **重要**
>
> *重要：* 请*不要*向邮件列表发送请求订阅的邮件，而应使用 Mailman 界面。

### 提交问题报告

建议、缺陷报告和代码贡献始终受到重视，请不必犹豫，报告你发现的任何问题。当然，附带修复补丁的缺陷报告更受欢迎。

在具备互联网邮件连接能力的机器上提交缺陷报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪进度；FreeBSD 开发者会尽力尽快回复所有报告的缺陷。FreeBSD 网站上提供[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)，该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，即便移到非 FreeBSD 系统上也应很容易。强烈建议使用此接口。如果由于某种原因无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交缺陷报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上提供的[《如何编写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含许多关于编写和提交有效问题报告的有用提示。

## 进一步阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，有些则在线或印刷版提供。

### 发行文档

还有许多其他文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版都会包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）两种形式。某些发行版还可能包含其他格式，如便携式文档格式（`.PDF`）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一些一般信息以及获取发行版的一些简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 10.0-RELEASE 与上一发行版（FreeBSD 9.2-RELEASE）相比的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，展示已用 FreeBSD 测试并已知可正常工作的设备。
- `ERRATA.TXT`：发行勘误。最新的发行后信息可在本文件中找到，它主要适用于发行版（而非快照）。安装 FreeBSD 发行版前务必查阅本文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

在支持 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的平台（目前为 amd64、i386、ia64、pc98 和 sparc64）上，这些文档通常可在安装期间通过文档菜单获取。系统安装完成后，你可以通过重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具再次访问此菜单。

> **注意**
>
> *注意*：安装任何发行版前，务必阅读其勘误，以了解任何“最新消息”或发行后问题。每个发行版随附的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误的其他副本位于 <https://www.freebsd.org/releases/>（以及所有保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org/cgi/man.cgi)访问。一般来说，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是就特定主题编写的。此类手册页的显著例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

由 FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息合集是 FreeBSD 手册和 FreeBSD 常见问题解答（FAQ）文档。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/)或其镜像获取。如果安装了 `doc` 发行版集，你可以使用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册包含安装 FreeBSD 的分步指南。

FreeBSD 项目还维护许多涵盖更专门 FreeBSD 相关主题的在线书籍和文章。这些材料涵盖广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的准则。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集获取。

关于 FreeBSD 的其他书籍和文档列表，可在 FreeBSD 手册的[参考文献](https://docs.freebsd.org/en/books/handbook/#bibliography)中找到。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍也同样适用，其中一些也列在参考文献中。

## 致谢

FreeBSD 代表着来自世界各地数百甚至数千名个人累积的工作成果，他们花费了无数小时才促成这一发行版。FreeBSD 开发者和贡献者的完整列表，请参阅 FreeBSD 网站或其任何镜像上的[《FreeBSD 贡献者》](https://docs.freebsd.org/en/articles/contributors/)。

同样特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能实现。
