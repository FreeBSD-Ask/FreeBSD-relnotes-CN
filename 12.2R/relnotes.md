# FreeBSD 12.2-RELEASE 发行说明（2020 年 10 月 27 日）

## 摘要

FreeBSD 12.2-RELEASE 的发行说明汇总了 12-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。文中还给出了关于升级的简要说明。

## 引言

本文档包含 FreeBSD 12.2-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的功能，并提供了一些从旧版 FreeBSD 升级的说明。

这些发行说明所适用的发行版本，代表了自 12-STABLE 创建以来该开发分支上的最新节点。有关该分支预构建二进制发行版本的信息，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 获取。

这些发行说明所适用的发行版本，位于 12-STABLE 开发分支上 12.1-RELEASE 与未来的 12.3-RELEASE 之间的某个节点。有关该分支预构建二进制发行版本的信息，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 获取。

本次 FreeBSD 12.2-RELEASE 发行属于正式发行版本，可从 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任一镜像站点获取。有关获取此（或其他）FreeBSD 发行版本的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 中的 [获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录在发行周期后期或发行后发现的“最新”信息，通常包括已知缺陷、安全公告和文档更正。FreeBSD 12.2-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍了自 12.1-RELEASE 以来 FreeBSD 中最值得用户注意的新增或变更功能。一般来说，除非明确标记为已合并（MERGED）的特性，此处描述的变更均为 12-STABLE 分支所独有。

典型的发行说明条目记录了 12.1-RELEASE 之后发布的安全公告、新增的驱动或硬件支持、新增的命令或选项、重大缺陷修复，或随附软件的升级。它们也可能列出主要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具，支持在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

对于基于源码的升级（即从源代码重新编译 FreeBSD 基本系统），可按 **/usr/src/UPDATING** 中的说明从旧版本升级。

> **重要**：
>
> 仅在备份全部数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出了自 12.1-RELEASE 以来的各种安全公告和勘误通知。

### 安全公告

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

### 勘误通知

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

## 用户空间

本节介绍用户空间应用程序、随附软件和系统工具的变更与新增内容。

### 用户空间配置变更

新增 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量 `linux_mounts_enable`，用于在 `linux_enable` 设为 `YES` 时控制是否将 Linux 专用的文件系统挂载到 **/compat/linux**。[r364883](http://svn.freebsd.org/viewvc/base?view=revision&revision=364883)（由 FreeBSD 基金会赞助）

[devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 工具已更新，将恢复时默认的 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 通知从 `kern` 改为 `kernel`。[r365540](http://svn.freebsd.org/viewvc/base?view=revision&revision=365540)

### 用户空间应用程序变更

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 工具已更新，支持 [crontab(5)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=5&format=html) 中的两个新参数：`-n` 和 `-q`，分别用于在成功运行时不发送邮件，以及不记录命令执行的日志。[r353134](http://svn.freebsd.org/viewvc/base?view=revision&revision=353134)

[dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 工具已更新，新增了以下操作数：[r355520](http://svn.freebsd.org/viewvc/base?view=revision&revision=355520)

- `conv=fsync`
- `conf=fdatasync`
- `oflag=fsync`
- `oflag=sync`
- `iflag=fullblock`

用法详情请参阅 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html)。

[fsck_msdosfs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_msdosfs&sektion=8&format=html) 工具已更新，包含多项增强，例如减少内存占用、新增用于禁用 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 的 `-M` 参数等。[r357568](http://svn.freebsd.org/viewvc/base?view=revision&revision=357568)

[showmount(8)](https://man.freebsd.org/cgi/man.cgi?query=showmount&sektion=8&format=html) 工具已更新，实现了对长选项的支持。[r357078](http://svn.freebsd.org/viewvc/base?view=revision&revision=357078)

新增 [certctl(8)](https://man.freebsd.org/cgi/man.cgi?query=certctl&sektion=8&format=html) 工具。[r357082](http://svn.freebsd.org/viewvc/base?view=revision&revision=357082)

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 工具已更新，新增基于属性的过滤器。[r359739](http://svn.freebsd.org/viewvc/base?view=revision&revision=359739)

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 工具已更新，修复了在导出中使用 `-maproot` 或 `-mapall` 时，某些情况下组列表显示不正确的问题。[r362602](http://svn.freebsd.org/viewvc/base?view=revision&revision=362602)

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 工具已更新，指定 “`-f -`” 时会从 [stdin(4)](https://man.freebsd.org/cgi/man.cgi?query=stdin&sektion=4&format=html) 读取命令。[r362687](http://svn.freebsd.org/viewvc/base?view=revision&revision=362687)

[hostapd(8)](https://man.freebsd.org/cgi/man.cgi?query=hostapd&sektion=8&format=html) 和 [wpa_supplicant(8)](https://man.freebsd.org/cgi/man.cgi?query=wpa_supplicant&sektion=8&format=html) 工具已更新，支持 802.11n、802.11w、802.11ac 和 802.11ax。[r363441](http://svn.freebsd.org/viewvc/base?view=revision&revision=363441)

[sesutil(8)](https://man.freebsd.org/cgi/man.cgi?query=sesutil&sektion=8&format=html) 工具已更新，新增 `show` 子命令，以便以友好的方式输出信息。[r364115](http://svn.freebsd.org/viewvc/base?view=revision&revision=364115)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 工具已更新，支持设置更多 AHCI 控制器参数。[r364334](http://svn.freebsd.org/viewvc/base?view=revision&revision=364334)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具已更新，允许在 Jail 环境中运行 Linux。

### 贡献软件

[tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html) 工具更新至 6.21.00 版本。[r354191](http://svn.freebsd.org/viewvc/base?view=revision&revision=354191)（由 DARPA、AFRL 赞助）

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 工具更新至 v551 版本。[r355503](http://svn.freebsd.org/viewvc/base?view=revision&revision=355503)

[libbsdxml(3)](https://man.freebsd.org/cgi/man.cgi?query=libbsdxml&sektion=3&format=html) 库更新至 2.2.9 版本。[r355603](http://svn.freebsd.org/viewvc/base?view=revision&revision=355603)

[resolvconf(8)](https://man.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8&format=html) 工具更新至 3.9.2 版本。[r355745](http://svn.freebsd.org/viewvc/base?view=revision&revision=355745)

[pcap(3)](https://man.freebsd.org/cgi/man.cgi?query=pcap&sektion=3&format=html) 库更新至 1.9.1 版本。[r356340](http://svn.freebsd.org/viewvc/base?view=revision&revision=356340)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具更新至 4.9.3 版本。[r356340](http://svn.freebsd.org/viewvc/base?view=revision&revision=356340)

[mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 工具已更新，解决了 `-f` 不考虑类型变更的问题，修复了 [getlogin(2)](https://man.freebsd.org/cgi/man.cgi?query=getlogin&sektion=2&format=html) 失败时 `-c` 的用户名逻辑，并修复了发生哈希冲突时 `-O` 不继续向下遍历的问题。[r356532](http://svn.freebsd.org/viewvc/base?view=revision&revision=356532)

Elf Tool Chain 更新至上游 r3769 修订版。[r358779](http://svn.freebsd.org/viewvc/base?view=revision&revision=358779)（由 FreeBSD 基金会赞助）

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具更新至 5.2.5 版本。[r359635](http://svn.freebsd.org/viewvc/base?view=revision&revision=359635)

OpenSSH 更新至 7.9p1 版本。[r360313](http://svn.freebsd.org/viewvc/base?view=revision&revision=360313)（由 FreeBSD 基金会赞助）

时区数据库文件更新至 2020a 版本。[r360361](http://svn.freebsd.org/viewvc/base?view=revision&revision=360361)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 工具更新至 1.10.1 版本。[r361435](http://svn.freebsd.org/viewvc/base?view=revision&revision=361435)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库更新至 3.4.3 版本。[r362132](http://svn.freebsd.org/viewvc/base?view=revision&revision=362132)

私有 apr 库更新至 1.7.0 版本。[r362180](http://svn.freebsd.org/viewvc/base?view=revision&revision=362180)

svn{,lite} 工具更新至 1.14.0 LTS 版本。[r362180](http://svn.freebsd.org/viewvc/base?view=revision&revision=362180)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具套件更新至 4.2.8p15 版本。[r362716](http://svn.freebsd.org/viewvc/base?view=revision&revision=362716)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具更新至 5.39 版本。[r362842](http://svn.freebsd.org/viewvc/base?view=revision&revision=362842)

[bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 工具更新至 3.1.1 版本。[r362987](http://svn.freebsd.org/viewvc/base?view=revision&revision=362987)

私有 sqlite3 工具更新至 3.32.3 版本。[r363179](http://svn.freebsd.org/viewvc/base?view=revision&revision=363179)

BSD [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具更新至 20200719 版本。[r363352](http://svn.freebsd.org/viewvc/base?view=revision&revision=363352)

Sendmail 工具更新至 8.16.1 版本。[r363465](http://svn.freebsd.org/viewvc/base?view=revision&revision=363465)

[nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 工具已更新，新增 `--sctp` 参数。[r363474](http://svn.freebsd.org/viewvc/base?view=revision&revision=363474)

clang、llvm、lld、lldb、compiler-rt 工具和 libc++ 更新至 10.0.1 版本。[r363494](http://svn.freebsd.org/viewvc/base?view=revision&revision=363494)

OpenSSL 更新至 1.1.1h 版本。[r366177](http://svn.freebsd.org/viewvc/base?view=revision&revision=366177)

### 弃用的应用程序

[amd(8)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=8&format=html) 工具已标记为弃用，计划在 FreeBSD 13.0 中移除。[r355075](http://svn.freebsd.org/viewvc/base?view=revision&revision=355075)

### 运行时库与 API

`ifconfig` 库已更新，可像 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 那样报告 [bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=bridge&sektion=4&format=html) 接口的状态。[r363037](http://svn.freebsd.org/viewvc/base?view=revision&revision=363037)

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

[read(2)](https://man.freebsd.org/cgi/man.cgi?query=read&sektion=2&format=html) 系统调用已变更，默认禁止对目录执行 `read()` 调用。新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `security.bsd.allow_read_dir`，将其设为 `1` 可恢复原有行为。[r363017](http://svn.freebsd.org/viewvc/base?view=revision&revision=363017)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动现已在 FreeBSD/powerpc64 上默认启用。[r363712](http://svn.freebsd.org/viewvc/base?view=revision&revision=363712)

`machdep.kdb_on_nmi` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 已移除。`machdep.panic_on_nmi` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 可调参数已改为直接进入调试器。[r364002](http://svn.freebsd.org/viewvc/base?view=revision&revision=364002)

新增对 APEI（ACPI Platform Error Interfaces，ACPI 平台错误接口）的支持。[r364003](http://svn.freebsd.org/viewvc/base?view=revision&revision=364003)（由 iXsystems 赞助）

## 设备与驱动

本节介绍自 12.1-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动已标记为弃用，将在 FreeBSD 13.0 中移除。[r361044](http://svn.freebsd.org/viewvc/base?view=revision&revision=361044)

[ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) 驱动已标记为弃用，将在 FreeBSD 13.0 中移除。[r364431](http://svn.freebsd.org/viewvc/base?view=revision&revision=364431)

[apm(4)](https://man.freebsd.org/cgi/man.cgi?query=apm&sektion=4&format=html) 驱动已标记为弃用，将在 FreeBSD 13.0 中移除。[r365542](http://svn.freebsd.org/viewvc/base?view=revision&revision=365542)

[ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 和 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动已标记为弃用，将在 FreeBSD 13.0 中移除。[r365542](http://svn.freebsd.org/viewvc/base?view=revision&revision=365542)（由 FreeBSD 基金会赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

[mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动已从 32 位 **GENERIC** 内核配置中移除。[r352741](http://svn.freebsd.org/viewvc/base?view=revision&revision=352741)

[virtio_blk(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_blk&sektion=4&format=html) 驱动已更新，支持 TRIM。[r365702](http://svn.freebsd.org/viewvc/base?view=revision&revision=365702)（由 Klara Systems 赞助）

ZFS 文件系统已更新，可按数据集输出读写的 `kstat` 信息。[r365917](http://svn.freebsd.org/viewvc/base?view=revision&revision=365917)（由 Klara Systems 赞助）

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

控制台现显示在引导加载器内，可在可用的控制台设备之间切换。[r366691](http://svn.freebsd.org/viewvc/base?view=revision&revision=366691)

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 和 [tun(4)](https://man.freebsd.org/cgi/man.cgi?query=tun&sektion=4&format=html) 设备已更新，在重命名时会创建 **/dev** 别名。[r354060](http://svn.freebsd.org/viewvc/base?view=revision&revision=354060)

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 驱动已更新，支持 RFC6598/运营商级 NAT 子网。[r359694](http://svn.freebsd.org/viewvc/base?view=revision&revision=359694)

[ng_nat(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_nat&sektion=4&format=html) 驱动已更新，允许附着到以太网接口。[r359697](http://svn.freebsd.org/viewvc/base?view=revision&revision=359697)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动更新至 1.11.29 版本。[r363876](http://svn.freebsd.org/viewvc/base?view=revision&revision=363876)（由 Intel Corporation 赞助）

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动更新至 2.2.0 版本。[r365381](http://svn.freebsd.org/viewvc/base?view=revision&revision=365381)（由 Amazon, Inc. 赞助）

无线网络协议栈和多个驱动的更新已引入，以提供更好的 802.11n 和 802.11ac 支持。[r365670](http://svn.freebsd.org/viewvc/base?view=revision&revision=365670)（由 Rubicon Communications, LLC（Netgate）赞助）

新增 **ice(4)** 驱动，支持 Intel 100Gb 以太网卡。[r365733](http://svn.freebsd.org/viewvc/base?view=revision&revision=365733)（由 Intel Corporation 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动更新至 1.25.0.0 版本。[r365961](http://svn.freebsd.org/viewvc/base?view=revision&revision=365961)（由 Chelsio Communications 赞助）

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具更新至 1.15.10 版本。

## 关于未来 FreeBSD 发行版的一般说明

### 默认 `CPUTYPE` 变更

从 FreeBSD-13.0 开始，i386 架构的默认 `CPUTYPE` 将从 `486` 改为 `686`。

这意味着默认生成的二进制文件将要求 686 级 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.0 将继续支持较旧的 CPU，但需要此功能的用户必须自行构建发行版才能获得官方支持。

由于 i486 和 i586 CPU 的主要用途通常是在嵌入式市场，对普通最终用户的影响预计很小：这类 CPU 的新硬件早已淡出，从统计上看，此类系统的部署基数也大多接近退役年限。

此项变更考虑了多个因素。例如，i486 不支持 64 位原子操作；虽然可以在内核中模拟，却无法在用户空间中模拟。此外，32 位 amd64 库自诞生起就是 i686。

由于大部分 32 位测试由开发者在 64 位硬件上通过内核中的 `COMPAT_FREEBSD32` 选项使用 lib32 库完成，此项变更可确保更好的覆盖率和用户体验。这也与大多数 Linux 发行版长期以来的做法一致。

预计这将是 i386 默认 `CPUTYPE` 的最后一次提升。

> **重要**：
>
> 此项变更不影响 FreeBSD 12.x 或 11.x 系列发行版。
