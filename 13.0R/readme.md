# FreeBSD 13.0-RELEASE 自述文件

## 摘要

本文简要介绍 FreeBSD 13.0-RELEASE，包括如何获取 FreeBSD 的相关信息、联系 FreeBSD 项目的各种方式，以及指向其他信息来源的指引。

## 目录

- [引言](https://www.freebsd.org/releases/13.0R/readme.html#intro)
- [获取 FreeBSD](https://www.freebsd.org/releases/13.0R/readme.html#obtain)
- [联系 FreeBSD 项目](https://www.freebsd.org/releases/13.0R/readme.html#contacting)
- [延伸阅读](https://www.freebsd.org/releases/13.0R/readme.html#seealso)
- [致谢](https://www.freebsd.org/releases/13.0R/readme.html#acknowledgements)

## 引言

本发行版是 FreeBSD 13.0-RELEASE，即 13-STABLE 分支上的最新节点。

## 关于 FreeBSD

FreeBSD 是一款源自 4.4 BSD Lite2 的开源操作系统，适用于 64 位 x86 PC 硬件（amd64）、32 位 x86 PC 硬件（i386）、64 位 Arm ARMv8-A AArch64 系统（aarch64）、32 位 Arm ARMv6/7 系统（armv6/7）、PowerPC 系统（powerpc、powerpc64）、RISC-V（riscv64）系统和 MIPS 系统（mips、mips64）。FreeBSD 可搭配各种外设和配置使用，可用于从软件开发、游戏到互联网服务提供的各类场景。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核和基本发行版中所有实用工具的完整源代码。安装源代码发行版后，你确实可以用一条命令从头重新编译整个系统，这使其非常适合学生、研究人员，或只是想了解系统运作方式的用户。

本项目还提供大量第三方移植软件（Ports 集合），便于获取并安装你喜爱的各种传统 UNIX 实用工具。每个 Port 都包含一组脚本，用一条命令即可完成软件的获取、配置、构建和安装。数以万计的 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为功能强大且全面的操作环境，远超许多商业版 UNIX 所提供的功能。大多数 Port 也提供预编译的软件包，可通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具快速安装。

## 目标受众

本 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 获取 FreeBSD

FreeBSD 可通过多种方式获取。最便捷的方式是下载发行版镜像。最近发行版的镜像链接可在 FreeBSD 网站的[下载页面](https://www.freebsd.org/where/)找到。该页面包含关于不同类型可用镜像的信息，以及获取 FreeBSD 副本的其他方式。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [freebsd-questions](mailto:freebsd-questions@FreeBSD.org)。

如果你在跟进 13-STABLE 分支的开发工作，必须加入 [freebsd-stable](https://lists.freebsd.org/mailman/listinfo/freebsd-stable)，以便及时了解可能影响你使用和维护系统方式的近期开发和变更。

作为一个主要由志愿者推动的项目，FreeBSD 项目始终欢迎愿意伸出援手的人——期望实现的增强功能早已远超实现它们所需的时间。如需就技术问题联系开发者，或愿意提供帮助，请发送邮件至 [freebsd-hackers](mailto:freebsd-hackers@FreeBSD.org)。

请注意，这些邮件列表的流量可能相当大。如果你的邮件访问速度较慢或费用较高，或只关心 FreeBSD 的重大事件，订阅 [freebsd-announce](https://lists.freebsd.org/mailman/listinfo/freebsd-announce) 可能更合适。

所有邮件列表均可由任何有意愿的人自由加入。请访问 [FreeBSD Mailman 信息页面](https://www.freebsd.org/mailman/listinfo)。在那里可以了解加入各邮件列表、访问归档等更多信息。此外还有若干面向特殊兴趣小组、此处未提及的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](https://www.freebsd.org/support/#mailing-list)获取。

> **重要**：
>
> 不要向邮件列表发送要求订阅的邮件。请改用 Mailman 界面。

### 提交问题报告

建议、缺陷报告和代码贡献始终备受重视。发现任何问题都请不吝报告。附带修复的缺陷报告当然更受欢迎。

在有互联网连接的机器上，提交缺陷报告的首选方式是使用 [Bugzilla 缺陷跟踪器](https://bugs.freebsd.org)。以此方式提交的问题报告（PR）将被归档并跟踪处理进度；FreeBSD 开发者会尽力尽快响应所有已报告的缺陷。FreeBSD 网站上提供[所有活跃 PR 的列表](https://bugs.freebsd.org/search/)；借助该列表可以了解其他用户遇到的潜在问题。

更多信息请参阅 [编写 FreeBSD 问题报告](https://docs.freebsd.org/en/articles/problem-reports/)，该文档可在 FreeBSD 网站上找到，其中提供了许多关于编写和提交有效问题报告的实用提示。

## 延伸阅读

关于 FreeBSD 的信息来源很多；部分随本发行版提供，其他则可在线获取或购买印刷版本。

### 发行版文档

还有若干其他文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）两种版本。部分发行版还可能包含便携文档格式（`.PDF`）等其他格式。

* `README.TXT`：本文件，提供关于 FreeBSD 的一般信息以及获取发行版的简要说明。
* `RELNOTES.TXT`：发行说明，展示 FreeBSD 13.0-RELEASE 相对于前一发行版（FreeBSD 12.2-RELEASE）的新增和不同之处。
* `HARDWARE.TXT`：硬件兼容列表，展示已测试且已知可与 FreeBSD 正常工作的设备。
* `ERRATA.TXT`：发行版勘误。本文件包含发布后期及发布后的最新信息，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前务必查阅本文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

安装期间，可通过“文档”菜单访问这些文档。系统安装完成后，重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具即可再次访问该菜单。

> **注意**：
>
> 要了解任何最新消息或发布后的问题，在安装任何发行版之前阅读其勘误文件极为重要。随每个发行版提供的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases>（以及任何保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 自带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://www.freebsd.org/cgi/man.cgi)访问。一般而言，手册页提供关于 FreeBSD 用户可用的各种命令和 API 的信息。

某些情况下，手册页是为介绍特定主题而编写的。此类手册页的显著例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

FreeBSD 项目维护着两份非常有用的 FreeBSD 相关信息集合：FreeBSD 手册和 FreeBSD FAQ（常见问题解答文档）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](https://www.freebsd.org/doc/)或其镜像获取。如果安装了 `doc` 发行版集，你可以用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册中包含逐步安装 FreeBSD 的指南。

此外还有许多由 FreeBSD 项目维护的在线书籍和文章，涵盖更专业的 FreeBSD 相关主题。这些资料涉及广泛的话题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考文献](https://docs.freebsd.org/en/books/handbook/bibliography/)中找到。由于 FreeBSD 深厚的 UNIX 血统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列于参考文献中。

## 致谢

FreeBSD 是来自世界各地数百乃至数千人累计工作的成果，他们投入了无数时间来完成本发行版。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任何镜像上的 [FreeBSD 贡献者](https://docs.freebsd.org/en/articles/contributors/)。

还要特别感谢全世界数以千计的 FreeBSD 用户和测试者，没有他们，本发行版根本不可能实现。
