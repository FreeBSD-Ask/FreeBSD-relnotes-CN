# FreeBSD 10.3-RELEASE 勘误

## 摘要

本文列出 FreeBSD 10.3-RELEASE 的勘误项，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 10.3-RELEASE 的勘误文档将维护至 FreeBSD 10.3-RELEASE 发行之时。

### 目录

- [引言](https://www.freebsd.org/releases/10.3R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/10.3R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/10.3R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/10.3R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/10.3R/errata.html#late-news)

## 引言

本勘误文档包含有关 FreeBSD 10.3-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何情况或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及所有保持该位置最新镜像的站点。

FreeBSD 10.3-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-16:09.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:09.ntp.asc) | 2016 年 4 月 29 日 | 多个 ntp 漏洞。 |
| [FreeBSD-SA-16:17.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:17.openssl.asc) | 2016 年 4 月 29 日 | 多个 OpenSSL 漏洞。 |
| [FreeBSD-SA-16:18.atkbd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:18.atkbd.asc) | 2016 年 5 月 17 日 | 键盘驱动缓冲区溢出 |
| [FreeBSD-SA-16:19.sendmsg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:19.sendmsg.asc) | 2016 年 5 月 17 日 | [sendmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=sendmsg&sektion=2&format=html) 中的参数处理不正确 |
| [FreeBSD-SA-16:20.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:20.linux.asc) | 2016 年 5 月 31 日 | Linux 兼容层中的内核栈信息披露 |
| [FreeBSD-SA-16:21.43bsd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:21.43bsd.asc) | 2016 年 5 月 31 日 | 4.3BSD 兼容层中的内核栈信息披露 |
| [FreeBSD-SA-16:22.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:22.libarchive.asc) | 2016 年 5 月 31 日 | 绝对路径遍历漏洞 |
| [FreeBSD-SA-16:23.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:23.libarchive.asc) | 2016 年 5 月 31 日 | 绝对路径遍历漏洞 |
| [FreeBSD-SA-16:24.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:24.ntp.asc) | 2016 年 6 月 3 日 | 多个 ntp 漏洞 |
| [FreeBSD-SA-16:25.bspatch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:25.bspatch.asc) | 2016 年 7 月 25 日 | 堆溢出漏洞 |
| [FreeBSD-SA-16:26.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:26.openssl.asc) | 2016 年 9 月 23 日 | 多个漏洞 |
| [FreeBSD-SA-16:27.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:27.openssl.asc) | 2016 年 9 月 26 日 | OpenSSL 套件中的回归问题 |
| [FreeBSD-SA-16:29.bspatch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:29.bspatch.asc) | 2016 年 10 月 10 日 | 堆溢出漏洞 |
| [FreeBSD-SA-16:30.portsnap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:30.portsnap.asc) | 2016 年 10 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-16:31.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:31.libarchive.asc) | 2016 年 10 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-16:33.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:33.openssh.asc) | 2016 年 11 月 2 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-16:35.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:35.openssl.asc) | 2016 年 11 月 2 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-16:36.telnetd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:36.telnetd.asc) | 2016 年 12 月 6 日 | 可能的 [login(1)](https://man.freebsd.org/cgi/man.cgi?query=login&sektion=1&format=html) 参数注入 |
| [FreeBSD-SA-16:37.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:37.libc.asc) | 2016 年 12 月 6 日 | [link_ntoa(3)](https://man.freebsd.org/cgi/man.cgi?query=link_ntoa&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-16:38.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:38.bhyve.asc) | 2016 年 12 月 6 日 | 可能从 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机逃逸 |
| [FreeBSD-SA-16:39.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:39.ntp.asc) | 2016 年 12 月 22 日 | 多个漏洞 |
| [FreeBSD-SA-17:01.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:01.openssh.asc) | 2017 年 1 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-17:02.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:02.openssl.asc) | 2017 年 2 月 23 日 | 修复 OpenSSL RC4_MD5 密码漏洞 |
| [FreeBSD-SA-17:03.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:03.ntp.asc) | 2017 年 4 月 12 日 | 多个漏洞 |
| [FreeBSD-SA-17:04.ipfilter](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:04.ipfilter.asc) | 2017 年 4 月 27 日 | 修复分片处理时的 panic |
| [FreeBSD-SA-17:05.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:05.heimdal.asc) | 2017 年 7 月 12 日 | 修复 KDC-REP 服务名验证漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-16:06.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:06.libc.asc) | 2016 年 5 月 4 日 | libc [hash(3)](https://man.freebsd.org/cgi/man.cgi?query=hash&sektion=3&format=html) 中的性能回归 |
| [FreeBSD-EN-16:07.ipi](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:07.ipi.asc) | 2016 年 5 月 4 日 | x86 IPI 投递延迟过高 |
| [FreeBSD-EN-16:08.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:08.zfs.asc) | 2016 年 5 月 4 日 | ZFS 中的内存泄漏 |
| [FreeBSD-EN-16:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:09.freebsd-update.asc) | 2016 年 7 月 25 日 | 修复 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 对 FreeBSD 11.0-RELEASE 的支持 |
| [FreeBSD-EN-16:10.dhclient](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:10.dhclient.asc) | 2016 年 8 月 11 日 | 更好地处理从 DHCP 服务器收到的未知选项 |
| [FreeBSD-EN-16:11.vmbus](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:11.vmbus.asc) | 2016 年 8 月 11 日 | 避免对通道消息锁使用自旋锁 |
| [FreeBSD-EN-16:12.hv_storvsc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:12.hv_storvsc.asc) | 2016 年 8 月 11 日 | 仅在 Windows 10 宿主系统上启用 INQUIRY 结果检查 |
| [FreeBSD-EN-16:13.vmbus](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:13.vmbus.asc) | 2016 年 8 月 11 日 | 为 TSC 频率校准及时注册时间计数器 |
| [FreeBSD-EN-16:14.hv_storvsc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:14.hv_storvsc.asc) | 2016 年 8 月 11 日 | 禁用 [hv_storvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_storvsc&sektion=4&format=html) 中不正确的 callout |
| [FreeBSD-EN-16:15.vmbus](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:15.vmbus.asc) | 2016 年 8 月 11 日 | 更好地处理 Hyper-V 中的 GPADL 设置失败 |
| [FreeBSD-EN-16:16.hv_storvsc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:16.hv_storvsc.asc) | 2016 年 8 月 11 日 | 修复 SCSI INQUIRY 检查和错误处理 |
| [FreeBSD-EN-16:17.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:17.vm.asc) | 2016 年 10 月 25 日 | 若干虚拟内存问题 |
| [FreeBSD-EN-16:19.tzcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:19.tzcode.asc) | 2016 年 12 月 6 日 | 修复关于无效时区缩写的警告 |
| [FreeBSD-EN-16:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:20.tzdata.asc) | 2016 年 12 月 6 日 | 更新时区数据库信息 |
| [FreeBSD-EN-17:05.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:05.xen.asc) | 2017 年 2 月 23 日 | Xen 迁移增强 |
| [FreeBSD-EN-17:06.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:06.hyperv.asc) | 2017 年 7 月 12 日 | 与 Azure 虚拟机的启动兼容性改进 |

## 未解决问题

- FreeBSD/i386 10.3-RELEASE 作为客户机操作系统在 VirtualBox 上运行时，可能出现磁盘 I/O 访问问题。这取决于特定的硬件配置，与 VirtualBox 或宿主操作系统的具体版本无关。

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

- FreeBSD/i386 10.3-RELEASE 安装在 ZFS 上时，若在用未修改的 `GENERIC` 内核启动时尝试挂载 ZFS 池，可能在启动过程中崩溃。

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

- 发现一个问题：在将 `IPSEC` 编译进内核的系统上，[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 的 `-s` 选项会导致段错误。该问题已在 `stable/10` 分支中解决，计划在 10.3-RELEASE 发行后发布勘误通知。

  [2015-08-19] 已作为 FreeBSD-EN-15:12 解决。

- 发现一个问题：从 FreeBSD 9.3 及更早版本进行基于源码的升级时，[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 会产生大量杂乱输出。该问题在 PR 202277 中报告，经调查确定不会导致基于源码的升级失败后，计划在发行后发布勘误通知。

  [2015-08-19] 已作为 FreeBSD-EN-15:11 解决。

- 发现 FreeBSD 虚拟机与 vagrant 配合使用时存在问题，会影响 VirtualBox：使用 `vagrant up` 进行首次启动时，虚拟机无法启动。

  该问题是由于虚拟机 MAC 未设置，因为 FreeBSD 未提供默认的 `Vagrantfile`。

  不过，已观察到再次执行 `vagrant up` 可让虚拟机成功启动，并可通过 `vagrant ssh` 访问。

- [2015-08-16] 发现 FreeBSD 10.3-RELEASE 发行说明中关于 `drm` 设备驱动的一处错误。r282199 的条目称该驱动已更新至与 Linux 3.8.13 版本一致，但该条目本应说明此变更影响与设备无关的代码，并未使 `drm` 驱动完全符合所述的 Linux 版本。

## 最新消息

暂无消息。
