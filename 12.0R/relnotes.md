# FreeBSD 12.0-RELEASE 发行说明（2018 年 12 月 11 日）

## 摘要

FreeBSD 12.0-RELEASE 的发行说明汇总了 12-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上一个发行版以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。文中还附有若干关于升级的简要说明。

## 目录

- [引言](https://www.freebsd.org/releases/12.0R/relnotes.html#intro)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/12.0R/relnotes.html#upgrade)
- [安全与勘误](https://www.freebsd.org/releases/12.0R/relnotes.html#security-errata)
  - [安全公告](https://www.freebsd.org/releases/12.0R/relnotes.html#security)
  - [勘误通知](https://www.freebsd.org/releases/12.0R/relnotes.html#errata)
- [用户空间](https://www.freebsd.org/releases/12.0R/relnotes.html#userland)
  - [用户空间配置变更](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-config)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-programs)
  - [贡献软件](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-contrib)
  - [安装与配置工具](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-installer)
  - [/etc/rc.d 脚本](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-rc)
  - [运行时库与 API](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-libraries)
  - [ABI 兼容性](https://www.freebsd.org/releases/12.0R/relnotes.html#userland-abi)
- [内核](https://www.freebsd.org/releases/12.0R/relnotes.html#kernel)
  - [内核错误修复](https://www.freebsd.org/releases/12.0R/relnotes.html#kernel-bugfix)
  - [内核配置](https://www.freebsd.org/releases/12.0R/relnotes.html#kernel-config)
- [设备与驱动](https://www.freebsd.org/releases/12.0R/relnotes.html#drivers)
  - [设备驱动](https://www.freebsd.org/releases/12.0R/relnotes.html#drivers-device)
  - [网络驱动](https://www.freebsd.org/releases/12.0R/relnotes.html#drivers-network)
  - [弃用的驱动](https://www.freebsd.org/releases/12.0R/relnotes.html#drivers-deprecated)
- [硬件支持](https://www.freebsd.org/releases/12.0R/relnotes.html#hardware)
  - [硬件支持](https://www.freebsd.org/releases/12.0R/relnotes.html#hardware-support)
  - [图形支持](https://www.freebsd.org/releases/12.0R/relnotes.html#hardware-graphics)
  - [虚拟化支持](https://www.freebsd.org/releases/12.0R/relnotes.html#hardware-virtualization)
  - [ARM 支持](https://www.freebsd.org/releases/12.0R/relnotes.html#hardware-arm)
- [存储](https://www.freebsd.org/releases/12.0R/relnotes.html#storage)
  - [常规存储](https://www.freebsd.org/releases/12.0R/relnotes.html#storage-general)
  - [网络存储](https://www.freebsd.org/releases/12.0R/relnotes.html#storage-net)
  - [ZFS](https://www.freebsd.org/releases/12.0R/relnotes.html#storage-zfs)
- [引导加载器变更](https://www.freebsd.org/releases/12.0R/relnotes.html#boot)
  - [引导加载器变更](https://www.freebsd.org/releases/12.0R/relnotes.html#boot-loader)
- [网络](https://www.freebsd.org/releases/12.0R/relnotes.html#network)
  - [常规网络](https://www.freebsd.org/releases/12.0R/relnotes.html#network-general)
  - [网络协议](https://www.freebsd.org/releases/12.0R/relnotes.html#network-protocols)
- [Ports 集合与软件包基础设施](https://www.freebsd.org/releases/12.0R/relnotes.html#ports)
  - [打包变更](https://www.freebsd.org/releases/12.0R/relnotes.html#ports-packages)
- [文档](https://www.freebsd.org/releases/12.0R/relnotes.html#doc)
  - [文档源变更](https://www.freebsd.org/releases/12.0R/relnotes.html#doc-sources)
- [发布工程与集成](https://www.freebsd.org/releases/12.0R/relnotes.html#releng)
  - [集成变更](https://www.freebsd.org/releases/12.0R/relnotes.html#releng-changes)

## 引言

本文档包含 FreeBSD 12.0-RELEASE 的发行说明，介绍 FreeBSD 近期新增、变更或删除的功能，并提供从旧版 FreeBSD 升级的若干注意事项。

本发行说明适用的发行版本，代表自 12-STABLE 创建以来该开发分支上的最新节点。有关该分支上预构建的二进制发行版本的信息，请访问 <https://www.FreeBSD.org/releases/>。

本发行说明适用的发行版本，位于 12-STABLE 开发分支上 11.2-RELEASE 与未来的 13.0-RELEASE 之间的某一节点。有关该分支上预构建的二进制发行版本的信息，请访问 <https://www.FreeBSD.org/releases/>。

FreeBSD 12.0-RELEASE 的这一发行版本属于正式发布版本，可在 <https://www.FreeBSD.org/releases/> 或其任一镜像站点找到。有关获取此版本（或其他版本）FreeBSD 发行版本的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 的 [获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/#mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录在发行周期后期或发行后发现的“最新”信息，通常包含已知缺陷、安全公告及文档更正。FreeBSD 12.0-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文介绍自 11.2-RELEASE 以来 FreeBSD 中最值得用户注意的新增或变更功能。一般而言，此处所述的变更仅属于 12-STABLE 分支，除非特别标注为已合并（MERGED）的功能。

典型的发行说明条目记录 11.2-RELEASE 之后发布的最新安全公告、新驱动或硬件支持、新命令或选项、重大错误修复或贡献软件升级，也可能列出主要 Ports/软件包的变更或发布工程实践。显然，发行说明无法列出两次发行之间对 FreeBSD 的每一处变更；本文主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

[amd64, i386] RELEASE 版本之间（以及各安全分支的快照之间）的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

从旧版本进行基于源码的升级（即从源代码重新编译 FreeBSD 基本系统）是受支持的，具体请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 只有在备份*全部*数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 11.2-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| 无公告。 | | |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| 无勘误通知。 | | |

## 用户空间

本节涵盖用户空间应用程序、贡献软件和系统工具的变更与新增。

### 用户空间配置变更

**/dev/acpi** 的组权限已变更，允许 `operator` GID 中的用户调用 [acpiconf(8)](https://man.freebsd.org/cgi/man.cgi?query=acpiconf&sektion=8&format=html) 将系统挂起。[r335864](http://svn.freebsd.org/viewvc/base?view=revision&revision=335864)（由 DARPA, AFRL 赞助）

默认 [devfs.rules(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs.rules&sektion=5&format=html) 配置已更新，允许在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中使用 [mount_fusefs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_fusefs&sektion=8&format=html)。[r336565](http://svn.freebsd.org/viewvc/base?view=revision&revision=336565)

`PAGER` 的默认值现在对大多数命令为 [less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html)。[r337497](http://svn.freebsd.org/viewvc/base?view=revision&revision=337497)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具已更新，会拒绝指定 [setuid(2)](https://man.freebsd.org/cgi/man.cgi?query=setuid&sektion=2&format=html) 或可执行日志文件的配置条目。[r338165](http://svn.freebsd.org/viewvc/base?view=revision&revision=338165)（由 Dell EMC Isilon 赞助）

`WITH_REPRODUCIBLE_BUILD` 这一 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 开关现已默认启用。[r338642](http://svn.freebsd.org/viewvc/base?view=revision&revision=338642)（由 FreeBSD 基金会赞助）

LDNS 现在启用 `DANE-TA`，并已移除 `GOST`。[r339303](http://svn.freebsd.org/viewvc/base?view=revision&revision=339303)

新增 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 开关 `WITH_RETPOLINE`，用于为用户空间构建启用 retpoline 缓解措施。[r340773](http://svn.freebsd.org/viewvc/base?view=revision&revision=340773)（由 FreeBSD 基金会赞助）

### 用户空间应用程序变更

xlint 以及构建 lint 库或 lint 源码的能力已被移除。

[dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 工具已更新，支持 `if` 和 `else` 语句。[r304200](http://svn.freebsd.org/viewvc/base?view=revision&revision=304200)

基本系统中的旧版 [gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 工具现安装到 **/usr/libexec**，供 [crashinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=crashinfo&sektion=8&format=html) 使用。不再安装 gdbserver 和 gdbtui 工具。交互式调试应使用 [lldb(1)](https://man.freebsd.org/cgi/man.cgi?query=lldb&sektion=1&format=html) 或来自 **devel/gdb** 的新版 [gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html)。新增 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 开关 `WITHOUT_GDB_LIBEXEC`，可禁止构建 [gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html)。在 sparc64 上，[gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 工具仍安装于 **/usr/bin**。[r317416](http://svn.freebsd.org/viewvc/base?view=revision&revision=317416)

[setfacl(1)](https://man.freebsd.org/cgi/man.cgi?query=setfacl&sektion=1&format=html) 工具已更新，新增 `-R` 选项，用于递归操作目录。[r332396](http://svn.freebsd.org/viewvc/base?view=revision&revision=332396)（由 FreeBSD 基金会赞助）

[cat(1)](https://man.freebsd.org/cgi/man.cgi?query=cat&sektion=1&format=html) 工具已更新，无论以 `-ne` 还是 `-be` 调用，输出对齐方式均保持一致。[r323865](http://svn.freebsd.org/viewvc/base?view=revision&revision=323865)

amd64 的默认引导链接器已改为 [ld_lld(1)](https://man.freebsd.org/cgi/man.cgi?query=ld_lld&sektion=1&format=html)。[r334391](http://svn.freebsd.org/viewvc/base?view=revision&revision=334391)（由 FreeBSD 基金会赞助）

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具已更新，新增配置开关，可覆盖配置错误的 DHCP 服务器所提供的 `interface-mtu` 选项。[r334443](http://svn.freebsd.org/viewvc/base?view=revision&revision=334443)

[asf(8)](https://man.freebsd.org/cgi/man.cgi?query=asf&sektion=8&format=html) 工具已被移除，因为 [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在在内部处理内核模块状态。[r335222](http://svn.freebsd.org/viewvc/base?view=revision&revision=335222)（由 FreeBSD 基金会赞助）

新增 **sha224(1)** 工具。[r336126](http://svn.freebsd.org/viewvc/base?view=revision&revision=336126)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 工具已更新，支持在多个提供者使用相同口令和/或密钥时一次性初始化它们。[r336659](http://svn.freebsd.org/viewvc/base?view=revision&revision=336659)

i386 的默认引导链接器已改为 [ld_lld(1)](https://man.freebsd.org/cgi/man.cgi?query=ld_lld&sektion=1&format=html)。[r336901](http://svn.freebsd.org/viewvc/base?view=revision&revision=336901)（由 FreeBSD 基金会赞助）

armv7 的默认引导链接器已改为 [ld_lld(1)](https://man.freebsd.org/cgi/man.cgi?query=ld_lld&sektion=1&format=html)。[r337057](http://svn.freebsd.org/viewvc/base?view=revision&revision=337057)（由 FreeBSD 基金会赞助）

[dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 工具已更新，新增 `status=progress` 选项，每秒在单行上打印一次操作进度，与 GNU [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 类似。[r337505](http://svn.freebsd.org/viewvc/base?view=revision&revision=337505)

[date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 工具已更新，新增 `-I` 选项，以 ISO 8601 格式打印输出。[r337332](http://svn.freebsd.org/viewvc/base?view=revision&revision=337332)

新增 [bectl(8)](https://man.freebsd.org/cgi/man.cgi?query=bectl&sektion=8&format=html) 工具，为管理 ZFS 引导环境提供管理接口，类似 **sysutils/beadm**。[r337663](http://svn.freebsd.org/viewvc/base?view=revision&revision=337663)

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 工具已更新，新增 `--color=when` 选项，其中 when 可为 `always`、`auto`（默认）或 `never`。[r337956](http://svn.freebsd.org/viewvc/base?view=revision&revision=337956)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 工具已更新，为 `-l` 和 `-s` 选项新增 `help` 子命令，使用时分别打印支持的 LPC 和 PCI 设备列表。[r338210](http://svn.freebsd.org/viewvc/base?view=revision&revision=338210)（由 iXsystems 赞助）

[tftp(1)](https://man.freebsd.org/cgi/man.cgi?query=tftp&sektion=1&format=html) 工具已更新，默认传输模式由 ASCII 改为二进制。[r338258](http://svn.freebsd.org/viewvc/base?view=revision&revision=338258)

[last(1)](https://man.freebsd.org/cgi/man.cgi?query=last&sektion=1&format=html) 工具已更新，加入 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 支持。[r338352](http://svn.freebsd.org/viewvc/base?view=revision&revision=338352)

[lastlogin(8)](https://man.freebsd.org/cgi/man.cgi?query=lastlogin&sektion=8&format=html) 工具已更新，加入 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 支持。[r338353](http://svn.freebsd.org/viewvc/base?view=revision&revision=338353)

[chown(8)](https://man.freebsd.org/cgi/man.cgi?query=chown&sektion=8&format=html) 工具已更新，防止 UID 或 GID 参数分别超过 `UID_MAX` 或 `GID_MAX` 时溢出。[r338950](http://svn.freebsd.org/viewvc/base?view=revision&revision=338950)（由 Dell EMC Isilon 赞助）

[ctm(1)](https://man.freebsd.org/cgi/man.cgi?query=ctm&sektion=1&format=html) 及相关工具已标记为弃用，将于 FreeBSD 13.0 中移除。[r340444](http://svn.freebsd.org/viewvc/base?view=revision&revision=340444)

### 贡献软件

ELF Tool Chain 已更新至 r3614 版本。[r333063](http://svn.freebsd.org/viewvc/base?view=revision&revision=333063)（由 FreeBSD 基金会赞助）

[zstd(1)](https://man.freebsd.org/cgi/man.cgi?query=zstd&sektion=1&format=html) 工具已更新至 1.3.4 版本。[r331602](http://svn.freebsd.org/viewvc/base?view=revision&revision=331602)（由 Dell EMC Isilon 赞助）

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) Terminus BSD 控制台字体已更新至 4.46 版本。[r332452](http://svn.freebsd.org/viewvc/base?view=revision&revision=332452)（由 FreeBSD 基金会赞助）

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新至 5.2.4 版本。[r333783](http://svn.freebsd.org/viewvc/base?view=revision&revision=333783)

clang、llvm、lld、lldb、compiler-rt 工具及 libc++ 已更新至 6.0.1 版本。[r335799](http://svn.freebsd.org/viewvc/base?view=revision&revision=335799)

bsnmp 工具已更新至 1.13 版本。[r335885](http://svn.freebsd.org/viewvc/base?view=revision&revision=335885)

WPA 工具已更新至 2.6 版本。[r336203](http://svn.freebsd.org/viewvc/base?view=revision&revision=336203)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具已更新，允许以非 root 用户运行。[r336525](http://svn.freebsd.org/viewvc/base?view=revision&revision=336525)

> **注意**
>
> 从 FreeBSD 11.x 及更早版本进行基于源码的升级时，需要在运行 `installworld` 目标之前存在 `ntpd` 的 UID（123）和 GID（123）。有关基于源码升级的详细步骤，请参阅 `UPDATING` 中“重新构建全部内容并安装”一节。

[dtrace_udplite(4)](https://man.freebsd.org/cgi/man.cgi?query=dtrace_udplite&sektion=4&format=html) 新增了对 UDP-lite 的支持。[r337018](http://svn.freebsd.org/viewvc/base?view=revision&revision=337018)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至 5.34 版本。[r337442](http://svn.freebsd.org/viewvc/base?view=revision&revision=337442)

lua 工具已更新至 5.3.5 版本。[r337810](http://svn.freebsd.org/viewvc/base?view=revision&revision=337810)

[dtrace_sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=dtrace_sctp&sektion=4&format=html) 新增了对 send、receive 和 state-change 提供者的支持。[r338213](http://svn.freebsd.org/viewvc/base?view=revision&revision=338213)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具已更新至 4.2.8p12 版本。[r338126](http://svn.freebsd.org/viewvc/base?view=revision&revision=338126)

OpenSSH 已更新至 7.8p1 版本。[r338561](http://svn.freebsd.org/viewvc/base?view=revision&revision=338561)

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 工具已更新至 1.14.4 版本。[r338826](http://svn.freebsd.org/viewvc/base?view=revision&revision=338826)

[sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html) 新增了更多 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 支持。[r339216](http://svn.freebsd.org/viewvc/base?view=revision&revision=339216)

Serf 已更新至 1.3.9 版本。[r339256](http://svn.freebsd.org/viewvc/base?view=revision&revision=339256)

ACPICA 已更新至 20181003 版本。[r339262](http://svn.freebsd.org/viewvc/base?view=revision&revision=339262)

Unbound 已更新至 1.8.1 版本。[r339278](http://svn.freebsd.org/viewvc/base?view=revision&revision=339278)

时区数据库文件已更新至 2018g 版本。[r339937](http://svn.freebsd.org/viewvc/base?view=revision&revision=339937)

OpenSSL 已更新至 1.1.1a 版本。[r340711](http://svn.freebsd.org/viewvc/base?view=revision&revision=340711)

### 安装与配置工具

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 安装程序和 [zfsboot(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsboot&sektion=8&format=html) 引导代码已更新，新增 UEFI+GELI 安装选项。[r338282](http://svn.freebsd.org/viewvc/base?view=revision&revision=338282)（由 Klara Systems 赞助）

### /etc/rc.d 脚本

新增 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本，用于创建 [cfumass(4)](https://man.freebsd.org/cgi/man.cgi?query=cfumass&sektion=4&format=html) LUN。[r332857](http://svn.freebsd.org/viewvc/base?view=revision&revision=332857)（由 FreeBSD 基金会赞助）

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 的 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本已更新，新增变量 `geli_groups`，在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置后可支持挂接多个提供者。[r335673](http://svn.freebsd.org/viewvc/base?view=revision&revision=335673)

[rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 子系统已更新，支持 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中的新关键字 `enable`、`disable` 和 `delete`，可与 [rc.d(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.d&sektion=8&format=html) 脚本和 [service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 工具配合使用。用法请参阅 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html)。[r340348](http://svn.freebsd.org/viewvc/base?view=revision&revision=340348)（由 Smule, Inc. 赞助）

### 运行时库与 API

新增 [getrandom(2)](https://man.freebsd.org/cgi/man.cgi?query=getrandom&sektion=2&format=html) 系统调用和 [getentropy(3)](https://man.freebsd.org/cgi/man.cgi?query=getentropy&sektion=3&format=html) 库，兼容 Linux 和 OpenBSD 的实现。[r331279](http://svn.freebsd.org/viewvc/base?view=revision&revision=331279)

[arc4random(3)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=3&format=html) 库已更新，与 OpenBSD 1.35 版本保持一致。[r338059](http://svn.freebsd.org/viewvc/base?view=revision&revision=338059)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库已更新至 3.3.3 版本。[r338600](http://svn.freebsd.org/viewvc/base?view=revision&revision=338600)

### ABI 兼容性

新增 **get_s(3)**。[r331936](http://svn.freebsd.org/viewvc/base?view=revision&revision=331936)

[pthread(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread&sektion=3&format=html) 库已更新，纳入 POSIX/SUSv4-2018 合规性改进。[r337992](http://svn.freebsd.org/viewvc/base?view=revision&revision=337992)

[arc4random(3)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=3&format=html) 库已更新，移除了 `arc4random_stir()` 和 `arc4random_addrandom()`。[r338331](http://svn.freebsd.org/viewvc/base?view=revision&revision=338331)

## 内核

本节涵盖未另行归类的内核配置、系统调优和系统控制参数变更。

### 内核错误修复

ACPI 子系统已更新，为支持 ACPI 6.0 实现了 `Device` 对象类型，部分 Dell PowerEdge(TM) AMD Epyc(TM) 系统需要此支持。[r326956](http://svn.freebsd.org/viewvc/base?view=revision&revision=326956)（由 Dell EMC Isilon 赞助）

修复了 IPv6-AH IPSEC 填充的问题，现与 RFC4302 一致。[r334625](http://svn.freebsd.org/viewvc/base?view=revision&revision=334625)（由 Dell EMC Isilon 赞助）

[amdsmn(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsmn&sektion=4&format=html) 和 [amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 驱动已更新，可挂接到 AMD Ryzen 2(TM) 主机桥。[r340446](http://svn.freebsd.org/viewvc/base?view=revision&revision=340446)

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 驱动已更新，修复了 AMD 2990WX CPU 的温度报告。[r340447](http://svn.freebsd.org/viewvc/base?view=revision&revision=340447)

### 内核配置

`VIMAGE` 内核配置选项现已默认启用。[r324810](http://svn.freebsd.org/viewvc/base?view=revision&revision=324810)

[dumpon(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpon&sektion=8&format=html) 工具已更新，当内核配置文件包含 `GZIO` 选项时，支持压缩的内核崩溃转储。更多信息请参阅 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 和 [dumpon(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpon&sektion=8&format=html)。[r324965](http://svn.freebsd.org/viewvc/base?view=revision&revision=324965)（由 Dell EMC Isilon 赞助）

[ext2fs(5)](https://man.freebsd.org/cgi/man.cgi?query=ext2fs&sektion=5&format=html) 文件系统已更新，支持对 ext4 的完整读写。[r327584](http://svn.freebsd.org/viewvc/base?view=revision&revision=327584)

`pmtimer` 设备已从 i386 的 `GENERIC` 内核配置中移除。其功能现属于 [apm(4)](https://man.freebsd.org/cgi/man.cgi?query=apm&sektion=4&format=html)。[r327774](http://svn.freebsd.org/viewvc/base?view=revision&revision=327774)

[dumpon(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpon&sektion=8&format=html) 工具已更新，当内核配置文件包含 `ZSTDIO` 选项时，支持 [zstd(1)](https://man.freebsd.org/cgi/man.cgi?query=zstd&sektion=1&format=html) 压缩的内核崩溃转储。更多信息请参阅 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 和 [dumpon(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpon&sektion=8&format=html)。[r329240](http://svn.freebsd.org/viewvc/base?view=revision&revision=329240)（由 Dell EMC Isilon 赞助）

新增 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 开关 `WITH_KERNEL_RETPOLINE`，用于为内核构建启用 retpoline 缓解措施。[r330110](http://svn.freebsd.org/viewvc/base?view=revision&revision=330110)（由 FreeBSD 基金会赞助）

`EKCD`、`GZIO`、`ZSTDIO` 和 `NETDUMP` 内核配置选项现已在 amd64、i386、aarch64、powerpc、powerpc64 和 sparc64 架构上默认启用。[r333890](http://svn.freebsd.org/viewvc/base?view=revision&revision=333890)

新增内核配置选项 `KASSERT_PANIC_OPTIONAL`，允许在运行时不一定要调用 [panic(9)](https://man.freebsd.org/cgi/man.cgi?query=panic&sektion=9&format=html) 即可改变 [KASSERT(9)](https://man.freebsd.org/cgi/man.cgi?query=KASSERT&sektion=9&format=html) 的行为。该选项默认禁用。[r338214](http://svn.freebsd.org/viewvc/base?view=revision&revision=338214)（由 Dell EMC Isilon 赞助）

`NUMA` 选项现已在 amd64 的 `GENERIC` 和 `MINIMAL` 内核配置中默认启用。[r338602](http://svn.freebsd.org/viewvc/base?view=revision&revision=338602)（由 Dell EMC Isilon、Netflix 赞助）

## 设备与驱动

本节涵盖 11.2-RELEASE 以来设备和设备驱动的变更与新增。

### 设备驱动

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 设备已更新，允许用 `^C` 终止大块读取。[r331070](http://svn.freebsd.org/viewvc/base?view=revision&revision=331070)（由 Dell EMC Isilon 赞助）

新增对 Microchip LAN78xx(TM) USB3-GigE 控制器的支持。[r333713](http://svn.freebsd.org/viewvc/base?view=revision&revision=333713)（由 FreeBSD 基金会赞助）

[usb_template(4)](https://man.freebsd.org/cgi/man.cgi?query=usb_template&sektion=4&format=html) 新增 `multifunction` 设备，可同时提供大容量存储、CDC ACM（串行）和 CDC ECM（以太网）。[r333760](http://svn.freebsd.org/viewvc/base?view=revision&revision=333760)（由 FreeBSD 基金会赞助）

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 驱动已更新，移除了 Yarrow 算法。Fortuna 算法仍是默认且现在唯一可用的算法。[r338324](http://svn.freebsd.org/viewvc/base?view=revision&revision=338324)

新增 [netdump(4)](https://man.freebsd.org/cgi/man.cgi?query=netdump&sektion=4&format=html) 驱动，提供一种在系统发生 panic后将内核崩溃转储传输到远程主机的机制。更多信息和配置细节请参阅 [netdump(4)](https://man.freebsd.org/cgi/man.cgi?query=netdump&sektion=4&format=html) 和 [dumpon(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpon&sektion=8&format=html)。[r333283](http://svn.freebsd.org/viewvc/base?view=revision&revision=333283)（由 Dell EMC Isilon 赞助）

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 驱动已更新，修复了伪随机数生成期间过度活动的问题。[r338292](http://svn.freebsd.org/viewvc/base?view=revision&revision=338292)

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已更新，性能得到改进，绘制文本的速度提高到原来的 2 至 6 倍。[r338316](http://svn.freebsd.org/viewvc/base?view=revision&revision=338316)

[ichwd(4)](https://man.freebsd.org/cgi/man.cgi?query=ichwd&sektion=4&format=html) 驱动已更新，为 Intel Lewisburg PCH（C620）芯片组新增 TCO 看门狗定时器支持。[r340190](http://svn.freebsd.org/viewvc/base?view=revision&revision=340190)（由 Panzura 赞助）

### 网络驱动

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动已更新至 1.9.9-k 版本。[r333149](http://svn.freebsd.org/viewvc/base?view=revision&revision=333149)（由 Intel Corporation 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，当内核配置包含 `RATELIMIT` 选项时，为 `SO_MAX_PACING_RATE` [setsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&format=html) 选项提供硬件支持。[r334143](http://svn.freebsd.org/viewvc/base?view=revision&revision=334143)（由 Chelsio Communications 赞助）

[ixlv(4)](https://man.freebsd.org/cgi/man.cgi?query=ixlv&sektion=4&format=html) 驱动已更名为 [iavf(4)](https://man.freebsd.org/cgi/man.cgi?query=iavf&sektion=4&format=html)，并更新为使用 [iflib(9)](https://man.freebsd.org/cgi/man.cgi?query=iflib&sektion=9&format=html)。[ixlv(4)](https://man.freebsd.org/cgi/man.cgi?query=ixlv&sektion=4&format=html) 内核模块现为 [iavf(4)](https://man.freebsd.org/cgi/man.cgi?query=iavf&sektion=4&format=html) 的硬链接，以便从早期 FreeBSD 版本升级时保持向后兼容。[r339338](http://svn.freebsd.org/viewvc/base?view=revision&revision=339338)（由 Panzura 赞助）

### 弃用的驱动

[lmc(4)](https://man.freebsd.org/cgi/man.cgi?query=lmc&sektion=4&format=html) 驱动已被移除。[r333144](http://svn.freebsd.org/viewvc/base?view=revision&revision=333144)（由 FreeBSD 基金会赞助）

[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动已被移除。[r333173](http://svn.freebsd.org/viewvc/base?view=revision&revision=333173)（由 Limelight Networks 赞助）

[nxge(4)](https://man.freebsd.org/cgi/man.cgi?query=nxge&sektion=4&format=html) 驱动已被移除。[r333322](http://svn.freebsd.org/viewvc/base?view=revision&revision=333322)（由 Limelight Networks 赞助）

[vxge(4)](https://man.freebsd.org/cgi/man.cgi?query=vxge&sektion=4&format=html) 驱动已被移除。[r333717](http://svn.freebsd.org/viewvc/base?view=revision&revision=333717)（由 Limelight Networks 赞助）

[jedec_ts(4)](https://man.freebsd.org/cgi/man.cgi?query=jedec_ts&sektion=4&format=html) 驱动已在 12.0-RELEASE 中移除，其功能由 [jedec_dimm(4)](https://man.freebsd.org/cgi/man.cgi?query=jedec_dimm&sektion=4&format=html) 取代。[r337033](http://svn.freebsd.org/viewvc/base?view=revision&revision=337033)

现代图形芯片组的 DRM 驱动已标记为弃用，并计划在 FreeBSD 13 中移除。DRM 内核模块可从 Ports 集合中的 **graphics/drm-stable-kmod** 或 **graphics/drm-legacy-kmod** 获取，也可通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 获取。此外，这些内核模块已被加入 lua [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 的 `module_blacklist`，因为强烈建议从 Ports 集合或 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 安装。[r339218](http://svn.freebsd.org/viewvc/base?view=revision&revision=339218)

下列驱动已在 FreeBSD 12.0 中弃用，在 FreeBSD 13.0 中已不再存在：[ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html)、[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)、[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html)、[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html)、[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html)、[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html)、[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html)、[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html)、[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html)、[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html)、[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html)、[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html)、[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html)、[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html)、[xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html)。[r339735](http://svn.freebsd.org/viewvc/base?view=revision&revision=339735)

## 硬件支持

本节涵盖物理机、虚拟机监控程序和虚拟化环境的一般硬件支持，以及不属于本文其他章节的硬件变更与更新。

### 硬件支持

新增对 powernv POWER9 MMU 初始化的支持。[r333273](http://svn.freebsd.org/viewvc/base?view=revision&revision=333273)

### 图形支持

FreeBSD 改变了 amd64 和 i386 上图形驱动的处理方式。现代 ATI/AMD 和 Intel 显卡的图形驱动现可在 Ports 集合中获取。基本系统驱动仍然可用并默认安装，但不支持当前一代的笔记本和台式机系统。

多数情况下，从 Ports 或软件包安装 **graphics/drm-kmod** 即可安装适合该系统的驱动，然后在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 的 `kld_list` 中加入相应的驱动。

对于 Broadwell(TM) 之后的 Intel（i915）系统，[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 条目为：

```sh
kld_list="/boot/modules/i915kms.ko"
```

使用 ATI/AMD 显卡的系统有两种选择。从 HD7000 系列 GPU 起的现代系统应使用：

```sh
kld_list="/boot/modules/amdgpu.ko"
```

使用 HD7000 GPU 之前发布的显卡的系统应使用：

```sh
kld_list="/boot/modules/radeonkms.ko"
```

> **注意**
>
> 安装 **graphics/drm-kmod** 后，必须将用户加入 `video` GID，X 才能正常启动。

> **注意**
>
> 使用基本系统提供的图形驱动时，`x11-drivers/xf86-video-ati` 提供的 `xserver` 驱动存在已知问题；应改用 `x11-drivers/xf86-video-ati-legacy`。

> **注意**
>
> 已知在 UEFI 下引导并使用 ATI/AMD 图形驱动时，在加载相应驱动之前屏幕可能显示乱码。有关 FreeBSD 图形支持的更多信息，请参阅 [图形 Wiki 页面](https://wiki.freebsd.org/Graphics)。

### 虚拟化支持

Amazon EC2(TM) AMI 实例现默认安装 **sysutils/amazon-ssm-agent**，但该服务在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中默认未启用。要启用该服务，请将以下内容添加到 EC2(TM) user-data：[r325254](http://svn.freebsd.org/viewvc/base?view=revision&revision=325254)

```sh
  >>/etc/rc.conf
    amazon_ssm_agent_enable="YES"
```

Amazon EC2(TM) AMI 实例现默认在 [sshd_config(5)](https://man.freebsd.org/cgi/man.cgi?query=sshd_config&sektion=5&format=html) 中禁用 `ChallengeResponseAuthentication`。[r326564](http://svn.freebsd.org/viewvc/base?view=revision&revision=326564)

Amazon EC2(TM) AMI 实例现默认使用 Amazon 内部 NTP 服务。[r326565](http://svn.freebsd.org/viewvc/base?view=revision&revision=326565)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 工具已更新，允许从用户空间控制 CPU 拓扑。[r332298](http://svn.freebsd.org/viewvc/base?view=revision&revision=332298)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 工具已更新，新增 [virtio_scsi(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_scsi&sektion=4&format=html) 存储支持。[r334940](http://svn.freebsd.org/viewvc/base?view=revision&revision=334940)（由 iXsystems 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 工具已更新，新增 NVMe 设备模拟。[r335974](http://svn.freebsd.org/viewvc/base?view=revision&revision=335974)（由 iXsystems 赞助）

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `security.jail.vmm_allowed`，设为 `1` 时允许在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 内使用 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html)。[r337023](http://svn.freebsd.org/viewvc/base?view=revision&revision=337023)（由 HardenedBSD, G2, Inc. 赞助）

Amazon EC2(TM) AMI 实例现默认禁用 PS/2 键盘和鼠标设备，使总引导时间缩短 2.5 秒。[r338321](http://svn.freebsd.org/viewvc/base?view=revision&revision=338321)

### ARM 支持

arm 系统上默认启用了对 USB OTG 串行终端的支持。[r335004](http://svn.freebsd.org/viewvc/base?view=revision&revision=335004)（由 FreeBSD 基金会赞助）

armv6 和 armv7 镜像现默认以 EFI 引导。[r336998](http://svn.freebsd.org/viewvc/base?view=revision&revision=336998)

新增对为 `PINE64-LTS` 系统构建 aarch64 镜像的支持。[r337000](http://svn.freebsd.org/viewvc/base?view=revision&revision=337000)

armv6 和 armv7 上默认启用了 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 支持。[r338666](http://svn.freebsd.org/viewvc/base?view=revision&revision=338666)（由 FreeBSD 基金会赞助）

## 存储

本节涵盖文件系统及其他本地和网络存储子系统的变更与新增。

### 常规存储

UFS/FFS 文件系统已更新，支持柱面组映射的校验哈希。校验哈希仅 UFS2 支持。[r323923](http://svn.freebsd.org/viewvc/base?view=revision&revision=323923)

CAM 目标层（CTL）的前端和后端选项已重构为使用 [nv(3)](https://man.freebsd.org/cgi/man.cgi?query=nv&sektion=3&format=html)，从而可创建多个 [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 前端端口。[r333446](http://svn.freebsd.org/viewvc/base?view=revision&revision=333446)（由 iXsystems 赞助）

默认 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 配置已更新，为 **/media** 挂载点添加 `noautoro` [automont(8)](https://man.freebsd.org/cgi/man.cgi?query=automont&sektion=8&format=html) 标志（默认已注释）。[r337749](http://svn.freebsd.org/viewvc/base?view=revision&revision=337749)（由 DARPA, AFRL 赞助）

UFS/FFS 文件系统已更新，合并 TRIM/`BIO_DELETE` 命令，由于同时发送的 TRIM 消息减少，读写请求也随之减少。[r338056](http://svn.freebsd.org/viewvc/base?view=revision&revision=338056)（由 Netflix 赞助）

UFS/FFS 文件系统已默认启用 TRIM 合并支持。将 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `vfs.ffs.dotrimcons` 设为 `0`，或在 [sysctl.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=sysctl.conf&sektion=5&format=html) 中添加 `vfs.ffs.dotrimcons=0`，即可禁用 TRIM 合并。[r338517](http://svn.freebsd.org/viewvc/base?view=revision&revision=338517)（由 Netflix 赞助）

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 工具已更新，新增 `-p` 选项，用于打印指定提供者的 GEOM 类。[r338640](http://svn.freebsd.org/viewvc/base?view=revision&revision=338640)（由 DARPA, AFRL 赞助）

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 工具已更新，新增 `-t` 选项，用于打印 GEOM 层级结构。[r338684](http://svn.freebsd.org/viewvc/base?view=revision&revision=338684)（由 DARPA, AFRL 赞助）

### 网络存储

NFS 4.1 版服务器已更新，加入 pNFS 服务器支持。[r335012](http://svn.freebsd.org/viewvc/base?view=revision&revision=335012)

### ZFS

ZFS 已更新，新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `vfs.zfs.arc_min_prefetch_ms` 和 `vfs.zfs.arc_min_prescient_prefetch_ms`，可改善 [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) `scrub` 子命令的性能。[r334844](http://svn.freebsd.org/viewvc/base?view=revision&revision=334844)

## 引导加载器变更

本节涵盖引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

lua [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，可检测已安装内核列表以供引导。[r329501](http://svn.freebsd.org/viewvc/base?view=revision&revision=329501)（由 Dell EMC Isilon 赞助）

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，在所有架构和所有类磁盘设备上支持 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html)。[r336252](http://svn.freebsd.org/viewvc/base?view=revision&revision=336252)（由 Microchip Technology, Inc. 赞助）

[init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html) 工具已更新，可运行用 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 以外语言（例如 Python）编写的可执行文件。[r337321](http://svn.freebsd.org/viewvc/base?view=revision&revision=337321)（由 DARPA, AFRL 赞助）

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，新增在引导过程早期加载 Intel 微码更新的支持。[r337715](http://svn.freebsd.org/viewvc/base?view=revision&revision=337715)（由 FreeBSD 基金会赞助）

新增 [kenv(1)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=1&format=html) 变量 `init_exec`，可通过 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 让 [init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html) 在打开控制台后执行文件，取代作为 PID `1` 的 [init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html)。[r337740](http://svn.freebsd.org/viewvc/base?view=revision&revision=337740)（由 DARPA, AFRL 赞助）

默认 [libstand(3)](https://man.freebsd.org/cgi/man.cgi?query=libstand&sektion=3&format=html) 解释器已改为 Lua。[r338050](http://svn.freebsd.org/viewvc/base?view=revision&revision=338050)

lua [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，支持模块黑名单。[r339218](http://svn.freebsd.org/viewvc/base?view=revision&revision=339218)

默认 lua [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 已更新，加入 `kernels_autodetect` 选项（默认 `YES`），补充了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 在 `329501` 修订中引入的可用引导内核列表支持。[r339308](http://svn.freebsd.org/viewvc/base?view=revision&revision=339308)

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

[carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 接口已更新，当 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `net.inet.carp.allow` 设为 `0` 时，保持状态为 `INIT` 而非 `MASTER`。[r333322](http://svn.freebsd.org/viewvc/base?view=revision&revision=333322)（由 iXsystems 赞助）

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 数据包过滤器现可在使用 [vnet(9)](https://man.freebsd.org/cgi/man.cgi?query=vnet&sektion=9&format=html) 的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 内使用。

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 数据包过滤器已更新，改用 [rmlock(9)](https://man.freebsd.org/cgi/man.cgi?query=rmlock&sektion=9&format=html) 而非 [rwlock(9)](https://man.freebsd.org/cgi/man.cgi?query=rwlock&sektion=9&format=html)，性能显著提升。[r334375](http://svn.freebsd.org/viewvc/base?view=revision&revision=334375)

网络栈新增 `SO_REUSEPORT_LB` 选项，允许多个程序或线程绑定到同一端口，传入连接通过哈希函数进行负载均衡。[r334719](http://svn.freebsd.org/viewvc/base?view=revision&revision=334719)（由 Limelight Networks 赞助）

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) ioctl 接口和 [pfctl(8)](https://man.freebsd.org/cgi/man.cgi?query=pfctl&sektion=8&format=html) 现支持 `2^32` bps 或更高的 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 带宽参数。HFSC 调度规则已升级，可在高达 100 Gbps 的带宽参数下正确运行；传给未升级规则的带宽参数现会被截断在先前的 32 位上限。[r338253](http://svn.freebsd.org/viewvc/base?view=revision&revision=338253)

### 网络协议

已移除对令牌环网络的支持。[r331714](http://svn.freebsd.org/viewvc/base?view=revision&revision=331714)（由 DARPA, AFRL 赞助）

已移除对 Arcnet 协议的支持。[r332490](http://svn.freebsd.org/viewvc/base?view=revision&revision=332490)（由 DARPA, AFRL 赞助）

## Ports 集合与软件包基础设施

本节涵盖 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具已更新至 1.10.5_5 版本。

KDE 已更新至 5.12.5 版本。

Perl 已更新至 5.26.2 版本。

Python 已更新至 2.7 版本。

## 文档

本节涵盖 FreeBSD 文档项目源码和工具链的变更。

### 文档源变更

新增 [arch(7)](https://man.freebsd.org/cgi/man.cgi?query=arch&sektion=7&format=html) 手册页，包含针对特定架构的详细信息。[r303033](http://svn.freebsd.org/viewvc/base?view=revision&revision=303033)（由 FreeBSD 基金会赞助）

## 发布工程与集成

本节涵盖 FreeBSD 发布工程流程特有的变更。

### 集成变更

FreeBSD/i386 的 U 盘安装镜像已改为使用 MBR 分区方案而非 GPT，以解决某些 BIOS 的引导问题。[r332446](http://svn.freebsd.org/viewvc/base?view=revision&revision=332446)（由 FreeBSD 基金会赞助）

FreeBSD/amd64 的 U 盘安装镜像已改为使用 MBR 分区方案而非 GPT，以解决某些 BIOS 的引导问题。[r334337](http://svn.freebsd.org/viewvc/base?view=revision&revision=334337)（由 FreeBSD 基金会赞助）
