# FreeBSD 11.3-RELEASE 勘误

## 摘要

本文列出 FreeBSD 11.3-RELEASE 的勘误项，包含发行后或发行周期后期发现的、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能与软件或文档的运行或可用性相关的消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 11.3-RELEASE 勘误文档将维护至 FreeBSD 11.4-STABLE 发布（如适用）。

### 目录

- [引言](https://www.freebsd.org/releases/11.3R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/11.3R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/11.3R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/11.3R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/11.3R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 11.3-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解发行后发现的任何新情况，或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义均已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 11.3-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-SA-19:12.telnet](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:12.telnet.asc) | 2019 年 7 月 24 日 | 多个漏洞 |
| [FreeBSD-SA-19:13.pts](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:13.pts.asc) | 2019 年 7 月 24 日 | 写后释放漏洞 |
| [FreeBSD-SA-19:14.freebsd32](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:14.freebsd32.asc) | 2019 年 7 月 24 日 | 内核内存泄漏 |
| [FreeBSD-SA-19:15.mqueuefs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:15.mqueuefs.asc) | 2019 年 7 月 24 日 | 引用计数溢出 |
| [FreeBSD-SA-19:16.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:16.bhyve.asc) | 2019 年 7 月 24 日 | [xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) 越界读取 |
| [FreeBSD-SA-19:17.fd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:17.fd.asc) | 2019 年 7 月 24 日 | 引用计数泄漏 |
| [FreeBSD-SA-19:18.bzip2](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:18.bzip2.asc) | 2019 年 8 月 6 日 | 多个漏洞 |
| [FreeBSD-SA-19:19.mldv2](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:19.mldv2.asc) | 2019 年 8 月 6 日 | 越界内存访问 |
| [FreeBSD-SA-19:20.bsnmp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:20.bsnmp.asc) | 2019 年 8 月 6 日 | 消息长度验证不足 |
| [FreeBSD-SA-19:21.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:21.bhyve.asc) | 2019 年 8 月 6 日 | 对客户机所提供数据的验证不足 |
| [FreeBSD-SA-19:22.mbuf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:22.mbuf.asc) | 2019 年 8 月 20 日 | IPv6 远程拒绝服务 |
| [FreeBSD-SA-19:23.midi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:23.midi.asc) | 2019 年 8 月 20 日 | 内核内存泄漏 |
| [FreeBSD-SA-19:24.mqueuefs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:24.mqueuefs.asc) | 2019 年 8 月 20 日 | 引用计数溢出 |
| [FreeBSD-SA-19:25.mcepce](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:25.mcepsc.asc) | 2019 年 11 月 12 日 | 页面大小变更时的机器检查异常 |
| [FreeBSD-SA-19:26.mcu](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:26.mcu.asc) | 2019 年 11 月 12 日 | Intel CPU 微码更新 |
| [FreeBSD-SA-20:01.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:01.libfetch.asc) | 2020 年 1 月 28 日 | [fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-20:03.thrmisc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:03.thrmisc.asc) | 2020 年 1 月 28 日 | 内核栈数据泄露 |
| [FreeBSD-SA-20:04.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:04.tcp.asc) | 2020 年 3 月 18 日 | TCP IPv6 SYN 缓存内核信息泄露 |
| [FreeBSD-SA-20:05.if_oce_ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:05.if_oce_ioctl.asc) | 2020 年 3 月 18 日 | [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 权限检查不足 |
| [FreeBSD-SA-20:07.epair](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:07.epair.asc) | 2020 年 3 月 18 日 | 用户可控指针的使用不正确 |
| [FreeBSD-SA-20:08.jail](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:08.jail.asc) | 2020 年 3 月 18 日 | 嵌套 Jail 导致的内核内存泄漏 |
| [FreeBSD-SA-20:09.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:09.ntp.asc) | 2020 年 3 月 18 日 | 多种拒绝服务 |
| [FreeBSD-SA-20:10.ipfw](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:10.ipfw.asc) | 2020 年 4 月 21 日 | 无效的 [mbuf(9)](https://man.freebsd.org/cgi/man.cgi?query=mbuf&sektion=9&format=html) 处理 |
| [FreeBSD-SA-20:12.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:12.libalias.asc) | 2020 年 5 月 12 日 | 数据包长度验证不足 |
| [FreeBSD-SA-20:13.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:13.libalias.asc) | 2020 年 5 月 12 日 | 内存泄漏漏洞 |
| [FreeBSD-SA-20:14.sctp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:14.sctp.asc) | 2020 年 5 月 12 日 | 共享密钥更新中的检查不当 |
| [FreeBSD-SA-20:14.cryptodev](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:14.cryptodev.asc) | 2020 年 5 月 12 日 | 释放后使用问题 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-EN-19:13.mds](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:13.mds.asc) | 2019 年 7 月 24 日 | Intel CPU 漏洞缓解措施导致的系统崩溃 |
| [FreeBSD-EN-19:15.libunwind](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:15.libunwind.asc) | 2019 年 8 月 6 日 | 异常处理不正确 |
| [FreeBSD-EN-19:16.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:16.bhyve.asc) | 2019 年 8 月 20 日 | 指令模拟改进 |
| [FreeBSD-EN-19:17.ipfw](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:17.ipfw.asc) | 2019 年 8 月 20 日 | “jail”关键字修复 |
| [FreeBSD-EN-19:18.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:18.tzdata.asc) | 2019 年 10 月 23 日 | 时区数据库信息更新 |
| [FreeBSD-EN-20:01.ssp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:01.ssp.asc) | 2020 年 1 月 28 日 | canary 初始化顺序不精确 |
| [FreeBSD-EN-20:02.nmount](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:02.nmount.asc) | 2020 年 1 月 28 日 | 无效指针解引用 |
| [FreeBSD-EN-20:04.pfctl](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:04.pfctl.asc) | 2020 年 3 月 18 日 | 缺少 [pfctl(8)](https://man.freebsd.org/cgi/man.cgi?query=pfctl&sektion=8&format=html) 可调参数 |
| [FreeBSD-EN-20:06.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:06.ipv6.asc) | 2020 年 3 月 18 日 | 校验和计算不正确 |
| [FreeBSD-EN-20:07.quotad](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:07.quotad.asc) | 2020 年 4 月 21 日 | 与某些 NFS 服务器相关的回归问题 |
| [FreeBSD-EN-20:08.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:08.tzdata.asc) | 2020 年 5 月 12 日 | 时区数据库更新 |
| [FreeBSD-EN-20:10.build](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:10.build.asc) | 2020 年 5 月 12 日 | 构建主机 clang 版本检测不正确 |

## 未解决问题

- [2019-07-04] 已报告一个问题：在某些情况下使用 VNC 客户端连接 [bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 实例时可能导致崩溃。计划在发行后发布勘误通知。

- [2019-07-04] 发行周期后期报告了一个问题：使用 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 8.0.0 或更高版本编译的 [bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 虚拟机无法启动。计划在发行后发布勘误通知。

  据信此问题仅影响使用 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 编译的 OpenBSD 虚拟机。

- [2019-07-04] 已报告一个问题（相对而言发生得更早）：从 FreeBSD 11.3 升级到 FreeBSD 12.0 时，由于 FreeBSD 12.0 上不存在 `com.delphix:spacemap_v2` [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 特性，ZFS 存储池将无法导入。

  目前建议推迟从 FreeBSD 11.3 迁移到 FreeBSD 12.x，直到 FreeBSD 12.1 可用。

  据信从更早的 FreeBSD 11.x 发行版升级到 FreeBSD 12.0 不受影响。

## 最新消息

- [2019-12-06] 已报告 Google Compute Engine 平台上 FreeBSD 11.3-RELEASE 镜像的问题，该问题会导致虚拟机无法正常启动。

  虽然我们打算研究今后出现类似情况时如何处理，但目前不会提供更新后的镜像。

  希望在 Google Compute Engine 中使用 FreeBSD 的用户，建议使用 12.0-RELEASE 或 12.1-RELEASE；对于希望跟踪 11.*X* 的用户，来自 `stable/11` 的 `freebsd-11-3-stable-amd64-v20190801` 快照已被[报告可正常工作](https://github.com/cirruslabs/cirrus-ci-docs/issues/359#issuecomment-519314652)。

  更多详情请参阅 [PR 242303](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=242303)。
