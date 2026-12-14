# FreeBSD 4.9-RELEASE 质量保证

## 目标

为持续改进发布工程流程，我们确定了一些在候选发行版阶段需要大量质量保证测试的领域。下面列出了我们认为 4.9-RELEASE 中最值得关注的更改，因为它们涉及对系统的重大更改，或在发行前的开发周期很晚才加入。总的来说，我们在 QA 过程中的目标是检查以下几方面：

- 相较于先前发行版中已有的功能，系统在稳定性、正确性、互操作性或性能方面没有出现退化。
- 新功能在稳定性、正确性、互操作性或性能方面带来了预期的改进。

为了有效判断这一点，最好在多样化的环境中测试系统，施加各种工作负载，迫使系统在正常规格之内和之外运行。通常应特别关注系统在其他厂商的系统协同使用时保持（或新增）正确运行的能力。

## 需仔细探索的功能：

- 一个影响 IPFW2“limit”规则的 bug 在发行周期很晚时才修复；其他 ipfw2 功能应不受影响。我们希望听取有关 4.9-RC3 中 IFPW2 的任何反馈。
- [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具已更新，支持多种邮件传输代理（MTA）。因此，熟悉的 Network Services 菜单经过了修改，新增了一个名为 Mail 的选项。
- `xl` 驱动程序最近已更新，除其他改进外，还具备了完整的 busdma 支持。此驱动程序现在可以在启用了 PAE 的大内存系统上工作。
- 使用大内存配置（大于 4G）的用户应探索 4.9-RELEASE 中最近新增的 **PAE** 支持。

[发行说明](https://www.freebsd.org/releases/4.9R/relnotes/)始终是寻找可测试内容的好去处。

## 已知问题

- 当系统安装了某些 SATA 控制器时，内核在设备配置期间会完全挂起。（[补丁](http://people.FreeBSD.org/~jhb/patches/sata.patch)）
- 4.9-PRE 在负载很重的 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 系统上可重现地发生内核恐慌。[PR](http://www.FreeBSD.org/cgi/query-pr.cgi?pr=kern/57174)
