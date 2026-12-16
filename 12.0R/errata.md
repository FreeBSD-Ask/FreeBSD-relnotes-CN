# FreeBSD 12.0-RELEASE 勘误

## 摘要

本文列出 FreeBSD 12.0-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及与软件或文档相关、可能影响其运行或可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 12.0-RELEASE 的勘误文档将维护至 FreeBSD 13.0-RELEASE 发布为止。

## 目录

- [引言](https://www.freebsd.org/releases/12.0R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/12.0R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/12.0R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/12.0R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/12.0R/errata.html#late-news)

## 引言

本勘误文档包含有关 FreeBSD 12.0-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的情况，或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何为该位置保持最新镜像的站点。

FreeBSD 12-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-18:15.bootpd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:15.bootpd.asc) | 2018 年 12 月 19 日 | 缓冲区溢出 |
| [FreeBSD-SA-19:01.syscall](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:01.syscall.asc) | 2019 年 2 月 5 日 | 内核数据寄存器泄漏 |
| [FreeBSD-SA-19:02.fd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:02.fd.asc) | 2019 年 2 月 5 日 | 文件描述引用计数泄漏 |
| [FreeBSD-SA-19:03.wpa](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:03.wpa.asc) | 2019 年 5 月 14 日 | 多个漏洞 |
| [FreeBSD-SA-19:04.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:04.ntp.asc) | 2019 年 5 月 14 日 | [ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 中的需认证的拒绝服务 |
| [FreeBSD-SA-19:05.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:05.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 IPv6 分片重组导致的内核 panic |
| [FreeBSD-SA-19:06.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:06.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 ICMP/ICMP6 数据包过滤绕过 |
| [FreeBSD-SA-19:07.mds](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:07.mds.asc) | 2019 年 5 月 14 日 | 微架构数据采样 |
| [FreeBSD-SA-19:08.rack](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:08.rack.asc) | 2019 年 6 月 19 日 | 非默认 RACK TCP 协议栈中的资源耗尽 |
| [FreeBSD-SA-19:09.iconv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:09.iconv.asc) | 2019 年 7 月 2 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-19:10.ufs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:10.ufs.asc) | 2019 年 7 月 2 日 | 内核栈信息泄露 |
| [FreeBSD-SA-19:11.cd_ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:11.cd_ioctl.asc) | 2019 年 7 月 2 日 | [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 中的权限提升 |
| [FreeBSD-SA-19:12.telnet](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:12.telnet.asc) | 2019 年 7 月 24 日 | 多个漏洞 |
| [FreeBSD-SA-19:13.pts](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:13.pts.asc) | 2019 年 7 月 24 日 | 释放后写入漏洞 |
| [FreeBSD-SA-19:15.mqueuefs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:15.mqueuefs.asc) | 2019 年 7 月 24 日 | 引用计数溢出 |
| [FreeBSD-SA-19:16.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:16.bhyve.asc) | 2019 年 7 月 24 日 | [xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) 越界读取 |
| [FreeBSD-SA-19:17.fd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:17.fd.asc) | 2019 年 7 月 24 日 | 引用计数泄漏 |
| [FreeBSD-SA-19:18.bzip2](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:18.bzip2.asc) | 2019 年 8 月 6 日 | 多个漏洞 |
| [FreeBSD-SA-19:19.mldv2](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:19.mldv2.asc) | 2019 年 8 月 6 日 | 越界内存访问 |
| [FreeBSD-SA-19:20.bsnmp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:20.bsnmp.asc) | 2019 年 8 月 6 日 | 消息长度验证不足 |
| [FreeBSD-SA-19:21.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:21.bhyve.asc) | 2019 年 8 月 6 日 | 对客体提供的数据验证不足 |
| [FreeBSD-SA-19:22.mbuf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:22.mbuf.asc) | 2019 年 8 月 20 日 | IPv6 远程拒绝服务 |
| [FreeBSD-SA-19:23.midi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:23.midi.asc) | 2019 年 8 月 20 日 | 内核内存泄露 |
| [FreeBSD-SA-19:24.mqueuefs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:24.mqueuefs.asc) | 2019 年 8 月 20 日 | 引用计数溢出 |
| [FreeBSD-SA-19:25.mcepsc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:25.mcepce.asc) | 2019 年 11 月 12 日 | 页面大小变更时的机器检查异常 |
| [FreeBSD-SA-19:26.mcu](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:26.mcu.asc) | 2019 年 11 月 12 日 | Intel CPU 微码更新 |
| [FreeBSD-SA-20:01.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:01.libfetch.asc) | 2020 年 1 月 28 日 | [fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-20:02.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:02.ipsec.asc) | 2020 年 1 月 28 日 | 缺少防重放窗口检查 |
| [FreeBSD-SA-20:03.thrmisc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:03.thrmisc.asc) | 2020 年 1 月 28 日 | 内核栈数据泄露 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-19:01.cc_cubic](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:01.cc_cubic.asc) | 2019 年 1 月 9 日 | 使用 CUBIC 拥塞控制时连接停滞 |
| [FreeBSD-EN-19:02.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:02.tcp.asc) | 2019 年 1 月 9 日 | 发生丢包时 TCP 连接可能停滞并最终失败 |
| [FreeBSD-EN-19:03.sqlite](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:03.sqlite.asc) | 2019 年 1 月 9 日 | sqlite 更新 |
| [FreeBSD-EN-19:04.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:04.tzdata.asc) | 2019 年 1 月 9 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:06.dtrace](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:06.dtrace.asc) | 2019 年 2 月 5 日 | DTrace 与启用 SMAP 的系统不兼容 |
| [FreeBSD-EN-19:07.lle](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:07.lle.asc) | 2019 年 2 月 5 日 | LLE 表查找代码的竞争条件 |
| [FreeBSD-EN-19:08.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:08.tzdata.asc) | 2019 年 5 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:09.xinstall](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:09.xinstall.asc) | 2019 年 5 月 14 日 | [install(1)](https://man.freebsd.org/cgi/man.cgi?query=install&sektion=1&format=html) 在部分匹配的相对路径下失效 |
| [FreeBSD-EN-19:10.scp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:10.scp.asc) | 2019 年 5 月 14 日 | [scp(1)](https://man.freebsd.org/cgi/man.cgi?query=scp&sektion=1&format=html) 客户端中的文件名验证不足 |
| [FreeBSD-EN-19:11.net](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:11.net.asc) | 2019 年 6 月 19 日 | 网络协议栈中的锁定不正确 |
| [FreeBSD-EN-19:12.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:12.tzdata.asc) | 2019 年 7 月 2 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:13.mds](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:13.mds.asc) | 2019 年 7 月 24 日 | Intel CPU 漏洞缓解措施导致系统崩溃 |
| [FreeBSD-EN-19:14.epoch](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:14.epoch.asc) | 2019 年 8 月 6 日 | 锁定不正确 |
| [FreeBSD-EN-19:15.libunwind](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:15.libunwind.asc) | 2019 年 8 月 6 日 | 异常处理不正确 |
| [FreeBSD-EN-19:16.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:16.bhyve.asc) | 2019 年 8 月 20 日 | 指令模拟改进 |
| [FreeBSD-EN-19:17.ipfw](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:17.ipfw.asc) | 2019 年 8 月 20 日 | “jail”关键字修复 |
| [FreeBSD-EN-19:18.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:18.tzdata.asc) | 2019 年 10 月 23 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:19.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:19.loader.asc) | 2019 年 11 月 12 日 | UEFI 加载器内存碎片化 |
| [FreeBSD-EN-20:01.ssp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:01.ssp.asc) | 2020 年 1 月 28 日 | canary 初始化顺序不精确 |
| [FreeBSD-EN-20:02.nmount](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:02.nmount.asc) | 2020 年 1 月 28 日 | 无效指针解引用 |

## 未决问题

- [2018-12-11] 某些 Intel J1900 系统在 UEFI 模式下引导时可能挂起。目前观察到的解决方法是：在 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符下设置 `kern.vty=sc`。要使该设置在 [reboot(8)](https://man.freebsd.org/cgi/man.cgi?query=reboot&sektion=8&format=html) 之后仍然生效，请将 `kern.vty=sc` 添加到 [loader(5)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=5&format=html)。

  有关更多信息，请参阅 PR [230172](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=230172)。

- [2018-12-11] OpenSSL 1.1.1 版默认禁用 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 提供的硬件加密加速卡。目前拥有 [hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html)、[padlock(4)](https://man.freebsd.org/cgi/man.cgi?query=padlock&sektion=4&format=html)、[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 和 [ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 等加密设备的系统将无法利用硬件加密卸载。

  目前尚不清楚是否会发布勘误通知以重新启用 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html)。

- [2018-12-13] 由于 FreeBSD 12.0 基本系统体积较大，amd64 和 i386 的 disc1.iso 镜像无法装入 700 MB 的 CD-ROM。不过，自 FreeBSD 12.0-RELEASE 起，这些架构的 disc1.iso 可写入闪存盘或 DVD。

  有关更多信息，请参阅 PR [233989](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=233989)。

- [2018-12-13] 部分用户报告 FreeBSD 12.0-RELEASE 的引导消息除 `CPU0` 外不报告其他 CPU。这是 `r333334` 引入的预期行为，从而缩短了引导时间。

- [2018-12-13] FreeBSD 12.0 发行说明提到，现代显卡使用 **graphics/drm-stable-kmod** 和 **graphics/drm-legacy-kmod**。这些 Port 在 Ports 集合中已改为“元 Port”，并将在 `2019Q1` 季度分支中更名，此后应改用 **graphics/drm-kmod**。

## 最新消息

暂无最新消息。
