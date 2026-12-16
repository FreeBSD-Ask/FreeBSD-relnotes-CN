# FreeBSD 4.3-RELEASE 发行说明（2001 年 4 月 20 日）

**发行说明**

**FreeBSD 4.3-RELEASE 版**

任何安装失败或崩溃都应通过 send-pr 命令报告（喜欢 Web 界面的用户也可以访问 <http://www.FreeBSD.org/send-pr.html）。>

有关 FreeBSD 以及 4.3-RELEASE 目录布局的信息（尤其是如果你从软盘安装！），请参阅 ABOUT.TXT。安装说明请参阅 INSTALL.TXT 和 HARDWARE.TXT 文件。

目录：

- 1. 自 4.2-RELEASE 以来的新特性
  - 1.1 内核变更
  - 1.2 安全修复
  - 1.3 用户空间变更
- 2. 支持的配置
  - 2.1 磁盘控制器
  - 2.2 以太网卡
  - 2.3 FDDI
  - 2.4 ATM
  - 2.5 其他
- 3. 获取 FreeBSD
  - 3.1 FTP/邮件
  - 3.2 CD-ROM
- 4. 从旧版 FreeBSD 升级
- 5. 报告问题、提出建议、提交代码
- 6. 致谢

## 1. 自 4.2-RELEASE 以来的新特性

### 1.1 内核变更

崩溃转储的写合并（write combining）已实现。当 SCSI 和 IDE 磁盘都禁用了写缓存时，大型内存转储可能需要长达一小时才能完成，此功能在这种情况下很有用。

pccard 驱动程序和 pccardc(8) 现在支持在插入和取出卡时的多种“蜂鸣类型”。

3Ware Escalade 控制器的 twe(4) 驱动程序已更新。

Cisco Aironet 卡的 an(4) 驱动程序现在支持有线等效保密（WEP）加密，可通过 ancontrol(8) 设置。

wi(4) 和 an(4) 驱动程序现在默认为 BSS（基础设施）模式；以前默认为 ad-hoc 模式。

支持 Webgear Aviator 无线网卡的 ray(4) 驱动程序已提交。ray(4) 接口的运行方式可以通过 raycontrol(8) 修改。

新增对 Adaptec FSA 系列 PCI-SCSI RAID 控制器的支持，以 aac(4) 驱动程序的形式提供。

由 ed(4) 驱动程序支持的 Linksys 快速以太网 PCCARD 卡现在需要在其 pccard.conf(5) 配置行中添加标志 0x80000。此标志不是可选的。没有它，这些 Linksys 卡将无法被识别。

ed(4) 驱动程序中一处可能在数据包非常短且 BPF 或桥接处于活动状态时导致内核 panic 的错误已修复。

FFS 中一处可能在超大文件系统上导致超级块损坏的错误已纠正。

ISO-9660 文件系统现在有一个钩子，支持可加载的字符转换例程。sysutils/cd9660_unicode Port 包含一组常用的转换。

已实现新的 NFS 哈希函数（基于 Fowler/Noll/Vo 哈希算法），通过提高 nfsnode 哈希表的效率来改善 NFS 性能。

cs(4) 驱动程序已更新。

bridge(4) 和 dummynet(4) 获得了一些增强和错误修复。

ahc(4) 驱动程序已更新。各项改进包括：改善了与处于“RAID Port”模式的芯片以及安装了 AAA 和 ARO 卡的系统的兼容性，并提升了性能。还修复了一些错误，包括 Ultra2/U160 控制器上罕见的挂起。

cd(4) 驱动程序现在支持写操作。这允许写入 DVD-RAM、PD 及类似被探测为 CD 设备的驱动器。请注意，此变更只影响可随机访问的可写设备，不影响像 CD-R 驱动器那样只能顺序写入的设备，后者由 cdrecord(1) 支持。

“make buildkernel”过程略有变化。它现在从 KERNCONF 变量获取要构建的配置名称（KERNEL 仍然有效，但已弃用）。安装的内核名称可以用 INSTKERNEL 变量更改。NO_KERNELCLEAN 变量阻止清理内核构建目录（现在通过“make clean”而不是“config -r”完成）。

kobj 功能已从 -CURRENT 合并过来，以更好地支持声音驱动程序。

SoundBlaster 8 和 Soundblaster 16 的独立驱动程序现在取代了旧的统一驱动程序。

新增 ESS Maestro-3/Allegro 的驱动程序，但由于许可证限制，它无法编译进内核。要使用此驱动程序，请将以下行添加到 /boot/loader.conf：

```sh
snd_maestro3_load="YES"
```

pcm(4) 驱动程序现在支持 CMedia CMI8338/CMI8738 声音芯片以及 CS4281 声音芯片。

构建声音模块时，现在可以通过“kldload snd”加载所有驱动程序和基础设施。

isp(4) 驱动程序已更新。

ipfilter 已更新至 3.4.16。

ipfw(8) 新增一项功能（“me”），允许在 IP 地址动态变化的接口上进行数据包匹配。

TCP 的延迟 ACK 行为获得了一些错误修复。

TCP 现在支持对 TCP 快速恢复算法的 NewReno 修改。此行为可以通过 net.inet.tcp.newreno sysctl 变量控制。

TCP 现在对初始 SYN 段使用更激进的超时；这使初始连接尝试能更快地被丢弃。

如果返回正确的序列号，ICMP UNREACH_FILTER_PROHIB 消息现在可以 RST 处于 SYN_SENT 状态的 TCP 连接，这由 net.inet.tcp.icmp_may_rst sysctl 控制。

新增 sysctl net.inet.ip.check_interface（默认关闭），它使 IP 验证传入数据包到达的接口是否具有与数据包目的地址匹配的地址。

ata(4) 驱动程序已更新。

为提供更灵活的配置，ata(4) 驱动程序的各种选项现在是引导加载程序可调参数，而不是内核配置时的选项。

ata(4) 驱动程序现在在 Acer Alladin 芯片组上支持 ATA66 和 ATA100 模式。

kqueue(2) 已扩展到设备层，并修复了一些错误。

新增了一些针对 Linux 的信号处理修复，改善了在 Linux 模拟下运行的大量使用信号的程序的兼容性。

ida 磁盘驱动程序现在支持崩溃转储。

mly(4) 驱动程序在排队、并发方面有所改进，并修复了稳定性问题。

VLAN 网络代码中的若干小错误已修复。

Vinum 获得了一些错误修复。

Alpha 架构特有的变更：

- AlphaServer 1000 和 1000A 的机器相关代码中的一处错误已修复；该错误曾导致只有配备 EV4 的 AS1000 和配备 EV5 的 AS1000A 系统能正常工作。
- 已确认 API UP1100 主板可以正确工作。
- 已确认 API CS20 1U 高服务器可以正确工作。
- 新增 AlphaServer 2100A（“Lynx”）支持。
- AlphaServer 4000 和 4100 拒绝从 FreeBSD 安装软盘或安装 CD-ROM 引导。变通方法是将 2.88MB 软盘映像用“dd”写入硬盘并从其引导安装程序。一旦 sysinstall(8) 运行起来，就可以进行正常安装。在 AlphaServer 1200 和 8400 上也观察到了类似问题。
- 对于 AlphaServer 4100，带 PCI 桥接芯片的适配器卡可能引起麻烦。此外，能否从某适配器引导可能受适配器卡在特定 PCI hose 上的位置影响。请使用“send-pr”报告你在这一方面遇到的任何问题。

### 1.2 安全修复

对 Kerberos IV 实现应用了一些与环境变量、可能的缓冲区溢出以及覆盖票据文件相关的修复。

telnet(1) 现在能更好地清理其环境。

procfs(4) 中的若干漏洞已修复（参见安全公告 FreeBSD-SA-00:77）。

ipfw(8) 和 ip6fw(8) 中的一处错误已修复：入站 TCP 段可能被错误地当作“已建立”连接的一部分（参见安全公告 FreeBSD-SA-01:08）。

crontab(8) 中的一处错误已修复，该错误可能允许用户以有效的 crontab(5) 语法读取系统上的任何文件（参见安全公告 FreeBSD-SA-01:09）。

inetd(8) 中的一处漏洞已修复，该漏洞可能允许对 wheel 可访问文件的前 16 字节进行读取访问（参见安全公告 FreeBSD-SA-01:11）。

periodic(8) 中使用不安全临时文件的错误已纠正（参见安全公告 FreeBSD-SA-01:12）。

为修复一处可远程利用的缓冲区溢出，BIND 已更新至 8.2.3（参见安全公告 FreeBSD-SA-01:18）。

OpenSSH 现在有代码可以在检测到 RSA 失败时重新生成服务器密钥，从而防止（而不仅仅是通过连接限制来缓解）可能导致猜测服务器密钥（不是主机密钥）的攻击（参见安全公告 FreeBSD-SA-01:24）。

ICMP 中一处可能让攻击者破坏 TCP 和 UDP“会话”的错误已纠正。

timed(8) 中一处错误已纠正，该错误在收到某些畸形数据包时会使其崩溃（参见安全公告 FreeBSD-SA-01:28）。

rwhod(8) 中一处错误已纠正，该错误在收到某些畸形数据包时会使其崩溃（参见安全公告 FreeBSD-SA-01:29）。

FreeBSD 的 FFS 和 EXT2FS 实现中的一处安全漏洞已修复，该漏洞允许竞态条件，可能使用户未授权访问数据（参见安全公告 FreeBSD-SA-01:30）。

ntpd(8) 中一处可远程利用的漏洞已堵上（参见安全公告 FreeBSD-SA-01:31）。

IPFilter 碎片缓存中的一处安全漏洞已堵上（参见安全公告 FreeBSD-SA-01:32）。

glob(3) 中的缓冲区溢出已堵上，该问题可能导致任意代码在 FTP 服务器上运行。此外，为防止某些形式的 DOS 攻击，glob(3) 现在允许指定其返回的路径名匹配数量上限。ftpd(8) 现在使用了此功能（参见安全公告 FreeBSD-SA-01:33）。

TCP 的初始序列号现在使用从 OpenBSD 获得的算法进行更彻底的随机化。

许多程序的输出格式字符串已得到纠正，以降低漏洞风险。

许多使用临时文件的程序现在以更安全的方式使用它们。

### 1.3 用户空间变更

newfs(1) 现在实现了写合并，这可以使新文件系统的创建快上七倍。

config(8) 中的若干缓冲区溢出已修复。

Binutils 已升级至 2.10.1。

OpenSSL 已升级至 0.9.6。

OpenSSL 现在支持机器相关的汇编优化，由新增的 CPUTYPE/MACHINE_CPU Makefile 变量激活。

file(1) 已纳入 contrib，并以 3.33 版导入。

groff(1) 及其相关实用程序已更新至 FSF 1.16.1 版。

indent(1) 获得了一些新的格式化选项。

得益于一些新的对话框支持函数，sysinstall(8) 现在使用更直观的默认值。

sysinstall(8) 现在在二进制升级期间能正确保留 /etc/mail。

sysinstall(8) 中的默认根分区现在是 100MB。

libdisk 现在可以在安装时配置 i386 的 boot0 引导加载程序。

rm(1) 的 -v 现在会显示被删除文件的完整路径名。

lpr(1)、lpq(1) 和 lpd(8) 获得了一些小的增强。

OpenSSH 已升级至 2.3.0。此版本增加了对 Rijndael 加密算法的支持。

OpenSSH 新增了 Kerberos 兼容性。

OpenSSH 已修改，以更好地抵抗流量分析：要求“非回显”字符仍以空数据包回显，并对发送的口令进行填充，以免暗示口令长度。

syslogd(8) 现在支持“LOG_CONSOLE”设施（默认禁用），可用于记录 /dev/console 的输出。

cdcontrol(1) 现在使用 CDROM 环境变量选择默认设备。

所有软件包和 Port 现在都包含“origin”指令，这使 pkg_version(1) 之类的程序更容易确定某个软件包是从哪个目录构建的。

pkg_info(1) 现在可以接受 -g 标志，用于对照记录的校验和验证已安装的软件包（以检查它在安装后是否被修改过）。当然，如果用于审计目的，此机制的安全性只取决于 /var/db/pkg 的内容。

pkg_create(1) 和 pkg_add(1) 现在可以处理使用 bzip2(1) 压缩的软件包。pkg_add(1) 将使用 PACKAGEROOT 环境变量来确定新软件包的镜像站点。

pkg_info(1) 现在支持对已安装软件包的名称进行通配符匹配。-G 选项禁用此行为，-x 选项则使匹配改用正则表达式而不是 shell 通配符。

新增 pkg_sign(1) 和 pkg_check(1)，用于对二进制软件包文件进行数字签名和验证签名。

新增 pkg_update(1)，这是一个用于更新已安装软件包及其依赖关系的实用程序。

pkg_delete(1) 现在可以对软件包名称进行通配符/正则表达式匹配。此外，它支持用于删除所有软件包的 -a 选项和用于 rm(1) 风格交互式确认的 -i 选项。

pkg_create(1) 现在按依赖顺序而不是命令行指定的顺序记录依赖关系。这改善了“pkg_add -r”的功能。

pkg_version(1) 现在有一个与 Porter 手册相对应的版本号比较例程。它还有一个 -t 选项，用于测试地址比较。

awk 已从 gawk-3.0.4 升级至 gawk-3.0.6。这修复了许多非关键性错误，并包含一些性能调整。

在收到 SIGINFO 信号（通常来自控制终端的 control-T）后不久，fsck(8) 现在会输出一行，指示当前阶段编号以及与当前阶段相关的进度信息。

pwd(1) 现在可以兼作 realpath(1)，后者是一个将路径名解析为其底层物理路径的程序。

gcc(1) 已更新至 2.95.3。

gcc(1) 现在使用统一的 libgcc，而不是为多线程和非多线程程序各用一个。/usr/lib/libgcc_r.a 可以删除。

config(8) 现在能更好地把本应是错误的各类警告转换为带退出码的真正致命错误。这确保“make buildkernel”不会悄悄忽略它们，在没有人工阅读错误的情况下构建出一个假内核。

在 /etc/ssh/sshd_config 中，ConnectionsPerPeriod 参数已弃用，改用 MaxStartups。

find(1) 现在接受 -empty 标志，当文件或目录为空时返回真。

find(1) 现在接受用于不区分大小写匹配的 -iname 和 -ipath 原语，以及用于正则表达式匹配的 -regexp 和 -iregexp 原语。-E 标志现在启用扩展正则表达式。

ldconfig(8) 现在检查目录的所有权和权限以增强安全性；这些检查可以用 -i 标志禁用。

sendmail(8) 及相关实用程序已从 8.11.1 版升级至 8.11.3 版。更多信息请参见 /usr/src/contrib/sendmail/RELEASE_NOTES。

新增 make.conf 选项：SENDMAIL_MC 和 SENDMAIL_ADDITIONAL_MC。更多信息请参见 /etc/defaults/make.conf。

/etc/mail 中的 Makefile 现在支持：新增的 SENDMAIL_MC make.conf 选项；从 .mc 文件构建 .cf 文件的能力；通用的映射重建；重建 aliases 文件；以及停止、启动和重启 sendmail 的能力。

vidcontrol(1) 现在接受 -g 参数，用于在 VESA_800x600 光栅文本模式下选择自定义文本几何尺寸。

新增 rfork_thread(3) 库调用，作为 rfork(2) 的辅助函数。使用此函数应可避免需要实现复杂的栈交换代码。

compat3x 发行版已更新，包含 FreeBSD 3.5.1-RELEASE 中存在的库。

gperf 已更新至 2.7.2。

为赶上基本系统中的大多数其他网络实用程序，lpr(1)、lpd(8)、syslogd(8) 和 logger(1) 现在都支持 IPv6。

当被要求删除多个软件包时，pkg_delete(1) 现在会按依赖顺序而不是命令行指定的顺序尝试删除它们。

burncd(8) 现在支持多会话模式的 -m 选项（现在的默认行为是以单会话方式关闭光盘）。还新增了 -l 选项，用于从文件名获取映像文件列表；可以用“-”作为文件名表示标准输入。

tar(1) 现在支持 TAR_RSH 变量，主要用于启用 ssh(1) 作为传输方式。

make(1) 中的错误已修复，包括空后缀行为异常、对当前目录权限的错误假设以及潜在的缓冲区溢出。

新增的 CPUTYPE make.conf 变量控制在 OpenSSL 等各部分代码中编译处理器特定的优化。

引导时的 syscons 配置已移到与机器无关的 rc.syscons。

login(1) 现在会导出由 PAM 模块设置的环境变量。

ipfstat(8) 现在支持 -t 选项，开启类似 top(1) 的显示。

tftpd(8) 现在接受 -c 和 -C 选项，允许服务器根据连接客户端的 IP 地址执行 chroot(2)。tftp(1) 和 tftpd(8) 现在可以传输大于 65535 块的文件。

从 NetBSD 导入了 lastlogin(1) 实用程序，它会打印每个用户的上次登录时间。

/usr/src/share/examples/BSD_daemon/ 现在包含一个可缩放的 Beastie 图形。

bc 已从 1.04 更新至 1.06。

savecore(8) 现在支持 -k 选项，用于在保存崩溃转储后防止清除它。它还会尽量避免向崩溃转储文件写入大段零，以节省空间和时间。

tcsh 已更新至 6.10 版。

CVS_RSH 变量（由 cvs(1) 使用）的默认值现在是 ssh，而不是 rsh。

disklabel(8) 现在除了扇区外，还支持以千字节、兆字节或吉字节表示的分区大小。

Kerberos IV 已更新至 1.0.5。

Heimdal 已更新至 0.3e。

dump(8) 现在支持沿目录层级继承“nodump”标志。

ISC DHCP 客户端已更新至 2.0pl5。

stty(1) 现在支持“erase2”控制字符，因此“delete”和“backspace”都可以用来擦除字符。

split(1) 现在能够拆分大于 2GB 的文件。

units(1) 获得了一些更新和错误修复。

netstat(1) 现在按地址为每个接口跟踪输入和输出数据包。

netstat(1) 现在有 -W 标志，告诉它不要截断地址，即使地址对所打印的列来说太长。

sockstat(1) 现在有 -c 和 -l 标志，分别用于列出已连接的套接字和正在监听的套接字。

许多手册页在格式标记和内容方面都得到了改进。

“lprm -”现在对远程打印机队列有效。

mergemaster(8) 现在会加载 /etc/mergemaster.rc 文件，还会在需要时提示用户运行推荐的命令（如“newaliases”）。

ftpd(8) 现在支持只读模式的 -r 标志和禁用 EPSV 的 -E 标志。它还包含一些减少信息泄漏的修复，并能够指定编译时的端口范围。

rc(8) 现在有一个用于处理 rc.conf(5) 变量之间依赖关系的框架。

libfetch 用于被动 FTP 检索的默认 TCP 端口范围已更改；这影响 fetch(1) 的行为，后者新增了 -U 选项以恢复旧行为。

portmap(8) 现在接受 -h 选项，用于指示它应绑定到的 IP 地址。此选项可以多次指定，对于多宿主主机通常是必需的。

GNATS 已更新至 3.113。

tail(1) 现在能够处理大于 2GB 的文件。

## 2. 支持的配置

FreeBSD 目前可在种类繁多的基于 ISA、VLB、EISA、MCA 和 PCI 总线的 PC 上运行，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。还提供对通用 IDE 驱动器配置、各种 SCSI 控制器、网络和串行卡的支持。

以下是目前已知可与 FreeBSD 配合使用的所有外围设备列表。其他配置也可能工作，只是我们尚未收到有关确认。

### 2.1 磁盘控制器

IDE

ATA

Adaptec 1535 ISA SCSI 控制器

Adaptec 154x 系列 ISA SCSI 控制器

Adaptec 164x 系列 MCA SCSI 控制器

Adaptec 174x 系列 EISA SCSI 控制器，支持标准和增强模式。

Adaptec 274X/284X/2920C/294x/2950/3940/3950（Narrow/Wide/Twin）系列 EISA/VLB/PCI SCSI 控制器。

Adaptec AIC7850、AIC7860、AIC7880、AIC789x 板载 SCSI 控制器。

Adaptec 1510 系列 ISA SCSI 控制器（不能用于可引导设备）

Adaptec 152x 系列 ISA SCSI 控制器

基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

Adaptec 2100S、2400A、3200S 和 3400S SCSI RAID 控制器。

Adaptec FSA 系列 RAID 控制器：

- Adaptec AAC-2622
- Adaptec AAC-364
- Adaptec AAC-3642
- Dell PERC 2/QC
- Dell PERC 2/Si
- Dell PERC 3/Di
- Dell PERC 3/QC
- Dell PERC 3/Si
- HP NetRAID-4M

AdvanSys SCSI 控制器（所有型号）。

BusLogic MultiMaster 控制器：

［请注意 BusLogic/Mylex“Flashpoint”适配器目前尚不支持］

BusLogic MultiMaster“W”系列主机适配器：

- BT-948、BT-958、BT-958D

BusLogic MultiMaster“C”系列主机适配器：

- BT-946C、BT-956C、BT-956CD、BT-445C、BT-747C、BT-757C、BT-757CD、BT-545C、BT-540CF

BusLogic MultiMaster“S”系列主机适配器：

- BT-445S、BT-747S、BT-747D、BT-757S、BT-757D、BT-545S、BT-542D、BT-742A、BT-542B

BusLogic MultiMaster“A”系列主机适配器：

- BT-742A、BT-542B

真正的 BusLogic MultiMaster 克隆版 AMI FastDisk 控制器也受支持。

Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F 微通道（MCA）总线适配器也受支持。

支持 DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器。

DPT SmartRAID V 和 VI SCSI RAID 控制器：

- PM1554、PM2554、PM2654、PM2865、PM2754、PM3755、PM3757

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器：

- MegaRAID Series 418
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- HP NetRAID-1si
- HP NetRAID-3si
- HP Embedded NetRAID

支持从这些控制器引导。

Mylex DAC960 和 DAC1100 RAID 控制器，固件版本 2.x、3.x、4.x 和 5.x：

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

Mylex PCI to SCSI RAID 控制器，固件版本 6.x：

- AcceleRAID 160
- AcceleRAID 170
- AcceleRAID 352
- eXtremeRAID 2000
- eXtremeRAID 3000

未列出的兼容 Mylex 控制器应该可以工作，但尚未经过验证。

3ware Escalade ATA RAID 控制器。支持 5000、6000 和 7000 系列的所有成员。

SymBios（原 NCR）53C810、53C810a、53C815、53C820、53C825a、53C860、53C875、53C875j、53C885、53C895 和 53C896 PCI SCSI 控制器：

- ASUS SC-200
- Data Technology DTC3130（所有变体）
- Diamond FirePort（所有型号）
- NCR 卡（所有型号）
- Symbios 卡（所有型号）
- Tekram DC390W、390U 和 390F
- Tyan S1365

基于 NCR 53C500 的 PC-Card SCSI 主机适配器：

- IO DATA PCSC-DV
- KME KXLC002（TAXAN ICD-400PN 等）、KXLC004
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110、MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530、REX-5572（仅作为 SCSI 使用）

基于 TMC 18C30、18C50 的 ISA/PC-Card SCSI 主机适配器：

- Future Domain SCSI2GO
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- Melco IFC-SC
- RATOC REX-5536、REX-5536AM、REX-5536M、REX-9836A

Qlogic 控制器及其变体：

- Qlogic 1020、1040 SCSI 和 Ultra SCSI 主机适配器
- Qlogic 1240 双 Ultra SCSI 控制器
- Qlogic 1080 Ultra2 LVD 和 1280 双 Ultra2 LVD 控制器
- Qlogic 12160 Ultra3 LVD 控制器
- Qlogic 2100 和 Qlogic 2200 光纤通道 SCSI 控制器
- Performance Technology SBS440 ISP1000 变体
- Performance Technology SBS450 ISP1040 变体
- Performance Technology SBS470 ISP2100 变体
- Antares Microsystems P-0033 ISP2100 变体

DTC 3290 EISA SCSI 控制器，工作于 1542 仿真模式。

基于 Workbit Ninja SCSI-3 的 PC-Card SCSI 主机适配器：

- Alpha-Data AD-PCS201
- IO DATA CBSC16

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括硬盘、光盘、磁带机（包括 DAT 和 8mm Exabyte）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动程序以只读方式访问。WORM/CD-R/CD-RW 写入支持由 cdrecord 提供，它位于 Ports 树中。

目前支持以下 CD-ROM 类型系统：

- （cd）SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- （matcd）Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- （scd）Sony 专有接口（所有型号）
- （acd）ATAPI IDE 接口

以下驱动程序在旧的 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不受支持：

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。
- UltraStor 14F、24F 和 34F SCSI 控制器。
- Seagate ST01/02 SCSI 控制器。
- Future Domain 8xx/950 系列 SCSI 控制器。
- WD7000 SCSI 控制器。
- ［注：目前正在努力将 UltraStor 驱动程序移植到新的 CAM SCSI 框架，但无法估计何时完成或能否完成。］

不再维护的驱动程序，它们对你的硬件可能可用也可能不可用：

- （mcd）Mitsumi 专有 CD-ROM 接口（所有型号）

### 2.2 以太网卡

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器，包括：

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

Allied-Telesis AT1700 和 RE2000 卡

基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网 NIC，包括：

- 3Com 3c985-SX（Tigon 1 和 2）
- Alteon AceNIC 1000baseSX（Tigon 1 和 2）
- Alteon AceNIC 1000baseT（Tigon 2）
- DEC/Compaq EtherWORKS 1000
- Farallon PN9000SX
- NEC 千兆以太网
- Netgear GA620（Tigon 2）
- Netgear GA620T（Tigon 2，1000baseT）
- Silicon Graphics 千兆以太网

AMD PCnet/PCI（79c970 & 53c974 或 79c974）

AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO、PCnet/Home 和 HomePNA。

SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的克隆版。SMC Elite Ultra。SMC Etherpower II。

RealTek 8129/8139 快速以太网 NIC，包括：

- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Genius GF100TXR（RTL8139）
- NDC Communications NE100TX-E
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- Netronix Inc. EA-1210 NetEther 10/100
- KTX-9130TX 10/100 快速以太网
- Accton“Cheetah”EN1207D（MPX 5030/5038；RealTek 8139 克隆版）
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网 NIC，包括：

- LinkSys EtherFast LNE100TX
- NetGear FA310-TX Rev. D1
- Matrox FastNIC 10/100
- Kingston KNE110TX

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网 NIC：

- Accton EN1217（98715A）
- Adico AE310TX（98715A）
- Compex RL100-TX
- CNet Pro120A（98713 或 98713A）
- CNet Pro120B（98715）
- NDC Communications SFA100A（98713A）
- SVEC PN102TX（98713）

Macronix/Lite-On PNIC II LC82C115 快速以太网 NIC，包括：

- LinkSys EtherFast LNE100TX 第 2 版

Winbond W89C840F 快速以太网 NIC，包括：

- Trendware TE100-PCIE

VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网 NIC，包括：

- Hawking Technologies PN102TX
- D-Link DFE-530TX
- AOpen/Acer ALN-320

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网 NIC

Sundance Technologies ST201 PCI 快速以太网 NIC，包括：

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡，包括：

- SK-9841 1000baseLX 单模光纤，单端口
- SK-9842 1000baseSX 多模光纤，单端口
- SK-9843 1000baseLX 单模光纤，双端口
- SK-9844 1000baseSX 多模光纤，双端口

Texas Instruments ThunderLAN PCI NIC，包括：

- Compaq Netelligent 10、10/100、10/100 Proliant、10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP、10 T PCI UTP/Coax、10/100 TX UTP
- Compaq NetFlex 3P、3P Integrated、3P w/ BNC
- Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX 多功能

ADMtek Inc. 基于 AL981 的 PCI 快速以太网 NIC

ADMtek Inc. 基于 AN985 的 PCI 快速以太网 NIC

ADMtek Inc. 基于 AN986 的 USB 以太网 NIC，包括：

- LinkSys USB100TX
- Billionton USB100
- Melco Inc. LUA-TX
- D-Link DSB-650TX
- SMC 2202USB

基于 CATC USB-EL1210A 的 USB 以太网 NIC，包括：

- CATC Netmate
- CATC Netmate II
- Belkin F5U111

基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网 NIC，包括：

- LinkSys USB10T
- Entrega NET-USB-E45
- Peracom USB 以太网适配器
- 3Com 3c19250
- ADS Technologies USB-10BT
- ATen UC10T
- Netgear EA101
- D-Link DSB-650
- SMC 2102USB
- SMC 2104USB
- Corega USB-T

ASIX Electronics AX88140A PCI NIC，包括：

- Alfa Inc. GFC2204
- CNet Pro110B

基于 DEC DC21040、DC21041 或 DC21140 的 NIC（SMC Etherpower 8432T、DE245 等）

基于 DEC/Intel 21143 的快速以太网 NIC，包括：

- DEC DE500-BA
- Compaq Presario 7900 系列内置以太网
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网

Davicom DM9100 和 DM9102 PCI 快速以太网 NIC，包括：

- Jaton Corporation XpressNet

Fujitsu MB86960A/MB86965A，包括：

- CONTEC C-NET(PC)C Ethernet
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182、FMV-J182A、MBH10302、MBH10303 以太网 PCMCIA
- Fujitsu Towa LA501 Ethernet
- HITACHI HT-4840-11
- NextCom J Link NC5310
- RATOC REX-5588、REX-9822、REX-4886、REX-R280
- TDK LAK-CD021、LAK-CD021A、LAK-CD021BX

HP PC Lan+ 卡（型号：27247B 和 27252A）。

Intel EtherExpress 16

Intel EtherExpress Pro/10

Intel EtherExpress Pro/100B PCI 快速以太网

Intel InBusiness 10/100 PCI 网络适配器

Intel PRO/100+ Management 适配器

Isolan AT 4141-0（16 位）

Isolink 4110（8 位）

Novell NE1000、NE2000 和 NE2100 以太网接口。

模拟 NE2000 的 PCI 网卡：RealTek 8029、NetVin 5000、Winbond W89C940、Surecom NE-34、VIA VT86C926。

3Com 3C501 卡

3Com 3C503 Etherlink II

3Com 3c505 Etherlink/+

3Com 3C507 Etherlink 16/TP

3Com 3C509、3C529（MCA）、3C579、3C589/589B/589C/589D/589E/XE589ET/574TX/574B（PC-card/PCMCIA）、3C590/592/595/900/905/905B/905C PCI、3C556/556B MiniPCI，以及 EISA（Fast）Etherlink III /（Fast）Etherlink XL

3Com 3c980/3c980B Fast Etherlink XL 服务器适配器

3Com 3cSOHO100-TX OfficeConnect 适配器

基于 Crystal Semiconductor CS89x0 的 NIC，包括：

- IBM Etherjet ISA

NE2000 兼容 PC-Card（PCMCIA）以太网/快速以太网卡，包括：

- AR-P500 以太网卡
- Accton EN2212/EN2216/UE2216（OEM）
- Allied Telesis CentreCOM LA100-PCM_V2
- AmbiCom 10BaseT 卡
- BayNetworks NETGEAR FA410TXC 快速以太网
- CNet BC40 适配器
- COREGA Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD
- Compex Net-A 适配器
- CyQ've ELA-010
- D-Link DE-650/660
- Danpex EN-6200P2
- ELECOM Laneed LD-CDL/TX
- IO DATA PCLA/TE、PCET/TX、PCET/TX-R
- IBM Creditcard Ethernet I/II
- IC-CARD 以太网卡/IC-CARD+ 以太网卡
- Linksys EC2T/PCMPC100、EtherFast 10/100 PC Card（PCMPC100、V2、V3）
- Melco LPC-T/LPC2-T/LPC2-TX/LPC3-TX/LPC3-CLX
- NDC Ethernet Instant-Link
- National Semiconductor InfoMover NE4100
- Network Everywhere Ethernet 10BaseT PC Card
- Planex FNW-3600-T
- Socket LP-E
- Surecom EtherPerfect EP-427
- TDK LAK-CD031、Grey Cell GCS2000 以太网卡
- Telecom Device SuperSocket RE450T

Megahertz X-Jack 以太网 PC-Card CC-10BT

Xircom CreditCard 适配器（16 位）及同类产品

- Accton EN2226/Fast EtherCard（16 位版本）
- Compaq Netelligent 10/100 PC Card
- Intel EtherExpress PRO/100 Mobile Adapter（16 位版本）
- Xircom 10/100 Network PC Card 适配器
- Xircom Realport 卡 + 调制解调器（以太网部分）
- Xircom CreditCard Ethernet 10/100
- Xircom CreditCard 10Base-T“CreditCard Ethernet Adaptor IIps”（PS-CE2-10）
- Xircom CreditCard Ethernet 10/100 + 调制解调器（以太网部分）

National Semiconductor DP8393X（SONIC）以太网卡

- NEC PC-9801-83、-84、-103 和 -104
- NEC PC-9801N-25 和 -J02R

### 2.3 FDDI

DEC FDDI（DEFPA/DEFEA）NIC

### 2.4 ATM

- ATM 主机接口
  - FORE Systems, Inc. PCA-200E ATM PCI 适配器
  - Efficient Networks, Inc. ENI-155p ATM PCI 适配器
- ATM 信令协议
  - ATM Forum UNI 3.1 信令协议
  - ATM Forum UNI 3.0 信令协议
  - ATM Forum ILMI 地址注册
  - FORE Systems 专有的 SPANS 信令协议
  - 永久虚拟通道（PVC）
- IETF“Classical IP and ARP over ATM”模型
  - RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
  - RFC 1577，“Classical IP and ARP over ATM”
  - RFC 1626，“Default IP MTU for use over ATM AAL5”
  - RFC 1755，“ATM Signaling Support for IP over ATM”
  - RFC 2225，“Classical IP and ARP over ATM”
  - RFC 2334，“Server Cache Synchronization Protocol (SCSP)”
  - Internet Draft draft-ietf-ion-scsp-atmarp-00.txt，“A Distributed ATMARP Service Using SCSP”
- ATM 套接字接口

### 2.5 其他

使用共享 IRQ 的 AST 4 端口串行卡。

使用共享 IRQ 的 ARNET 8 端口串行卡。

ARNET（现为 Digiboard）Sync 570/i 高速串行。

Boca BB1004 4 端口串行卡（不支持调制解调器）

Boca IOAT66 6 端口串行卡（支持调制解调器）

Boca BB1008 8 端口串行卡（不支持调制解调器）

Boca BB2016 16 端口串行卡（支持调制解调器）

Comtrol Rocketport 卡。

Cyclades Cyclom-y 串行板。

使用共享 IRQ 的 STB 4 端口卡。

SDL Communications Riscom/8 串行板。

SDL Communications RISCom/N2 和 N2pci 高速同步串行板。

Stallion 多端口串行板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

Specialix SI/XIO/SX ISA、EISA 和 PCI 串行扩展卡/模块。

Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。（snd 驱动程序）

Advance Asound 100、110 和 Logic ALS120

C-Media CMI-8x38

Crystal Semiconductor CS461x/462x/428x

Crystal Semiconductor CS4281

ENSONIQ AudioPCI ES1370/1371

ESS ES1868、ES1869、ES1879 和 ES1888

ESS Maestro-1、Maestro-2 和 Maestro-2E

ESS Maestro-3/Allegro

ForteMedia fm801

Gravis UltraSound MAX/PnP

MSS/WSS 兼容 DSP

NeoMagic 256AV/ZX

OPTi 931/82C931

SoundBlaster、Soundblaster Pro、Soundblaster AWE-32、Soundblaster AWE-64

Trident 4DWave DX/NX

VIA Technologies VT82C686A

Yamaha DS1 和 DS1e

（newpcm 驱动程序）

Connectix QuickCam

Matrox Meteor Video 帧采集卡

Creative Labs Video Spigot 帧采集卡

Cortex1 帧采集卡

Hauppauge Wincast/TV 板卡（PCI）

STB TV PCI

Intel Smart Video Recorder III

各种基于 Brooktree Bt848 / Bt878 芯片的帧采集卡。

HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。

PS/2 鼠标

标准 PC 游戏杆

X-10 电源控制器

GPIB 和 Transputer 驱动程序。

Genius 和 Mustek 手持扫描仪。

基于 Xilinx XC6200 的可重构硬件卡，兼容 Virtual Computers（www.vcc.com）的 HOT1

支持 Dave Mills 实验性的 Loran-C 接收器。

Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA 和 ISA 标准速率（2Mbps）及 turbo 速率（6Mbps）无线网络适配器及同类产品

- 3COM 3crwe737A AirConnect 无线局域网 PC 卡
- Cabletron RoamAbout 802.11 DS
- Compaq WL100
- Corega KK 无线局域网 PCC-11、PCCA-11
- Laneed 无线卡
- ELECOM Air@Hawk/LD-WL11/PCC
- Farallon Skyline 11Mbps 无线
- ICOM SL-1100
- Intel PRO/Wireless 2011 局域网 PC 卡
- IO Data WN-B11/PCM
- Melco Airconnect WLI-PCM-L11
- NCR WaveLAN/IEEE 802.11
- NEC 无线卡 CMZ-RT-WP、PC-WL/11C、PK-WL001
- PLANEX GeoWave/GW-NS110
- TDK LAK-CD011WL

注意：这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备都由同一驱动程序支持。

Aironet 4500/4800 系列 802.11 无线适配器。PCMCIA、PCI 和 ISA 适配器均受支持。

Cisco Systems Aironet 340 系列（包括 340、341 和 342 型号）11Mbps 802.11 无线 NIC

Webgear Aviator 2.4GHz 无线适配器。

Toshiba Mobile HDD MEHDD20A（Type II）

Panasonic Flash ATA BN-040ABP3

Hewlett Packard M820e（CD 刻录机）

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1 FTP/邮件

你可以从 `ftp.FreeBSD.org`（FreeBSD 官方发行站点）通过 FTP 获取 FreeBSD 及其任意或全部可选软件包。

有关镜像 FreeBSD 软件的其他位置，请参见 MIRROR.SITES 文件。请从（网络意义上）离你最近的站点 FTP 下载发行版。我们永远欢迎更多镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

如果你无法访问互联网，只能依靠电子邮件，那么你仍然可以通过向 `ftpmail@ftpmail.vix.com` 发送邮件来获取文件——在邮件正文中写上关键字“help”，即可获得有关如何使用此机制获取文件的更多信息。但请注意，这最终会通过邮件传送*数十兆字节*的数据，只应作为绝对的最后手段使用！

### 3.2 CD-ROM

FreeBSD 4.x-RELEASE 的 CD 可从以下地址订购：

```sh
        BSDi / Walnut Creek CDROM
        4041 Pike Lane, Suite D
        Concord CA  94520
        USA
        +1-800-786-9907, +1-925-674-0783, +1-925-674-0821 (FAX)
```

或通过互联网从 <orders@cdrom.com> 或 <http://www.cdrom.com> 订购。其当前目录可以通过 FTP 从以下地址获取：

```sh
        ftp://ftp.cdrom.com/cdrom/catalog
```

每张 -RELEASE CD 的价格为 39.95 美元，附带 FreeBSD 订阅则为 24.95 美元。FreeBSD SNAPshot CD 在有货时为 39.95 美元，附带 FreeBSD-SNAP 订阅则为 14.95 美元（-RELEASE 和 -SNAP 订阅完全独立）。订阅后，你会在新版本发布时自动收到更新。每张光盘发货时将从你的信用卡扣款，你可以随时取消订阅，无需承担进一步义务。

运费（按订单而非按光盘计算）在美国、加拿大或墨西哥为 5 美元，海外为 9.00 美元。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款。加利福尼亚州居民请加 8.25% 销售税。

如果你因任何原因不满意，CD 附有无条件退货政策。

## 4. 从旧版 FreeBSD 升级

如果你要从先前版本的 FreeBSD 升级，最可能是 3.0，那么根据你选择的升级方式，可能会有一些问题影响你。升级 FreeBSD 发行版有两种常用的方法：

- 通过 /usr/src 使用源代码
- 使用 sysinstall 的（二进制）升级选项。

请阅读 UPGRADE.TXT 文件以获取更多信息，最好在开始升级之前阅读。

## 5. 报告问题、提出建议、提交代码。

你的建议、错误报告和代码贡献始终受到重视——请不要犹豫，报告你发现的任何问题（如果可以，最好附上修复方案！）。

从能收发互联网邮件的机器提交错误报告的首选方法是使用 send-pr 命令，或使用 <http://www.FreeBSD.org/send-pr.html> 上的 CGI 脚本。错误报告将由我们忠实的 bugfiler 程序尽职地归档，你可以放心，我们会尽力尽快回应所有报告的错误。以这种方式归档的错误也会显示在我们网站的 support 部分，因此它们既是有价值的错误报告，也是对其他用户关于需要注意的潜在问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以尝试发送到：

```sh
                freebsd-bugs@FreeBSD.org
```

请注意，send-pr 本身是一个 shell 脚本，很容易迁移到完全不同的系统上。我们非常希望你能使用此接口，因为它便于跟踪问题报告。不过，在提交之前，请先确认该问题是否可能已经被修复。

否则，如有任何问题或技术支持事宜，请发送邮件至：

```sh
                freebsd-questions@FreeBSD.org
```

如果你在跟踪 -stable 的开发工作，你肯定应该加入 -stable 邮件列表，以便及时了解可能影响你使用和维护系统方式的近期进展和变更：

```sh
        freebsd-stable@FreeBSD.org
```

此外，作为一项志愿者工作，我们总是乐意有更多人愿意帮忙——现有的期望改进已经远远超出我们独自能处理的数量！如需就技术事项联系我们或提供帮助，请发送邮件至：

```sh
                freebsd-hackers@FreeBSD.org
```

请注意，这些邮件列表的流量可能*相当*大，如果你的邮件访问又慢又贵，并且只对跟踪重要的 FreeBSD 事件感兴趣，你可能会更愿意订阅：

```sh
                freebsd-announce@FreeBSD.org
```

所有邮件列表都允许任何愿意的人自由加入。请向 <MajorDomo@FreeBSD.org> 发送邮件，并在邮件正文某一行的行首写上关键字 `help`。这会给你提供有关加入各个列表、访问存档等的更多信息。还有许多针对此处未提及的特殊兴趣小组的邮件列表，所以请发邮件给 majordomo 询问它们！

## 6. 致谢

FreeBSD 代表着全世界成百上千（甚至可能上万）个人累积的工作成果，他们非常努力地为你带来这个发行版。FreeBSD 项目全体人员的完整名单请参见：

```sh
        http://www.FreeBSD.org/handbook/staff.html
```

或者，如果你已加载 doc 发行版：

```sh
        file:/usr/share/doc/handbook/staff.html
```

还要特别感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能实现。

The FreeBSD Project

[发行版主页](https://www.freebsd.org/releases/)
