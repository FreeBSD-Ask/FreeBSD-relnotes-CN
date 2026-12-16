# FreeBSD 7.3-RELEASE 发布计划

## 引言

这是 FreeBSD 7.3 发行版的具体发布计划。关于发行工程流程的更多一般性信息，请参阅网站上的[发行工程](https://www.freebsd.org/releng/)部分。

关于即将发布的版本与已知问题的一般性讨论，应发送至公开的 [freebsd-stable](mailto:FreeBSD-stable@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/freebsd-glossary.html#mfc-glossary) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--: | :--: | :--: | :--: |
| 发布计划公告 | — | 2010 年 1 月 23 日 | 发布工程师向 `freebsd-stable@` 发送公告邮件，说明 FreeBSD 7.3 发行版的大致时间表。 |
| 代码冻结开始 | 2010 年 1 月 22 日 | 2010 年 1 月 23 日 | 此日期之后，所有对 RELENG_7 的提交都必须经 [re@FreeBSD.org](mailto:re@FreeBSD.org) 批准。对于常规的手册页与发行说明更新，某些非常活跃的文档提交者可不受此规则限制。应向开发者以及 `stable@` 和 `qa@` 邮件列表发送预告邮件。 |
| `BETA1` 构建 | 2010 年 1 月 25 日 | 2010 年 1 月 27 日 | 开始 BETA1 构建。 |
| 公告 `doc/` 树 slush | — | 2010 年 1 月 31 日 | 应向 `doc@` 发送即将进入 `doc/` 树 slush 状态的通知。 |
| `doc/` 树 slush | 2010 年 2 月 5 日 | 2010 年 2 月 5 日 | 从此时起直到 `doc/` 树打上标签，对 `en_US.ISO8859-1/` 子树的非必要提交应推迟，以便翻译团队有时间同步其工作。 |
| `doc/` 树打上标签 | 2010 年 2 月 10 日 | 2010 年 2 月 10 日 | 提升 `doc/` 子树的版本号。为 `doc/` 打上 `RELEASE_7_3_0` 标签。`doc/` slush 此时结束。 |
| Ports 树功能冻结 | 2010 年 2 月 8 日 | 2010 年 2 月 15 日 | 冻结期间，仅允许对 `ports/` 树进行功能安全的提交。 |
| `RELENG_7_3` 分支 | — | 2010 年 2 月 10 日 | 创建新的发行分支。更新相关各分支上的 `newvers.sh` 和 `release.ent`。 |
| `RC1` 构建 | 2010 年 2 月 8 日 | 2010 年 2 月 10 日 | 开始 RC1 构建。 |
| `RC2` 构建 | 2010 年 2 月 22 日 | 2010 年 3 月 1 日 | 开始 RC2 构建。 |
| `RELENG_7_3_0_RELEASE` 打上标签 | — | 2010 年 3 月 21 日 | 在 RELENG_7_3 分支上设置 7.3-RELEASE 的发行标签。 |
| `RELEASE` 构建 | — | 2010 年 3 月 21 日 | 开始 RELEASE 构建。 |
| 公告 | ~~2010 年 3 月 1 日~~ 2010 年 3 月 23 日 | 2010 年 3 月 23 日 | 在大多数镜像站点收到文件后发送公告。 |

## 附加信息

- [FreeBSD 7.3 状态页面](http://wiki.FreeBSD.org/Releng/7.3TODO)。
- [FreeBSD 发行工程网站](https://www.freebsd.org/releng/)。
