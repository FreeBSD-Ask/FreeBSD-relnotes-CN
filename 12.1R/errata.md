# FreeBSD 12.1-RELEASE 勘误

## 摘要

本文列出 FreeBSD 12.1-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法纳入发行文档的重要信息。这些信息包括安全公告，以及与软件或文档相关、可能影响其运行或可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 12.1-RELEASE 的勘误文档将维护至 FreeBSD 12.2-RELEASE 发布为止。

## 目录

- [引言](https://www.freebsd.org/releases/12.1R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/12.1R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/12.1R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/12.1R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/12.1R/errata.html#late-news)

## 引言

本勘误文档包含有关 FreeBSD 12.1-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何对该位置保持最新镜像的站点。

FreeBSD 12-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-19:25.mcepce](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:25.mcepsc.asc) | 2019 年 11 月 12 日 | 页大小变更时的机器检查异常 |
| [FreeBSD-SA-19:26.mcu](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:26.mcu.asc) | 2019 年 11 月 12 日 | Intel CPU 微码更新 |
| [FreeBSD-SA-20:01.libfetch](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:01.libfetch.asc) | 2020 年 1 月 28 日 | [fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-20:03.thrmisc](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:03.thrmisc.asc) | 2020 年 1 月 28 日 | 内核栈数据泄露 |
| [FreeBSD-SA-20:04.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:04.tcp.asc) | 2020 年 3 月 18 日 | TCP IPv6 SYN 缓存内核信息泄露 |
| [FreeBSD-SA-20:05.if_oce_ioctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:05.if_oce_ioctl.asc) | 2020 年 3 月 18 日 | [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 权限检查不足 |
| [FreeBSD-SA-20:06.if_ixl_ioctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:06.if_ixl_ioctl.asc) | 2020 年 3 月 18 日 | [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 权限检查不足 |
| [FreeBSD-SA-20:07.epair](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:07.epair.asc) | 2020 年 3 月 18 日 | 用户可控指针使用不当 |
| [FreeBSD-SA-20:08.jail](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:08.jail.asc) | 2020 年 3 月 18 日 | 嵌套 Jail 导致的内核内存泄露 |
| [FreeBSD-SA-20:09.ntp](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:09.ntp.asc) | 2020 年 3 月 18 日 | 多种拒绝服务 |
| [FreeBSD-SA-20:10.ipfw](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:10.ipfw.asc) | 2020 年 4 月 21 日 | 无效的 [mbuf(9)](https://man.freebsd.org/cgi/man.cgi?query=mbuf&sektion=9&format=html) 处理 |
| [FreeBSD-SA-20:11.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:11.openssl.asc) | 2020 年 4 月 21 日 | 远程拒绝服务 |
| [FreeBSD-SA-20:12.libalias](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:12.libalias.asc) | 2020 年 5 月 12 日 | 数据包长度验证不足 |
| [FreeBSD-SA-20:13.libalias](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:13.libalias.asc) | 2020 年 5 月 12 日 | 内存泄露漏洞 |
| [FreeBSD-SA-20:15.cryptodev](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:15.cryptodev.asc) | 2020 年 5 月 12 日 | 释放后使用问题 |
| [FreeBSD-SA-20:16.cryptodev](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:16.cryptodev.asc) | 2020 年 5 月 12 日 | MAC 密钥长度检查不足 |
| [FreeBSD-SA-20:17.usb](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:17.usb.asc) | 2020 年 6 月 9 日 | HID 描述符解析错误 |
| [FreeBSD-SA-20:19.unbound](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:19.unbound.asc) | 2020 年 7 月 8 日 | 多个漏洞 |
| [FreeBSD-SA-20:20.ipv6](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:20.ipv6.asc) | 2020 年 7 月 8 日 | 竞争条件与释放后使用 |
| [FreeBSD-SA-20:21.usb_net](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:21.usb_net.asc) | 2020 年 8 月 5 日 | 内存损坏 |
| [FreeBSD-SA-20:22.sqlite](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:22.sqlite.asc) | 2020 年 8 月 5 日 | 多个漏洞 |
| [FreeBSD-SA-20:23.sendmsg](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:23.sendmsg.asc) | 2020 年 8 月 5 日 | 权限提升 |
| [FreeBSD-SA-20:25.sctp](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:25.sctp.asc) | 2020 年 9 月 2 日 | 释放后使用缺陷 |
| [FreeBSD-SA-20:26.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:26.dhclient.asc) | 2020 年 9 月 2 日 | 堆溢出 |
| [FreeBSD-SA-20:27.ure](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:27.ure.asc) | 2020 年 9 月 15 日 | 数据包嵌套攻击 |
| [FreeBSD-SA-20:28.bhyve_vmcs](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:28.bhyve_vmcs.asc) | 2020 年 9 月 15 日 | 通过 VMCS 实现权限提升 |
| [FreeBSD-SA-20:29.bhyve_svm](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:29.bhyve_svm.asc) | 2020 年 9 月 15 日 | SVM 客户机逃逸 |
| [FreeBSD-SA-20:30.ftpd](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:30.ftpd.asc) | 2020 年 9 月 15 日 | 权限提升 |
| [FreeBSD-SA-20:31.icmp6](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:31.icmp6.asc) | 2020 年 12 月 1 日 | 错误消息处理中的释放后使用 |
| [FreeBSD-SA-20:32.rtsold](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:32.rtsold.asc) | 2020 年 12 月 1 日 | 多个漏洞 |
| [FreeBSD-SA-20:33.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:33.openssl.asc) | 2020 年 12 月 8 日 | 空指针解引用 |

> **译者注：** 英文原版将 SA-20:31、SA-20:32、SA-20:33 的日期写为 2019 年 12 月；经核对 FreeBSD 官方安全公告，三者分别于 2020-12-01、2020-12-01、2020-12-08 发布，此处按官方公告采用 2020 年。

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-19:19.loader](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:19.loader.asc) | 2019 年 11 月 12 日 | UEFI 加载器内存碎片化 |
| [FreeBSD-EN-20:01.ssp](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:01.ssp.asc) | 2020 年 1 月 28 日 | canary 初始化顺序不精确 |
| [FreeBSD-EN-20:03.sshd](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:03.sshd.asc) | 2020 年 3 月 18 日 | 登录成功后产生误导性的日志消息 |
| [FreeBSD-EN-20:05.mlx5en](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:05.mlx5en.asc) | 2020 年 3 月 18 日 | 修复数据包转发性能 |
| [FreeBSD-EN-20:06.ipv6](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:06.ipv6.asc) | 2020 年 3 月 18 日 | 校验和计算不正确 |
| [FreeBSD-EN-20:07.quotad](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:07.quotad.asc) | 2020 年 4 月 21 日 | 与某些 NFS 服务器存在回归问题 |
| [FreeBSD-EN-20:08.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:08.tzdata.asc) | 2020 年 5 月 12 日 | 时区数据库更新 |
| [FreeBSD-EN-20:09.igb](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:09.igb.asc) | 2020 年 5 月 12 日 | 修复无法切换到非活动状态的问题 |
| [FreeBSD-EN-20:10.build](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:10.build.asc) | 2020 年 5 月 12 日 | 构建主机 clang 版本检测不正确 |
| [FreeBSD-EN-20:11.ena](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:11.ena.asc) | 2020 年 6 月 9 日 | [ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 的稳定性问题 |
| [FreeBSD-EN-20:12.iflib](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:12.iflib.asc) | 2020 年 6 月 9 日 | 看门狗超时重置空闲队列 |
| [FreeBSD-EN-20:13.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:13.bhyve.asc) | 2020 年 7 月 8 日 | PCI 设备直通时崩溃 |
| [FreeBSD-EN-20:14.linuxkpi](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:14.linuxkpi.asc) | 2020 年 7 月 8 日 | 内核 panic |
| [FreeBSD-EN-20:15.mps](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:15.mps.asc) | 2020 年 7 月 8 日 | 内核 panic |
| [FreeBSD-EN-20:16.vmx](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:16.vmx.asc) | 2020 年 8 月 5 日 | 丢包与性能下降 |
| [FreeBSD-EN-20:17.linuxthread](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:17.linuxthread.asc) | 2020 年 9 月 2 日 | 内核 panic |
| [FreeBSD-EN-20:19.audit](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:19.audit.asc) | 2020 年 12 月 1 日 | execve/fexecve 系统调用审计 |
| [FreeBSD-EN-20:20.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:20.tzdata.asc) | 2020 年 12 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-20:22.callout](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:22.callout.asc) | 2020 年 12 月 1 日 | callout CPU 迁移中的竞争条件 |

## 未决问题

[2019-11-04] 后来发现了一个问题：使用在 FreeBSD 12.0-RELEASE 上构建的 **graphics/drm-kmod** Port 的系统会在启动时崩溃。建议在升级前删除该 Port，并自行构建该 Port，而不要使用上游二进制软件包。

## 最新消息

[2019-11-22] FreeBSD 12.1-RELEASE 的公告提到了 FreeBSD/amd64 Amazon EC2(TM) AMI（Amazon Machine Image）。虽然公告也提到 FreeBSD/aarch64 可在多个区域使用，但它当时尚未通过第三方验证，无法纳入 Amazon Marketplace。

FreeBSD 12.1-RELEASE aarch64 Amazon EC2(TM) AMI 现已在 Marketplace 的[此处](https://aws.amazon.com/marketplace/pp/B081NF7BY7/)提供。
