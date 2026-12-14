# FreeBSD 5.1-RELEASE 发布计划

## 引言

这是 FreeBSD 5.1 发行的具体发布计划。有关发布工程过程的更多一般信息，请参阅网站上的[发布工程](https://www.freebsd.org/releng/)部分。

有关发布工程过程或质量保证问题的一般讨论，请发送至公开的 [FreeBSD-qa](mailto:FreeBSD-qa@FreeBSD.org) 邮件列表。[MFC](https://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/misc.html#DEFINE-MFC) 请求应发送至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

FreeBSD 5.1 的主要功能之一将是进一步完善 FreeBSD 5.0 中引入的重新改造的 SMP 支持。

FreeBSD 5.1 将继续从 5-CURRENT 开发流发布。有关达到 5-STABLE 的里程碑的更多详情，请参见 [5-STABLE 路线图](http://docs.freebsd.org/doc/5.1-RELEASE/usr/share/doc/en_US.ISO8859-1/articles/5-roadmap/index.html) 页面。

当前的发布工程 [TODO 列表](https://www.freebsd.org/releases/5.1R/todo.html) 也可用。此列表在发布周期内定期更新。

## 计划

| 操作 | 预期 | 实际 | 描述 |
| :--- | :--- | :--- | :--- |
| `-CURRENT` 代码冻结 | 2003 年 5 月 5 日 | 2003 年 5 月 5 日 | 5.1 的 `src/` 代码冻结。对 `HEAD` 的提交需要 `re@FreeBSD.org` 批准。 |
| `5.1-BETA` | 2003 年 5 月 5 日 | 2003 年 5 月 15 日 | x86、alpha、sparc64 和 ia64 的 `5.1-BETA` 发行版。 |
| `5.1-BETA2` | 2003 年 5 月 19 日 | 2003 年 5 月 22 日 | x86、alpha、sparc64 和 ia64 的第二个 `5.1-BETA` 发行版。 |
| `RELENG_5_1` 分支创建 | 2003 年 5 月 30 日 | 2003 年 5 月 31 日 | 为发行版从 `HEAD` 分出 `src/` 分支。注意：此时不会创建 `RELENG_5` 分支。 |
| 关闭 `RELENG_5_1` 的调试 | 2003 年 5 月 30 日 | 2003 年 5 月 31 日 | 关闭 WITNESS、INVARIANTS 和 malloc 调试选项，与 5.0 的做法类似。 |
| 第一个发行候选版 | 2003 年 5 月 30 日 | 2003 年 6 月 1 日 | x86、alpha、sparc64 和 ia64 镜像发布并上传至 `ftp-master.FreeBSD.org`。 |
| `src/` 解冻 | 2003 年 5 月 30 日 | 2003 年 5 月 31 日 | 解冻 `HEAD` 源码。继续与 `re@FreeBSD.org` 协调重要提交，以推进 `5-STABLE`。 |
| Ports 树打标签 | 2003 年 5 月 30 日 | 2003 年 5 月 27 日 | Ports 的 `RELEASE_5_1_0` 标签的暂定日期。 |
| 版本号更新 | 2003 年 6 月 2 日 | 2003 年 6 月 3 日 | [此处](https://www.freebsd.org/doc/en_US.ISO8859-1/articles/releng/article.html#VERSIONBUMP)列出的文件将更新以反映 FreeBSD 5.1。 |
| `src/` 树打标签 | 2003 年 6 月 2 日 | 2003 年 6 月 4 日 | 用 `RELENG_5_1_0_RELEASE` 标记 `RELENG_5_1` 分支。 |
| `doc/` 树打标签 | 2003 年 6 月 2 日 | 2003 年 5 月 30 日 | 用 `RELEASE_5_1_0` 标记 `doc/` 树。 |
| 最终构建 | 2003 年 6 月 2 日 | 2003 年 6 月 4 日 | 开始 x86、alpha、sparc64、ia64 和 pc98 构建。 |
| 通知 `hubs@FreeBSD.org` | 2003 年 6 月 5 日 | 2003 年 6 月 5 日 | 向 `hubs@FreeBSD.org` 发送提醒邮件，让管理员有时间准备应对即将到来的负载高峰。站点管理员经常要求提前通知新的 ISO。 |
| 上传至 `ftp-master` | 2003 年 6 月 5 日 | 2003 年 6 月 8 日 | 发行版和软件包上传至 `ftp-master.FreeBSD.org`。 |
| FreeBSD 5.1 发布 | 2003 年 6 月 9 日 | 2003 年 6 月 9 日 | FreeBSD 5.1 在邮件列表中公告。 |
| FreeBSD 5.1 新闻稿 | 2003 年 6 月 9 日 | 2003 年 6 月 9 日 | 正式的新闻稿声明正在准备中，应在此时间发布到 `www.FreeBSD.org` 网站和各技术出版物。 |
