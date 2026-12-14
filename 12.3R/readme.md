# FreeBSD 12.3-RELEASE 自述文件

## 摘要

本文档简要介绍 FreeBSD 12.3-RELEASE。内容包括如何获取 FreeBSD、联系 FreeBSD 项目的各种途径，以及其他信息来源的指引。

## 引言

本发行版是 FreeBSD 12.3-RELEASE，即 12-STABLE 分支上的最新版本。

## 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，运行于 AMD64 和 Intel EM64T 架构的 PC 硬件（amd64）、Intel、AMD、Cyrix 或 NexGen x86 架构的 PC 硬件（i386）以及 UltraSPARC 机器（sparc64）。ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发中。FreeBSD 兼容多种外设和配置，可用于从软件开发、游戏到互联网服务提供的各类场景。

本版本 FreeBSD 包含运行此类系统所需的全部内容，包括内核和基本系统中所有实用程序的完整源代码。安装源代码发行版后，可通过一条命令从零开始重新编译整个系统，非常适合学生、研究人员或希望了解系统运作原理的用户。

FreeBSD 还提供大量第三方移植软件（Ports），便于获取和安装各类经典 UNIX 实用程序。每个 Port 由一组脚本组成，通过一条命令即可获取、配置、编译并安装软件。大量 Port，涵盖编辑器、编程语言、图形应用等，使 FreeBSD 成为功能强大且全面的操作环境，远超许多商业 UNIX 版本所提供的内容。多数 Port 还提供预编译的软件包，可通过安装程序快速安装。

## 目标受众

本发行版主要面向早期采用者，以及希望参与 FreeBSD 持续开发的其他用户。尽管 FreeBSD 开发团队尽力确保每个发行版都能按宣传正常工作，但 12-STABLE 在很大程度上仍处于开发过程中。

使用本发行版的基本要求是熟悉 FreeBSD 技术，并了解 FreeBSD 12-STABLE 的持续开发过程（相关讨论见 freebsd-current 邮件列表）。

对于更希望将 FreeBSD 用于实际业务、而非试验 FreeBSD 新技术的用户，正式发行版（如 12.2-RELEASE）通常更合适。发行版会经过一段测试和质量保证检查，以确保高可靠性和稳定性。

本发行版主要面向早期采用者，以及希望参与 FreeBSD 持续开发的其他用户。尽管 FreeBSD 开发团队尽力确保每个发行版都能按宣传正常工作，但 12-STABLE 在很大程度上仍处于开发过程中。

使用本发行版的基本要求是熟悉 FreeBSD 技术，并了解 FreeBSD 12-STABLE 的持续开发过程（相关讨论见 freebsd-current 邮件列表）。

对于更希望将 FreeBSD 用于实际业务、而非试验 FreeBSD 新技术的用户，正式发行版（如 12.2-RELEASE）通常更合适。发行版会经过一段测试和质量保证检查，以确保高可靠性和稳定性。

本版本 FreeBSD 适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍主要用于获取完整 FreeBSD 发行版的方式，而非更新现有安装。

### CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家出版商订购 CDROM 或 DVD。这通常是新安装时获取 FreeBSD 最便捷的方式，因为它提供了一种在必要时快速重装系统的便利方法。部分发行版包含 FreeBSD Ports 中的一些可选预编译软件包，或其他附加材料。

项目已知的 CDROM 和 DVD 出版商列表见手册的[获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/mirrors/)附录。

### FTP

可使用 FTP 从 **ftp://ftp.FreeBSD.org/**（FreeBSD 官方发行站点）或其任何镜像站点获取 FreeBSD 及其全部可选软件包。

镜像 FreeBSD 的站点列表见手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/mirrors/#ftp)一节。强烈建议从网络距离较近的镜像下载发行版。

始终欢迎增加新的镜像站点。如需了解成为官方镜像站点的更多信息，请联系 `<freebsd-admin@FreeBSD.org>`。镜像站点的实用信息也可参阅[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/)文章。

镜像站点通常包含用于创建 FreeBSD 发行版 CDROM 的 ISO 镜像，通常还包含软盘镜像（适用于支持的平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有一般问题或技术支持需求，请发送邮件至 freebsd-questions 邮件列表。

如果你跟踪 12-STABLE 分支的开发工作，必须加入 freebsd-current 邮件列表，以及时了解可能影响系统使用和维护方式的开发动态和变更。

FreeBSD 项目主要由志愿者推动，始终欢迎愿意提供帮助的人手加入——待实现的改进需求远超现有时间所能完成的数量。如需就技术问题联系开发者或提供帮助，请发送邮件至 freebsd-hackers 邮件列表。

请注意，这些邮件列表可能有较大的邮件流量。如果你的邮件访问速度较慢或费用较高，或只关注重大 FreeBSD 事件，订阅 freebsd-announce 邮件列表可能更合适。

所有邮件列表均可由任何希望加入的人自由订阅。请访问 [FreeBSD Mailman 信息页面](https://www.freebsd.org/mailman/listinfo)。该页面提供关于加入各邮件列表、访问归档等的更多信息。此外还有许多面向特定兴趣小组、此处未提及的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表](https://www.freebsd.org/support/#mailing-list)部分获取。

> **重要**
>
> 请勿向邮件列表发送订阅请求。请使用 Mailman 界面。

### 提交问题报告

欢迎提出建议、提交缺陷报告和贡献代码。如发现任何问题，请不要犹豫，及时报告。附带修复的缺陷报告当然更受欢迎。

在具有互联网连接的机器上提交缺陷报告的首选方式是使用 Bugzilla 缺陷跟踪器。以此方式提交的问题报告（PR）将被归档并跟踪其处理进度；FreeBSD 开发者将尽最大努力尽快响应所有报告的缺陷。FreeBSD 网站上提供[所有活跃 PR 的列表](https://bugs.freebsd.org/search/)；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 已弃用。

更多信息请参阅 FreeBSD 网站上的[《编写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含编写和提交有效问题报告的诸多实用建议。

## 延伸阅读

关于 FreeBSD 的信息来源众多；部分包含在本发行版中，部分可在网上或印刷版本中获取。

### 发行文档

另有若干文件提供关于本发行版的更具体信息。这些文件以多种格式提供。多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。部分发行版还可能包含其他格式，如便携文档格式（`.PDF`）。

- `README.TXT`：本文件，提供 FreeBSD 的概览以及获取发行版的简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 12.3-RELEASE 相对于上一版本（FreeBSD 12.3-RELEASE）的新增内容和变更。
- `HARDWARE.TXT`：硬件兼容列表，展示已测试并已知可与 FreeBSD 配合使用的设备。
- `ERRATA.TXT`：发行勘误。最新消息、发行后信息可在本文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前务必查阅本文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

在支持 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的平台（目前为 amd64、i386 和 sparc64）上，这些文档通常可在安装过程中通过文档菜单访问。系统安装完成后，可重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具再次访问此菜单。

> **注意**
>
> 要了解任何最新消息或发行后的问题，在安装任何发行版之前阅读其勘误文件极为重要。随各发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为本发行版的当前勘误查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases>（以及任何保持该位置最新镜像的站点）。

### 手册页

与几乎所有 UNIX 类操作系统一样，FreeBSD 包含一套联机手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org)访问。通常，手册页提供关于 FreeBSD 用户可用的不同命令和 API 的信息。

部分手册页旨在提供特定主题的信息。值得注意的例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

FreeBSD 项目维护的两个非常实用的 FreeBSD 相关信息集合是 FreeBSD 手册和 FreeBSD FAQ（常见问题解答文档）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/)或其镜像获取。如果安装 `doc` 发行版，可使用 Web 浏览器在本地阅读手册和 FAQ。特别地，手册包含 FreeBSD 安装的分步指南。

FreeBSD 项目维护的若干在线书籍和文章涵盖更专门的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从邮件列表的有效使用，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考文献](https://docs.freebsd.org/en/books/handbook/bibliography/)中找到。由于 FreeBSD 深厚的 UNIX 血统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中部分也列于参考文献中。

## 致谢

FreeBSD 是世界各地数百甚至数千人累计工作的成果，他们投入了无数时间来完成本发行版。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任何镜像上的[“FreeBSD 贡献者”](https://docs.freebsd.org/en/articles/contributors/)。

同时特别感谢全世界数以千计的 FreeBSD 用户和测试者，没有他们，本发行版根本无法实现。
