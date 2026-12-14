# FreeBSD 6.0-RELEASE 发布计划

## 引言

这是 FreeBSD 6.0 发布的具体时间表。有关发布工程流程的更多一般信息，请参见网站上的[发布工程](https://www.freebsd.org/releng/)部分。

关于发布工程流程或质量保证问题的总体讨论，应发送到公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/misc.html#DEFINE-MFC) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | 2005 年 6 月 3 日 | 2005 年 6 月 3 日 | 发布工程师向开发者发送公告邮件，说明 FreeBSD 6.0 发布的大致时间表。 |
| 宣布 Ports 冻结 | 2005 年 7 月 22 日 | 2005 年 7 月 22 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，确定为期一周的 Ports 冻结以及 Ports 树打标签的日期。 |
| 代码冻结开始 | 2005 年 6 月 10 日 | 2005 年 6 月 10 日 | 此日期之后，所有对 HEAD 的提交都必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。某些非常活跃的文档提交者在例行的手册页/发行说明更新上不受此规则限制。应向开发者以及 `stable@` 和 `qa@` 列表发送提醒邮件。 |
| 宣布 `doc/` 树 slush | -- | 2005 年 10 月 2 日 | 应向 `doc@` 发送即将进入 `doc/` 树 slush 的通知。 |
| Ports 树冻结 | 2005 年 8 月 1 日 | 2005 年 8 月 1 日 | 冻结期间仅允许对 `ports/` 树进行经批准的提交。 |
| `doc/` 树 slush | 2005 年 10 月 5 日 | 2005 年 10 月 5 日 | 自此时起，对 `en_US.ISO8859-1/` 子树的非必要提交应推迟到 `doc/` 树打标签之后，以便翻译团队有时间同步其工作。 |
| `doc/` 树打标签 | 2005 年 10 月 10 日 | 2005 年 10 月 12 日 | 提升 `doc/` 子树的版本号。为 `doc/` 添加 `RELEASE_6_0_0` 标签。`doc/` slush 于此时结束。 |
| `RELENG_6` 分支 | 2005 年 7 月 10 日 | 2005 年 7 月 11 日 | 创建新的主版本分支。更新涉及的各分支上的 `newvers.sh` 和 `release.ent`。 |
| 开始 `6.0-BETA1` 构建 | -- | 2005 年 7 月 11 日 | 开始为所有 Tier-1 平台构建第一个公开测试发行版。 |
| 发布 `6.0-BETA1` | -- | 2005 年 7 月 15 日 | 6.0-BETA1 的 Tier-1 平台映像构建完成、发布，并上传至 `ftp-master.FreeBSD.org`。 |
| 开始 `6.0-BETA2` 构建 | -- | 2005 年 8 月 1 日 | 开始为所有 Tier-1 平台构建第二个公开测试发行版。 |
| 发布 `6.0-BETA2` | -- | 2005 年 8 月 5 日 | 6.0-BETA2 的 Tier-1 平台映像构建完成、发布，并上传至 `ftp-master.FreeBSD.org`。 |
| 开始 `6.0-BETA3` 构建 | 2005 年 8 月 20 日 | 2005 年 8 月 25 日 | 开始为所有 Tier-1 平台构建第三个公开测试发行版。 |
| 发布 `6.0-BETA3` | 2005 年 8 月 22 日 | 2005 年 8 月 29 日 | 6.0-BETA3 的 Tier-1 平台映像构建完成、发布，并上传至 `ftp-master.FreeBSD.org`。 |
| 开始 `6.0-BETA4` 构建 | -- | 2005 年 9 月 3 日 | 开始为所有 Tier-1 平台构建第四个公开测试发行版。 |
| 发布 `6.0-BETA4` | -- | 2005 年 9 月 7 日 | 6.0-BETA4 的 Tier-1 平台映像构建完成、发布，并上传至 `ftp-master.FreeBSD.org`。 |
| 开始 `6.0-BETA5` 构建 | -- | 2005 年 9 月 17 日 | 开始为所有 Tier-1 平台构建第五个公开测试发行版。 |
| 发布 `6.0-BETA5` | -- | 2005 年 9 月 30 日 | 6.0-BETA5 的 Tier-1 平台映像构建完成、发布，并上传至 `ftp-master.FreeBSD.org`。 |
| `RELENG_6_0` 分支 | ~~2005 年 8 月 1 日~~ 待定 | 2005 年 10 月 9 日 | 创建新的发行分支。更新涉及的各分支上的 `newvers.sh` 和 `release.ent`。 |
| `src/` 解冻 | 待定 | -- | 解冻 `RELENG_6` 的 src。在发行版最终确定之前，继续与 `re@FreeBSD.org` 协调重要的签入。 |
| Ports 树打标签 | ~~2005 年 8 月 15 日~~ 2005 年 8 月 28 日 | 2005 年 8 月 28 日 | 为 `ports/` 添加 `RELEASE_6_0_0` 标签。 |
| Ports 树解冻 | ~~2005 年 8 月 15 日~~ 2005 年 8 月 28 日 | 2005 年 8 月 28 日 | `ports/` 树打标签后，将重新开放提交，但打标签之后的提交不会进入 6.0-RELEASE。 |
| 最终软件包构建开始 | ~~2005 年 8 月 15 日~~ 2005 年 8 月 28 日 | 2005 年 8 月 28 日 | Ports 集群和 [pointyhat](http://pointyhat.FreeBSD.org) 构建最终软件包。 |
| 构建 `6.0-RC1` | 2005 年 10 月 5 日 | 2005 年 10 月 9 日 | 开始为所有 Tier-1 平台构建第一个发行候选版本。 |
| 发布 `6.0-RC1` | 待定 | 2005 年 10 月 11 日 | 6.0-RC1 的 Tier-1 平台映像发布，并上传至 `ftp-master.FreeBSD.org`。 |
| 版本号提升 | 待定 | -- | [此处](https://www.freebsd.org/doc/en_US.ISO8859-1/articles/releng/article.html#VERSIONBUMP)列出的文件会更新，以反映 FreeBSD 6.0。 |
| `src/` 树打标签 | 待定 | -- | 为 `RELENG_6_0` 分支添加 `RELENG_6_0_0_RELEASE` 标签。 |
| 开始 `6.0-RELEASE` 构建 | 待定 | -- | 开始 6.0-RELEASE 的 Tier-1 构建。 |
| 提醒 `mirror-announce@FreeBSD.org` | 待定 | -- | 向 `mirror-announce@FreeBSD.org` 发送提醒邮件，让管理员有时间应对即将到来的负载高峰。站点管理员经常要求提前通知新的 ISO。 |
| 上传至 `ftp-master` | 待定 | -- | 发行版和软件包上传至 `ftp-master.FreeBSD.org`。 |
| 公告 | ~~2005 年 8 月 15 日~~ 待定 | -- | 在大多数镜像站点收到文件后发出公告。 |
| 移交至 secteam | 待定 | -- | 公告后一两周内，`RELENG_6_0` 分支移交给 FreeBSD 安全官团队。 |

## 更多信息

- [FreeBSD 6.0 开发者待办事项清单。](https://www.freebsd.org/releases/6.0R/todo/)
- [FreeBSD 6.0 代码冻结提交批准清单。](https://www.freebsd.org/releases/6.0R/approvals/)
- [FreeBSD 发布工程网站。](https://www.freebsd.org/releng/)
