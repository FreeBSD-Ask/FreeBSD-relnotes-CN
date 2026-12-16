# FreeBSD 4.2-RELEASE 发行说明（2000 年 11 月 21 日）

**发行说明**

**FreeBSD 4.2-RELEASE**

任何安装失败或崩溃都应使用 send-pr 命令报告（偏好基于网页界面的用户也可以访问 <http://www.FreeBSD.org/send-pr.html>）。

有关 FreeBSD 及 4.2-RELEASE 目录布局的信息（特别是如果你从软盘安装！），请参阅 `ABOUT.TXT`。安装说明请参阅 `INSTALL.TXT` 和 `HARDWARE.TXT` 文件。

要获取最新的 4-stable 快照，应始终访问：

<ftp://releng4.FreeBSD.org/pub/FreeBSD>

**目录：**

- 1. 自 4.1-RELEASE 以来的新变化
  - 1.1 内核变化
  - 1.2 安全修复
  - 1.3 用户空间变化
- 2. 支持的配置
  - 2.1 磁盘控制器
  - 2.2 以太网卡
  - 2.3 FDDI
  - 2.4 ATM
  - 2.5 其他
- 3. 获取 FreeBSD
  - 3.1 FTP/邮件
  - 3.2 光盘
- 4. 从旧版 FreeBSD 升级
- 5. 报告问题、提出建议、提交代码
- 6. 致谢

## 1. 自 4.1-RELEASE 以来的新变化

同时出现在 4.1.1 修正版本中的变化将标记为 [4.1.1]。

### 1.1. 内核变化

新增了 tap 驱动，这是一个用于桥接配置的虚拟以太网设备驱动。[4.1.1]

新增了 accept_filters，这是一项内核特性，用于降低在监听套接字上接受和读取新连接时的开销。[4.1.1]

现在支持 POSIX.1b 共享内存对象。其实现使用普通文件，但在对其执行 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 时自动启用 `MAP_NOSYNC` 标志。[4.1.1]

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 ATA100 控制器。[4.1.1]

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持标记队列，可通过 `ATA_ENABLE_TAGS` 选项启用。它还支持 ServerWorks ROSB4 ATA33 芯片组、CMD 648 ATA66 和 CMD 649 ATA100 芯片组以及 Cyrix 5530。它还支持 ATA“伪” RAID 控制器，包括 Promise Fasttrak 和 HighPoint HPT370 控制器。

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动现在支持 Alteon AceNIC 1000baseT 千兆以太网和 Netgear GA620T 1000baseT 千兆以太网卡。[4.1.1]

netgraph 子系统新增了 [ng_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bridge&sektion=4&format=html) 节点类型。同时还进行了其他错误修复和改进。[4.1.1]

对基于 Fujitsu MB86960A/MB86965A 的以太网 PC 卡的支持又回来了。[4.1.1]

新增了 [asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动，为 Adaptec SCSI RAID 控制器系列以及 DPT SmartRAID V 和 VI 系列提供支持。[4.1.1]

i386 引导加载器现在支持“nullconsole”控制台类型，适用于既没有视频控制台也没有串行端口的系统。[4.1.1]

新增了 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动，支持 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO、PCnet/Home 和 HomePNA 适配器。虽然这些卡已由 [lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动支持，但 pcn 驱动以 32 位模式运行这些芯片，并利用 RX 对齐特性实现零复制接收。该驱动还与机器无关，因此可同时用于 i386 和 alpha 平台。仍需要 lnc 驱动来支持非 PCI 卡。

[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动现在支持 ESS Solo 1、Maestro-1、Maestro-2 和 Maestro-2e；Forte Media fm801、ESS Maestro-2e 和 VIA Technologies VT82C686A 声卡/芯片组，并获得了其他一些更新。

将 `PQ_*CACHE` 选项替换为单一的 `PQ_CACHESIZE` 选项，以千字节为单位设置缓存大小。为向后兼容，旧选项仍受支持。

移除了用于配置 SMP 内核的 `NCPU`、`NAPIC`、`NBUS` 和 `NINTR` 内核配置选项。`NCPU` 现在最大设为 16，上述其他选项现在则是动态的。

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动更新完成。

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动更新完成，支持新的 AMI MegaRAID 型号。

新增了用于 National Semiconductor DP8393X（SONIC）以太网控制器的 [snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动。目前该驱动仅用于 PC-98 架构。

新增了用于 Intel 82801AA（ICH）SMBus 控制器及兼容设备的 [ich(4)](https://man.freebsd.org/cgi/man.cgi?query=ich&sektion=4&format=html) 驱动。

[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动更新到 2.15。新增了新的调谐器类型，并改进了 KLD 模块和内存分配。[4.1.1] 该驱动随后又更新到 2.17，修复了卸载和重新加载时 devfs 中的错误，并同步了一些 NetBSD 的更改。

PC 卡接口控制器（pcic）的默认设置改为轮询模式（irq 0）。

[ncv(4)](https://man.freebsd.org/cgi/man.cgi?query=ncv&sektion=4&format=html)、[nsp(4)](https://man.freebsd.org/cgi/man.cgi?query=nsp&sektion=4&format=html) 和 [stg(4)](https://man.freebsd.org/cgi/man.cgi?query=stg&sektion=4&format=html) 驱动已从 NetBSD/pc98 移植。它们支持基于 NCR 53C50 / Workbit Ninja SCSI-3 / TMC 18C30、18C50 的 PC 卡/ISA SCSI 控制器。

新增了 [mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动，用于固件 6.x 及更高版本的 Mylex PCI 转 SCSI AccelRAID 和 eXtremeRAID 控制器。

用于 3ware 控制器的 [twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动更新完成，改进了队列、错误处理与报告，并为 3ware 提供的 `3dm` 监控工具提供了用户接口。

新增了 [uscanner(4)](https://man.freebsd.org/cgi/man.cgi?query=uscanner&sektion=4&format=html) 驱动，使用 SANE 提供基本的 USB 扫描仪支持。（支持的扫描仪请见 SANE 主页。）已知 HP ScanJet 4100C、5200C 和 6300C 可以工作。

新增了用于 USB 调制解调器的 [umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动；目前支持 3Com 5605 USB 调制解调器。

### 1.2. 安全修复

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在允许用户在安装时选择三种“安全配置”。这些配置通过在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中启用或禁用各种系统服务，为新安装提供不同级别的系统安全性。[4.1.1]

修复了许多字符串处理库调用的错误，以降低缓冲区溢出类漏洞被利用的可能性。

修复了 Linux 模拟中的一个安全漏洞（见安全公告 FreeBSD-SA-00:42）。[4.1.1]

TCP 现在在选择初始序列号时使用更强的随机性（见安全公告 FreeBSD-SA-00:52）。

修复了 [finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 中一个可能让远程用户查看全局可读文件的错误（见安全公告 FreeBSD-SA-00:54）。

[rlogind(8)](https://man.freebsd.org/cgi/man.cgi?query=rlogind&sektion=8&format=html)、[rshd(8)](https://man.freebsd.org/cgi/man.cgi?query=rshd&sektion=8&format=html) 和 [fingerd(8)](https://man.freebsd.org/cgi/man.cgi?query=fingerd&sektion=8&format=html) 现在在 **/etc/inetd.conf** 中默认禁用。此更改仅影响新安装。

修正了 [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 中的若干缓冲区溢出问题（见安全公告 FreeBSD-SA-00:61）。

修正了 [top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 中的一个安全漏洞（见安全公告 FreeBSD-SA-00:62）。

修复了 [gethostbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyname&sektion=3&format=html) 中差一错误导致的一个潜在安全漏洞（见安全公告 FreeBSD-SA-00:63）。

修正了 [ncurses(3X)](https://man.freebsd.org/cgi/man.cgi?query=ncurses&sektion=3X&format=html) 库中的一个潜在缓冲区溢出，该问题可能导致在 [systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 中运行任意代码（见安全公告 FreeBSD-SA-00:68）。

修复了 [telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 中一个可能导致其消耗大量服务器资源的漏洞（见安全公告 FreeBSD-SA-00:69）。

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 中的 `nat deny_incoming` 命令现在可以正常工作（见安全公告 FreeBSD-SA-00:70）。

### 1.3. 用户空间变化

RSA Security 已放弃对 RSA 算法的所有专利权（在专利即将到期的两周前）。因此，OpenSSL 对 RSA 算法的原生实现现在默认启用，美国居民不再需要 rsaref Port 和 librsaUSA。[4.1.1]

新安装中 sshd 现在默认启用。[4.1.1]

已安装软件包的版本号有了新的（向后兼容的）语法，支持 Ports 集合 Makefile 中的 `PORTREVISION` 和 `PORTEPOCH` 变量。这些更改有助于跟踪 Ports 集合条目中的变化，如安全补丁或 FreeBSD 特有的更新，这些变化并未反映在原始第三方软件发行版中。[pkg_version(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_version&sektion=1&format=html) 现在可以比较这些新式版本号。[4.1.1]

sendmail 从 8.9.3 版升级到 8.11.1 版。重要变化包括：新的默认文件位置（见 **/usr/src/contrib/sendmail/cf/README**）；newaliases 仅限 root 和受信任用户使用；STARTTLS 加密；MSA 端口（587）默认开启。更多信息请参阅 **/usr/src/contrib/sendmail/RELEASE_NOTES**。

[mail.local(8)](https://man.freebsd.org/cgi/man.cgi?query=mail.local&sektion=8&format=html) 不再以 set-user-id 二进制文件安装。如果你使用的是自 3.1.0 以来任意时刻 FreeBSD 附带的默认 sendmail.cf 中的 **/etc/mail/sendmail.cf**，就没有问题。如果你使用手工配置的 sendmail.cf 和 mail.local 进行投递，请检查 Mlocal 行上是否设置了 `F="S"` 标志。使用 `.mc` 文件且需要添加该标志的人，可以在其 `.mc` 文件中加入以下行并重新生成 sendmail.cf 文件：

```sh
MODIFY_MAILER_FLAGS(`LOCAL', `+S')dnl
```

请注意，``FEATURE(`local_lmtp')`` 已经这样做了。

默认的 **/etc/mail/sendmail.cf** 禁用了 SMTP EXPN 和 VRFY 命令。

[vacation(1)](https://man.freebsd.org/cgi/man.cgi?query=vacation&sektion=1&format=html) 更新为使用 sendmail 附带的版本。

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 的配置构建工具安装在 **/usr/share/sendmail/cf/** 中。

OpenSSH 升级到 2.2.0。[ssh-add(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-add&sektion=1&format=html) 和 [ssh-agent(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-agent&sektion=1&format=html) 现在可以处理 DSA 密钥。新增了可与 ssh.com 客户端等互操作的 sftp 服务器。[scp(1)](https://man.freebsd.org/cgi/man.cgi?query=scp&sektion=1&format=html) 现在可以处理大于 2GB 的文件。改进了与其他 ssh2 客户端/服务器的互操作性。sshd 中新增了一项功能，用于限制未认证 SSH 连接的最大数量。

编译器链现在使用 FSF 提供的 C/C++ 运行时初始化代码。此更改带来了与各种 egcs 和 gcc Port 生成的代码以及 FSF 官方公开源代码更好的兼容性。

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 更新到 1.11。

线程库获得了一些信号处理方面的更改、错误修复和性能增强（包括零系统调用线程切换）。[gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 的线程支持也已更新以配合这些更改。

GDB 现在支持硬件观察点。[4.1.1]

[routed(8)](https://man.freebsd.org/cgi/man.cgi?query=routed&sektion=8&format=html) 更新到 2.22 版。[4.1.1]

新增了 [truncate(1)](https://man.freebsd.org/cgi/man.cgi?query=truncate&sektion=1&format=html) 工具，用于截断或扩展文件长度。[4.1.1]

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 可以使用 `-n` 选项，禁用每个请求的 DNS 查询。[4.1.1]

新增了 [kenv(1)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=1&format=html)，这是一个转储内核环境的命令。[4.1.1]

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 的行为现在由 **/etc/defaults/periodic.conf** 和 **/etc/periodic.conf** 控制。[4.1.1]

[logger(1)](https://man.freebsd.org/cgi/man.cgi?query=logger&sektion=1&format=html) 现在可以直接将消息发送到远程 syslog。[4.1.1]

OpenSSL 升级到 0.9.5a，包含大量错误修复和改进。[4.1.1]

[finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 现在可以通过 **finger.conf(5)** 文件支持 finger 别名。[4.1.1]

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动现在支持某些笔记本电脑上使用的 3Com 3C556 和 3C556B MiniPCI 适配器。[4.1.1]

[killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 现在是 C 程序，而不是 Perl 脚本。因此，killall 的 `-m` 选项现在使用 [regex(3)](https://man.freebsd.org/cgi/man.cgi?query=regex&sektion=3&format=html) 的正则表达式语法，而不是 [perl(1)](https://man.freebsd.org/cgi/man.cgi?query=perl&sektion=1&format=html) 的。[4.1.1]

新增了 [boot98cfg(8)](https://man.freebsd.org/cgi/man.cgi?query=boot98cfg&sektion=8&format=html)，这是一个 PC-98 引导管理器安装和配置工具。[4.1.1]

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 命令可以设置接口的链路层地址。[4.1.1]

[setproctitle(3)](https://man.freebsd.org/cgi/man.cgi?query=setproctitle&sektion=3&format=html) 从 libutil 移到 libc。[4.1.1]

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 现在接受 `-E` 选项，以支持扩展正则表达式。[4.1.1]

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 现在接受 `-i` 选项，在覆盖现有文件前请求用户确认。[4.1.1]

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 获得了一些更新和错误修复。

用户空间 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 获得了许多更新和错误修复。

Perl 的内部构建过程有所改变，不再依赖（也不再安装）miniperl。从源代码升级的用户应删除 **/usr/bin/miniperl**。

为提高性能和磁盘利用率，FreeBSD Ports 集合中的“Port 骨架”进行了重组。已安装的 Port 和软件包不应受到影响。

ncurses 更新到 ncurses-5.1-20001009。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 新增了 `:C///`（正则表达式替换）、`:L`（小写）和 `:U`（大写）变量修饰符。加入这些是为了减少 FreeBSD 与 OpenBSD/NetBSD make 程序之间的差异。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 显示的“in use”百分比指标现在真正反映所用网络 mbuf 的百分比。

[chio(1)](https://man.freebsd.org/cgi/man.cgi?query=chio&sektion=1&format=html) 现在可以通过卷标签而不是物理位置来指定元素，并且能够将元素返回到之前的位置。

BIND 发行版中的 ISC 库现在构建为 libisc。

IP Filter 现在受 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 启动时配置和初始化的支持。

## 2. 支持的配置

FreeBSD 目前运行在各种基于 ISA、VLB、EISA、MCA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（尽管不推荐 386sx）。还支持通用 IDE 驱动器配置、各种 SCSI 控制器、网络和串行卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也可能工作，只是我们尚未收到确认。

### 2.1. 磁盘控制器

- IDE
- ATA

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 164x 系列 MCA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器（标准和增强模式）
- Adaptec 274X/284X/2920C/294x/2950/3940/3950（Narrow/Wide/Twin）系列 EISA/VLB/PCI SCSI 控制器
- Adaptec AIC7850、AIC7860、AIC7880、AIC789x 板载 SCSI 控制器
- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可引导设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡

- Adaptec 1400、2100S、3200S 和 3400S SCSI RAID 控制器。

- AdvanSys SCSI 控制器（所有型号）。

- BusLogic MultiMaster 控制器：

> **注意**：BusLogic/Mylex“Flashpoint”适配器尚不受支持。

- BusLogic MultiMaster“W”系列主机适配器：
  - BT-948、BT-958、BT-958D
- BusLogic MultiMaster“C”系列主机适配器：
  - BT-946C、BT-956C、BT-956CD、BT-445C、BT-747C、BT-757C、BT-757CD、BT-545C、BT-540CF
- BusLogic MultiMaster“S”系列主机适配器：
  - BT-445S、BT-747S、BT-747D、BT-757S、BT-757D、BT-545S、BT-542D、BT-742A、BT-542B
- BusLogic MultiMaster“A”系列主机适配器：
  - BT-742A、BT-542B

- 真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器也受支持。

- Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F Microchannel（MCA）总线适配器也受支持。

- 支持 DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器。

- DPT SmartRAID V 和 VI SCSI RAID 控制器：
  - PM1554、PM2554、PM2654、PM2865、PM2754、PM3755、PM3757

- AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器：
  - MegaRAID 418
  - MegaRAID Enterprise 1200（428）
  - MegaRAID Enterprise 1300
  - MegaRAID Enterprise 1400
  - MegaRAID Enterprise 1500
  - MegaRAID Enterprise 1600
  - MegaRAID Elite 1500
  - MegaRAID Elite 1600
  - MegaRAID Express 200
  - MegaRAID Express 300
  - MegaRAID Express 400
  - Dell PERC
  - Dell PERC 2/SC
  - Dell PERC 2/DC

  部分 HP NetRAID 控制器是 AMI 设计的 OEM 版本，这些也受支持。支持从这些控制器引导。

- 配备 2.x、3.x、4.x 和 5.x 固件的 Mylex DAC960 和 DAC1100 RAID 控制器：
  - DAC960P
  - DAC960PD
  - DAC960PDU
  - DAC960PL
  - DAC960PJ
  - DAC960PG
  - AcceleRAID 150
  - AcceleRAID 250
  - eXtremeRAID 1100

  支持从这些控制器引导。不支持 EISA 适配器。

- 配备 6.x 固件的 Mylex PCI 转 SCSI RAID 控制器：
  - AcceleRAID 160
  - AcceleRAID 170
  - AcceleRAID 352
  - eXtremeRAID 2000
  - eXtremeRAID 3000

  未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

- 3ware Escalade ATA RAID 控制器。支持 5000 和 6000 系列的所有成员。

- SymBios（原 NCR）53C810、53C810a、53C815、53C820、53C825a、53C860、53C875、53C875j、53C885、53C895 和 53C896 PCI SCSI 控制器：
  - ASUS SC-200
  - Data Technology DTC3130（所有变体）
  - Diamond FirePort（全部）
  - NCR 卡（全部）
  - Symbios 卡（全部）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- 基于 NCR 53C500 的 PC 卡 SCSI 主机适配器：
  - IO DATA PCSC-DV
  - KME KXLC002（TAXAN ICD-400PN 等）、KXLC004
  - Macnica Miracle SCSI-II mPS110
  - Media Intelligent MSC-110、MSC-200
  - NEC PC-9801N-J03R
  - New Media Corporation BASICS SCSI
  - Qlogic Fast SCSI
  - RATOC REX-9530、REX-5572（仅作为 SCSI）

- 基于 TMC 18C30、18C50 的 ISA/PC 卡 SCSI 主机适配器：
  - Future Domain SCSI2GO
  - IBM SCSI PCMCIA Card
  - ICM PSC-2401 SCSI
  - Melco IFC-SC
  - RATOC REX-5536、REX-5536AM、REX-5536M、REX-9836A

- QLogic 1020、1040、1040B、1080 和 1240 SCSI 主机适配器。
- QLogic 2100 光纤通道适配器（仅私有环路）。

- DTC 3290 EISA SCSI 控制器（1542 模拟模式）。

- 基于 Workbit Ninja SCSI-3 的 PC 卡 SCSI 主机适配器：
  - Alpha-Data AD-PCS201
  - IO DATA CBSC16

在所有受支持的 SCSI 控制器上，均完整支持 SCSI-I 和 SCSI-II 外设，包括硬盘、光盘、磁带驱动器（包括 DAT 和 8mm Exabyte）、换盘器、处理器目标设备和 CDROM 驱动器。对于支持 CDROM 命令的 WORM 设备，CDROM 驱动提供只读访问支持。WORM/CD-R/CD-RW 刻录支持由 Ports 树中的 cdrecord 提供。

目前支持以下 CD-ROM 类型系统：

- `(cd)` SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- `(matcd)` Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- `(scd)` Sony 专有接口（所有型号）
- `(acd)` ATAPI IDE 接口

以下驱动在旧 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不受支持：

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。
- UltraStor 14F、24F 和 34F SCSI 控制器。
- Seagate ST01/02 SCSI 控制器。
- Future Domain 8xx/950 系列 SCSI 控制器。
- WD7000 SCSI 控制器。

> **注意**：目前正在将 UltraStor 驱动移植到新的 CAM SCSI 框架，但尚无法估计何时或是否能完成。

不受维护的驱动，它们可能适用于你的硬件，也可能不适用：

- `(mcd)` Mitsumi 专有 CD-ROM 接口（所有型号）

### 2.2. 以太网卡

- 基于 Adaptec AIC-6915 快速以太网控制芯片的 Adaptec Duralink PCI 快速以太网适配器，包括以下型号：
  - ANA-62011 64 位单端口 10/100baseTX 适配器
  - ANA-62022 64 位双端口 10/100baseTX 适配器
  - ANA-62044 64 位四端口 10/100baseTX 适配器
  - ANA-69011 32 位单端口 10/100baseTX 适配器
  - ANA-62020 64 位单端口 100baseFX 适配器

- Allied-Telesis AT1700 和 RE2000 卡

- 基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网网卡，包括以下型号：
  - 3Com 3c985-SX（Tigon 1 和 2）
  - Alteon AceNIC 1000baseSX（Tigon 1 和 2）
  - Alteon AceNIC 1000baseT（Tigon 2）
  - DEC/Compaq EtherWORKS 1000
  - Farallon PN9000SX
  - NEC 千兆以太网
  - Netgear GA620（Tigon 2）
  - Netgear GA620T（Tigon 2，1000baseT）
  - Silicon Graphics 千兆以太网

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）
- AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO、PCnet/Home 和 HomePNA。

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。SMC Elite Ultra。SMC Etherpower II。

- RealTek 8129/8139 快速以太网网卡，包括以下型号：
  - Allied Telesyn AT2550
  - Allied Telesyn AT2500TX
  - Genius GF100TXR（RTL8139）
  - NDC Communications NE100TX-E
  - OvisLink LEF-8129TX
  - OvisLink LEF-8139TX
  - Netronix Inc. EA-1210 NetEther 10/100
  - KTX-9130TX 10/100 快速以太网
  - Accton“Cheetah”EN1027D（MPX 5030/5038；RealTek 8139 克隆？）
  - SMC EZ Card 10/100 PCI 1211-TX

- Lite-On 82c168/82c169 PNIC 快速以太网网卡，包括以下型号：
  - LinkSys EtherFast LNE100TX
  - NetGear FA310-TX Rev. D1
  - Matrox FastNIC 10/100
  - Kingston KNE110TX

- Macronix 98713、98713A、98715、98715A 和 98725 快速以太网网卡
  - NDC Communications SFA100A（98713A）
  - CNet Pro120A（98713 或 98713A）
  - CNet Pro120B（98715）
  - SVEC PN102TX（98713）

- Macronix/Lite-On PNIC II LC82C115 快速以太网网卡，包括以下型号：
  - LinkSys EtherFast LNE100TX Version 2

- Winbond W89C840F 快速以太网网卡，包括以下型号：
  - Trendware TE100-PCIE

- VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网网卡，包括以下型号：
  - Hawking Technologies PN102TX
  - D-Link DFE-530TX
  - AOpen/Acer ALN-320

- Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网网卡

- Sundance Technologies ST201 PCI 快速以太网网卡，包括以下型号：
  - D-Link DFE-550TX

- SysKonnect SK-984x PCI 千兆以太网卡，包括以下型号：
  - SK-9841 1000baseLX 单模光纤，单端口
  - SK-9842 1000baseSX 多模光纤，单端口
  - SK-9843 1000baseLX 单模光纤，双端口
  - SK-9844 1000baseSX 多模光纤，双端口

- Texas Instruments ThunderLAN PCI 网卡，包括以下型号：
  - Compaq Netelligent 10、10/100、10/100 Proliant、10/100 双端口
  - Compaq Netelligent 10/100 TX 嵌入式 UTP、10 T PCI UTP/同轴、10/100 TX UTP
  - Compaq NetFlex 3P、3P 集成、3P 带 BNC
  - Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
  - Racore 8165 10/100baseTX
  - Racore 8148 10baseT/100baseTX/100baseFX 多功能

- 基于 ADMtek Inc. AL981 的 PCI 快速以太网网卡
- 基于 ADMtek Inc. AN985 的 PCI 快速以太网网卡
- 基于 ADMtek Inc. AN986 的 USB 以太网网卡，包括以下型号：
  - LinkSys USB100TX
  - Billionton USB100
  - Melco Inc. LUA-TX
  - D-Link DSB-650TX
  - SMC 2202USB

- 基于 CATC USB-EL1210A 的 USB 以太网网卡，包括以下型号：
  - CATC Netmate
  - CATC Netmate II
  - Belkin F5U111

- 基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网网卡，包括以下型号：
  - LinkSys USB10T
  - Entrega NET-USB-E45
  - Peracom USB Ethernet Adapter
  - 3Com 3c19250
  - ADS Technologies USB-10BT
  - ATen UC10T
  - Netgear EA101
  - D-Link DSB-650
  - SMC 2102USB
  - SMC 2104USB
  - Corega USB-T

- ASIX Electronics AX88140A PCI 网卡，包括以下型号：
  - Alfa Inc. GFC2204
  - CNet Pro110B

- DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）
- DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的网卡（SMC Etherpower 8432T、DE245 等）

- Davicom DM9100 和 DM9102 PCI 快速以太网网卡，包括以下型号：
  - Jaton Corporation XpressNet

- Fujitsu MB86960A/MB86965A，包括以下型号：
  - CONTEC C-NET(PC)C Ethernet
  - Eiger Labs EPX-10BT
  - Fujitsu FMV-J182、FMV-J182A、MBH10302、MBH10303 Ethernet PCMCIA
  - Fujitsu Towa LA501 Ethernet
  - HITACHI HT-4840-11
  - NextCom J Link NC5310
  - RATOC REX-5588、REX-9822、REX-4886、REX-R280
  - TDK LAK-CD021、LAK-CD021A、LAK-CD021BX

- HP PC Lan+ 卡（型号：27247B 和 27252A）。

- Intel EtherExpress 16
- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/100B PCI 快速以太网
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器

- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）

- Novell NE1000、NE2000 和 NE2100 以太网接口。

- 模拟 NE2000 的 PCI 网卡：RealTek 8029、NetVin 5000、Winbond W89C940、Surecom NE-34、VIA VT86C926。

- 3Com 3C501 卡

- 3Com 3C503 Etherlink II

- 3Com 3c505 Etherlink/+

- 3Com 3C507 Etherlink 16/TP

- 3Com 3C509、3C529（MCA）、3C579、3C589/589B/589C/589D/589E/XE589ET/574TX/574B（PC 卡/PCMCIA）、3C590/592/595/900/905/905B/905C PCI、3C556/556B MiniPCI 以及 EISA（Fast）Etherlink III /（Fast）Etherlink XL

- 3Com 3c980/3c980B Fast Etherlink XL 服务器适配器

- 3Com 3cSOHO100-TX OfficeConnect 适配器

- 基于 Crystal Semiconductor CS89x0 的网卡，包括：
  - IBM Etherjet ISA

- 兼容 NE2000 的 PC 卡（PCMCIA）以太网/快速以太网卡，包括以下型号：
  - AR-P500 以太网卡
  - Accton EN2212/EN2216/UE2216（OEM）
  - Allied Telesis CentreCOM LA100-PCM_V2
  - AmbiCom 10BaseT 卡
  - BayNetworks NETGEAR FA410TXC 快速以太网
  - CNet BC40 适配器
  - COREGA Ether PCC-T/EtherII PCC-T/FEther PCC-TXF
  - Compex Net-A 适配器
  - CyQ've ELA-010
  - D-Link DE-650/660
  - Danpex EN-6200P2
  - IO DATA PCLATE
  - IBM Creditcard 以太网 I/II
  - IC-CARD 以太网/IC-CARD+ 以太网
  - Linksys EC2T/PCMPC100
  - Melco LPC-T
  - NDC Ethernet Instant-Link
  - National Semiconductor InfoMover NE4100
  - Network Everywhere Ethernet 10BaseT PC 卡
  - Planex FNW-3600-T
  - Socket LP-E
  - Surecom EtherPerfect EP-427
  - TDK LAK-CD031、Grey Cell GCS2000 以太网卡
  - Telecom Device SuperSocket RE450T

- Megahertz X-Jack 以太网 PC 卡 CC-10BT

- Xircom CreditCard 适配器（16 位）及同类产品
  - Accton EN2226/Fast EtherCard（16 位版）
  - Compaq Netelligent 10/100 PC 卡
  - Intel EtherExpress PRO/100 Mobile Adapter（16 位版）
  - Xircom Realport 卡 + 调制解调器（以太网部分）
  - Xircom CreditCard Ethernet 10/100
  - Xircom CreditCard 10Base-T“CreditCard Ethernet Adaptor IIps”（PS-CE2-10）
  - Xircom CreditCard Ethernet 10/100 + 调制解调器（以太网部分）

- National Semiconductor DP8393X（SONIC）以太网卡
  - NEC PC-9801-83、-84、-103 和 -104
  - NEC PC-9801N-25 和 -J02R

### 2.3. FDDI

- DEC FDDI（DEFPA/DEFEA）网卡

### 2.4. ATM

- ATM 主机接口
  - FORE Systems, Inc. PCA-200E ATM PCI 适配器
  - Efficient Networks, Inc. ENI-155p ATM PCI 适配器

- ATM 信令协议
  - ATM 论坛 UNI 3.1 信令协议
  - ATM 论坛 UNI 3.0 信令协议
  - ATM 论坛 ILMI 地址注册
  - FORE Systems 专有的 SPANS 信令协议
  - 永久虚拟通道（PVC）

- IETF“经典 IP 和 ARP over ATM”模型
  - RFC 1483，“ATM 适配层 5 上的多协议封装”
  - RFC 1577，“经典 IP 和 ARP over ATM”
  - RFC 1626，“ATM AAL5 上使用的默认 IP MTU”
  - RFC 1755，“IP over ATM 的 ATM 信令支持”
  - RFC 2225，“经典 IP 和 ARP over ATM”
  - RFC 2334，“服务器缓存同步协议（SCSP）”
  - Internet Draft draft-ietf-ion-scsp-atmarp-00.txt，“使用 SCSP 的分布式 ATMARP 服务”

- ATM 套接字接口

### 2.5. 其他

- 使用共享 IRQ 的 AST 4 端口串行卡。

- 使用共享 IRQ 的 ARNET 8 端口串行卡。
- ARNET（现为 Digiboard）Sync 570/i 高速串行卡。

- Boca BB1004 4 端口串行卡（不支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（不支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）

- Comtrol Rocketport 卡。

- Cyclades Cyclom-y 串行板。

- 使用共享 IRQ 的 STB 4 端口卡。

- SDL Communications Riscom/8 串行板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串行板。

- Stallion 多端口串行板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

- Specialix SI/XIO/SX ISA、EISA 和 PCI 串行扩展卡/模块。

- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。（snd 驱动）

- Advance Asound 100、110 和 Logic ALS120
- Crystal Semiconductor CS461x/462x/428x
- ENSONIQ AudioPCI ES1370/1371
- ESS ES1868、ES1869、ES1879 和 ES1888
- ESS Maestro-1、Maestro-2 和 Maestro-2E
- ForteMedia fm801
- Gravis UltraSound MAX/PnP
- 兼容 MSS/WSS 的 DSP
- NeoMagic 256AV/ZX
- OPTi 931/82C931
- SoundBlaster、Soundblaster Pro、Soundblaster AWE-32、Soundblaster AWE-64
- Trident 4DWave DX/NX
- VIA Technologies VT82C686A
- Yamaha DS1 和 DS1e

（newpcm 驱动）

- Connectix QuickCam
- Matrox Meteor 视频帧采集卡
- Creative Labs Video Spigot 帧采集卡
- Cortex1 帧采集卡
- Hauppauge Wincast/TV 板卡（PCI）
- STB TV PCI
- Intel Smart Video Recorder III
- 基于 Brooktree Bt848 / Bt878 芯片的各种帧采集卡

- HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。

- PS/2 鼠标

- 标准 PC 游戏杆

- X-10 电源控制器

- GPIB 和 Transputer 驱动。

- Genius 和 Mustek 手持扫描仪。

- 基于 Xilinx XC6200 的可重配置硬件卡，兼容 Virtual Computers（www.vcc.com）的 HOT1

- 支持 Dave Mills 的实验性 Loran-C 接收器。

- Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA 和 ISA 标准速率（2Mbps）及加速速率（6Mbps）无线网络适配器及同类产品
  - NCR WaveLAN/IEEE 802.11
  - Cabletron RoamAbout 802.11 DS
  - Compaq WL100
  - Corega KK Wireless LAN PCC-11
  - Laneed 无线卡
  - ELECOM Air@Hawk/LD-WL11/PCC
  - Farallon Skyline 11Mbps Wireless
  - ICOM SL-1100
  - Melco Airconnect WLI-PCM-L11
  - NEC Wireless Card CMZ-RT-WP
  - PLANEX GeoWave/GW-NS110
  - TDK LAK-CD011WL

> **注意**：这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备都使用同一驱动。

- Aironet 4500/4800 系列 802.11 无线适配器。PCMCIA、PCI 和 ISA 适配器均受支持。
- Cisco Systems Aironet 340 系列（包括 340、341 和 342 型号）11Mbps 802.11 无线网卡

- Toshiba Mobile HDD MEHDD20A（Type II）

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从 ftp.FreeBSD.org 获取 FreeBSD 及其全部或部分可选软件包，这是 FreeBSD 的官方发行站点。

有关镜像 FreeBSD 软件的其他位置，请参阅 `MIRROR.SITES` 文件。请从离你最近（就网络而言）的站点 FTP 获取发行版。我们始终欢迎额外的镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

### 3.2. 光盘

可通过以下地址订购 FreeBSD 4.x-RELEASE 光盘：

```sh
BSDi
4041 Pike Lane, Suite F
Concord CA 94520
```

电话：1-800-786-9907、+1-925-674-0783、+1-925-674-0821（传真）

或通过互联网从 <orders@osd.bsdi.com> 或 <http://www.freebsdmall.com> 订购。

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 后为 $24.95。FreeBSD SNAPshot CD 在有货时为 $39.95，订阅 FreeBSD-SNAP 后为 $14.95（-RELEASE 与 -SNAP 订阅完全独立）。订阅后，你将在新版本发布时自动收到更新。每张光盘发货时才会从你的信用卡扣款，你可以随时取消订阅，无需承担进一步义务。

运费（按订单而非按光盘计算）在美国、加拿大和墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 信用卡或美元支票，并在美国境内提供货到付款。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，光盘享有无条件退货政策。

## 4. 从旧版 FreeBSD 升级

如果你要从旧版 FreeBSD 升级，最可能的情况是从 3.0 升级，以下一些问题可能会影响你，当然这取决于你选择的升级方式。升级 FreeBSD 发行版有两种常见方式：

- 使用源代码，通过 **/usr/src**
- 使用 sysinstall 的（二进制）升级选项。

更多信息请阅读 `UPGRADE.TXT` 文件，最好在开始升级之前阅读。

## 5. 报告问题、提出建议、提交代码

你的建议、错误报告和代码贡献始终受到重视——如果你发现任何问题，请随时报告（如果可以，最好附上修复方案！）。

在具备互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用位于 <http://www.FreeBSD.org/send-pr.html> 的 CGI 脚本。错误报告将由我们忠实的 bugfiler 程序尽职归档，你可以放心，我们会尽力尽快回复所有报告的错误。以这种方式提交的错误也会显示在我们网站的支持部分，因此它们既是有价值的错误报告，也是提醒其他用户注意潜在问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以尝试发送到：

<freebsd-bugs@FreeBSD.org>

请注意，send-pr 本身是一个 shell 脚本，应该很容易移植，甚至到完全不同的系统。我们更希望你使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请尽量确认问题是否已经被修复。

否则，如有任何疑问或技术支持问题，请发送邮件至：

<freebsd-questions@FreeBSD.org>

如果你在跟进 -stable 的开发工作，绝对应该加入 -stable 邮件列表，以便及时了解可能影响你使用和维护系统方式的近期开发和变更：

<freebsd-stable@FreeBSD.org>

此外，作为一个志愿者项目，我们总是乐于见到愿意伸出援手的人——我们想要的改进已经远远超出我们自己的处理能力！如需就技术问题联系我们，或提供帮助，请发送邮件至：

<freebsd-hackers@FreeBSD.org>

请注意，这些邮件列表的流量可能 **相当** 大。如果你的邮件访问较慢或费用较高，且只关注 FreeBSD 的重要事件，你可能会更愿意改订阅：

<freebsd-announce@FreeBSD.org>

任何愿意加入的人都可以自由订阅所有邮件列表。向 <MajorDomo@FreeBSD.org> 发送邮件，并在邮件正文中单独一行写入关键字 `help`。这样你会获得关于加入各种列表、访问归档等更多信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，你可以向 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 凝聚了来自世界各地的数十人乃至数百人的累积工作，他们非常努力地为你带来了这个发行版。有关 FreeBSD 项目工作人员的完整列表，请参阅：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你已加载 doc 发行版：

`file:/usr/share/doc/handbook/staff.html`

特别感谢：

- 列于 <http://www.FreeBSD.org/handbook/donors.html> 的捐赠者
- 以及全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能完成。

我们真诚希望你喜爱这个 FreeBSD 发行版！

**FreeBSD 项目**

[发行版首页](https://www.freebsd.org/releases/)
