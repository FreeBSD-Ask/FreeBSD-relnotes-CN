# FreeBSD 6.4-RELEASE 发布计划

## 引言

这是 FreeBSD 6.4 发布的具体时间表。有关发布工程流程的更多通用信息，请参阅网站上的[发布工程](https://www.freebsd.org/releng/)部分。

关于发布工程流程或质量保证问题的常规讨论，应发送至公开的 [freebsd-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/freebsd-glossary.html#mfc-glossary) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| 提醒公告 | -- | 2008 年 8 月 22 日 | 发布工程师向开发者发送公告邮件，说明 FreeBSD 6.4 发布的大致时间表。 |
| 宣布 Ports 冻结 | -- | 2008 年 8 月 22 日 | `portmgr@` 的某位成员应向 `freebsd-ports@` 发送邮件，确定为期一周的 Ports 冻结和 Ports 树打标签的日期。 |
| 代码冻结开始 | 2008 年 8 月 29 日 | 2008 年 9 月 2 日 | 此日期之后，所有提交到 HEAD 的更改都必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。少数极为活跃的文档提交者在进行常规手册页/发行说明更新时不受此规则限制。应向开发者以及 `stable@` 和 `qa@` 邮件列表发送预告邮件。 |
| 宣布 `doc/` 树 slush | 待定 | -- | 应将 `doc/` 树即将进入 slush 状态的通知发送至 `doc@`。 |
| Ports 树冻结 | 2008 年 9 月 8 日 | 2008 年 9 月 8 日 | 冻结期间，只有经过批准的提交才允许进入 `ports/` 树。 |
| `doc/` 树 slush | 2008 年 9 月 8 日 | 2008 年 9 月 8 日 | 从此时起直到 `doc/` 树打标签之后，应推迟对 `en_US.ISO8859-1/` 子树的非必要提交，以便翻译团队有时间同步其工作。 |
| `doc/` 树打标签 | 2008 年 9 月 15 日 | 2008 年 9 月 16 日 | 提升 `doc/` 子树的版本号。为 `doc/` 打上 `RELEASE_6_4_0` 标签。`doc/` 的 slush 状态此时结束。 |
| `BETA1` 构建 | 2008 年 9 月 1 日 | 2008 年 9 月 5 日 | 开始 `BETA1` 构建。 |
| `RELENG_6_4` 分支 | 2008 年 9 月 6 日 | 2008 年 10 月 2 日 | 创建新的发布分支。更新涉及的各分支上的 `newvers.sh` 和 `release.ent`。 |
| `RC1` 构建 | 2008 年 9 月 8 日 | 2008 年 10 月 5 日 | 开始 `RC1` 构建。 |
| Ports 树打标签 | 2008 年 9 月 15 日 | 2008 年 9 月 22 日 | 为 `ports/` 打上 `RELEASE_6_4_0` 标签。 |
| Ports 树解冻 | 2008 年 9 月 15 日 | 2008 年 9 月 22 日 | `ports/` 树打标签之后将重新开放提交，但打标签之后的提交不会进入 6.4-RELEASE。 |
| 最终软件包构建开始 | 2008 年 9 月 15 日 | 2008 年 9 月 22 日 | Ports 集群和 [pointyhat](http://pointyhat.FreeBSD.org) 构建最终的软件包。 |
| `RC2` 构建 | 2008 年 9 月 22 日 | 2008 年 11 月 2 日 | 开始 `RC2` 构建。 |
| `RELEASE` 构建 | 2008 年 11 月 12 日 | 2008 年 11 月 26 日 | 开始 `RELEASE` 构建。 |
| 公告 | ~~2008 年 10 月 6 日~~ | 2008 年 11 月 28 日 | 在大多数镜像站点收到文件后发布公告。 |
| 移交安全团队 | 待定 | 2008 年 12 月 12 日 | `RELENG_6_4` 分支在公告发布后一两周内移交给 FreeBSD 安全官团队。 |

## 附加信息

- [FreeBSD 发布工程网站](https://www.freebsd.org/releng/)
