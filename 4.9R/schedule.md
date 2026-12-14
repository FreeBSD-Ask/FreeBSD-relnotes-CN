# FreeBSD 4.9-RELEASE 发布计划

## 引言

这是 FreeBSD 4.9 的具体发布计划。有关发布工程流程的更多一般信息，请参见网站上的[发布工程](https://www.freebsd.org/releng/)部分。

有关发布工程流程或质量保证问题的一般讨论，请发送至公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://docs.freebsd.org/en/books/faq/#mfc-glossary) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | 2003 年 7 月 28 日 | 2003 年 7 月 28 日 | 发布工程师向 `developers@FreeBSD.org` 发送公告邮件，附上 FreeBSD 4.9 发布的大致时间表。 |
| 再次提醒公告 | 2003 年 8 月 18 日 | 2003 年 8 月 18 日 | 提前一周提醒。 |
| 再次提醒公告 | 2003 年 8 月 24 日 | 2003 年 8 月 24 日 | 最终提醒，附上冻结开始的确切时间（GMT）。 |
| 4.9-PRERELEASE 测试指南发布 | 2003 年 8 月 25 日 | -- | 应发布一份[测试指南](https://www.freebsd.org/releases/4.9R/qa.html)，其中包含有关近期变更以及预发布/RC 期间应彻底测试的系统区域的信息。 |
| `4.9-PRERELEASE` | 2003 年 8 月 25 日 | 2003 年 8 月 25 日 | 更新 `newvers.sh` 和 `release.ent`。 |
| FTP 站点更新 | 2003 年 8 月 25 日 | 2003 年 8 月 25 日 | `pkg_add -r` 可用于 `4.9-PRERELEASE` 机器。 |
| 代码冻结开始 | 2003 年 8 月 25 日 | 2003 年 8 月 25 日 | 此日期之后，所有对 `RELENG_4` 分支的提交都必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。某些高度活跃的文档提交者在例行的手册页/发行说明更新上可豁免此规则。应向 `developers@`、`stable@` 和 `qa@` 列表发送提醒邮件。 |
| `4.9-RC` | 2003 年 9 月 12 日 | 2003 年 9 月 28 日 | 更新 `newvers.sh` 和 `release.ent`。 |
| 宣布 Ports 冻结 | 2003 年 8 月 19 日 | 2003 年 8 月 19 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，并密送 `developers@`，以确定为期一周的 Ports 冻结及 Ports 树打标签的日期。 |
| 第一个发布候选版本 | 2003 年 9 月 12 日 | 2003 年 9 月 28 日 | 发布 x86 和 Alpha 架构的第一个发布候选版本。ISO 镜像应上传至 `ftp-master.FreeBSD.org` 和 `releng4.FreeBSD.org`。网络安装目录应上传至 `ftp-master.FreeBSD.org`。**packages/** 目录应为*相对*符号链接，如发布工程文章所述。向 [mirror-announce@FreeBSD.org](mailto:mirror-announce@FreeBSD.org) 发送通知，说明“正常发布周期”即将开始，RC ISO 和安装目录将在未来几周内陆续上传。 |
| 提醒 `-stable` | 2003 年 9 月 12 日 | 2003 年 9 月 28 日 | 快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| 第二个发布候选版本 | 2003 年 9 月 17 日 | 2003 年 10 月 8 日 | 注意：此候选版本的发布日期取决于用户对 RC1 的体验。 |
| 第三个发布候选版本 | 2003 年 10 月 17 日 | 2003 年 10 月 18 日 | |
| Ports 树冻结 | 2003 年 9 月 10 日 | 2003 年 9 月 10 日 | 冻结期间仅允许对 **ports/** 树进行经批准的提交。 |
| 宣布 **doc/** 树 slush | 2003 年 10 月 17 日 | 2003 年 10 月 18 日 | 应向 `doc@` 发送即将到来的 **doc/** 树 slush 的通知。 |
| **doc/** 树 slush | 2003 年 10 月 18 日 | 2003 年 10 月 18 日 | 从此时起，对 **en_US.ISO8859-1/** 子树的非必要提交应推迟到 **doc/** 树打标签之后，以便翻译团队有时间同步其工作。 |
| Ports 树打标签 | 2003 年 9 月 23 日 | 2003 年 9 月 24 日 | 为 **ports/** 添加 `RELEASE_4_9_0` 标签。 |
| Ports 树解冻 | -- | -- | **ports/** 树打标签后将重新开放提交，但打标签后的提交不会进入 4.9-RELEASE。 |
| 最终软件包构建开始 | 2003 年 9 月 19 日 | 2003 年 10 月 10 日 | Ports 集群和 [bento](http://bento.FreeBSD.org) 构建最终软件包。 |
| **doc/** 树打标签 | 2003 年 10 月 20 日 | 2003 年 10 月 21 日 | **doc/** 子树的版本号提升。为 **doc/** 添加 `RELEASE_4_9_0` 标签。**doc/** slush 在此时结束。 |
| `RELENG_4_9` 分支 | 2003 年 10 月 18 日 | 2003 年 10 月 22 日 | 创建发布分支。 |
| 通知 freebsd-stable@ | 2003 年 10 月 18 日 | 2003 年 10 月 23 日 | 应向 freebsd-stable@ 列表发送通知，让过于急切的用户知道标签已创建，但发行版尚未就绪。标签可能会在公告发布前调整。请引导用户到 freebsd-qa@ 了解详情。 |
| 版本号提升 | 2003 年 10 月 18 日 | -- | 更新[此处](https://docs.freebsd.org/en/articles/releng/#version-bump)列出的文件，以反映这是 FreeBSD 4.9。 |
| 更新网站上的 man.cgi | 2003 年 10 月 18 日 | 2003 年 10 月 19 日 | 确保 man web 网关默认显示 4.9 手册页。同时确保 `docs.xml` 指向这些手册页。 |
| src 树打标签 | 2003 年 10 月 21 日 | -- | 为 **src/** 添加 `RELENG_4_9_0_RELEASE` 标签。 |
| 最终构建 | 2003 年 10 月 21 日 | -- | 在纯净环境中为 x86 和 Alpha 进行最终构建。 |
| 提醒 `mirror-announce@FreeBSD.org` | 2003 年 10 月 21 日 | -- | 向 [mirror-announce@FreeBSD.org](mailto:mirror-announce@FreeBSD.org) 发送提醒邮件，让管理员有时间为即将到来的负载峰值做好准备。站点管理员经常要求提前通知新的 ISO。 |
| 上传至 `ftp-master` | 2003 年 10 月 21 日 | -- | 发行版（和软件包？）上传至 `ftp-master.FreeBSD.org`。 |
| 公告 | 2003 年 10 月 23 日 | -- | 在大多数镜像站点接收到文件后发出公告。 |
| 解冻代码树 | 2003 年 10 月 23 日 | -- | 向 `developers@` 发送公告，说明发行版已发布，对 `RELENG_4` 的提交不再需要批准。同时说明对 `RELENG_4_9` 分支的提交策略。 |

## 更多信息

- [FreeBSD 4.9 开发者待办列表](https://www.freebsd.org/releases/4.9R/todo/)
- [FreeBSD 4.9 质量保证指南](https://www.freebsd.org/releases/4.9R/qa/)
- [FreeBSD 发布工程网站](https://www.freebsd.org/releng/)
- [FreeBSD busdma 驱动项目页面](https://www.freebsd.org/projects/busdma/)
