# FreeBSD 13.1-RELEASE 勘误

## 摘要

本文列出 FreeBSD 13.1-RELEASE 的勘误项，包含发行后或在发行周期后期发现的、未能纳入发行版文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 13.1-RELEASE 的勘误文档将维护至 FreeBSD 13.2-RELEASE 发布为止。

## 目录

- [引言](https://www.freebsd.org/releases/13.1R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/13.1R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/13.1R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/13.1R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/13.1R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 13.1-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，了解发行后发现或可能已经修复的任何问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及该位置的所有最新镜像站点。

FreeBSD 13-STABLE 的源代码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-22:09.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:09.elf.asc) | 2022 年 8 月 9 日 | elf_note_prpsinfo() 中的越界读取 |
| [FreeBSD-SA-22:10.aio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:10.aio.asc) | 2022 年 8 月 9 日 | AIO 凭据引用计数泄漏 |
| [FreeBSD-SA-22:11.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:11.vm.asc) | 2022 年 8 月 9 日 | 陈旧的虚拟内存映射导致内存信息泄露 |
| [FreeBSD-SA-22:12.lib9p](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:12.lib9p.asc) | 2022 年 8 月 9 日 | 9p 消息处理中缺少边界检查 |
| [FreeBSD-SA-22:13.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:13.zlib.asc) | 2022 年 8 月 30 日 | zlib 堆缓冲区溢出 |
| [FreeBSD-SA-22:14.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:14.heimdal.asc) | 2022 年 11 月 29 日（修订版） | Heimdal 中的多个漏洞 |
| [FreeBSD-SA-22:15.ping](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:15.ping.asc) | 2022 年 11 月 29 日 | [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 中的栈溢出 |
| [FreeBSD-SA-23:01.geli](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:01.geli.asc) | 2023 年 2 月 8 日 | GELI 从标准输入读取时静默忽略密钥文件 |
| [FreeBSD-SA-23:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:03.openssl.asc) | 2023 年 2 月 16 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-23:04.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:04.pam_krb5.asc) | 2023 年 6 月 21 日 | 通过 pam_krb5 发起的网络身份验证攻击 |
| [FreeBSD-SA-23:06.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:06.ipv6.asc) | 2023 年 8 月 1 日 | IPv6 分片重组中的远程拒绝服务 |
| [FreeBSD-SA-23:07.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:07.bhyve.asc) | 2023 年 8 月 1 日 | 通过 fwctl 实现 bhyve 特权级客户机逃逸 |
| [FreeBSD-SA-23:08.ssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:08.ssh.asc) | 2023 年 8 月 1 日 | 通过 ssh-agent 转发可能实现远程代码执行 |
| [FreeBSD-SA-23:09.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:09.pam_krb5.asc) | 2023 年 8 月 1 日 | 通过 pam_krb5 发起的网络身份验证攻击 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-22:16.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:16.kqueue.asc) | 2022 年 8 月 9 日 | [kevent(2)](https://man.freebsd.org/cgi/man.cgi?query=kevent&sektion=2&format=html) 定时器触发过于频繁 |
| [FreeBSD-EN-22:17.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:17.cam.asc) | 2022 年 8 月 9 日 | SCSI 错误恢复期间的内核内存损坏 |
| [FreeBSD-EN-22:19.pam_exec](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:19.pam_exec.asc) | 2022 年 8 月 9 日 | [pam_exec(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_exec&sektion=8&format=html) 中的空指针解引用 |
| [FreeBSD-EN-22:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:20.tzdata.asc) | 2022 年 8 月 30 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:21.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:21.zfs.asc) | 2022 年 11 月 1 日 | ZFS B 树释放后使用 |
| [FreeBSD-EN-22:22.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:22.tzdata.asc) | 2022 年 11 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:23.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:23.vm.asc) | 2022 年 11 月 1 日 | 内存页变为无法回收 |
| [FreeBSD-EN-22:24.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:24.zfs.asc) | 2022 年 11 月 1 日 | 无法通过 NFS 访问 ZFS 快照目录 |
| [FreeBSD-EN-22:25.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:25.tcp.asc) | 2022 年 11 月 1 日 | TCP SACK 重传可能导致数据损坏 |
| [FreeBSD-EN-22:26.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:26.cam.asc) | 2022 年 11 月 1 日 | CAM [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 兼容性破坏 |
| [FreeBSD-EN-22:27.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:27.loader.asc) | 2022 年 11 月 1 日 | UEFI 加载器无法引导较旧的 amd64 内核 |
| [FreeBSD-EN-22:28.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:28.heimdal.asc) | 2022 年 11 月 29 日 | Heimdal KDC 中的回归问题 |
| [FreeBSD-EN-23:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:01.tzdata.asc) | 2023 年 2 月 8 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:02.sdhci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:02.sdhci.asc) | 2023 年 2 月 8 日 | [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 写保护设置异常 |
| [FreeBSD-EN-23:03.ena](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:03.ena.asc) | 2023 年 2 月 8 日 | ena 驱动在第七代 AWS 实例类型中重置后崩溃 |
| [FreeBSD-EN-23:04.ixgbe](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:04.ixgbe.asc) | 2023 年 2 月 8 日 | ixgbe 对 82599ES 错误地报告输入错误 |
| [FreeBSD-EN-23:05.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:05.tzdata.asc) | 2023 年 6 月 21 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:06.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:06.loader.asc) | 2023 年 6 月 21 日 | x86 内核控制台配置 |
| [FreeBSD-EN-23:07.mpr](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:07.mpr.asc) | 2023 年 6 月 21 日 | [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 可能无法初始化设备 |

## 未决问题

无未决问题。

## 最新消息

[2022-07-12] 在 RISCV 虚拟机镜像中发现一个较晚才暴露的问题：所生成的镜像会变成零字节文件。因此，这些镜像已被移除。
