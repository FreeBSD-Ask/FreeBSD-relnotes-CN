# FreeBSD 6.2-RELEASE 待办事项

以下是一份需要为 FreeBSD 6.2 解决而未决的问题清单。如果你对本清单有任何更新，请发送电子邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

- [重大问题](https://www.freebsd.org/releases/6.2R/todo.html#major)
- [测试重点](https://www.freebsd.org/releases/6.2R/todo.html#testing)
- [内核压力测试套件发现的问题](https://www.freebsd.org/releases/6.2R/todo.html#stresstest)

## 6.2-RELEASE 的重大问题

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| 暂无待处理的重大问题。 | | | |

## 6.2-RELEASE 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 稳定性修复 | 需要测试 | Scott Long | 2006 年 10 月 24 日前后，若干针对 [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 的稳定性修复从 HEAD 合并到了 RELENG_6。初步测试结果令人满意，但更多的测试报告会很有帮助。 |
| [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 稳定性修复 | 需要测试 | Scott Long、Jack F. Vogel、Gleb Smirnoff、Kris Kennaway | 自 8 月以来，[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动中观察到了若干难以诊断的稳定性问题。截至 2006 年 10 月 27 日，Intel 提供的新版驱动（版本 6.2.9）已提交到 RELENG_6 进行测试。**更新**：2006 年 11 月 10 日提交的额外更改修复了另外一些观察到的稳定性问题，并恢复了缺失的 jumbo 帧功能。 |
| [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 内核选择修复 | 需要测试 | Erwin Lansing | [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中的一个缺陷可能导致：如果用户没有从发行版菜单中选择发行版，它就无法在新磁盘上安装内核。据信此问题已于 2006 年 10 月 29 日修复，但还需要更多测试。 |
| [ggated(8)](https://man.freebsd.org/cgi/man.cgi?query=ggated&sektion=8&format=html) | 需要测试 | Paweł Jakub Dawidek | 最近提交的 [ggated(8)](https://man.freebsd.org/cgi/man.cgi?query=ggated&sektion=8&format=html) 补丁据信修复了一些相当严重的问题，如 PR [kern/104829](http://www.FreeBSD.org/cgi/query-pr.cgi?pr=104829) 中所报告的那样。 |
| [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 修复 | 需要测试 | Konstantin Belousov | [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 中的若干死锁和锁定错误已修复。 |
| [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 修复 | 需要测试 | Martin Blapp | 针对 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 层中已知问题的若干变通方案已提交。 |

## 压力测试引发的内核 panic

系统一直在接受 Peter Holm 的[内核压力测试套件](http://www.holm.cc/stress/)的测试。以下问题最近由该测试套件发现。
