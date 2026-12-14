# FreeBSD 9.2-RELEASE 自述文件

## 摘要

本文简要介绍 FreeBSD 9.2-RELEASE。内容包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及其他信息来源的指引。

## 引言

本发行版是 FreeBSD 9.2-RELEASE 的快照，即 9.2-STABLE 分支上的最新节点。

## 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，运行于 AMD64 和 Intel EM64T 架构的 PC 硬件（amd64）、Intel、AMD、Cyrix 或 NexGen“x86”架构的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发中。FreeBSD 兼容多种外设和配置，可用于从软件开发、游戏到互联网服务提供的各类用途。

本 FreeBSD 发行版包含运行此类系统所需的全部内容，包括内核和基本系统中所有实用工具的完整源代码。安装源代码发行版后，只需一条命令就能从头重新编译整个系统，因此对学生、研究人员或单纯想了解系统如何运作的用户来说非常理想。

本项目还提供大量第三方移植软件（“Ports 集合”），便于获取和安装所有你喜爱的传统 UNIX 实用工具。每个“Port”由一组脚本组成，用于获取、配置、构建和安装某个软件，只需一条命令即可完成。超过 24,000 个 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为功能强大且全面的操作环境，远超许多商业版 UNIX 所提供的内容。大多数 Port 还提供预编译的“软件包”，可从安装程序快速安装。

## 目标受众

本快照主要面向早期采用者以及其他希望参与 FreeBSD 持续开发的用户。虽然 FreeBSD 开发团队尽力确保每个快照都按宣传运行，但 9.2-STABLE 在很大程度上仍在开发中。

使用本快照的基本要求是具备 FreeBSD 技术能力，并了解 FreeBSD 9.2-STABLE 的持续开发流程（如 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)中所讨论）。

对于更倾向于将 FreeBSD 用于业务而非尝试 FreeBSD 新技术的用户，正式发行版（如 9.1-RELEASE）通常更为合适。发行版经过一段时间的测试和质量保证检查，以确保高可靠性和稳定性。

## 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍主要用于获取完整 FreeBSD 发行版、而非更新现有安装的方式。

## CDROM 和 DVD

FreeBSD 发行版可从多家出版商订购 CDROM 或 DVD。这通常是新安装时获取 FreeBSD 最便捷的方式，因为它提供了一种在必要时快速重装系统的便利方法。部分发行版还包含 FreeBSD Ports 集合中的一些可选预编译“软件包”，或其他附加材料。

项目已知的 CDROM 和 DVD 出版商列表见手册的[“获取 FreeBSD”](https://docs.freebsd.org/en/books/handbook/#mirrors)附录。

## FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（FreeBSD 官方发行站点）或其任何“镜像站点”获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的站点列表见手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp)一节。强烈建议选择一个（网络意义上）较近的镜像站点下载发行版。

始终欢迎新增镜像站点。如需了解成为官方镜像站点的详细信息，请联系 <freebsd-admin@FreeBSD.org>。你也可在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/)一文中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相应平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 联系 FreeBSD 项目

## 电子邮件和邮件列表

如有任何问题或一般技术支持需求，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你跟踪 9.2-STABLE 的开发进展，则*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响系统使用和维护方式的最新开发动态与变更。

FreeBSD 项目主要由志愿者推动，始终欢迎愿意施以援手的人加入——待实现的改进需求早已远超现有时间所能完成的数量。如需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*非常*大。如果你的邮件访问速度较慢或费用较高，或仅关注 FreeBSD 的重大事件，订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)可能更为合适。

所有邮件列表均可由任何有意者自由加入。请访问 [FreeBSD Mailman 信息页](http://www.FreeBSD.org/mailman/listinfo)。那里有加入各列表、访问存档等更多信息。此外还有许多面向特殊兴趣小组、未在此列出的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/#mailing-list)获取。

## 重要：

请*不要*向邮件列表发送要求订阅的邮件，应改用 Mailman 界面。

## 提交问题报告

建议、缺陷报告和代码贡献始终受到重视——如发现任何问题，请勿犹豫，及时报告。附带修复的缺陷报告当然更受欢迎。

在具有互联网邮件连接的机器上，提交缺陷报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以此方式提交的“问题报告”（PR）将被归档并跟踪其进展；FreeBSD 开发者会尽快响应所有报告的缺陷。[所有活跃 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上查阅；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，应易于移植到非 FreeBSD 系统。强烈推荐使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交缺陷报告，可尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息，请参阅 FreeBSD 网站上的[《撰写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含撰写和提交有效问题报告的诸多实用提示。

## 延伸阅读

关于 FreeBSD 的信息来源众多；部分包含在本发行版中，部分可在线获取或以印刷版本获取。

## 发行文档

另有若干文件提供关于本快照发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。部分发行版还可能包含其他格式，如便携文档格式（`.PDF`）。

* `README.TXT`：本文件，提供 FreeBSD 的一些概况以及获取发行版的简要说明。
* `RELNOTES.TXT`：发行说明，展示 FreeBSD 9.2-RELEASE 与前一版本（FreeBSD 9.1-RELEASE）相比新增和不同之处。
* `HARDWARE.TXT`：硬件兼容列表，展示经 FreeBSD 测试并已知可正常工作的设备。
* `ERRATA.TXT`：发行勘误。发布后期及发布后的信息可在此文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前，务必查阅此文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

## 注意：

在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发行后的问题。随各发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <http://www.FreeBSD.org/releases/>（以及任何保持该位置最新镜像的站点）。

## 手册页

与几乎所有 UNIX 类操作系统一样，FreeBSD 附带一组在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供 FreeBSD 用户可用的各类命令和 API 的信息。

部分手册页专门介绍特定主题。值得注意的例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

## 书籍和文章

FreeBSD 项目维护的两套极其实用的 FreeBSD 相关信息是 FreeBSD Handbook（手册）和 FreeBSD FAQ（常见问题解答文档）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/en)或其镜像获取。如果安装了 `doc` 发行集，可用网页浏览器在本地阅读手册和 FAQ。特别要注意，手册包含逐步安装 FreeBSD 的指南。

FreeBSD 项目还维护了许多涵盖更专业化 FreeBSD 主题的在线书籍和文章。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双系统启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行集获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考文献](https://docs.freebsd.org/en/books/handbook/#bibliography)中找到。由于 FreeBSD 深厚的 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中部分也列于参考文献中。

## 致谢

FreeBSD 是世界各地数以百计甚至千计的个人累计工作的成果，他们投入了无数小时来完成本快照。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任一镜像上的[《FreeBSD 贡献者》](https://docs.freebsd.org/en/articles/contributors/)。

同时，特别感谢全球数以千计的 FreeBSD 用户和测试者，没有他们，本快照将无法实现。
