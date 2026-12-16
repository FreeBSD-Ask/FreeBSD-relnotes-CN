# FreeBSD 12.3-RELEASE 勘误

## 摘要

本文列出 FreeBSD 12.3-RELEASE 的勘误项，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 12.3-RELEASE 的勘误文档将维护至 FreeBSD 12.4-RELEASE 发行。

## 目录

- [引言](https://www.freebsd.org/releases/12.3R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/12.3R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/12.3R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/12.3R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/12.3R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 12.3-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何情况，或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)，以及所有保持该位置最新镜像的站点。

FreeBSD 12-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 [https://www.FreeBSD.org/security/](https://www.FreeBSD.org/security/)。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-22:02.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:02.wifi.asc) | 2022 年 3 月 15 日 | 多个 WiFi 问题 |
| [FreeBSD-SA-22:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:03.openssl.asc) | 2022 年 3 月 15 日 | OpenSSL 证书解析无限循环 |
| [FreeBSD-SA-22:04.netmap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:04.netmap.asc) | 2022 年 4 月 6 日 | netmap 中可能的 Jail 逃逸漏洞 |
| [FreeBSD-SA-22:05.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:05.bhyve.asc) | 2022 年 4 月 6 日 | bhyve e82545 设备模拟越界写入 |
| [FreeBSD-SA-22:06.ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:06.ioctl.asc) | 2022 年 4 月 6 日 | mpr/mps/mpt 驱动 ioctl 堆越界写入 |
| [FreeBSD-SA-22:07.wifi_meshid](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:07.wifi_meshid.asc) | 2022 年 4 月 6 日 | 802.11 堆缓冲区溢出 |
| [FreeBSD-SA-22:08.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:08.zlib.asc) | 2022 年 4 月 6 日 | zlib 压缩越界写入 |
| [FreeBSD-SA-22:09.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:09.elf.asc) | 2022 年 8 月 9 日 | `elf_note_prpsinfo()` 中的越界读取 |
| [FreeBSD-SA-22:10.aio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:10.aio.asc) | 2022 年 8 月 9 日 | AIO 凭据引用计数泄漏 |
| [FreeBSD-SA-22:11.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:11.vm.asc) | 2022 年 8 月 9 日 | 陈旧的虚拟内存映射导致内存信息泄露 |
| [FreeBSD-SA-22:13.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:13.zlib.asc) | 2022 年 8 月 30 日 | zlib 堆缓冲区溢出 |
| [FreeBSD-SA-22:14.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:14.heimdal.asc) | 2022 年 11 月 29 日（修订） | Heimdal 中的多个漏洞 |
| [FreeBSD-SA-22:15.ping](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:15.ping.asc) | 2022 年 11 月 29 日 | **ping(8)** 中的栈溢出 |
| [FreeBSD-SA-23:01.geli](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:01.geli.asc) | 2023 年 2 月 8 日 | GELI 从标准输入读取密钥文件时会静默忽略它 |
| [FreeBSD-SA-23:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:03.openssl.asc) | 2023 年 2 月 16 日 | OpenSSL 中的多个漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-22:02.xsave](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:02.xsave.asc) | 2022 年 1 月 11 日 | XSAVE 状态大小不正确 |
| [FreeBSD-EN-22:03.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:03.hyperv.asc) | 2022 年 1 月 11 日 | 与部分 Hyper-V 版本的 vPCI 兼容性改进 |
| [FreeBSD-EN-22:04.pcid](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:04.pcid.asc) | 2022 年 1 月 11 日 | PCID 模式失效处理不正确 |
| [FreeBSD-EN-22:06.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:06.libalias.asc) | 2022 年 1 月 11 日 | libalias 中分片 IPv4 数据包处理不正确 |
| [FreeBSD-EN-22:08.i386](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:08.i386.asc) | 2022 年 2 月 1 日 | i386 TLB 失效逻辑中的回归 |
| [FreeBSD-EN-22:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:09.freebsd-update.asc) | 2022 年 3 月 15 日 | freebsd-update 创建了错误的启动环境 |
| [FreeBSD-EN-22:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:14.tzdata.asc) | 2022 年 3 月 22 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:17.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:17.cam.asc) | 2022 年 8 月 9 日 | SCSI 错误恢复期间的内核内存损坏 |
| [FreeBSD-EN-22:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:20.tzdata.asc) | 2022 年 8 月 30 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:22.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:22.tzdata.asc) | 2022 年 11 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:28.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:28.heimdal.asc) | 2022 年 11 月 29 日 | Heimdal KDC 中的回归 |
| [FreeBSD-EN-23:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:01.tzdata.asc) | 2023 年 2 月 8 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:04.ixgbe](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:04.ixgbe.asc) | 2023 年 2 月 8 日 | ixgbe 错误上报 82599ES 的输入错误 |

## 未决问题

暂无已知的未决问题。

## 最新消息

暂无最新消息。
