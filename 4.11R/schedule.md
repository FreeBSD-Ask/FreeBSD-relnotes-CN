# FreeBSD 4.11-RELEASE 发布计划

## 引言

这是 FreeBSD 4.11 的具体发布日程。有关发布工程流程的更多一般信息，请参阅网站上的[发布工程](https://www.freebsd.org/releng/index.html)部分。

有关发布工程流程或质量保证问题的一般讨论，请发送至公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/misc.html#DEFINE-MFC) 请求请发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 日程

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | 2004 年 11 月 30 日 | 2004 年 11 月 30 日 | 发布工程师向开发者发送公告邮件，附上 FreeBSD 4.11 发行的大致日程。 |
| 4.11-BETA 测试指南发布 | -- | -- | 应发布一份[测试指南](https://www.freebsd.org/releases/4.11R/qa.html)，其中包含有关近期变更以及预发行/RC 期间应彻底测试的系统区域的信息。 |
| 宣布 Ports 冻结 | -- | 2004 年 12 月 18 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，确定为期一周的 Ports 冻结以及 Ports 树打标签的日期。 |
| `4.11-PRERELEASE` | 2004 年 12 月 6 日 | 2004 年 12 月 6 日 | 更新 `newvers.sh`。 |
| 代码冻结开始 | 2004 年 12 月 13 日 | 2004 年 12 月 13 日 | 此日期之后，所有提交至 `RELENG_4` 分支的变更都必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。某些非常活跃的文档提交者在对 man 页/发行说明进行例行更新时可豁免此规则。应向开发者以及 `stable@` 和 `qa@` 邮件列表发送预警邮件。 |
| `RELENG_4_11` 分支 | 2004 年 12 月 17 日 | 2004 年 12 月 17 日 | 创建发行分支。更新相关各分支上的 `newvers.sh` 和 `release.ent`。 |
| 解冻代码树 | 2004 年 12 月 17 日 | 2004 年 12 月 17 日 | 向开发者发布公告，说明提交至 `RELENG_4` 不再需要批准。同时说明提交至 `RELENG_4_11` 分支的政策。 |
| `4.11-RC` | 2004 年 12 月 17 日 | 2004 年 12 月 17 日 | 更新 `newvers.sh` 和 `release.ent`。 |
| 第一个发行候选版 | 2004 年 12 月 20 日 | 2004 年 12 月 18 日 | 面向 x86 和 Alpha 架构的第一个发行候选版发布。ISO 镜像应上传至 `ftp-master.FreeBSD.org`。网络安装目录也应上传至 `ftp-master.FreeBSD.org`。`packages/` 目录应为*相对*符号链接，如 releng 文章所述。构建开始时，请向 [mirror-announce@FreeBSD.org](mailto:mirror-announce@FreeBSD.org) 发送说明，表示“正常发行周期”即将开始，RC ISO 和安装目录将在接下来几周内陆续提供。 |
| 提醒 `-stable` | 2004 年 12 月 20 日 | 2004 年 12 月 18 日 | 首个快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| 第二个发行候选版 | 2005 年 1 月 3 日 | 2005 年 1 月 3 日 | 注意：此候选版的发行日期取决于用户对 RC1 的体验。 |
| 提醒 `-stable` | 2005 年 1 月 3 日 | 2005 年 1 月 3 日 | 第二个快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| 第三个发行候选版 | 2005 年 1 月 17 日 | 2005 年 1 月 17 日 | 注意：此候选版的发行日期取决于用户对 RC2 的体验。 |
| 提醒 `-stable` | 2005 年 1 月 17 日 | 2005 年 1 月 17 日 | 第三个快照上传后，应向 `qa@FreeBSD.org` 和 `stable@FreeBSD.org` 发送消息。 |
| Ports 树冻结 | 2004 年 12 月 30 日 | 2004 年 12 月 31 日 | 冻结期间，仅允许经批准的变更提交至 `ports/` 树。 |
| 宣布 `doc/` 树半冻结 | 2004 年 12 月 27 日 | 2004 年 12 月 29 日 | 关于即将到来的 `doc/` 树半冻结的通知应发送至 `doc@`。 |
| `doc/` 树半冻结 | 2005 年 1 月 14 日 | 2005 年 1 月 15 日 | 从此时起至 `doc/` 树打标签之后，应推迟向 `en_US.ISO8859-1/` 子树的非必要提交，以便翻译团队有时间同步其工作。 |
| Ports 树打标签 | 2005 年 1 月 6 日 | 2005 年 1 月 8 日 | 为 `ports/` 打上 `RELEASE_4_11_0` 标签。 |
| Ports 树解冻 | 2005 年 1 月 7 日 | 2005 年 1 月 8 日 | `ports/` 树打标签后将重新开放提交，但打标签之后的提交不会进入 4.11-RELEASE。 |
| 最终软件包构建开始 | 2005 年 1 月 6 日 | -- | Ports 集群和 [pointyhat](http://pointyhat.freebsd.org) 构建最终软件包。 |
| `doc/` 树打标签。 | 2005 年 1 月 18 日 | -- | 提升 `doc/` 子树的版本号。为 `doc/` 打上 `RELEASE_4_11_0` 标签。`doc/` 半冻结期此时结束。 |
| 版本号提升。 | 2005 年 1 月 20 日 | 2005 年 1 月 21 日 | 更新[此处](https://www.freebsd.org/doc/en_US.ISO8859-1/articles/releng/article.html#VERSIONBUMP)列出的文件，以反映这是 FreeBSD 4.11。 |
| src 树打标签。 | 2005 年 1 月 20 日 | 2005 年 1 月 21 日 | 为 `src/` 打上 `RELENG_4_11_0_RELEASE` 标签。 |
| 最终构建。 | 2005 年 1 月 20 日 | 2005 年 1 月 21 日 | 在纯净环境中为 x86 和 Alpha 执行最终构建。 |
| 提醒 `mirror-announce@FreeBSD.org` | 2005 年 1 月 21 日 | 2005 年 1 月 24 日 | 向 [mirror-announce@FreeBSD.org](mailto:mirror-announce@FreeBSD.org) 发送预警邮件，让管理员有时间应对即将到来的负载高峰。站点管理员经常要求提前通知新 ISO。 |
| 上传至 `ftp-master`。 | 2005 年 1 月 22 日 | 2005 年 1 月 24 日 | 发行版上传至 `ftp-master.FreeBSD.org`（软件包应在此之前完成，否则会堵塞镜像站点，发行文件的传播耗时过长） |
| 更新网站上的 man.cgi。 | 2005 年 1 月 24 日 | 2005 年 1 月 25 日 | 确保 man 到 web 的网关默认显示 4.11 手册页。同时确保 `docs.xml` 指向这些手册页。 |
| 公告 | 2005 年 1 月 24 日 | 2005 年 1 月 25 日 | 在多数镜像站点收到发行文件后发送公告。 |
| 移交给 secteam | 2005 年 2 月 2 日 | 2005 年 2 月 1 日 | 公告发布后一到两周，RELENG_4_11 分支移交给 FreeBSD 安全官团队。 |

## 附加信息

- [FreeBSD 4.11 开发者待办事项列表。](https://www.freebsd.org/releases/4.11R/todo/)
- [FreeBSD 发布工程网站。](https://www.freebsd.org/releng/index.html)
