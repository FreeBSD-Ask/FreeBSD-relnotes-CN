# FreeBSD 4.10-RELEASE 发布计划

## 引言

这是 FreeBSD 4.10 的具体发布计划。有关发布工程过程的更多一般信息，请参阅网站上的[发布工程](https://www.freebsd.org/releng/)部分。

关于发布工程过程或质量保证问题的一般讨论，请发送至公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://docs.freebsd.org/en/books/faq/#mfc-glossary) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | 2004 年 3 月 30 日 | 2004 年 3 月 30 日 | 发布工程师向 `developers@FreeBSD.org` 发送公告邮件，附上 FreeBSD 4.10 发布的大致时间表。 |
| 4.10-BETA 测试指南发布 | 2004 年 3 月 30 日 | 2004 年 3 月 30 日 | 应发布一份[测试指南](https://www.freebsd.org/releases/4.10R/qa.html)，其中包含有关近期变更以及预发布/RC 期间应彻底测试的系统区域的信息。 |
| 宣布 Ports 冻结 | 2004 年 4 月 3 日 | 2004 年 4 月 3 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，并密送 `developers@`，以确定为期一周的 Ports 冻结及 Ports 树打标签的日期。 |
| `4.10-BETA` | 2004 年 4 月 7 日 | 2004 年 4 月 10 日 | 更新 `newvers.sh` 和 `release.ent`。 |
| 代码冻结开始 | 2004 年 4 月 7 日 | 2004 年 4 月 7 日 | 此日期之后，所有对 `RELENG_4` 分支的提交必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。某些高度活跃的文档提交者可豁免此规则，用于例行的手册页/发行说明更新。应向 `developers@`、`stable@` 和 `qa@` 列表发送提醒邮件。 |
| `RELENG_4_10` 分支 | 2004 年 4 月 20 日 | 2004 年 4 月 21 日 | 创建发布分支。 |
| 解冻代码树 | 2004 年 4 月 20 日 | 2004 年 4 月 22 日 | 向 `developers@` 发送公告，说明对 `RELENG_4` 的提交不再需要批准。同时说明对 `RELENG_4_10` 分支的提交策略。 |
| `4.10-RC` | 2004 年 4 月 20 日 | 2004 年 4 月 24 日 | 更新 `newvers.sh` 和 `release.ent`。 |
| 第一个发布候选版本 | 2004 年 4 月 21 日 | 2004 年 4 月 22 日 | 发布 x86 和 Alpha 架构的第一个发布候选版本。ISO 镜像应上传至 `ftp-master.FreeBSD.org`。网络安装目录应上传至 `ftp-master.FreeBSD.org`。`packages/` 目录应为**相对**符号链接，如发布工程文章所述。构建开始时，向 [mirror-announce@FreeBSD.org](mailto:mirror-announce@FreeBSD.org) 发送通知，说明“正常发布周期”即将开始，RC ISO 和安装目录将在未来几周内陆续上传。 |
| 提醒 `-stable` | 2004 年 4 月 21 日 | 2004 年 4 月 23 日 | 第一个快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| 第二个发布候选版本 | 2004 年 4 月 27 日 | 2004 年 5 月 2 日 | 注意：此候选版本的发布日期取决于用户对 RC1 的体验。 |
| 提醒 `-stable` | 2004 年 4 月 28 日 | 2004 年 5 月 3 日 | 第二个快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| 第三个发布候选版本 | -- | 2004 年 5 月 17 日 | 注意：此候选版本的发布日期取决于用户对 RC2 的体验。 |
| 提醒 `-stable` | -- | 2004 年 5 月 17 日 | 第三个快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| Ports 树冻结 | 2004 年 4 月 20 日 | 2004 年 4 月 20 日 | 冻结期间仅允许对 `ports/` 树进行经批准的提交。 |
| 宣布 `doc/` 树 slush | -- | 2004 年 4 月 12 日 | 应向 `doc@` 发送即将到来的 `doc/` 树 slush 的通知。 |
| `doc/` 树 slush | 2004 年 4 月 17 日 | 2004 年 4 月 17 日 | 此时起应延迟对 `en_US.ISO8859-1/` 子树的非必要提交，直到 `doc/` 树打标签之后，以便翻译团队有时间同步其工作。 |
| Ports 树打标签 | 2004 年 4 月 27 日 | 2004 年 4 月 28 日 | 为 `ports/` 添加 `RELEASE_4_10_0` 标签。 |
| Ports 树解冻 | 2004 年 4 月 27 日 | 2004 年 4 月 28 日 | `ports/` 树打标签后，`ports/` 树将重新开放提交，但打标签后的提交不会进入 4.10-RELEASE。 |
| 最终软件包构建开始 | -- | -- | Ports 集群和 [bento](http://bento.FreeBSD.org) 构建最终软件包。 |
| `doc/` 树打标签。 | 2004 年 4 月 24 日 | 2004 年 4 月 24 日 | `doc/` 子树版本号提升。为 `doc/` 添加 `RELEASE_4_10_0` 标签。`doc/` slush 在此时结束。 |
| 版本号提升。 | ~~2004 年 5 月 4 日~~ 2004 年 5 月 22 日 | 2004 年 5 月 24 日 | 更新[此处](https://docs.freebsd.org/en/articles/releng/#version-bump)列出的文件，以反映这是 FreeBSD 4.10。 |
| 更新网站上的 man.cgi。 | ~~2004 年 5 月 4 日~~ 2004 年 5 月 22 日 | 2004 年 5 月 25 日 | 确保 man web 网关默认显示 4.10 手册页。同时确保 `docs.xml` 指向这些手册页。 |
| src 树打标签。 | ~~2004 年 5 月 4 日~~ 2004 年 5 月 22 日 | 2004 年 5 月 25 日 | 为 `src/` 添加 `RELENG_4_10_0_RELEASE` 标签。 |
| 最终构建。 | ~~2004 年 5 月 4 日~~ 2004 年 5 月 22 日 | 2004 年 5 月 26 日 | 在纯净环境中为 x86 和 Alpha 进行最终构建。 |
| 提醒 `mirror-announce@FreeBSD.org` | ~~2004 年 5 月 4 日~~ 2004 年 5 月 23 日 | 2004 年 5 月 25 日 | 向 [mirror-announce@FreeBSD.org](mailto:mirror-announce@FreeBSD.org) 发送提醒邮件，让管理员有时间为即将到来的负载峰值做准备。站点管理员经常要求提前通知新的 ISO。 |
| 上传至 `ftp-master`。 | ~~2004 年 5 月 4 日~~ 2004 年 5 月 23 日 | 2004 年 5 月 26 日 | 发行版上传至 `ftp-master.FreeBSD.org`（软件包应在此前完成，否则会阻塞镜像站点，发布文件的传播耗时过长）。 |
| 公告 | ~~2004 年 5 月 5 日~~ 2004 年 5 月 24 日 | 2004 年 5 月 27 日 | 在大多数镜像站点接收到文件后发出公告。 |
| 移交给安全团队 | -- | 2004 年 6 月 3 日 | 公告发布后一两周内，`RELENG_4_10` 分支移交给 FreeBSD 安全官团队。 |

## 更多信息

- [FreeBSD 4.10 开发者待办列表。](https://www.freebsd.org/releases/4.10R/todo/)
- [FreeBSD 4.10 质量保证指南。](https://www.freebsd.org/releases/4.10R/qa/)
- [FreeBSD 发布工程网站。](https://www.freebsd.org/releng/)
- [FreeBSD busdma 驱动项目页面。](https://www.freebsd.org/projects/busdma/)
