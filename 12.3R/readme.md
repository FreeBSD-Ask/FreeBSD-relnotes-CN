# FreeBSD 12.3-RELEASE 自述文件

## 摘要

本文简要介绍 FreeBSD 12.3-RELEASE，包括获取 FreeBSD 的方法、联系 FreeBSD 项目的各种途径，以及一些其他信息来源的指引。

## 目录

- [引言](https://www.freebsd.org/releases/12.3R/readme.html#intro)
- [获取 FreeBSD](https://www.freebsd.org/releases/12.3R/readme.html#obtain)
- [联系 FreeBSD 项目](https://www.freebsd.org/releases/12.3R/readme.html#contacting)
- [延伸阅读](https://www.freebsd.org/releases/12.3R/readme.html#seealso)
- [致谢](https://www.freebsd.org/releases/12.3R/readme.html#acknowledgements)

## 引言

本发行版是 FreeBSD 12.3-RELEASE，即 12-STABLE 分支上的最新节点。

## 关于 FreeBSD

FreeBSD 是一款基于 4.4 BSD Lite 的操作系统，可运行于基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen x86 的 PC 硬件（i386）以及 UltraSPARC 机器（sparc64）上。面向 ARM（arm）、MIPS（mips）和 PowerPC（powerpc）架构的版本目前也在开发之中。FreeBSD 兼容种类繁多的外设与配置，适用场景从软件开发、游戏一直到互联网服务提供。

本 FreeBSD 发行版包含运行此类系统所需的一切，其中包括内核的完整源代码以及基本发行版中的所有实用工具。安装源码发行版后，你只需一条命令就能真正从零重新编译整个系统，因此它非常适合学生、研究人员，或者只是想弄清系统如何运作的用户。

此外还提供大量第三方移植软件（Ports 集合），以便轻松获取并安装你喜爱的各种传统 UNIX 实用工具。每个 Port 都由一组脚本组成，用一条命令即可获取、配置、构建并安装某个软件。数以万计的 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为功能强大而全面的操作环境，远远超出许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译软件包的形式提供，可通过安装程序快速安装。

## 目标受众

本发行版主要面向早期采用者，以及希望参与 FreeBSD 持续开发的其他各类用户。尽管 FreeBSD 开发团队尽力确保每个发行版都能如宣传般正常工作，但 12-STABLE 在很大程度仍是开发中的成果。

使用本发行版的基本要求是具备 FreeBSD 技术能力，并了解 FreeBSD 12-STABLE 的持续开发过程（相关讨论见 [freebsd-current 邮件列表](https://lists.freebsd.org/mailman/listinfo/freebsd-current)）。

对于更希望将 FreeBSD 用于实际业务、而非试验 FreeBSD 新技术的用户，正式发行版（如 12.2-RELEASE）通常更为合适。正式发行版会经过一段时间的测试和质量保证检查，以确保高可靠性和稳定性。

本 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍获取完整 FreeBSD 发行版的主要途径，而不涉及更新现有安装。

### CDROM 和 DVD

FreeBSD RELEASE 发行版可从多家出版商处订购 CDROM 或 DVD。对于全新安装来说，这往往是最便捷的获取方式，因为必要时可以借此快速重装系统。部分发行版还附带 FreeBSD Ports 集合中的一些可选预编译软件包，或其他附加材料。

项目已知的 CDROM 和 DVD 出版商列表，见手册中的[获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/mirrors/)附录。

### FTP

你可以使用 FTP 从 `ftp://ftp.FreeBSD.org/`（FreeBSD 官方发行站点）或其任一镜像站获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的站点列表见手册的 [FTP 站点](https://docs.freebsd.org/en/books/handbook/mirrors/#ftp)一节。强烈建议你选择一个（从网络角度而言）距离较近的镜像站来下载发行版。

我们始终欢迎新的镜像站。如需了解成为官方镜像站的更多细节，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)。镜像站的实用信息也可在[镜像 FreeBSD](https://docs.freebsd.org/en/articles/hubs/)一文中找到。

镜像站通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像。它们通常还包含软盘镜像（适用于支持的平台），以及通过网络安装所需的文件。最后，镜像站通常还存有最新发行版的一套软件包。

## 联系 FreeBSD 项目

### 电子邮件和邮件列表

如有任何疑问或一般技术支持问题，请发送邮件至 [freebsd-questions 邮件列表](https://lists.freebsd.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 12-STABLE 的开发工作，就必须加入 [freebsd-current 邮件列表](https://lists.freebsd.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新开发动态与变更。

FreeBSD 项目主要由志愿者推动，始终乐于接纳愿意提供帮助的人手——期望实现的增强功能远多于实现它们所需的时间。如需就技术问题联系开发者，或表示愿意提供帮助，请发送邮件至 [freebsd-hackers 邮件列表](https://lists.freebsd.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能相当大。如果你的邮件访问速度较慢或费用较高，或者只关心 FreeBSD 的重大事件，那么订阅 [freebsd-announce 邮件列表](https://lists.freebsd.org/mailman/listinfo/freebsd-announce)可能更合适。

所有邮件列表都可由任何有意愿的人自由加入。请访问 [FreeBSD Mailman 信息页面](https://www.freebsd.org/mailman/listinfo)，那里有加入各邮件列表、访问归档等更多信息。此外还有许多面向特定兴趣小组、此处未提及的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表](https://www.freebsd.org/support/#mailing-list)部分获取。

> **重要**：
>
> 请勿向邮件列表发送订阅请求，而应使用 Mailman 界面。

### 提交问题报告

我们始终重视建议、缺陷报告和代码贡献——发现任何问题都请毫不犹豫地报告。附带修复的缺陷报告当然更受欢迎。

从具备互联网连接的机器提交缺陷报告的首选方式是使用 Bugzilla 缺陷跟踪器。以此方式提交的问题报告（PR）会被归档并跟踪处理进度；FreeBSD 开发者会尽力尽快回复所有报告的缺陷。[所有活跃 PR 的列表](https://bugs.freebsd.org/search/)可在 FreeBSD 网站上找到；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 已弃用。

更多信息请参阅 FreeBSD 网站上的[《编写 FreeBSD 问题报告》](https://docs.freebsd.org/en/articles/problem-reports/)，其中包含许多关于编写和提交有效问题报告的实用提示。

## 延伸阅读

关于 FreeBSD 的信息来源很多；部分随本发行版提供，其他则可在网上或印刷版本中获取。

### 发行版文档

还有若干文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。部分发行版还可能包含其他格式，如便携文档格式（`.PDF`）。

- `README.TXT`：本文件，提供关于 FreeBSD 的一般信息，以及获取发行版的简要说明。
- `RELNOTES.TXT`：发行说明，展示 FreeBSD 12.3-RELEASE 相较上一发行版（FreeBSD 12.2-RELEASE）的新增和不同之处。
- `HARDWARE.TXT`：硬件兼容列表，展示已测试并已知可与 FreeBSD 正常工作的设备。
- `ERRATA.TXT`：发行版勘误。发行后期及发行后的最新信息可在本文件中找到，它主要适用于发行版（而非快照）。安装 FreeBSD 发行版前务必查阅本文件，因为其中包含自发行版创建以来发现并修复的问题的最新信息。

在支持 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的平台（目前为 amd64、i386 和 sparc64）上，这些文档通常可在安装过程中通过文档菜单访问。系统安装完成后，你可以重新运行 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具再次访问此菜单。

> **注意**：
>
> 在安装任何发行版之前，阅读其勘误极为重要，以便了解任何最新消息或发行后的问题。随各发行版附带的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上持续更新，应作为本发行版的当前勘误查阅。这些勘误副本位于 [https://www.FreeBSD.org/releases](https://www.FreeBSD.org/releases)（以及所有保持该位置最新镜像的站点）。

### 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套联机手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://www.freebsd.org/cgi/man.cgi)访问。一般而言，手册页提供关于 FreeBSD 用户可用命令和 API 的信息。

有些手册页用于介绍特定主题。值得注意的例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 书籍和文章

FreeBSD 项目维护的两套非常有用的 FreeBSD 相关信息，是 FreeBSD 手册和 FreeBSD FAQ（常见问题解答）。[手册](https://docs.freebsd.org/en/books/handbook/)和 [FAQ](https://docs.freebsd.org/en/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](https://docs.freebsd.org/)或其镜像获取。如果你安装了 `doc` 发行版集，便可以用 Web 浏览器在本地阅读手册和 FAQ。特别要注意，手册中包含逐步安装 FreeBSD 的指南。

FreeBSD 项目还维护若干在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料涉及广泛内容，从有效使用邮件列表，到 FreeBSD 与其他操作系统双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行版集获取。

关于 FreeBSD 的其他书籍和文档列表，可在 FreeBSD 手册的[参考文献](https://docs.freebsd.org/en/books/handbook/bibliography/)中找到。由于 FreeBSD 与 UNIX 渊源深厚，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列于参考文献中。

## 致谢

FreeBSD 凝聚了世界各地数百乃至数千人的累计工作，他们投入无数小时，促成了这一发行版。完整的 FreeBSD 开发者和贡献者列表，请参阅 FreeBSD 网站或其任一镜像上的[“FreeBSD 贡献者”](https://docs.freebsd.org/en/articles/contributors/)。

同时特别感谢全世界数以万计的 FreeBSD 用户和测试者，没有他们，这一发行版根本无法实现。
