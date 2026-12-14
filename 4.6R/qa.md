# FreeBSD 4.6-RELEASE 质量保证

## 目标

为持续改进发布工程流程，我们在候选发布阶段确定了若干需要大量质量保证测试的领域。下面列出了 4.6-PRERELEASE 中我们认为最值得关注的变更，因为它们涉及对系统的重大修改，或者在临近发布的开发周期后期才加入。总体而言，QA 过程的目标是检查若干方面：

- 系统在先前版本已有特性的稳定性、正确性、互操作性和性能方面没有出现退步。
- 新特性在稳定性、正确性、互操作性或性能方面带来了预期的改进。

为有效判断这一点，宜在多样化的环境中测试系统，施加各种工作负载，迫使系统在正常规格之内和之外运行。通常尤其应关注系统与其他厂商的系统配合使用时能否持续（或新增）正确运行的能力。

## 需要仔细探索的特性

- DHCP 客户端支持。本发行版将对 ISC DHCP 客户端（v3.0.1 RC8）进行重大更新。常见情况已经过充分测试，但在更苛刻或不寻常的环境中进行测试会有所帮助。特别是新的动态 DNS 更新功能尚未得到充分测试。
- [sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 升级。ISDN 项目（i4b）曾维护 SyncPPP 驱动的一个派生版本，i4b 项目的贡献者对其做了许多增强和错误修复。另一方面，常规源码树中 sppp 驱动的其他改进和错误修复没有回馈到该版本，最终发展出了两个不同的 SyncPPP 驱动。几个月前，i4b 版本已被合并回 FreeBSD-current，这些变更如今也已并入 FreeBSD-stable，从而消除了 i4b 的独立版本。sppp 用户（两种版本的用户）应仔细测试新版本。以前使用 i4b 版本的用户应发现所有这些改进仍然存在（最值得注意的是 VJ 头压缩）。在硬件（HDLC）设备（如 [ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) 或 [sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html)）上使用 sppp 的用户应该不会遇到故障，但可能会注意到 VJ 头压缩的协商现在默认启用。使用 [spppcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=spppcontrol&sektion=8&format=html) 修改默认行为。请将你发现的任何故障或异常报告至 <joerg@FreeBSD.org>。
- XFree86 4.2.0。sysinstall 现在安装 XFree86 4.2.0 而不是 XFree86 3.3.6；XFree86 安装现在使用“普通”二进制软件包，而不是过去发行版中的特殊 tarball。Ports 基础设施现在将 XFree86 版本 4 作为满足依赖关系的默认版本。

[发行说明](https://www.freebsd.org/releases/4.6R/relnotes/)始终是查找可测试内容的好地方。

## 已知问题

- 由于 sysinstall 中的缓冲区截断，4.6-RC1 中的 GNOME 元 Port（`x11/gnome`）无法正确安装。此问题已修复，在 4.6-RC2（以及任何后续候选发布快照）中可正常工作。
- [nslookup(1)](https://man.freebsd.org/cgi/man.cgi?query=nslookup&sektion=1&format=html) 在 4.6-RC1 和 4.6-RC2 中有一些 bug。这些 bug 已得到修正，从 4.6-RC3 起应能正常工作。
- 一些用户报告了带标记队列（tagged queueing）和 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动的稳定性问题。这些问题仅在主板上的 ATA 通道使用标记（tags）时出现。
- TCP 默认窗口大小可能存在一些问题（参见 kern/34801）。4.6-RELEASE 的默认窗口大小已从 65536 减小到 57344。（需要勘误项。）
- 一些 XFree86 配置工具会将生成的配置文件写到 sysinstall 不会查找的位置，从而使从 sysinstall 内部启动的 XFree86 安装变得复杂。4.6-RELEASE 中已将这些位置改为 **/etc/X11/XF86Config**。（需要勘误项。）
- Ports 树中的一些文件名过长，导致 sysinstall 之后出现奇怪的 **/usr/@LongLink** 文件。4.6-RELEASE 中已缩短这些文件名。
- 在某些情况下，dhclient 可能陷入无限循环。
