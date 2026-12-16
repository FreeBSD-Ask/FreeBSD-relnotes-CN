# FreeBSD 10.4-RELEASE 勘误

## 摘要

本文列出 FreeBSD 10.4-RELEASE 的勘误项，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 10.4-RELEASE 的勘误文档将维护至 FreeBSD 10.4-RELEASE 发行之时。

### 目录

- [引言](https://www.freebsd.org/releases/10.4R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/10.4R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/10.4R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/10.4R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/10.4R/errata.html#late-news)

## 引言

本勘误文档包含有关 FreeBSD 10.4-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何情况或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及所有保持该位置最新镜像的站点。

FreeBSD 10.4-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-17:06.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:06.openssh.asc) | 2017 年 8 月 10 日 | 拒绝服务漏洞 |
| [FreeBSD-SA-17:07.wpa](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:07.wpa.asc) | 2017 年 10 月 16 日 | WPA2 协议漏洞 |
| [FreeBSD-SA-17:08.ptrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:08.ptrace.asc) | 2017 年 11 月 15 日 | 通过 `ptrace(PT_LWPINFO)` 造成内核数据泄露 |
| [FreeBSD-SA-17:09.shm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:09.sch.asc) | 2017 年 11 月 15 日 | POSIX shm 允许 Jail 访问全局命名空间 |
| [FreeBSD-SA-17:10.kldstat](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:10.kldstat.asc) | 2017 年 11 月 15 日 | 信息泄露 |
| [FreeBSD-SA-17:11.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:11.openssl.asc) | 2017 年 11 月 29 日 | 多个漏洞 |
| [FreeBSD-SA-17:12.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:12.openssl.asc) | 2017 年 12 月 9 日 | 多个漏洞 |
| [FreeBSD-SA-18:01.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:01.ipsec.asc) | 2018 年 3 月 7 日 | 修复 IPSEC 验证和释放后使用 |
| [FreeBSD-SA-18:02.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:02.ntp.asc) | 2018 年 3 月 7 日 | 多个漏洞 |
| [FreeBSD-SA-18:04.vt](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:04.vt.asc) | 2018 年 4 月 4 日 | 修复 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台内存泄漏 |
| [FreeBSD-SA-18:05.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:05.ipsec.asc) | 2018 年 4 月 4 日 | 修复拒绝服务 |
| [FreeBSD-SA-18:06.debugreg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:06.debugreg.asc) | 2018 年 5 月 8 日 | x86 调试异常处理不当 |
| [FreeBSD-SA-18:08.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:08.tcp.asc) | 2018 年 8 月 6 日 | TCP 重组中的资源耗尽 |
| [FreeBSD-SA-18:09.l1tf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:09.l1tf.asc) | 2018 年 8 月 14 日 | L1 终端故障（L1TF）内核信息泄露 |
| [FreeBSD-SA-18:10.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:10.ip.asc) | 2018 年 8 月 14 日 | IP 分片重组中的资源耗尽 |
| [FreeBSD-SA-18:11.hostapd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:11.hostapd.asc) | 2018 年 8 月 14 日 | 未认证的 EAPOL-Key 解密漏洞 |
| [FreeBSD-SA-18:12.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:12.elf.asc) | 2018 年 9 月 12 日 | ELF 标头解析不当 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-17:09.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:09.tzdata.asc) | 2017 年 11 月 2 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:01.tzdata.asc) | 2018 年 3 月 7 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:02.file](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:02.file.asc) | 2018 年 3 月 7 日 | 基于栈的缓冲区溢出 |
| [FreeBSD-EN-18:03.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:03.tzdata.asc) | 2018 年 4 月 4 日 | 更新时区数据库信息 |
| [FreeBSD-EN-18:04.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:04.mem.asc) | 2018 年 4 月 4 日 | 多个小型内核内存泄漏 |
| [FreeBSD-EN-18:05.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:05.mem.asc) | 2018 年 5 月 8 日 | 多个小型内核内存泄漏 |
| [FreeBSD-EN-18:06.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:06.tzdata.asc) | 2018 年 5 月 8 日 | 更新时区数据库信息 |
| [FreeBSD-EN-18:11.listen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:11.listen.asc) | 2018 年 9 月 27 日 | `listen` 系统调用中的拒绝服务 |
| [FreeBSD-EN-18:12.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:12.mem.asc) | 2018 年 9 月 27 日 | 两个系统调用中的小型内核内存泄漏 |

## 未解决问题

- FreeBSD/i386 10.4-RELEASE 作为客户机操作系统在 VirtualBox 上运行时，可能出现磁盘 I/O 访问问题。这取决于特定的硬件配置，与 VirtualBox 或宿主操作系统的具体版本无关。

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

- FreeBSD/i386 10.4-RELEASE 安装在 ZFS 上时，若在用未修改的 `GENERIC` 内核启动时尝试挂载 ZFS 池，可能在启动过程中崩溃。

  如 **/usr/src/UPDATING** 条目 `20121223` 所述，已观察到用 `options KSTACK_PAGES=4` 重建内核可解决启动时崩溃。然而，这并非纳入 `GENERIC` 内核配置的理想方案，因为增大 `KSTACK_PAGES` 会在本已资源紧张的环境中隐式减少可用的用户态线程数。

  考虑到 ZFS 对资源的较高需求，加之 i386 对通用工作负载的特定调优要求，强烈不建议在 FreeBSD/i386 `GENERIC` 内核上使用 ZFS。

  若要在 ZFS 上安装 FreeBSD/i386，可在安装后配置系统以增大 `KSTACK_PAGES`。

  当 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 提示对系统执行额外的安装后配置时，选择 **[ YES ]**。

  此过程需要本地可用的系统源码。若安装时未选择 `System source code` 发行版，可使用 svnlite 获取：

  ```sh
  # mkdir -p /usr/src
  # svnlite co https://svn.freebsd.org/base/releng/10.4 /usr/src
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

- 发现 FreeBSD 虚拟机与 vagrant 配合使用时存在问题，会影响 VirtualBox：使用 `vagrant up` 进行首次启动时，虚拟机无法启动。

  该问题是由于虚拟机 MAC 未设置，因为 FreeBSD 未提供默认的 `Vagrantfile`。

  不过，已观察到再次执行 `vagrant up` 可让虚拟机成功启动，并可通过 `vagrant ssh` 访问。

## 最新消息

暂无消息。
