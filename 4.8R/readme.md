# FreeBSD 4.8-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.1.2.16 2003/01/06 22:09:00 bmah Exp $
```

本文档简要介绍 FreeBSD 4.8-RELEASE。其中包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及指向其他信息源的指引。

## 1 引言

本发行版是 FreeBSD 4.8-RELEASE，即 4-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 Intel、AMD、Cyrix 或 NexGen“x86”架构的 PC 硬件以及 Compaq（前身为 DEC）Alpha 计算机。适用于 IA64、PowerPC 和 Sparc64 架构的版本目前也在开发中。FreeBSD 可配合各种外设和配置使用，可应用于从软件开发到游戏再到互联网服务提供的各种场合。

此 FreeBSD 发行版包含运行此类系统所需的一切，包括内核和基本发行版中所有工具的完整源代码。安装源代码发行版后，你只需一条命令即可从零开始重新编译整个系统，因此它非常适合学生、研究人员，或仅仅想了解系统如何运作的用户。

此外还提供了大量第三方移植软件（即“Ports 集合”），让你能轻松获取并安装所有喜爱的传统 UNIX 工具到 FreeBSD。每个“Port”由一组脚本组成，可通过一条命令检索、配置、编译并安装某个软件。从编辑器到编程语言再到图形应用程序，超过 8,300 个 Port 使 FreeBSD 成为一个强大而全面的操作环境，其覆盖范围远超许多商业版 UNIX。大多数 Port 也以预编译的“软件包”形式提供，可从安装程序快速安装。

### 1.2 目标读者

此 FreeBSD 发行版适合所有用户。它经过了一段时间的测试和质量保证检查，以确保最高的可靠性和可信度。

## 2 获取 FreeBSD

FreeBSD 可通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而非更新现有安装的方式。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可从多家发行商处订购 CDROM 或 DVD。对于全新安装而言，这往往是最方便的 FreeBSD 获取方式，因为必要时可以方便地快速重装系统。某些发行版还包含 FreeBSD Ports 集合中部分可选的预编译“软件包”。

项目已知的 CDROM 和 DVD 发行商列表，见 FreeBSD 手册的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/)（FreeBSD 的官方发行站点）或其任意“镜像”站点获取 FreeBSD 及其任意或全部可选软件包。

FreeBSD 镜像站点的列表可在 FreeBSD 手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分找到，也可在 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上找到。强烈建议选择一个（从网络角度而言）较近的镜像站点来下载发行版。

我们始终欢迎更多镜像站点。有关成为官方镜像站点的更多详情，请联系 <[freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org)>。

镜像站点通常包含开始安装所需的软盘映像，以及安装过程本身所需的发行文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 映像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持方面的疑问，请发送邮件至 FreeBSD 一般问题邮件列表 <[freebsd-questions@FreeBSD.org](mailto:freebsd-questions@FreeBSD.org)>。

如果你在跟进 -STABLE 的开发工作，**必须**加入 FreeBSD-STABLE 邮件列表 <[freebsd-stable@FreeBSD.org](mailto:freebsd-stable@FreeBSD.org)>，以便及时了解可能影响你使用和维护系统方式的最新发展和变更。

FreeBSD 项目主要由志愿者推动，始终乐于接受愿意帮忙的额外人手——期望实现的改进早已远超投入实施的时间。如需就技术问题联系开发者，或提供帮助，请发送邮件至 FreeBSD 技术讨论邮件列表 <[freebsd-hackers@FreeBSD.org](mailto:freebsd-hackers@FreeBSD.org)>。

请注意，这些邮件列表的流量可能**很大**。如果你的邮件访问速度慢或费用高昂，或只关心 FreeBSD 的重大事件，订阅 FreeBSD 公告邮件列表 <[freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)>可能更合适。

任何愿意加入的人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页面](http://lists.FreeBSD.org/mailman/listinfo)。你可以在那里获取有关加入各列表、访问归档等更多信息。还有许多面向此处未提及的特定兴趣群体的邮件列表；可通过 majordomo 或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取更多信息。

> **重要：** 请勿向这些列表发送要求订阅的邮件。请改用 <[majordomo@FreeBSD.org](mailto:majordomo@FreeBSD.org)> 地址。

### 3.2 提交问题报告

我们始终重视建议、bug 报告和代码贡献——请毫不犹豫地报告你发现的任何问题。附带修复补丁的 bug 报告当然更受欢迎。

从具备互联网邮件连接的机器提交 bug 报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令，或使用 [http://www.FreeBSD.org/send-pr.html](http://www.FreeBSD.org/send-pr.html) 上的网页表单。以这种方式提交的“问题报告”（PR）会被归档并跟踪处理进度；FreeBSD 开发者会尽力尽快回复所有报告的 bug。[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)可在 FreeBSD 网站上查阅；该列表有助于了解其他用户遇到的潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，应该很容易移植到非 FreeBSD 系统上。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交 bug 报告，可以尝试将其发送至 FreeBSD 问题报告邮件列表 <[freebsd-bugs@FreeBSD.org](mailto:freebsd-bugs@FreeBSD.org)>。

更多信息请参见 FreeBSD 网站上提供的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中提供了许多关于撰写和提交有效问题报告的有用提示。

## 4 进一步阅读

有关 FreeBSD 的信息来源很多；有些随本发行版提供，另一些则可在网上或印刷版中获取。

### 4.1 发行文档

还有其他若干文件提供了有关本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）两种版本。某些发行版还可能包含其他格式，例如 PostScript（`.PS`）或便携式文档格式（`.PDF`）。

- `README.TXT`：本文件，提供有关 FreeBSD 的一些一般信息以及关于获取发行版的一些简要说明。

- `RELNOTES.TXT`：发行说明，展示 FreeBSD 4.8-RELEASE 与上一发行版（FreeBSD 4.7-RELEASE）相比的新增内容和差异。

- `HARDWARE.TXT`：硬件兼容列表，展示经过 FreeBSD 测试并已知可工作的设备。

- `INSTALL.TXT`：从发行介质安装 FreeBSD 的安装说明。

- `ERRATA.TXT`：发行勘误。此文件包含发行后的最新信息，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意：** 其中若干文档（特别是 `RELNOTES.TXT`、`HARDWARE.TXT` 和 `INSTALL.TXT`）包含特定硬件架构专用的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每份文档适用的架构将在该文档的标题中列出。

这些文档通常可在安装过程中通过 Documentation 菜单获取。系统安装完成后，你可以运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具再次访问此菜单。

> **注意：** 在安装任何发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发行后的问题。每个发行版附带的勘误文件（很可能就在本文件旁边）按定义已过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)（以及任何保持此位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

有时，手册页是为提供特定主题的信息而编写的。此类手册页的著名例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息集合是 FreeBSD 手册和 FreeBSD 常见问题解答（FAQ）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果你安装了 `doc` 发行套件，可以使用 Web 浏览器在本地阅读手册和 FAQ。

还有许多由 FreeBSD 项目维护的在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料涉及广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双启动，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行套件获取。

有关 FreeBSD 的其他书籍和文档列表可在 FreeBSD 手册的[参考文献](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 具有深厚的 UNIX 血统，许多为 UNIX 系统编写的其他文章和书籍同样适用，其中一些也列于参考文献中。

## 5 致谢

FreeBSD 代表了来自世界各地的数百甚至数千个人的累积工作，他们投入了无数小时来完成此发行版。有关 FreeBSD 开发者和贡献者的完整列表，请参见 FreeBSD 网站或其任意镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢全球数以千计的 FreeBSD 用户和测试者，没有他们，此发行版根本不可能实现。

---

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 4-STABLE 用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
