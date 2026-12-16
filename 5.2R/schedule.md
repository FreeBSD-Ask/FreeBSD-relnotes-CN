# FreeBSD 5.2-RELEASE 发布计划

## 引言

这是 FreeBSD 5.2 的具体发布计划。有关发布工程过程的更多一般信息，请参阅网站上的[发布工程](https://www.freebsd.org/releng/index.html)部分。

关于发布工程过程或质量保证问题的一般讨论，请发送至公开的 [FreeBSD-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/misc.html#DEFINE-MFC) 请求请发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

FreeBSD 5.2 将继续从 5-CURRENT 开发流发布。有关达到 5-STABLE 的里程碑的更多详情，请参阅 [5-STABLE 路线图](http://docs.freebsd.org/doc/5.2-RELEASE/usr/share/doc/en_US.ISO8859-1/articles/5-roadmap/index.html)页面。

当前的发布工程 [TODO 列表](https://www.freebsd.org/releases/5.2R/todo.html) 也可用。此列表在发布周期内定期更新。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| `src/` 树冻结 | 2003 年 11 月 17 日 | 2003 年 11 月 18 日 | 在 `HEAD` 分支上宣布 5.2 的 `src/` 代码冻结。对 `HEAD` 的提交需要 `re@FreeBSD.org` 批准。 |
| `ports/` 树冻结 | 2003 年 11 月 17 日 | 2003 年 11 月 19 日 | 宣布 5.2 的 `ports/` 代码冻结。对 `ports/` 的提交需要 `portmgr@FreeBSD.org` 批准。 |
| 开始 `5.2-BETA` 构建 | 2003 年 11 月 17 日 | 2003 年 11 月 24 日 | 开始为所有 Tier-1 平台构建 5.2-BETA disc1 和 disc2。 |
| 发布 `5.2-BETA` | 2003 年 11 月 19 日 | 2003 年 11 月 26 日 | 5.2-BETA tier-1 平台镜像发布并上传至 `ftp-master.FreeBSD.org`。 |
| `RELENG_5_2` 分支创建 | 2003 年 12 月 1 日 | 2003 年 12 月 6 日 | 为发行版从 `HEAD` 分支 `src/`。注意：此时不会创建 `RELENG_5` 分支。 |
| 关闭 `RELENG_5_2` 调试 | 2003 年 12 月 1 日 | 2003 年 12 月 6 日 | 关闭 WITNESS、INVARIANTS 和 malloc 调试选项，类似于 5.1 的做法。 |
| 开始 `5.2-RC1` 构建 | 2003 年 12 月 1 日 | 2003 年 12 月 7 日 | 开始为所有 Tier-1 平台构建 5.2-RC1 disc1 和 disc2。 |
| `src/` 解冻 | 2003 年 12 月 1 日 | 2003 年 12 月 6 日 | 解冻 `HEAD` src。继续与 `re@FreeBSD.org` 协调重要的提交，以推进 `5-STABLE`。 |
| 发布 `5.2-RC1` | 2003 年 12 月 3 日 | 2003 年 12 月 10 日 | 5.2-RC1 tier-1 平台镜像发布并上传至 `ftp-master.FreeBSD.org`。 |
| Ports 树打标签 | 2003 年 12 月 3 日 | 2003 年 12 月 3 日 | Ports 的 `RELEASE_5_2_0` 标签的暂定日期。 |
| `doc/` 树进入冻结缓冲期 | 2003 年 12 月 8 日 | 2003 年 12 月 9 日 | 宣布 5.2 的 `doc/` 冻结缓冲期。从此时到 `doc/` 树打标签为止，非关键变更应推迟，以便翻译团队有时间完成其发行工作。 |
| 开始 `5.2-RC2` 构建 | 2003 年 12 月 19 日 | 2003 年 12 月 21 日 | 开始为所有 Tier-1 平台构建 5.2-RC2 disc1 和 disc2。 |
| 发布 `5.2-RC2` | 2003 年 12 月 21 日 | 2003 年 12 月 23 日 | 5.2-RC2 tier-1 平台镜像发布并上传至 `ftp-master.FreeBSD.org`。 |
| `doc/` 树打标签 | 2003 年 12 月 12 日 | 2003 年 12 月 12 日 | 用 `RELEASE_5_2_0` 为 `doc/` 树打标签。 |
| 版本号提升 | 2004 年 1 月 | 2004 年 1 月 11 日 | [此处](https://www.freebsd.org/doc/en_US.ISO8859-1/articles/releng/article.html#VERSIONBUMP)列出的文件会更新以反映 FreeBSD 5.2。 |
| `src/` 树打标签 | 2004 年 1 月 | 2004 年 1 月 11 日 | 用 `RELENG_5_2_0_RELEASE` 为 `RELENG_5_2` 分支打标签。 |
| 开始 `5.2-RELEASE` 构建 | 2004 年 1 月 | 2004 年 1 月 11 日 | 开始 5.2-RELEASE Tier-1 构建。 |
| 通知 `mirror-announce@FreeBSD.org` | 2004 年 1 月 | 2004 年 1 月 11 日 | 向 `mirror-announce@FreeBSD.org` 发送预告邮件，让管理员有时间准备即将到来的负载高峰。站点管理员经常要求为新的 ISO 提前通知。 |
| 上传至 `ftp-master` | 2004 年 1 月 | 2004 年 1 月 11 日 | 发行版和软件包上传至 `ftp-master.FreeBSD.org`。 |
| 宣布 FreeBSD 5.2 | 2004 年 1 月 | 2004 年 1 月 12 日 | FreeBSD 5.2 向邮件列表公布。 |
| FreeBSD 5.2 新闻稿 | 2004 年 1 月 | 2004 年 1 月 12 日 | 正式的新闻稿声明正在筹备中，应在此刻发布到 `www.FreeBSD.org` 网站和各技术刊物。 |
