# FreeBSD 6.4-RELEASE amd64 发行说明（2008 年 11 月 28 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: releng/6.4/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml 185279 2008-11-25 02:19:13Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被声明为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标声明时，名称后会带有“™”或“®”符号。

FreeBSD 6.4-RELEASE 的发行说明概述了 6.4-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大更改。此外还简要介绍了升级方面的注意事项。

## 1 引言

本文档包含 FreeBSD 6.4-RELEASE 在 AMD64 硬件平台上的发行说明。它描述了 FreeBSD 最近新增、更改或删除的功能，还提供了一些关于从 FreeBSD 以前版本升级的说明。

此 FreeBSD 6.4-RELEASE 是一个正式发行版本，可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任何镜像站点找到。有关获取此（或其他）FreeBSD 发行版本的更多信息，请参阅[《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发布周期后期或发布之后发现的“最新”信息。通常，它包含已知错误、安全公告以及对文档的更正。FreeBSD 6.4-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新增内容

本节描述自 6.3-RELEASE 以来 FreeBSD 中最受用户关注的新增或更改的功能。

典型的发行说明条目记录了 6.3-RELEASE 之后发布的近期安全公告、新增的驱动或硬件支持、新增的命令或选项、重大错误修复或贡献软件升级。它们也可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请查阅 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 上提供的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-08:03.sendfile](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:03.sendfile.asc) | 2008 年 2 月 14 日 | [sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 只写文件权限绕过 |
| [SA-08:05.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-08:05.openssh.asc) | 2008 年 4 月 17 日 | OpenSSH X11 转发权限提升 |
| [SA-08:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-08:06.bind.asc) | 2008 年 7 月 13 日 | DNS 缓存投毒 |
| [SA-08:07.amd64](http://security.freebsd.org/advisories/FreeBSD-SA-08:07.amd64.asc) | 2008 年 9 月 3 日 | amd64 swapgs 本地权限提升 |
| [SA-08:09.icmp6](http://security.freebsd.org/advisories/FreeBSD-SA-08:09.icmp6.asc) | 2008 年 9 月 3 日 | IPv6 连接导致远程内核崩溃 |
| [SA-08:10.nd6](http://security.freebsd.org/advisories/FreeBSD-SA-08:10.nd6.asc) | 2008 年 10 月 1 日 | IPv6 邻居发现协议路由漏洞 |
| [SA-08:11.arc4random](http://security.freebsd.org/advisories/FreeBSD-SA-08:11.arc4random.asc) | 2008 年 11 月 24 日 | [arc4random(9)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=9&format=html) 可预测序列漏洞 |

### 2.2 内核更改

opencrypto 框架（[crypto(9)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=9&format=html)）和 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 子系统现在支持 Camellia 分组密码。

FreeBSD 内核的 [malloc(9)](https://man.freebsd.org/cgi/man.cgi?query=malloc&sektion=9&format=html) 现在支持缓冲区损坏保护（RedZone）。它可在运行时检测 [free(9)](https://man.freebsd.org/cgi/man.cgi?query=free&sektion=9&format=html) 和 [realloc(9)](https://man.freebsd.org/cgi/man.cgi?query=realloc&sektion=9&format=html) 中的缓冲区下溢和上溢错误，并打印内存分配位置和释放位置的回溯信息。更多细节请参见 `DEBUG_REDZONE` 内核选项。

[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 的客户端功能已在 FreeBSD 内核中实现。此实现为 [flock(2)](https://man.freebsd.org/cgi/man.cgi?query=flock&sektion=2&format=html) 风格的锁提供了正确的语义，[lockf(1)](https://man.freebsd.org/cgi/man.cgi?query=lockf&sektion=1&format=html) 命令行工具和 [pidfile(3)](https://man.freebsd.org/cgi/man.cgi?query=pidfile&sektion=3&format=html) 库使用了这些锁。它还实现了服务器重启后的恢复，并确保在获取锁之前将脏缓存块写入服务器（从而允许多个客户端利用文件锁安全地共享数据）。此外，新增了内核选项 `options NFSLOCKD` 并默认启用。如果启用了内核支持，[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 会自动检测并使用该功能。

#### 2.2.1 引导加载程序更改

FreeBSD 现在支持从 BIOS 引导带 GPT 标签的磁盘。

引导加载程序使用的 BTX 内核已改为从实模式调用 BIOS 例程。此更改使 FreeBSD 可以从 USB 设备引导。

#### 2.2.2 硬件支持

[acpi_asus(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_asus&sektion=4&format=html) 驱动现在支持 Asus EeePC 背光控制。

##### 2.2.2.1 多媒体支持

`DRM` 驱动现在支持 i915 GME 设备。

##### 2.2.2.2 网络接口支持

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持基于 BCM5906 的适配器。

#### 2.2.3 网络协议

[dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 子系统现在支持 `fast` 模式运行，允许某些数据包绕过 dummynet 调度器。当数据包流量低于管道带宽时，这可以实现更低的延迟和更小的开销，并消除子系统中的递归。新增了 sysctl 变量 `net.inet.ip.dummynet.io_fast` 以启用此功能。

[resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 现在允许域名中使用下划线。虽然这违反了 RFC 1034 [STD 13]，但某些名称服务器以及其他流行操作系统的解析器库接受这种做法。

#### 2.2.4 磁盘与存储

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动现在支持大于 2TB 的 RAID 的 64 位阵列，并支持同时打开设备以向控制器发送命令。

修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动在 ServerWorks HT1000 芯片组上的数据损坏问题。

提高了 [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动的稳定性。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在支持 `mpt_user` 个性。

### 2.3 用户空间更改

[bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html) 工具现在支持以下选项：`--numeric-owner`、`-S` 和 `-s`。

修复了 [cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具中导致 POSIX.1e ACL（另见 [acl(3)](https://man.freebsd.org/cgi/man.cgi?query=acl&sektion=3&format=html)）无法正确复制的一个错误。

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 工具现在支持 `-m` 标志，除非 `crontab` 文件中通过 `MAILTO=` 行显式指定，否则它将覆盖 cron 邮件的默认收件人。

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 现在支持 `-n` 标志，其作用与 `-N` 标志相反。

[dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 和 [restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 工具现在支持扩展属性（另见 [extattr(9)](https://man.freebsd.org/cgi/man.cgi?query=extattr&sektion=9&format=html)）。

[fortune(6)](https://man.freebsd.org/cgi/man.cgi?query=fortune&sektion=6&format=html) 程序现在支持 `FORTUNE_PATH` 环境变量，用于指定 fortune 文件的搜索路径。

修复了 [fortune(6)](https://man.freebsd.org/cgi/man.cgi?query=fortune&sektion=6&format=html) 程序中导致 `-e` 选项无法处理多个文件的一个错误。

[freebsd-update.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update.conf&sektion=5&format=html) 现在支持 `IDSIgnorePaths` 语句。

[fwcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fwcontrol&sektion=8&format=html) 工具现在支持 `-f node` 选项，用于将 *node* 指定为下次总线重置时的根节点。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具现在支持 `:u` 变量修饰符，用于删除相邻的重复单词。

修复了 [morse(6)](https://man.freebsd.org/cgi/man.cgi?query=morse&sektion=6&format=html) 程序输出语法不正确的问题。

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 工具现在支持 `-h bindip` 选项，用于指定 TCP 和 UDP 请求所绑定的 IP 地址。此选项可多次指定。如果未指定 `-h` 选项，将使用 `INADDR_ANY`。注意，使用此选项指定 IP 地址时，会自动将 `127.0.0.1` 以及（如果启用了 IPv6）`::1` 添加到列表中。

[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 工具现在支持 `-L` 标志，用于更改滚动速度，并将 `-U` 选项的行为改为仅影响滚动阈值。

[mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 现在在跨设备将目录移动到已有目录时遵循 POSIX 规范。

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 现在在 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中支持 `daily_status_mail_rejects_shorten` 配置变量。这使被拒邮件报告可以按黑名单统计拒绝数量，而不提供各个发件主机的详细信息。默认配置保持报告原样。

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在像 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 一样使用退出状态 `0` 和 `2`。

修复了 [telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 中即使指定了 `-a all` 选项仍会尝试认证的一个错误。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 和 [vmstat(8)](https://man.freebsd.org/cgi/man.cgi?query=vmstat&sektion=8&format=html) 现在支持 `-P` 标志，用于显示每 CPU 统计信息。

[watch(8)](https://man.freebsd.org/cgi/man.cgi?query=watch&sektion=8&format=html) 工具现在可同时支持超过 10 个 [snp(4)](https://man.freebsd.org/cgi/man.cgi?query=snp&sektion=4&format=html) 设备。

#### 2.3.1 **/etc/rc.d** 脚本

`ike` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本已删除。

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `dummynet_enable` 变量，当 `firewall_enable` 为 `YES` 时允许加载 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 内核模块。

`ppp` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在支持多个实例。更多细节请参见 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中 `ppp_profile` 变量的说明。

新增了 `rfcomm_pppd_server` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本，可在引导时以服务器模式启动 [rfcomm_pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_pppd&sektion=8&format=html)。可同时启动多个配置文件。更多细节请参见 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html)。

`sysctl` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在除了 **/etc/sysctl.conf** 之外，还支持加载 **/etc/sysctl.conf.local**。

当 `firewall_type` 为 `simple` 或 `client` 时，[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持为 `rc.firewall` 设置的防火墙规则配置接口和所连接的网络。请参见 `firewall_client_net`、`firewall_simple_iif`、`firewall_simple_inet`、`firewall_simple_oif` 和 `firewall_simple_onet`。

### 2.4 贡献软件

**am-utils** 已更新至 6.1.5 版。

**ISC BIND** 已更新至 9.3.5-P2 版。

**bzip2** 已从 1.0.4 更新至 1.0.5。

**NTP** 已更新至 4.2.4p5 版。

**FILE** 已更新至 4.21 版。

`libarchive` 实际上已更新至 2.5.4b。注意，由于保持了 API/ABI 兼容性，内部版本号仍为 1.9.25。

**ncurses** 库已更新至 5.6-20080503 版。

**OpenPAM** 已更新至 Hydrangea 版本。

**sendmail** 已从 8.14.2 更新至 8.14.3。

**tcsh** 已更新至 6.15.00 版。

时区数据库已从 **tzdata2007k** 版本更新至 **tzdata2008e** 版本。

### 2.5 Ports/软件包集合基础设施

`pkg_install` 工具已升级至 2008 年 5 月 30 日的 8.0-CURRENT 快照。

[pkg_sign(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_sign&sektion=1&format=html) 和 [pkg_check(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_check&sektion=1&format=html) 工具已删除。

### 2.6 发布工程与集成

受支持的 **GNOME** 桌面环境（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已从 2.20.1 更新至 2.22.3。

受支持的 **KDE** 桌面环境（[x11/kde3](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）版本已从 3.5.8 更新至 3.5.10。

## 3 从 FreeBSD 以前发行版升级

仅支持从 FreeBSD 5.3-RELEASE 或更高版本通过源代码升级至 FreeBSD 6.4-RELEASE。希望升级到 6.4-RELEASE 的较旧系统用户需要先更新至 FreeBSD 5.3 或更高版本，然后再升级至 FreeBSD 6.4-RELEASE。

> **重要**
>
> 当然，只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
