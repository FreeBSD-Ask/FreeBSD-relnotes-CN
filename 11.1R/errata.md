# FreeBSD 11.1-RELEASE 勘误

## 摘要

本文列出 FreeBSD 11.1-RELEASE 的勘误项，包含在发行后或发行周期后期发现的、无法另行纳入发行版文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 11.1-RELEASE 的勘误文档将维护至 FreeBSD 11.1-RELEASE 发布为止。

### 目录

- [引言](https://www.freebsd.org/releases/11.1R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/11.1R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/11.1R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/11.1R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/11.1R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 11.1-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解发布后可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行版上的副本）按定义均已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 11.1-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

所有 FreeBSD CERT 安全公告列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-17:06.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:06.openssh.asc) | 2017 年 8 月 10 日 | 拒绝服务漏洞 |
| [FreeBSD-SA-17:07.wpa](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:07.wpa.asc) | 2017 年 10 月 16 日 | WPA2 协议漏洞 |
| [FreeBSD-SA-17:08.ptrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:08.ptrace.asc) | 2017 年 11 月 15 日 | 通过 `ptrace(PT_LWPINFO)` 的内核数据泄露 |
| [FreeBSD-SA-17:10.kldstat](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:10.kldstat.asc) | 2017 年 11 月 15 日 | 信息泄露 |
| [FreeBSD-SA-17:11.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:11.openssl.asc) | 2017 年 11 月 29 日 | 多个漏洞 |
| [FreeBSD-SA-17:12.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:12.openssl.asc) | 2017 年 12 月 9 日 | 多个漏洞 |
| [FreeBSD-SA-18:01.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:01.ipsec.asc) | 2018 年 3 月 7 日 | 修复 IPSEC 校验及释放后使用（use-after-free） |
| [FreeBSD-SA-18:02.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:02.ntp.asc) | 2018 年 3 月 7 日 | 多个漏洞 |
| [FreeBSD-SA-18:03.speculative_execution](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:03.speculative_execution.asc) | 2018 年 3 月 14 日 | 推测执行漏洞 |
| [FreeBSD-SA-18:04.vt](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:04.vt.asc) | 2018 年 4 月 4 日 | 修复 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台内存泄露 |
| [FreeBSD-SA-18:05.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:05.ipsec.asc) | 2018 年 4 月 4 日 | 修复拒绝服务 |
| [FreeBSD-SA-18:06.debugreg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:06.debugreg.asc) | 2018 年 5 月 8 日 | x86 调试异常处理不当 |
| [FreeBSD-SA-18:07.lazyfpu](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:07.lazyfpu.asc) | 2018 年 6 月 21 日 | 修复 Lazy FPU 信息泄露 |

> **注意**：
>
> 本公告针对 FreeBSD 11.1 在 amd64 CPU 上的最严重问题。我们预计会更新本公告，以涵盖 amd64 CPU 上的 10.x。未来的 FreeBSD 发行版将在 i386 和其他 CPU 上解决此问题。

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-17:07.vnet](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:07.vnet.asc) | 2017 年 8 月 10 日 | 异步 I/O 导致的 VNET 内核 panic |
| [FreeBSD-EN-17:08.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:08.pf.asc) | 2017 年 8 月 10 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 清理线程导致内核 panic |
| [FreeBSD-EN-17:09.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:09.tzdata.asc) | 2017 年 11 月 2 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:01.tzdata.asc) | 2018 年 3 月 7 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:02.file](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:02.file.asc) | 2018 年 3 月 7 日 | 基于栈的缓冲区溢出 |
| [FreeBSD-EN-18:03.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:03.tzdata.asc) | 2018 年 4 月 4 日 | 更新时区数据库信息 |
| [FreeBSD-EN-18:04.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:04.mem.asc) | 2018 年 4 月 4 日 | 多处小型内核内存泄露 |
| [FreeBSD-EN-18:05.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:05.mem.asc) | 2018 年 5 月 8 日 | 多处小型内核内存泄露 |
| [FreeBSD-EN-18:06.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:06.tzdata.asc) | 2018 年 5 月 8 日 | 更新时区数据库信息 |
| [FreeBSD-EN-18:07.pmap](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:07.pmap.asc) | 2018 年 6 月 21 日 | 修复 Xen 客户机的 TLB |

## 未解决问题

- 在引导未修改的 `GENERIC` 内核时尝试挂载 ZFS 池，安装在 ZFS 上的 FreeBSD/i386 可能会在引导期间崩溃。自修订版本 `r286584` 起新增了一项系统可调参数，使可调参数 `kern.kstack_pages` 无需重新编译内核即可配置。为缓解此类配置下的系统崩溃，请在引导菜单中选择 `Escape to loader prompt`，并在 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符下的 `OK` 之后输入以下行：

  ```sh
  set kern.kstack_pages=4
  boot
  ```

  将以下行添加到 **/boot/loader.conf** 以使更改在重启后保持：

  ```sh
  kern.kstack_pages=4
  ```

- [2017-07-21] 由于早期版本的 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 存在一个在升级过程中难以规避的缺陷，要通过 buildworld 从源码将系统升级至 -CURRENT 或 11.1-RELEASE，必须先将运行 9.x 的机器升级到至少修订版本 r286035，或将运行 10.x 的机器升级到修订版本 r286033。从 10.3-RELEASE 进行的基于源码的升级不受影响。这与以往的情况不同：过去通常可以从早期稳定分支上的任意版本升级，因此应谨慎从事。

- [2017-07-25] FreeBSD/arm64 目前缺乏 EFI 实时时钟（RTC）支持，可能导致系统以错误的时间引导。作为变通方法，可以启用 [ntpdate(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpdate&sektion=8&format=html)，或在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中包含 `ntpd_sync_on_start="YES"`。

- [2017-07-25] 在 FreeBSD/arm64 和“root on ZFS”安装中发现了一个晚期问题：无法定位根 ZFS 池。目前没有变通方法。

- [2017-07-26] 给在 VirtualBox 中从 11.1-RC2 升级的用户的说明：如果从 11.1-RC1 升级到 11.1-RC2 时遇到系统 panic，并因此在本机构建了 `emulators/virtualbox-ose-additions{,-nox11}` Port 作为解决方案，那么在从 11.1-RC2 升级到 11.1-RELEASE 时，需要重新构建该 Port，或使用以下任一命令从 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 镜像重新安装软件包：

  ```sh
   # pkg install -f virtualbox-ose-additions
  ```

  或：

  ```sh
   # pkg install -f virtualbox-ose-additions-nox11
  ```

  为确保系统在重启进入更新后的内核后不会 panic，建议在可能的情况下于重启前在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中禁用 `vboxguest` 服务，或使用 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 强制重新安装该软件包。从 11.1-RC1 及更早版本以及从 11.1-RC3 升级到 11.1-RELEASE 的系统应不受影响。

- [2017-07-27] 发行说明错误地声称修订版本 `r315330` 由 Rubicon Communications, LLC（Netgate）赞助，而实际上这项工作是由 Hiroki Mori 独立完成的。

- [2017-08-09] 发行说明曾称 [ruptime(1)](https://man.freebsd.org/cgi/man.cgi?query=ruptime&sektion=1&format=html)、[rwho(1)](https://man.freebsd.org/cgi/man.cgi?query=rwho&sektion=1&format=html) 和 [rwhod(8)](https://man.freebsd.org/cgi/man.cgi?query=rwhod&sektion=8&format=html) 工具已被标记为“弃用”，但该变更在 12.0-CURRENT 中被撤销了。不过，发行说明该条目中提到的其他工具没有变化。

- [2017-11-06] 发现使用 vagrant 的 FreeBSD 虚拟机存在问题，会影响 VirtualBox：虚拟机在通过 `vagrant up` 初次引导时无法启动。该问题是由于虚拟机的 MAC 地址未设置，因为 FreeBSD 不提供默认的 `Vagrantfile`。不过已经观察到，再次执行 `vagrant up` 能使虚拟机成功引导，并可通过 `vagrant ssh` 访问。

## 最新消息

暂无最新消息。
