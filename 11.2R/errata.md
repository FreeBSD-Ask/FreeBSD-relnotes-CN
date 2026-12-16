# FreeBSD 11.2-RELEASE 勘误

## 摘要

本文列出 FreeBSD 11.2-RELEASE 的勘误项，包含发行后或在发行周期后期发现的、未能纳入发行版文档的重要信息。这些信息包括安全公告，以及可能与软件或文档的运行或可用性相关的消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 11.2-RELEASE 勘误文档将维护至 FreeBSD 11.2-RELEASE 发布为止。

### 目录

- [引言](https://www.freebsd.org/releases/11.2R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/11.2R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/11.2R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/11.2R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/11.2R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 11.2-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解发行后的任何新发现，或可能已被发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义均已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 11.2-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-18:08.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:08.tcp.asc) | 2018 年 8 月 6 日 | TCP 重组中的资源耗尽 |
| [FreeBSD-SA-18:09.l1tf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:09.l1tf.asc) | 2018 年 8 月 14 日 | L1 Terminal Fault（L1TF）内核信息泄露 |
| [FreeBSD-SA-18:10.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:10.ip.asc) | 2018 年 8 月 14 日 | IP 分片重组中的资源耗尽 |
| [FreeBSD-SA-18:11.hostapd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:11.hostapd.asc) | 2018 年 8 月 14 日 | 未认证的 EAPOL-Key 解密漏洞 |
| [FreeBSD-SA-18:12.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:12.elf.asc) | 2018 年 9 月 12 日 | ELF 头解析不当 |
| [FreeBSD-SA-18:13.nfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:13.nfs.asc) | 2018 年 11 月 27 日 | 多个漏洞 |
| [FreeBSD-SA-18:14.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:14.bhyve.asc) | 2018 年 12 月 4 日 | 边界检查不足 |
| [FreeBSD-SA-18:15.bootpd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:15.bootpd.asc) | 2018 年 12 月 19 日 | 缓冲区溢出 |
| [FreeBSD-SA-19:01.syscall](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:01.syscall.asc) | 2019 年 2 月 5 日 | 内核数据寄存器泄露 |
| [FreeBSD-SA-19:02.fd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:02.fd.asc) | 2019 年 2 月 5 日 | 文件描述符引用计数泄露 |
| [FreeBSD-SA-19:03.wpa](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:03.wpa.asc) | 2019 年 5 月 14 日 | 多个漏洞 |
| [FreeBSD-SA-19:04.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:04.ntp.asc) | 2019 年 5 月 14 日 | [ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 中的认证拒绝服务 |
| [FreeBSD-SA-19:05.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:05.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 IPv6 分片重组 panic |
| [FreeBSD-SA-19:06.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:06.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 ICMP/ICMP6 数据包过滤器绕过 |
| [FreeBSD-SA-19:07.mds](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:07.mds.asc) | 2019 年 5 月 14 日 | 微架构数据采样 |
| [FreeBSD-SA-19:09.iconv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:09.iconv.asc) | 2019 年 7 月 2 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-19:10.ufs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:10.ufs.asc) | 2019 年 7 月 2 日 | 内核栈泄露 |
| [FreeBSD-SA-19:11.cd_ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:11.cd_ioctl.asc) | 2019 年 7 月 2 日 | [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 中的权限提升 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-18:08.lazyfpu](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:08.lazyfpu.asc) | 2018 年 9 月 12 日 | Lazy FPU 修复中的回归 |
| [FreeBSD-EN-18:09.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:09.ip.asc) | 2018 年 9 月 27 日 | IP 分片修复导致 IPv6 重组失败 |
| [FreeBSD-EN-18:10.syscall](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:10.syscall.asc) | 2018 年 9 月 27 日 | `freebsd4_getfsstat` 系统调用中的空指针解引用 |
| [FreeBSD-EN-18:11.listen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:11.listen.asc) | 2018 年 9 月 27 日 | `listen` 系统调用中的拒绝服务 |
| [FreeBSD-EN-18:12.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:12.mem.asc) | 2018 年 9 月 27 日 | 两个系统调用中的小型内核内存泄漏 |
| [FreeBSD-EN-18:13.icmp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:13.icmp.asc) | 2018 年 11 月 27 日 | ICMP 缓冲区下溢 |
| [FreeBSD-EN-18:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:14.tzdata.asc) | 2018 年 11 月 27 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:15.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:15.loader.asc) | 2018 年 11 月 27 日 | 延迟内核加载破坏 loader 密码 |
| [FreeBSD-EN-18:16.ptrace](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:16.ptrace.asc) | 2018 年 12 月 19 日 | 附加到已停止进程时的内核 panic |
| [FreeBSD-EN-18:17.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:17.vm.asc) | 2018 年 12 月 19 日 | Intel Skylake(TM) CPU 上负载下的内核 panic |
| [FreeBSD-EN-18:18.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:18.zfs.asc) | 2018 年 12 月 19 日 | ZFS vnode 回收死锁 |
| [FreeBSD-EN-19:03.sqlite](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:03.sqlite.asc) | 2019 年 1 月 9 日 | sqlite 更新 |
| [FreeBSD-EN-19:04.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:04.tzdata.asc) | 2019 年 1 月 9 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:05.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:05.kqueue.asc) | 2019 年 1 月 9 日 | kqueue 竞争条件与内核 panic |
| [FreeBSD-EN-19:08.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:08.tzdata.asc) | 2019 年 5 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:09.xinstall](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:09.xinstall.asc) | 2019 年 5 月 14 日 | [install(1)](https://man.freebsd.org/cgi/man.cgi?query=install&sektion=1&format=html) 在相对路径部分匹配时损坏 |
| [FreeBSD-EN-19:12.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:12.tzdata.asc) | 2019 年 7 月 2 日 | 时区数据库信息更新 |

## 未解决问题

- 安装于 ZFS 上的 FreeBSD/i386，在启动未经修改的 `GENERIC` 内核时尝试挂载 ZFS 池，可能在启动过程中崩溃。

    自修订版 `r286584` 起新增一个系统可调项，使 `kern.kstack_pages` 可调项无需重新编译内核即可配置。

    为缓解此类配置下的系统崩溃，请在引导菜单中选择 `Escape to loader prompt`，并在 `OK` 提示符后，从 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入以下行：

    ```sh
    set kern.kstack_pages=4
    boot
    ```

    要使更改在重启后保持生效，请将以下行添加到 **/boot/loader.conf**：

    ```ini
    kern.kstack_pages=4
    ```

- [2017-07-25] FreeBSD/arm64 目前缺少 EFI 实时时钟（RTC）支持，可能导致系统以错误的时间启动。

    作为变通方法，可启用 [ntpdate(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpdate&sektion=8&format=html)，或在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中包含 `ntpd_sync_on_start="YES"`。

- [2017-07-25] 在 FreeBSD/arm64 和“根文件系统位于 ZFS 上”的安装中发现一个后期问题：无法定位根 ZFS 池。

    目前没有变通方法。

- [2017-11-06] 发现使用 vagrant 的 FreeBSD 虚拟机存在一个问题，会影响 VirtualBox：使用 `vagrant up` 进行初始启动时，虚拟机无法启动。

    该问题是由于虚拟机 MAC 未设置，因为 FreeBSD 不提供默认的 `Vagrantfile`。

    不过，据观察，再次执行 `vagrant up` 可使虚拟机成功启动，并可通过 `vagrant ssh` 访问。

- [2018-06-21] 在发行周期后期发现一个问题：在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中启用 [zfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsd&sektion=8&format=html) 时，某些条件下从池中移除 ZFS vdev 会导致系统崩溃。

    目前据信仅限于从由多个 `mirror` vdev 组成的池中移除某个 `mirror` vdev。

    更多信息及问题调查的最新进展，请参阅 PR [228750](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=228750)。

- [2018-06-26] 在发行周期后期发现一个问题：通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 从上游软件包镜像安装 `emulators/virtualbox-ose-kmod` 后，可能发生系统崩溃。

    据观察，从 [ports(7)](https://man.freebsd.org/cgi/man.cgi?query=ports&sektion=7&format=html) 集合构建 `emulators/virtualbox-ose-kmod` 可绕过该崩溃。

    更多信息请参阅 PR [228535](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=228535)。

- [2018-06-26] 在为 FreeBSD 11.2-RELEASE 标记 `releng/11.2` 分支后发现，[硬件](hardware.md) 页面缺少几个设备驱动。缺失的驱动 [alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html)、[liquidio(4)](https://man.freebsd.org/cgi/man.cgi?query=liquidio&sektion=4&format=html) 和 [mos(4)](https://man.freebsd.org/cgi/man.cgi?query=mos&sektion=4&format=html) 已添加到 11-STABLE 的[硬件页面](https://www.freebsd.org/releases/11.2R/hardware/)。

- [2018-06-26] `UPDATING` 中指向基于源码升级说明的 URL 错误地指向了一个已不存在的页面。正确的 URL 是 [https://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html](https://docs.freebsd.org/en/books/handbook/#makeworld)。

- [2018-06-27] FreeBSD 11.2 的公告邮件错误地声称新增了 `ocs_fw(4)` 驱动；实际上应为 [ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html)。

- [2018-06-28] 在 FreeBSD 11.2 发布后，有报告称通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 从上游软件包镜像安装 `x11/nvidia-driver` 时出现问题。

    据报道，从 [ports(7)](https://man.freebsd.org/cgi/man.cgi?query=ports&sektion=7&format=html) 集合构建 `x11/nvidia-driver` 可解决该问题。

    更多信息请参阅 PR [228536](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=228536)。

- [2018-10-18] 在 10.x 上，排除 NFS 的自定义内核配置并不明确要求在通过 ZFS-on-root 启动时包含 `krpc` 选项，例如在内核配置中设置 `MODULES_OVERRIDE="zfs opensolaris"` 时。

    然而在 11.x 中，如果内核配置排除了 `NFS`，则明确需要 `krpc`。

## 最新消息

暂无最新消息。
