# FreeBSD 4.0-RELEASE 发行说明（2000 年 3 月 14 日）

**发行说明**

**FreeBSD 版本 4.0-RELEASE**

任何安装失败或崩溃都应使用 send-pr 命令报告（偏好基于网页界面的用户也可以访问 <http://www.FreeBSD.org/send-pr.html>）。

有关 FreeBSD 及 4.0-RELEASE 目录布局的信息（特别是如果你从软盘安装！），请参阅 `ABOUT.TXT`。安装说明请参阅 `INSTALL.TXT` 和 `HARDWARE.TXT` 文件。

要获取最新的 4.0-STABLE 快照，应始终访问：

<ftp://current.FreeBSD.org/pub/FreeBSD>

如果你希望获取 3.X-RELEASE 之后的最新技术。

**目录：**

- 1. 自 3.1/4.0 分支以来的新变化
  - 1.1 内核变化
  - 1.2 安全修复
  - 1.3 用户空间变化
- 2. 支持的配置
  - 2.1 磁盘控制器
  - 2.2 以太网卡
  - 2.3 ATM
  - 2.4 其他
- 3. 获取 FreeBSD
  - 3.1 FTP/邮件
  - 3.2 光盘
- 4. 从旧版 FreeBSD 升级
- 5. 报告问题、提出建议、提交代码
- 6. 致谢

## 1. 自 3.1/4.0 分支以来的新变化

这里描述的所有变化都是 4.0 分支特有的，除非特别标记为 [已合并] 功能。

### 1.1. 内核变化

NFS 经过大幅改进，修复了错误并进行了性能调优。

新增了对超过 32 个信号的支持。

现在支持符合 POSIX 1003.1 的 `SA_SIGINFO` 信号处理程序。`SIGFPE` 信号处理程序（包括 `SA_SIGINFO` 和传统 BSD 处理程序）现在会获得有意义的错误代码，用于描述错误类型。参见 [sigaction(2)](https://man.freebsd.org/cgi/man.cgi?query=sigaction&sektion=2&format=html)。

IA32 硬件调试寄存器现已受支持。参见 [ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 和 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html)。

新增了能感知 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，用于 Linux 模式。

VM 系统进行了大量错误修复和性能改进，特别是 `mmap()` 及相关函数。新增了 `MAP_NOSYNC` 选项，以更好地支持将共享文件用作 IPC 机制。VM 系统的交换器已完全重写，性能大幅提升，尤其是在通过 NFS 交换时。

新增了 SVR4 二进制模拟器。

新增了对 NTFS 文件系统的直接访问支持。

新增了对 NWFS 文件系统和 NetWare 客户端连接的支持。**ports/net/ncplib** 中新增了多种 NetWare 相关工具，如 ipxping 和 ncprint。

新的 ATA/ATAPI 驱动已实现。这个新子系统的目标是在现代 ATA/ATAPI 系统上最大化性能。`ata` 驱动支持所有主要芯片组，包括 Promise 和 Abit/SIIG 等 PCI 卡控制器上使用的芯片组。支持总线主控 DMA 传输，最高可达新的 ATA/66 模式。`ata` 驱动会自动将硬件设置为尽可能高的传输模式，以最大化系统吞吐量。支持的设备包括所有符合 ATA 规范的磁盘以及 ATAPI CDROM、CD-R、CD-RW、DVD-ROM、DVD-RAM、LS120、ZIP 和磁带驱动器。`ata` 驱动还支持 PCCARD ATA 设备。`ata` 驱动还具备错误处理和超时代码，以避免 ATA/ATAPI 设备“挂起”的问题。

新工具 `burncd` 已编写完成，便于轻松控制 ATAPI CD-R 和 CD-RW 驱动器，并能以多种格式（包括多会话模式）刻录 CD-R/RW 介质。

新增了对基于 Alteon Networks Tigon 1 和 Tigon 2 芯片组的 PCI 千兆以太网适配器的驱动支持，包括 Alteon AceNIC、3Com 3c985 和 Netgear GA620。[已合并]

新增了对基于 Lucent Hermes 芯片组的 IEEE 802.11 PCMCIA 无线网络适配器的驱动支持，包括 Lucent WaveLAN/IEEE 802.11、Cabletron RoamAbout 和 Melco Aireconnect。2Mbps 和 6Mbps Turbo 适配器均受支持。[已合并]

新增了对基于 ADMtek Inc. AL981 Comet 芯片组的 PCI 快速以太网卡的驱动支持。[已合并]

新增了对基于 ADMtek Inc. AL985 Centaur 芯片组的 PCI 快速以太网卡的驱动支持。[已合并]

新增了对 Rise mP6 处理器的支持。[已合并]

新增了对 SysKonnect SK-984x PCI 千兆以太网适配器的驱动支持。[已合并]

新增了对基于 Adaptec AIC-6915 快速以太网控制器的 Adaptec Duralink PCI 以太网适配器的驱动支持。[已合并]

新增了对基于 Sundance Technologies ST201 控制器的 PCI 快速以太网适配器的驱动支持，包括 D-Link DFE-550TX。[已合并]

新增了对 3Com 3c905C-TX 的驱动支持。[已合并]

新增了对基于 SMC SMC9xxx 的以太网适配器的驱动支持。

IPFW 有多项改进，包括状态检查、基于用户和组的防火墙、带任意日志上限的动态日志记录以及概率性规则匹配。[已合并]

IPv6 IPFW 已从 KAME 项目导入。

`dummynet` 流量整形器现在能高效处理数千个独立队列。[已合并]

桥接功能有多项修复，现在支持接口群集，并在每个群集内独立进行桥接。[已合并]

新增了顶层 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 分类“security”，IPFW 现在使用 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 将所有消息记录到 **/var/log/security**。

新增了对基于 Silicon Integrated Systems SiS 900 和 SiS 7016 以太网控制器的 PCI 快速以太网适配器的驱动支持。[已合并]

新增了对基于 Davicom DM9100 和 DM9102 以太网控制器的 PCI 快速以太网适配器的驱动支持，包括 Jaton Corporation XpressNet。

新增了阻止传入 ICMP 重定向、传出 RST 帧和传入 `SYN|FIN` 帧的支持，以减轻或消除某些类型 DoS 攻击的影响。[已合并]

新增了转发 IP 数据报而不检查或递减 TTL 的支持，使网关和防火墙不那么显眼，从而减少受攻击的风险。[已合并]

旧的 `sd`（SCSI 磁盘）向后兼容支持已被移除。**/etc/fstab** 中任何对 **/dev/sd\*** 的使用都必须替换为 **/dev/da\***。此外，脚本中任何对 **/dev/\*sd\*** 的使用也都需要更改。即使 **/dev** 中仍有旧的 `sd` 设备条目，它们也不再有效。

`al`、`ax`、`dm`、`pn` 和 `mx` 驱动已被移除，代之以单一驱动（`dc`），以减少代码重复。新驱动支持旧驱动所支持的所有芯片组，并改进了对基于 DEC/Intel 21143 的 10/100 网卡的支持。

新增了对 3Com 3c450-TX HomeConnect PCI 以太网网卡的驱动支持。[已合并]

新增了对基于 ADMtek AN986 Pegasus 芯片的 USB 以太网适配器的驱动支持，包括 LinkSys USB100TX、Billionton USB100、Melco Inc. LU-ATX、D-Link 650TX 和 SMC-2202USB。

新增了对基于 Kawasaki LSI KL5KUSB101B 芯片的 USB 以太网适配器的驱动支持，包括 LinkSys USB10T、Peracom USB Ethernet Adapter、3Com 3c19250、Entrega NET-USB-E45、ADS Technologies USB-10BT、ATen UC10T、Netgear EA101、D-Link DSB-650 以及 SMC 2102USB 和 2104USB。

IPfilter 3.3.8 版已集成。

新增了对基于 CATC USB-EL1210A 芯片的 USB 以太网适配器的驱动支持，包括 CATC Netmate 和 Netmate II，以及 Belkin F5U111。

新增了对 Aironet 4500/4800 802.11 无线适配器的驱动支持。包括 PCMCIA、PCI 和 ISA 型号。

IPv6 支持已从 KAME 项目导入。这包括内核 IPv6 协议栈（**sys/netinet6**）、TCP IPv6 支持、可配置的 IPv6 和 IPv4 隧道（承载于 IPv6 或 IPv4 之上），以及 IPv6 TCP 到 IPv4 TCP 的转换网关支持。libc 中新增了与协议无关的名称解析函数（`getaddrinfo`、`getnameinfo` 等）。

新进程的浮点异常（除零、下溢/溢出、无效范围等）现在默认禁用。使用 [fpsetmask(3)](https://man.freebsd.org/cgi/man.cgi?query=fpsetmask&sektion=3&format=html) 重新启用你需要的异常。请注意，整数除零不受 FPU 覆盖，在此更改后仍会触发陷阱。另请注意，当浮点变量过大时将 float/double 转换为整数，现在也不会触发陷阱（无法将其与我们希望屏蔽的其他操作区分开）。

### 1.2. 安全修复

在 FreeBSD 4.0 的开发过程中，应用了大量安全增强和修复。其中大多数也已回溯移植到 3.X-STABLE 系列。

新增了 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 系统调用和管理命令（[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html)），为创建安全的进程执行环境提供了更大的灵活性。

OpenSSL v0.9.4（通用加密与 SSL2/3/TLSv1 工具包）已集成到基本系统中。将来它将为 FreeBSD 工具开箱即用地提供强加密。

OpenSSH 1.2 已集成到基本系统中。OpenSSH 是 SSH v1 协议的一个免费（BSD 许可）、功能完整的实现，可与其他 SSH v1 客户端和服务器完全互操作，例如 **/usr/ports/security/ssh** Port。OpenSSH 提供了该 Port 的所有功能——事实上，它基于该软件在许可变得严格之前的较早版本。如果你在 sysinstall 中选择安装 `DES` 加密发行版，FreeBSD 4.0 将开箱即用地提供 SSH 客户端/服务器功能。

Telnet 新增了一种名为 SRA 的加密认证机制。SRA 使用 Diffie-Hellman 交换建立会话密钥，然后用该密钥对用户名和密码进行 DES 加密。作为副作用，会话密钥还用于对会话本身进行 DES 加密。SRA 易受中间人攻击，DH 参数偏小，DES 也已显老态，但其优点是完全无需对机器做任何管理性更改即可工作，至少比明文前进了一步。要使用它，你需要运行 `telnet -ax`，或设置 `.telnetrc` 使其默认启用。

IPsec 支持已从 KAME 项目导入。这包括 IPsec 隧道模式（通过安全网关实现虚拟专用网络）和 IPsec 传输模式（实现安全的套接字级通信）。此外，内核内部的加密代码已导入 **sys/crypto**，以下用户空间程序也新增了 IPsec 支持：**sbin/ping**、**usr.sbin/inetd**、**usr.sbin/rrenumd**、**usr.sbin/traceroute6**、**usr.sbin/rtadvd**、**usr.sbin/setkey**。

### 1.3. 用户空间变化

基础 C/C++ 编译器已从 GCC 2.7.2 升级到 GCC 2.95.2。这为用户提供了完整的 ISO C++ 支持和初步的 C9x 支持。

对 **/bin/sh** 做了各种更改，以提高对 POSIX 1003.2 的符合度，特别是在脚本方面。

通过 f2c 实现的 f77 模拟已被原生 F77 编译器取代。

时区数据库已更新，涵盖欧洲、前苏联以及中南美洲的所有近期变更。时区数据文件现在包含一个幻数，便于识别。

Groff/troff/eqn 已更新到 1.15 版。

Gdb 已更新到 4.18 版。

作为 FreeBSD 审计项目的一部分，应用了大量修复以提升 FreeBSD 代码的安全性。

FreeBSD 的线程库 `libc_r` 增加了许多功能和性能改进，使其几乎完全符合 POSIX。此外，Linux 内核支持的 LinuxThreads 库现在作为 Port（**ports/devel/linuxthreads**）提供，可用于原生 FreeBSD 程序。

新增了以下专用 IPv6 应用程序：

- **sbin/ping6**
- **sbin/rtsol**
- **usr.sbin/gifconfig**
- **usr.sbin/ifmcstat**
- **usr.sbin/pim6dd**
- **usr.sbin/pim6sd**
- **usr.sbin/prefix**
- **usr.sbin/rip6query**
- **usr.sbin/route6d**
- **usr.sbin/rrenumd**
- **usr.sbin/rtadvd**
- **usr.sbin/rtsold**
- **usr.sbin/traceroute6**

以下应用程序已更新以支持 IPv6：

- usr.bin/netstat
- usr.bin/fstat
- usr.bin/sockstat
- usr.sbin/tcpdchk
- usr.sbin/tcpdump
- usr.sbin/trpt
- libexec/ftpd
- libexec/rlogind
- libexec/rshd
- libexec/telnetd

许多 Port 已更新以支持 IPv6。请参阅 `ipv6` 虚拟 Ports 类别获取列表。

Sysinstall 为 PC 卡安装介质启用了 PC 卡控制器和 [pccardd(8)](https://man.freebsd.org/cgi/man.cgi?query=pccardd&sektion=8&format=html)。

## 2. 支持的配置

FreeBSD 目前运行在各种基于 ISA、VLB、EISA、MCA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（尽管不推荐 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网络和串行卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也可能工作，只是我们尚未收到确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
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

- 支持 DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器。DPT SmartRAID/CACHE V 尚不受支持。

- SymBios（原 NCR）53C810、53C810a、53C815、53C820、53C825a、53C860、53C875、53C875j、53C885、53C895 和 53C896 PCI SCSI 控制器：
  - ASUS SC-200
  - Data Technology DTC3130（所有变体）
  - Diamond FirePort（全部）
  - NCR 卡（全部）
  - Symbios 卡（全部）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- QLogic 1020、1040、1040B、1080 和 1240 SCSI 主机适配器。
- QLogic 2100 光纤通道适配器（仅私有环路）。

- DTC 3290 EISA SCSI 控制器（1542 模拟模式）。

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
  - Alteon AceNIC（Tigon 1 和 2）
  - 3Com 3c985-SX（Tigon 1 和 2）
  - Netgear GA620（Tigon 2）
  - Silicon Graphics 千兆以太网
  - DEC/Compaq EtherWORKS 1000
  - NEC 千兆以太网

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）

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
  - Melco Inc. LU-ATX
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
- DEC FDDI（DEFPA/DEFEA）网卡

- Davicom DM9100 和 DM9102 PCI 快速以太网网卡，包括以下型号：
  - Jaton Corporation XpressNet

- Fujitsu MB86960A/MB86965A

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

- 3Com 3C509、3C529（MCA）、3C579、3C589/589B/589C/589D/589E/XE589ET/574TX/574B（PC 卡/PCMCIA）、3C590/592/595/900/905/905B/905C PCI 以及 EISA（Fast）Etherlink III /（Fast）Etherlink XL

- 3Com 3c980/3c980B Fast Etherlink XL 服务器适配器

- 3Com 3cSOHO100-TX OfficeConnect 适配器

- Toshiba 以太网卡

- 基于 Crystal Semiconductor CS89x0 的网卡，包括：
  - IBM Etherjet ISA

- 兼容 NE2000 的 PC 卡（PCMCIA）以太网/快速以太网卡，包括以下型号：
  - AR-P500 以太网卡
  - Accton EN2212/EN2216/UE2216（OEM）
  - Allied Telesis CentreCOM LA100-PCM_V2
  - AmbiCom 10BaseT 卡
  - BayNetworks NETGEAR FA410TXC 快速以太网
  - CNet BC40 适配器
  - COREGA Ether PCC-T/EtherII PCC-T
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
  - Telecom Device SuperSocket RE450T

- Megahertz X-Jack 以太网 PC 卡 CC-10BT

### 2.3. ATM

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

### 2.4. 其他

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

- 由 Crystal Semiconductors、OPTi、Creative Labs、Avance、Yamaha 和 ENSONIQ 制造的大多数 ISA 音频编解码器。（pcm 驱动）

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

- Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA 和 ISA 标准速率（2Mbps）及加速速率（6Mbps）无线网络适配器及同类产品（NCR WaveLAN/IEEE 802.11、Cabletron RoamAbout 802.11 DS 和 Melco Airconnect）。注意：这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备都使用同一驱动。

- Aironet 4500/4800 系列 802.11 无线适配器。PCMCIA、PCI 和 ISA 适配器均受支持。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从 ftp.FreeBSD.org 获取 FreeBSD 及其全部或部分可选软件包，这是 FreeBSD 的官方发行站点。

有关镜像 FreeBSD 软件的其他位置，请参阅 `MIRROR.SITES` 文件。请从离你最近（就网络而言）的站点 FTP 获取发行版。我们始终欢迎额外的镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

如果你无法访问互联网，只能使用电子邮件，那么你仍可以通过向 <ftpmail@ftpmail.vix.com> 发送邮件来获取文件：在邮件中写入关键字“help”，即可获得有关如何使用此机制获取文件的更多信息。但请注意，这样做会通过邮件发送**数十兆字节**的数据，只应作为最后的办法使用！

### 3.2. 光盘

可通过以下地址订购 FreeBSD 4.0-RELEASE 和 3.X-RELEASE 光盘：

```sh
Walnut Creek CDROM
4041 Pike Lane, Suite F
Concord CA 94520
```

电话：1-800-786-9907、+1-925-674-0783、+1-925-674-0821（传真）

或通过互联网从 <orders@cdrom.com> 或 <http://www.cdrom.com> 订购。其当前目录可以通过 FTP 从以下地址获取：

<ftp://ftp.cdrom.com/cdrom/catalog>

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 后为 $24.95。FreeBSD SNAPshot CD 在有货时为 $39.95，订阅 FreeBSD-SNAP 后为 $14.95（-RELEASE 与 -SNAP 订阅完全独立）。订阅后，你将在新版本发布时自动收到更新。每张光盘发货时才会从你的信用卡扣款，你可以随时取消订阅，无需承担进一步义务。

运费（按订单而非按光盘计算）在美国、加拿大和墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 信用卡或美元支票，并在美国境内提供货到付款。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，光盘享有无条件退货政策。

## 4. 从旧版 FreeBSD 升级

如果你要从旧版 FreeBSD 升级，最可能的情况是从 3.0 升级，以下一些问题可能会影响你，当然这取决于你选择的升级方式。升级 FreeBSD 发行版有两种常见方式：

- 使用源代码，通过 **/usr/src**
- 使用 sysinstall 的（二进制）升级选项。

更多信息请阅读 `UPGRADE.TXT` 文件。

## 5. 报告问题、提出建议、提交代码

你的建议、错误报告和代码贡献始终受到重视——如果你发现任何问题，请随时报告（如果可以，最好附上修复方案！）。

在具备互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用位于 <http://www.FreeBSD.org/send-pr.html> 的 CGI 脚本。错误报告将由我们忠实的 bugfiler 程序尽职归档，你可以放心，我们会尽力尽快回复所有报告的错误。以这种方式提交的错误也会显示在我们网站的支持部分，因此它们既是有价值的错误报告，也是提醒其他用户注意潜在问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以尝试发送到：

<freebsd-bugs@FreeBSD.org>

请注意，send-pr 本身是一个 shell 脚本，应该很容易移植，甚至到完全不同的系统。我们更希望你使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请尽量确认问题是否已经被修复。

否则，如有任何疑问或技术支持问题，请发送邮件至：

<freebsd-questions@FreeBSD.org>

此外，作为一个志愿者项目，我们总是乐于见到愿意伸出援手的人——我们想要的改进已经远远超出我们自己的处理能力！如需就技术问题联系我们，或提供帮助，请发送邮件至：

<freebsd-hackers@FreeBSD.org>

请注意，这些邮件列表的流量可能**相当**大。如果你的邮件访问较慢或费用较高，且只关注 FreeBSD 的重要事件，你可能会更愿意改订阅：

<freebsd-announce@FreeBSD.org>

任何愿意加入的人都可以自由订阅所有邮件列表。向 <MajorDomo@FreeBSD.org> 发送邮件，并在邮件正文中单独一行写入关键字 `help`。这样你会获得关于加入各种列表、访问归档等更多信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，你可以向 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 凝聚了来自世界各地的数十人乃至数百人的累积工作，他们非常努力地为你带来了这个发行版。有关 FreeBSD 项目工作人员的完整列表，请参阅：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你已加载 doc 发行版：

`file:/usr/share/doc/handbook/staff.html`

特别感谢：

- 列于 <http://www.FreeBSD.org/handbook/donors.html> 的捐赠者
- Justin M. Seger <jseger@FreeBSD.org>，几乎凭一己之力将 Ports 集合转换为 ELF。
- Doug Rabson <dfr@FreeBSD.org> 和 John Birrell <jb@FreeBSD.org>，使 FreeBSD/alpha 成为现实；以及 NetBSD 项目提供的大量间接帮助。
- Peter Wemm <peter@FreeBSD.org>，贡献了新的内核模块系统（Doug Rabson 给予了大量帮助）。
- 以及全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能完成。

我们真诚希望你喜爱这个 FreeBSD 发行版！

**FreeBSD 项目**
