# FreeBSD 13.0-RELEASE 勘误

## 摘要

本文列出 FreeBSD 13.0-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、因而无法纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 13.0-RELEASE 的勘误文档将维护至 FreeBSD 13.1-RELEASE 发布为止。

## 目录

- [引言](https://www.freebsd.org/releases/13.0R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/13.0R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/13.0R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/13.0R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/13.0R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 13.0-RELEASE 的“最新消息”。安装此版本之前，务必查阅本文档，了解发行后发现的、可能已经修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及该位置的所有最新镜像站点。

FreeBSD 13-STABLE 的源代码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-21:11.smap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:11.smap.asc) | 2021 年 5 月 26 日 | 缓解措施绕过 |
| [FreeBSD-SA-21:12.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:12.libradius.asc) | 2021 年 5 月 26 日 | 拒绝服务 |
| [FreeBSD-SA-21:13.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:13.bhyve.asc) | 2021 年 8 月 24 日 | **bhyve(8)** 设备模型中缺少错误处理 |
| [FreeBSD-SA-21:14.ggatec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:14.ggatec.asc) | 2021 年 8 月 24 日 | **ggatec(8)** 中的远程代码执行 |
| [FreeBSD-SA-21:15.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:15.libfetch.asc) | 2021 年 8 月 24 日 | libfetch 越界读取 |
| [FreeBSD-SA-21:16.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:16.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-22:01.vt](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:01.vt.asc) | 2022 年 1 月 11 日 | vt 控制台缓冲区溢出 |
| [FreeBSD-SA-22:02.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:02.wifi.asc) | 2022 年 3 月 15 日 | 多个 WiFi 问题 |
| [FreeBSD-SA-22:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:03.openssl.asc) | 2022 年 3 月 15 日 | OpenSSL 证书解析无限循环 |
| [FreeBSD-SA-22:04.netmap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:04.netmap.asc) | 2022 年 4 月 6 日 | netmap 中潜在的 Jail 逃逸漏洞 |
| [FreeBSD-SA-22:05.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:05.bhyve.asc) | 2022 年 4 月 6 日 | bhyve e82545 设备模拟越界写入 |
| [FreeBSD-SA-22:06.ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:06.ioctl.asc) | 2022 年 4 月 6 日 | mpr/mps/mpt 驱动 ioctl 堆越界写入 |
| [FreeBSD-SA-22:07.wifi_meshid](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:07.wifi_meshid.asc) | 2022 年 4 月 6 日 | 802.11 堆缓冲区溢出 |
| [FreeBSD-SA-22:08.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:08.zlib.asc) | 2022 年 4 月 6 日 | zlib 压缩越界写入 |
| [FreeBSD-SA-22:09.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:09.elf.asc) | 2022 年 8 月 9 日 | elf_note_prpsinfo() 中的越界读取 |
| [FreeBSD-SA-22:10.aio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:10.aio.asc) | 2022 年 8 月 9 日 | AIO 凭据引用计数泄漏 |
| [FreeBSD-SA-22:11.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:11.vm.asc) | 2022 年 8 月 9 日 | 陈旧虚拟内存映射导致的内存泄露 |
| [FreeBSD-SA-22:12.lib9p](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:12.lib9p.asc) | 2022 年 8 月 9 日 | 9p 消息处理中缺少边界检查 |
| [FreeBSD-SA-22:13.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:13.zlib.asc) | 2022 年 8 月 30 日 | zlib 堆缓冲区溢出 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-21:12.divert](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:12.divert.asc) | 2021 年 5 月 26 日 | 在 divert 套接字上发送时内核双重释放 |
| [FreeBSD-EN-21:13.mpt](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:13.mpt.asc) | 2021 年 5 月 26 日 | maxphys 值较大时 **mpt(4)** 出现 I/O 错误 |
| [FreeBSD-EN-21:14.pms](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:14.pms.asc) | 2021 年 5 月 26 日 | **pms(4)** 数据损坏 |
| [FreeBSD-EN-21:15.virtio](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:15.virtio.asc) | 2021 年 5 月 26 日 | **virtio(4)** 设备探测失败 |
| [FreeBSD-EN-21:16.bc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:16.bc.asc) | 2021 年 5 月 26 日 | dc 更新 |
| [FreeBSD-EN-21:17.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:17.libradius.asc) | 2021 年 6 月 1 日 | **rad_get_attr(3)** 中的验证不正确 |
| [FreeBSD-EN-21:18.libc++](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:18.libc++.asc) | 2021 年 6 月 30 日 | libc++ 中缺少 C++20 头文件 |
| [FreeBSD-EN-21:19.libcasper](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:19.libcasper.asc) | 2021 年 6 月 30 日 | libcasper 断言失败 |
| [FreeBSD-EN-21:20.vlan](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:20.vlan.asc) | 2021 年 6 月 30 日 | **vlan(4)** 缺少向后兼容性 |
| [FreeBSD-EN-21:21.ipfw](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:21.ipfw.asc) | 2021 年 6 月 30 日 | 启用 ipfw 链路层过滤时内核 panic |
| [FreeBSD-EN-21:22.linux_futex](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:22.linux_futex.asc) | 2021 年 6 月 30 日 | Linux 兼容层 **futex(2)** 系统调用漏洞 |
| [FreeBSD-EN-21:23.virtio_blk](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:23.virtio_blk.asc) | 2021 年 8 月 24 日 | **virtio_blk(4)** 在某些管理程序上无法挂接 |
| [FreeBSD-EN-21:24.libcrypto](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:24.libcrypto.asc) | 2021 年 8 月 24 日 | OpenSSL 1.1.1e API 函数未导出 |
| [FreeBSD-EN-21:25.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:25.bhyve.asc) | 2021 年 8 月 24 日 | 修复大 I/O 的 NVMe iovec 构造 |
| [FreeBSD-EN-21:26.libevent](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:26.libevent.asc) | 2021 年 11 月 4 日 | libevent1 ABI 破坏 |
| [FreeBSD-EN-21:27.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:27.caroot.asc) | 2021 年 11 月 4 日 | 根证书包更新 |
| [FreeBSD-EN-21:28.vmci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:28.vmci.asc) | 2021 年 11 月 4 日 | 修复 vmci 驱动初始化中的内核 panic |
| [FreeBSD-EN-21:29.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:29.tzdata.asc) | 2021 年 11 月 4 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:01.fsck_ffs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:01.fsck_ffs.asc) | 2022 年 1 月 11 日 | fsck_ffs 无法纠正某些错误 |
| [FreeBSD-EN-22:02.xsave](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:02.xsave.asc) | 2022 年 1 月 11 日 | XSAVE 状态大小不正确 |
| [FreeBSD-EN-22:03.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:03.hyperv.asc) | 2022 年 1 月 11 日 | 针对某些 Hyper-V 版本的 vPCI 兼容性改进 |
| [FreeBSD-EN-22:05.tail](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:05.tail.asc) | 2022 年 1 月 11 日 | `tail -F` 无法跟踪某些类型的日志轮转 |
| [FreeBSD-EN-22:06.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:06.libalias.asc) | 2022 年 1 月 11 日 | libalias 中分片 IPv4 数据包处理不正确 |
| [FreeBSD-EN-22:07.la57](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:07.la57.asc) | 2022 年 2 月 1 日 | Intel CPU LA57 引导失败 |
| [FreeBSD-EN-22:10.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:10.zfs.asc) | 2022 年 3 月 15 日 | ZFS 写入无法更新文件大小 |
| [FreeBSD-EN-22:11.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:11.zfs.asc) | 2022 年 3 月 15 日 | ZFS **lseek(2)** 不一致 |
| [FreeBSD-EN-22:12.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:12.zfs.asc) | 2022 年 3 月 15 日 | 并发执行 `zfs list` 时 ZFS 崩溃 |
| [FreeBSD-EN-22:13.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:13.zfs.asc) | 2022 年 3 月 21 日 | ZFS 数据丢失 |
| [FreeBSD-EN-22:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:14.tzdata.asc) | 2022 年 3 月 22 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:15.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:15.pf.asc) | 2022 年 4 月 6 日 | **pf(4)** 表可能无法加载 |
| [FreeBSD-EN-22:17.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:17.cam.asc) | 2022 年 8 月 9 日 | SCSI 错误恢复期间的内核内存损坏 |
| [FreeBSD-EN-22:18.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:18.wifi.asc) | 2022 年 8 月 9 日 | WiFi 补丁更新 |
| [FreeBSD-EN-22:19.pam_exec](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:19.pam_exec.asc) | 2022 年 8 月 9 日 | **pam_exec(8)** 中的空指针解引用 |
| [FreeBSD-EN-22:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:20.tzdata.asc) | 2022 年 8 月 30 日 | 时区数据库信息更新 |

## 未决问题

无未决问题。

## 最新消息

[2021-04-05] 在 **/usr/bin/dc** 程序中发现一个非常后期的问题。`P` 命令未能正确弹出栈顶值，这会破坏在打印结果后继续执行的复杂脚本。**/usr/bin/bc** 程序不受影响，因为它不依赖 dc 作为执行引擎。

[2021-04-14] 发现一个问题：升级期间，当内核已更新而 **/sbin/ifconfig** 仍是旧版本时，VLAN 接口会被配置为无效的以太网协议类型。这会导致 VLAN 接口发送无效流量，使网络无法正常工作。安装更新后的 **/sbin/ifconfig** 二进制文件后，VLAN 即可正确创建。如果升级期间依赖通过 VLAN 进行网络访问，建议在重新启动之前先安装新的 world（运行第二次 `freebsd-update install`）。
