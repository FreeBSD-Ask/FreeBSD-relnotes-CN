# FreeBSD 7.0-RELEASE 发布计划

## 引言

这是 FreeBSD 7.0 的具体发布计划。有关发布工程过程的更多通用信息，请参阅网站上的 [发布工程](https://www.freebsd.org/releng/) 部分。

关于发布工程过程或质量保证问题的常规讨论，请发送至公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/misc.html#DEFINE-MFC) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | 待定 | 2007 年 10 月 15 日 | 发布工程师向开发者发送公告邮件，附上 FreeBSD 7.0 发行的大致时间表。 |
| 宣布 Ports 冻结 | 2007 年 10 月 23 日 | 2007 年 10 月 23 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，确定为期一周的 Ports 冻结及 Ports 树打标签的日期。 |
| 代码冻结开始 | 2007 年 6 月 18 日 | 2007 年 6 月 19 日 | 此日期之后，所有对 HEAD 的提交必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。某些高度活跃的文档提交者对于常规的手册页/发行说明更新不受此规则限制。应向开发者以及 `stable@` 和 `qa@` 列表发送提醒邮件。 |
| 宣布 `doc/` 树 slush | 待定 | 2007 年 11 月 19 日 | 应向 `doc@` 发送即将到来的 `doc/` 树 slush 的通知。 |
| Ports 树冻结 | 2007 年 10 月 30 日 | 2007 年 10 月 30 日 | 冻结期间仅允许对 `ports/` 树进行经批准的提交。 |
| `doc/` 树 slush | 2007 年 11 月 25 日 | 2007 年 11 月 25 日 | 此时起应延迟对 `en_US.ISO8859-1/` 子树的非必要提交，直到 `doc/` 树打标签之后，以便翻译团队有时间同步其工作。 |
| `doc/` 树打标签 | 2007 年 12 月 5 日 | 2007 年 12 月 5 日 | `doc/` 子树版本号提升。为 `doc/` 添加 `RELEASE_7_0_0` 标签。`doc/` slush 在此时结束。 |
| `RELENG_7` 分支 | -- | 2007 年 10 月 11 日 | 创建新的主版本分支。更新涉及各分支的 `newvers.sh` 和 `release.ent`。 |
| `BETA1` 构建 | 2007 年 10 月 17 日 | 2007 年 10 月 19 日 | 开始 `BETA1` 构建。 |
| `BETA2` 构建 | 2007 年 10 月 31 日 | 2007 年 10 月 31 日 | 开始 `BETA2` 构建。 |
| `BETA3` 构建 | 2007 年 11 月 14 日 | 2007 年 11 月 16 日 | 开始 `BETA3` 构建。 |
| `BETA4` 构建 | 2007 年 11 月 28 日 | 2007 年 12 月 2 日 | 开始 `BETA4` 构建。 |
| `RELENG_7_0` 分支 | 2007 年 12 月 12 日 | 2007 年 12 月 22 日 | 创建新的发行分支。更新涉及各分支的 `newvers.sh` 和 `release.ent`。 |
| `RC1` 构建 | 2007 年 12 月 12 日 | 2007 年 12 月 22 日 | 开始 `RC1` 构建。 |
| `RC2` 构建 | 2008 年 1 月 28 日 | 2008 年 2 月 7 日 | 开始 `RC2` 构建。 |
| Ports 树打标签 | 2007 年 12 月 14 日 | 2007 年 12 月 11 日 | 为 `ports/` 添加 `RELEASE_7_0_0` 标签。 |
| Ports 树解冻 | 2007 年 12 月 14 日 | 2007 年 12 月 11 日 | `ports/` 树打标签后，`ports/` 树将重新开放提交，但打标签后的提交不会进入 7.0-RELEASE。 |
| 最终软件包构建开始 | 2007 年 12 月 14 日 | 2007 年 12 月 12 日 | Ports 集群和 [pointyhat](http://pointyhat.FreeBSD.org) 构建最终软件包。 |
| `RELEASE` 构建 | 2008 年 2 月 11 日 | 2008 年 2 月 23 日 | 开始 `RELEASE` 构建。 |
| 公告 | 2008 年 2 月 26 日 | 2008 年 2 月 27 日 | 在大多数镜像站点接收到文件后发出公告。 |
| 移交至 secteam | 待定 | 2008 年 3 月 5 日 | 公告后一两周内，`RELENG_7_0` 分支移交给 FreeBSD 安全官团队。 |

## 更多信息

- [FreeBSD 7.0 开发者待办事项列表](https://www.freebsd.org/releases/7.0R/todo/)。
- [FreeBSD 7.0 代码冻结提交批准清单](https://www.freebsd.org/releases/7.0R/approvals/)。
- [FreeBSD 发布工程网站](https://www.freebsd.org/releng/)。
