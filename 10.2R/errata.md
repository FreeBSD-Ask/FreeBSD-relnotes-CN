# FreeBSD 10.2-RELEASE 勘误

## 摘要

本文列出 FreeBSD 10.2-RELEASE 的勘误项，包含发行后或在发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 10.2-RELEASE 的勘误文档将维护至 FreeBSD 10.3-RELEASE 发行之时。

### 目录

- [引言](#引言)
- [安全公告](#安全公告)
- [勘误通知](#勘误通知)
- [未解决问题](#未解决问题)
- [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 10.2-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何情况或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及所有保持该位置最新镜像的站点。

FreeBSD 10.2-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-15:20.expat](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:20.expat.asc) | 2015 年 8 月 18 日 | 修复 [libbsdxml(3)](https://man.freebsd.org/cgi/man.cgi?query=libbsdxml&sektion=3&format=html) 中的多个整数溢出。 |
| [FreeBSD-SA-15:22.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:22.openssh.asc) | 2015 年 8 月 25 日 | 多个漏洞 |
| [FreeBSD-SA-15:24.rpcbind](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:24.rpcbind.asc) | 2015 年 9 月 29 日 | 远程拒绝服务 |
| [FreeBSD-SA-15:25.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:25.ntp.asc) | 2015 年 10 月 26 日 | 多个漏洞 |
| [FreeBSD-SA-15:26.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:26.openssl.asc) | 2015 年 12 月 5 日 | 多个漏洞 |
| [FreeBSD-SA-16:01.sctp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:01.sctp.asc) | 2016 年 1 月 14 日 | ICMPv6 错误消息漏洞 |
| [FreeBSD-SA-16:02.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:02.ntp.asc) | 2016 年 1 月 14 日 | Panic 阈值绕过漏洞 |
| [FreeBSD-SA-16:03.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:03.linux.asc) | 2016 年 1 月 14 日 | `futex` 处理不当 |
| [FreeBSD-SA-16:04.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:04.linux.asc) | 2016 年 1 月 14 日 | [setgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=setgroups&sektion=2&format=html) 系统调用漏洞 |
| [FreeBSD-SA-16:05.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:05.tcp.asc) | 2016 年 1 月 14 日 | MD5 签名拒绝服务 |
| [FreeBSD-SA-16:06.bsnmpd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:06.bsnmpd.asc) | 2016 年 1 月 14 日 | 默认配置文件权限不安全 |
| [FreeBSD-SA-16:07.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:07.openssh.asc) | 2016 年 1 月 14 日 | OpenSSH 客户端信息泄露 |
| [FreeBSD-SA-16:09.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:09.ntp.asc) | 2016 年 1 月 27 日 | 多个漏洞。 |
| [FreeBSD-SA-16:10.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:10.linux.asc) | 2016 年 1 月 27 日 | [issetugid(2)](https://man.freebsd.org/cgi/man.cgi?query=issetugid&sektion=2&format=html) 系统调用漏洞。 |
| [FreeBSD-SA-16:11.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:11.openssl.asc) | 2016 年 1 月 30 日 | SSLv2 密码套件降级漏洞。 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-15:11.toolchain](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:11.toolchain.asc) | 2015 年 8 月 18 日 | 修复从 FreeBSD 9.x 及更早版本升级时 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 的语法错误。 |
| [FreeBSD-EN-15:12.netstat](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:12.netstat.asc) | 2015 年 8 月 18 日 | 修复 32 位系统上 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 的数据处理不当。 |
| [FreeBSD-EN-15:13.vidcontrol](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:13.vidcontrol.asc) | 2015 年 8 月 18 日 | 允许 [vidcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=vidcontrol&sektion=1&format=html) 为 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 传入尺寸参数。 |
| [FreeBSD-EN-15:15.pkg](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:15.pkg.asc) | 2015 年 8 月 25 日 | 对受支持的 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 签名方式检查不足。 |
| [FreeBSD-EN-15:16.pw](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:16.pw.asc) | 2015 年 9 月 16 日 | 修复创建数字用户名或组时 [pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 的回归问题。 |
| [FreeBSD-EN-15:17.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:17.libc.asc) | 2015 年 9 月 16 日 | 修复 libc 对多线程进程信号的处理。 |
| [FreeBSD-EN-15:18.pkg](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:18.pkg.asc) | 2015 年 9 月 16 日 | 为 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 引导过程实现 `pubkey` 支持。 |
| [FreeBSD-EN-15:19.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:19.kqueue.asc) | 2015 年 11 月 4 日 | 对于大于 2GB 的文件，[kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 的写入事件从不会触发。 |
| [FreeBSD-EN-15:20.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:20.vm.asc) | 2015 年 11 月 4 日 | 应用在正确的内存地址上因段错误而退出。 |
| [FreeBSD-EN-16:01.filemon](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:01.filemon.asc) | 2016 年 1 月 14 日 | bmake 和 [filemon(4)](https://man.freebsd.org/cgi/man.cgi?query=filemon&sektion=4&format=html) 的稳定性问题。 |
| [FreeBSD-EN-16:02.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:02.pf.asc) | 2016 年 1 月 14 日 | TCP 校验和无效的问题。 |
| [FreeBSD-EN-16:03.yplib](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:03.yplib.asc) | 2016 年 1 月 14 日 | YP/NIS 库缺陷。 |

## 未解决问题

- FreeBSD/i386 10.2-RELEASE 作为客户机操作系统在 VirtualBox 上运行时，可能出现磁盘 I/O 访问问题。这取决于特定的硬件配置，与 VirtualBox 或宿主操作系统的具体版本无关。

  据报道，运行在其他管理程序（如 Xen 或 KVM）上的虚拟机也可能出现不稳定。

  这会导致各种错误，并使 FreeBSD 相当不稳定。虽然原因尚不清楚，但禁用未映射 I/O 可作为变通方法。要禁用它，请在引导菜单选择 `Escape to loader prompt`，并在 `OK` 之后从 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入以下行：

  ```sh
  set vfs.unmapped_buf_allowed=0
  boot
  ```

  请注意，启动后须将以下行添加到 **/boot/loader.conf**。它会在每次启动时禁用未映射 I/O：

  ```ini
  vfs.unmapped_buf_allowed=0
  ```

- FreeBSD/i386 10.2-RELEASE 安装在 ZFS 上时，若在用未修改的 `GENERIC` 内核启动时尝试挂载 ZFS 池，可能在启动过程中崩溃。

  如 **/usr/src/UPDATING** 条目 `20121223` 所述，已观察到用 `options KSTACK_PAGES=4` 重建内核可解决启动时崩溃。然而，这并非纳入 `GENERIC` 内核配置的理想方案，因为增大 `KSTACK_PAGES` 会在本已资源紧张的环境中隐式减少可用的用户态线程数。

  考虑到 ZFS 对资源的较高需求，加之 i386 对通用工作负载的特定调优要求，强烈不建议在 FreeBSD/i386 `GENERIC` 内核上使用 ZFS。

  若要在 ZFS 上安装 FreeBSD/i386，可在安装后配置系统以增大 `KSTACK_PAGES`。

  当 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 提示对系统执行额外的安装后配置时，选择 **[ YES ]**。

  此过程需要本地可用的系统源码。若安装时未选择 `System source code` 发行版，可使用 svnlite 获取：

  ```sh
  # mkdir -p /usr/src
  # svnlite co svn://svn.freebsd.org/base/releng/10.2 /usr/src
  ```

  构建重建内核所需的 `kernel-toolchain`：

  ```sh
  # make -C /usr/src kernel-toolchain
  ```

  接下来，创建内核配置文件以增大 `KSTACK_PAGES` 选项：

  ```sh
  # printf "include GENERIC\noptions KSTACK_PAGES=4\n" > /usr/src/sys/i386/conf/ZFS
  ```

  然后构建并安装 *ZFS* 内核：

  ```sh
  # make -C /usr/src buildkernel KERNCONF=ZFS
  # make -C /usr/src installkernel KERNCONF=ZFS
  ```

  > **警告**
  >
  > 极其重要的是要注意，默认情况下 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会安装 `GENERIC` 内核配置，因此强烈建议 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 使用者避免使用此类配置进行 FreeBSD 提供的内核二进制升级。

- 由于 [bsdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdconfig&sektion=8&format=html) 与 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 不兼容，FreeBSD DVD 安装程序中的软件包将无法被 [bsdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdconfig&sektion=8&format=html) 识别。

  要从 `dvd1.iso` 安装程序安装软件包，请创建 **/dist** 目标目录，并手动挂载 `dvd1.iso`：

  ```sh
  # mkdir -p /dist
  # mount -t cd9660 /dev/cd0 /dist
  ```

  > **注意**
  >
  > 务必为 `dvd1.iso` 安装程序使用正确的 **/dev** 设备路径。

  接下来，将 `REPOS_DIR` 设为安装程序中 `repos/` 目录的路径，以便 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 使用正确的仓库元数据。

  若使用 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html)：

  ```sh
  # export REPOS_DIR=/dist/packages/repos
  ```

  若使用 [csh(1)](https://man.freebsd.org/cgi/man.cgi?query=csh&sektion=1&format=html)：

  ```sh
  # setenv REPOS_DIR /dist/packages/repos
  ```

  > **注意**
  >
  > 请记住，若继续使用 `dvd1.iso` 安装程序提供的软件包，在当前 shell 会话终止后需要重新设置 `REPOS_DIR`。

  最后，从 ISO 引导 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html)，并安装所需软件包：

  ```sh
  # pkg bootstrap
  # pkg install xorg-server xorg gnome3 [...]
  ```

- 发现一个问题：[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 的 `-s` 选项会在内核中编译了 `IPSEC` 的系统上引发段错误。该问题已在 `stable/10` 分支中解决，计划在 10.2-RELEASE 发布后发布勘误通知。

  [2015-08-19] 已作为 FreeBSD-EN-15:12 解决。

- 发现一个问题：从 FreeBSD 9.3 及更早版本进行基于源码的升级时，[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 会生成大量噪声输出。该问题已在 PR 202277 中报告，经调查确定该问题不会导致基于源码的升级失败后，计划在发行后发布勘误通知。

  [2015-08-19] 已作为 FreeBSD-EN-15:11 解决。

- 发现 VirtualBox 上的 FreeBSD 虚拟机与 vagrant 配合使用时存在问题，会影响 VirtualBox：使用 `vagrant up` 进行首次启动时，虚拟机无法启动。

  该问题是由于虚拟机 MAC 未设置，因为 FreeBSD 未提供默认的 `Vagrantfile`。

  不过，已观察到再次执行 `vagrant up` 可让虚拟机成功启动，并可通过 `vagrant ssh` 访问。

- [2015-08-16] 发现 FreeBSD 10.2-RELEASE 发行说明中关于 `drm` 设备驱动的条目有误。该条目（对应 r282199）称驱动已更新以匹配 Linux 3.8.13 版本，然而该条目本应注明此变更影响的是与设备无关的代码，并不能使 `drm` 驱动完全与所述的 Linux 版本保持一致。

## 最新消息

暂无消息。
