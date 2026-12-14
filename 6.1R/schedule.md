# FreeBSD 6.1-RELEASE 发布计划

## 引言

这是 FreeBSD 6.1 的具体发布计划。有关发布工程过程的更多一般信息，请参阅网站上的[发布工程](https://www.freebsd.org/releng/)部分。

关于发布工程过程或质量保证问题的一般讨论，请发送至公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://docs.freebsd.org/en/books/faq/#mfc-glossary) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--: | :--: | :--: | :--: |
| 提醒公告 | -- | 2006 年 1 月 25 日 | 发布工程师向开发者发送公告邮件，附上 FreeBSD 6.1 发布的大致时间表。 |
| 代码冻结开始 | 2006 年 1 月 31 日 | 2006 年 1 月 31 日 | 此日期之后，所有对 HEAD 的提交都必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。对于例行的手册页/发行说明更新，某些高度活跃的文档提交者可豁免此规则。应向开发者以及 `stable@` 和 `qa@` 邮件列表发送提醒邮件。 |
| 宣布 Ports 冻结 | -- | 2006 年 2 月 5 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，确定为期一周的 Ports 冻结及 Ports 树打标签的日期。 |
| 开始 `6.1-BETA1` 构建 | 2006 年 2 月 5 日 | 2006 年 2 月 5 日 | 开始为所有 Tier-1 平台构建第一个公开测试发行版。 |
| 发布 `6.1-BETA1` | 2006 年 2 月 5 日 | 2006 年 2 月 5 日 | 6.1-BETA1 Tier-1 平台镜像构建完成、发布并上传至 `ftp-master.FreeBSD.org`。 |
| 开始 `6.1-BETA2` 构建 | 2006 年 2 月 19 日 | 2006 年 2 月 16 日 | 开始为所有 Tier-1 平台构建第二个公开测试发行版。 |
| 发布 `6.1-BETA2` | 2006 年 2 月 19 日 | 2006 年 2 月 20 日 | 6.1-BETA2 Tier-1 平台镜像构建完成、发布并上传至 `ftp-master.FreeBSD.org`。 |
| Ports 树冻结 | 2006 年 2 月 20 日 | 2006 年 2 月 23 日 | 冻结期间仅允许对 `ports/` 树进行经批准的提交。 |
| 开始 `6.1-BETA3` 构建 | -- | 2006 年 3 月 1 日 | 开始为所有 Tier-1 平台构建第三个公开测试发行版。 |
| 发布 `6.1-BETA3` | -- | 2006 年 3 月 3 日 | 6.1-BETA3 Tier-1 平台镜像构建完成、发布并上传至 `ftp-master.FreeBSD.org`。 |
| 开始 `6.1-BETA4` 构建 | 2006 年 3 月 12 日 | 2006 年 3 月 13 日 | 开始为所有 Tier-1 平台构建第四个公开测试发行版。 |
| 发布 `6.1-BETA4` | -- | 2006 年 3 月 14 日 | 6.1-BETA4 Tier-1 平台镜像构建完成、发布并上传至 `ftp-master.FreeBSD.org`。 |
| `RELENG_6_1` 分支 | ~~2006 年 3 月 5 日~~ 2006 年 4 月 5 日 | 2006 年 4 月 5 日 | 创建新的主版本分支。更新涉及的各分支上的 `newvers.sh` 和 `release.ent`。 |
| `src/` 解冻 | 待定 | -- | 解冻 `RELENG_6` src。在发行版最终确定之前，继续与 `re@FreeBSD.org` 协调重要的签入。 |
| 构建 `6.1-RC1` | ~~2006 年 3 月 5 日~~ 2006 年 4 月 5 日 | 2006 年 4 月 5 日 | 开始为所有 Tier-1 平台构建第一个发布候选版本。 |
| 发布 `6.1-RC1` | ~~2006 年 3 月 5 日~~ 2006 年 4 月 10 日 | -- | 6.1-RC1 Tier-1 平台镜像发布并上传至 `ftp-master.FreeBSD.org`。 |
| Ports 树打标签 | 2006 年 3 月 6 日 | 2006 年 3 月 14 日 | 为 `ports/` 添加 `RELEASE_6_1_0` 标签。 |
| Ports 树解冻 | 2006 年 3 月 6 日 | 2006 年 3 月 14 日 | `ports/` 树打标签后，`ports/` 树将重新开放提交，但打标签之后的提交不会进入 6.1-RELEASE。 |
| 最终软件包构建开始 | 待定 | -- | Ports 集群和 [pointyhat](http://pointyhat.FreeBSD.org) 构建最终软件包。 |
| 宣布 `doc/` 树 slush | 2006 年 3 月 6 日 | 2006 年 3 月 6 日 | 应向 `doc@` 发送即将到来的 `doc/` 树 slush 通知。 |
| `doc/` 树 slush | ~~2006 年 3 月 10 日~~ 2006 年 4 月 7 日 | 2006 年 4 月 7 日 | 从此时起，对 `en_US.ISO8859-1/` 子树的非必要提交应延迟到 `doc/` 树打标签之后，以便翻译团队有时间同步其工作。 |
| 构建 `6.1-RC2` | ~~2006 年 3 月 12 日~~ 2006 年 4 月 30 日 | 2006 年 4 月 30 日 | 开始为所有 Tier-1 平台构建第二个发布候选版本。 |
| 发布 `6.1-RC2` | ~~2006 年 3 月 12 日~~ 2006 年 5 月 2 日 | 2006 年 5 月 2 日 | 6.1-RC2 Tier-1 平台镜像发布并上传至 `ftp-master.FreeBSD.org`。 |
| `doc/` 树打标签 | ~~2006 年 3 月 13 日~~ 2006 年 4 月 10 日 | 2006 年 4 月 17 日 | `doc/` 子树版本号提升。为 `doc/` 添加 `RELEASE_6_1_0` 标签。`doc/` slush 在此时结束。 |
| 版本号提升 | ~~2006 年 3 月 17 日~~ 2006 年 5 月 7 日 | -- | 更新[此处](https://docs.freebsd.org/en/articles/releng/#version-bump)列出的文件，以反映 FreeBSD 6.1。 |
| `src/` 树打标签 | ~~2006 年 3 月 17 日~~ 2006 年 5 月 7 日 | 2006 年 5 月 7 日 | 为 `RELENG_6_1` 分支添加 `RELENG_6_1_0_RELEASE` 标签。 |
| 开始 `6.1-RELEASE` 构建 | ~~2006 年 3 月 17 日~~ 2006 年 5 月 7 日 | 2006 年 5 月 7 日 | 开始 6.1-RELEASE Tier-1 构建。 |
| 提醒 `mirror-announce@FreeBSD.org` | ~~2006 年 3 月 17 日~~ 2006 年 5 月 7 日 | -- | 向 `mirror-announce@FreeBSD.org` 发送提醒邮件，让管理员有时间为即将到来的负载高峰做准备。站点管理员经常要求提前通知新的 ISO。 |
| 上传至 `ftp-master` | ~~2006 年 3 月 19 日~~ 2006 年 5 月 8 日 | 2006 年 5 月 8 日 | 发行版和软件包上传至 `ftp-master.FreeBSD.org`。 |
| 公告 | ~~2006 年 3 月 20 日~~ 2006 年 5 月 8 日 | 2006 年 5 月 8 日 | 在大多数镜像站点接收到文件后发出公告。 |
| 移交至 secteam | 待定 | -- | 公告后一两周内，`RELENG_6_1` 分支移交给 FreeBSD 安全官团队。 |

## 更多信息

- [FreeBSD 6.1 开发者待办事项列表。](https://www.freebsd.org/releases/6.1R/todo/)
- [FreeBSD 6.1 代码冻结提交批准清单。](https://www.freebsd.org/releases/6.1R/approvals/)
- [FreeBSD 发布工程网站。](https://www.freebsd.org/releng/)
