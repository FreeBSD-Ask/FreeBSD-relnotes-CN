# FreeBSD 4.6-RELEASE 发布计划

## 引言

这是 FreeBSD 4.6 发行的具体时间表。有关发布工程流程的更一般信息，请参见网站的[发布工程](https://www.freebsd.org/releng/)部分。

有关发布工程流程或质量保证问题的一般性讨论，应发送到公开的 [FreeBSD-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/misc.html#DEFINE-MFC) 请求应发送到 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 行动 | 预期 | 实际 | 说明 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | 2002 年 4 月 1 日 | 2002 年 4 月 9 日 | 发布工程师向 `developers@FreeBSD.org` 发送公告邮件，概述 FreeBSD 4.6 发行的大致时间表。 |
| 4.6-PRERELEASE 测试指南发布 | 持续进行 | -- | 应发布一份[测试指南](https://www.freebsd.org/releases/4.6R/qa.html)，其中包含有关近期变更以及预发布/RC 期间应彻底测试的系统领域的信息。 |
| `4.6-PRERELEASE` | 2002 年 5 月 1 日 | 2002 年 5 月 1 日 | `newvers.sh` 和 `release.ent` 已更新。 |
| FTP 站点更新 | 2002 年 5 月 1 日 | 2002 年 5 月 18 日 | `pkg_add -r` 对 `4.6-PRERELEASE` 机器可用。 |
| 代码冻结开始 | 2002 年 5 月 1 日 | 2002 年 5 月 1 日 | 此日期之后，对 `RELENG_4` 分支的所有提交必须得到 [re@FreeBSD.org](mailto:re@FreeBSD.org) 的批准。某些非常活跃的文档提交者对常规手册页/发行说明更新可豁免此规则。应向 `developers@`、`stable@` 和 `qa@` 列表发送预告邮件。 |
| 商业软件演示更新。 | 2002 年 5 月 15 日 | -- | 第二张光盘包含商业软件演示，这些演示应更新为最新版本。 |
| `4.6-RC` | 2002 年 5 月 15 日 | 2002 年 5 月 15 日 | `newvers.sh` 和 `release.ent` 已更新。 |
| 宣布 Ports 冻结 | 2002 年 5 月 15 日 | 2002 年 5 月 19 日 | `portmgr` 中的某人应向 `freebsd-ports@` 发邮件并密送 `developers@`，以确定为期一周的 Ports 冻结和 Ports 树标记的日期。 |
| 通知 hubs | 2002 年 5 月 28 日 | -- | 在发行版上传之前，应向 `freebsd-hubs@FreeBSD.org` 发送消息。站点管理员经常要求提前通知新的 ISO。 |
| 第一个候选发布版 | 2002 年 5 月 16 日 | 2002 年 5 月 17 日 | x86 和 Alpha 架构的第一个候选发布版发布。ISO 映像应上传到 `ftp-master.FreeBSD.org` 和 `releng4.FreeBSD.org`。网络安装目录应上传到 `ftp-master.FreeBSD.org`。`packages/` 和 `XF86336/` 目录可以符号链接以节省空间，只要确保使用*相对*符号链接即可。 |
| 通知 `-stable` | 2002 年 5 月 17 日 | 2002 年 5 月 17 日 | 快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| 发布软件包拆分 | 2002 年 5 月 17 日 | -- | 提议的软件包拆分（哪些软件包放在 4 张光盘套装的哪张光盘上）应发布到 `qa@FreeBSD.org`、`ports@FreeBSD.org` 和 `stable@FreeBSD.org`。 |
| 第二个候选发布版 | 2002 年 5 月 ?? 日 | 2002 年 5 月 18 日 | 注意：此候选发布版的发布日期取决于用户对 RC1 的体验。 |
| 第三个候选发布版 | -- | -- | 不会有 4.6 RC3 快照。 |
| Ports 树冻结。 | 2002 年 5 月 24 日 | 2002 年 5 月 25 日 | `CVSROOT/avail` 会锁定除执行标记的人之外的所有人。用 `RELEASE_4_6_0` 标记整个 Ports 树大约需要 2 小时。此后 ports/ 树将重新开放提交，但标记之后的提交不会进入 4.6-RELEASE。 |
| 最终软件包构建开始 | 2002 年 5 月 25 日 | -- | Ports 集群和 [bento](http://bento.FreeBSD.org/) 构建最终软件包。 |
| 软件包拆分 | 2002 年 5 月 26 日 | -- | 必须将软件包拆分，使依赖关系相似的软件包出现在四张光盘的每一张上，而最流行的软件包出现在第一张光盘上。 |
| `doc/` 树标记。 | 2002 年 5 月 27 日 | 2002 年 5 月 27 日 | 文档的 `RELEASE_4_6_0` 标记。 |
| 第四个候选发布版 | 2002 年 6 月 3 日 | 2002 年 6 月 6 日 | x86 和 Alpha 架构的 4.6 RC4 将从 `ftp.FreeBSD.org` 和镜像站点提供。 |
| `RELENG_4_6` 分支 | 2002 年 6 月 5 日 | 2002 年 6 月 6 日 | 创建发行分支。 |
| 致 freebsd-stable@ 的说明 | 2002 年 6 月 5 日 | 2002 年 6 月 6 日 | 应向 `freebsd-stable@` 发送说明，让过于焦急的用户知道标记已创建，但发行版尚未就绪。标记可能会在公告发出前滑动。请用户到 `freebsd-qa@` 了解详情。 |
| 版本号更新。 | 2002 年 6 月 5 日 | 2002 年 6 月 8 日 | [此处](https://www.freebsd.org/doc/en_US.ISO8859-1/articles/releng/article.html#versionbump)列出的文件已更新，以反映这是 FreeBSD 4.6。 |
| 更新网站上的 man.cgi。 | 2002 年 6 月 6 日 | 2002 年 6 月 3 日 | 确保 man 到 web 网关默认显示 4.6 手册页。还要确保 docs.xml 指向这些手册页。 |
| `src` 树标记。 | 2002 年 6 月 10 日 | 2002 年 6 月 10 日 | src 的 `RELENG_4_6_0_RELEASE` 标记。 |
| 最终构建。 | 2002 年 6 月 10 日 | -- | 在纯净环境中为 x86 和 Alpha 进行最终构建。 |
| 提醒 `hubs@FreeBSD.org` | 2002 年 6 月 10 日 | 2002 年 6 月 11 日 | 向 [hubs@FreeBSD.org](mailto:hubs@FreeBSD.org) 发送预告邮件，让管理员有时间应对即将到来的负载峰值。 |
| 上传至 `ftp-master`。 | 2002 年 6 月 10 日 | 2002 年 6 月 14 日 | 发行版和软件包上传至 `ftp-master.FreeBSD.org`。 |
| 公告 | 2002 年 6 月 10 日 | 2002 年 6 月 15 日 | 在大多数镜像站点收到文件后发出公告。 |
| 解冻代码树 | 2002 年 6 月 10 日 | 6 月 16 日 | 向 developers@ 发送公告，说明发行版已发布，对 `RELENG_4` 的提交不再需要批准。同时说明对 `RELENG_4_6` 分支的提交策略。 |
