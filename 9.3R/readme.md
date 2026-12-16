# FreeBSD 9.3-RELEASE 自述文件

## 摘要

本文档简要介绍 FreeBSD 9.3-RELEASE。内容包括如何获取 FreeBSD、联系 FreeBSD 项目的各种途径，以及其他信息来源的指引。

## 目录

- [引言](#引言)
- [获取 FreeBSD](#获取-freebsd)
- [联系 FreeBSD 项目](#联系-freebsd-项目)
- [延伸阅读](#延伸阅读)
- [致谢](#致谢)

## 引言

本发行版是 FreeBSD 9.3-RELEASE，即 9.3-STABLE 分支上的最新版本。

## 关于 FreeBSD

FreeBSD 是基于 4.4 BSD Lite 的操作系统，运行于 AMD64 和 Intel EM64T 架构的 PC 硬件（amd64）、Intel、AMD、Cyrix 或 NexGen “x86” 架构的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC 机器（sparc64）。目前也在开发 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本。FreeBSD 兼容多种外设和配置，可用于软件开发、游戏、互联网服务提供等各类场景。

本版本 FreeBSD 包含运行此类系统所需的全部内容，包括内核和基本系统中所有实用程序的完整源代码。安装源代码发行版后，可通过一条命令从零开始重新编译整个系统，非常适合学生、研究人员或希望了解系统运作原理的用户。

FreeBSD 还提供大量第三方移植软件（“Ports Collection”），便于获取和安装各类经典 UNIX 实用程序。每个 Port 由一组脚本组成，通过一条命令即可获取、配置、编译并安装软件。超过 24,000 个 Port，涵盖编辑器、编程语言、图形应用等，使 FreeBSD 成为功能强大且全面的操作环境，远超许多商业版 UNIX 所提供的内容。多数 Port 还提供预编译的“软件包”，可从安装程序快速安装。

## 目标受众

本版本 FreeBSD 适合所有用户。经过测试和质量保证阶段，确保了最高的可靠性和稳定性。

## 获取 FreeBSD

可通过多种方式获取 FreeBSD。本节着重介绍那些主要用于获取完整 FreeBSD 发行版、而非更新现有安装的方式。

## CDROM 和 DVD

FreeBSD 发行版可从多家发行商订购 CDROM 或 DVD。对于全新安装，这通常是最便捷的获取方式，因为必要时可方便地快速重装系统。部分发行版还包含 FreeBSD Ports Collection 中的一些可选预编译“软件包”或其他额外材料。

项目已知的 CDROM 和 DVD 发行商列表见 FreeBSD 手册的 [“获取 FreeBSD”](https://docs.freebsd.org/en/books/handbook/#mirrors) 附录。

## FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（FreeBSD 官方发行站点）或其任一“镜像站点”获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的站点列表见 FreeBSD 手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/#mirrors-ftp) 一节。强烈建议选择一个（网络意义上）较近的镜像站点下载发行版。

始终欢迎新增镜像站点。如需了解成为官方镜像站点的详细信息，请联系 <freebsd-admin@FreeBSD.org>。你也可在 [镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于相应平台），以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 联系 FreeBSD 项目

## 电子邮件和邮件列表

如有任何问题或一般技术支持需求，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你跟踪 9.3-STABLE 的开发进展，则 *必须* 加入 [FreeBSD-STABLE 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-stable)，以及时了解可能影响系统使用和维护方式的最新开发动态与变更。

FreeBSD 项目主要由志愿者推动，始终欢迎有意协助的人士加入——待实现的改进需求早已远超现有时间所能完成的数量。如需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能 *非常* 大。如果你的邮件访问速度较慢或费用较高，或仅关注 FreeBSD 的重大事件，订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce) 可能更合适。

所有邮件列表均可由任何有意者自由加入。请访问 [FreeBSD Mailman 信息页](http://lists.FreeBSD.org/mailman/listinfo/)。那里有加入各列表、访问存档等更多信息。此外还有许多面向特殊兴趣小组、未在此列出的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的 [邮件列表部分](https://www.freebsd.org/support/#mailing-list) 获取。

## 重要：

请 *不要* 向邮件列表发送要求订阅的邮件，应改用 Mailman 界面。

## 提交问题报告

建议、缺陷报告和代码贡献始终受到重视——如发现任何问题，请勿犹豫，及时报告。附带修复的缺陷报告当然更受欢迎。

在有互联网邮件连接的机器上，提交缺陷报告的方式是使用 [Bugzilla 网页界面](https://bugs.freebsd.org/submit/)。“问题报告”（PR）以此方式提交后将被归档并跟踪其进展；FreeBSD 开发者会尽快响应所有报告的缺陷。还提供 [所有活跃 PR 的搜索界面](https://bugs.freebsd.org/search/)；该列表有助于了解其他用户遇到的潜在问题。

注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 是一个占位 shell 脚本，会提示使用 Bugzilla 界面。

更多信息请参阅 FreeBSD 网站上的 [《编写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含编写和提交有效问题报告的诸多实用建议。

## 延伸阅读

关于 FreeBSD 的信息来源众多；部分包含在本发行版中，部分可在网上或印刷版本中获取。

## 发行文档

另有若干文件提供关于本发行版的更具体信息。这些文件以多种格式提供。多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。部分发行版还可能包含其他格式，如便携文档格式（`.PDF`）。

* `README.TXT`：本文件，提供 FreeBSD 的概览以及获取发行版的简要说明。
* `RELNOTES.TXT`：发行说明，展示 FreeBSD 9.3-RELEASE 相对于上一版本（FreeBSD 9.2-RELEASE）的新增内容和变更。
* `HARDWARE.TXT`：硬件兼容列表，展示已测试并确认可用的设备。
* `ERRATA.TXT`：发行勘误。发行后期的最新信息可在此文件中找到，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版前，务必查阅此文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

## 注意：

在安装任何发行版前阅读其勘误极为重要，以了解任何“最新消息”或发行后的问题。随各发行版附带的勘误文件（通常就在本文件旁）按定义已过时，但互联网上保留有持续更新的副本，应将其视为本版本的“当前勘误”。这些勘误副本位于 `FreeBSD 发行版页面`（以及任何保持该位置最新镜像的站点）。

## 手册页

与几乎所有 UNIX 类操作系统一样，FreeBSD 附带一组在线手册页，可通过 **man(1)** 命令或 FreeBSD 网站上的 [超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi) 访问。一般而言，手册页提供 FreeBSD 用户可用的各类命令和 API 的信息。

部分手册页专门介绍特定主题。典型示例包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

## 书籍和文章

FreeBSD 项目维护的两套极其实用的 FreeBSD 相关信息是 FreeBSD Handbook 和 FreeBSD FAQ（常见问题解答文档）。[手册](https://docs.freebsd.org/en/books/handbook/) 和 [FAQ](https://docs.freebsd.org/en/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/en) 或其镜像获取。如果安装了 `doc` 发行集，可用网页浏览器在本地阅读手册和 FAQ。特别要注意，手册包含逐步安装 FreeBSD 的指南。

FreeBSD 项目还维护了许多涵盖更专业化 FreeBSD 主题的在线书籍和文章。这些材料涉及广泛主题，从邮件列表的有效使用，到 FreeBSD 与其他操作系统的双系统启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行集获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的 [参考书目](https://docs.freebsd.org/en/books/handbook/#bibliography) 中找到。由于 FreeBSD 深植于 UNIX 传统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中部分也列于参考书目中。

## 致谢

FreeBSD 是世界各地数以百计甚至千计的个人累计工作的成果，他们投入了无数小时来完成本发行版。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任一镜像上的 [《FreeBSD 贡献者》](https://docs.freebsd.org/en/articles/contributors/)。

同时，特别感谢全球数以千计的 FreeBSD 用户和测试者，没有他们，本发行版将无法实现。
