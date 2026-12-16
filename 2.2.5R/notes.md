# FreeBSD 2.2.5-RELEASE 发行说明（1997 年 10 月）

**发行说明**

**FreeBSD 2.2.5-RELEASE**

- 有关发行目录布局的信息，请参见文件 **ABOUT.TXT**。如果你从软盘安装，尤其重要的是*阅读这一部分*！

- 同样重要的是检查文件 **ERRATA.TXT**，了解此版本的最新问题。该文件包含有关重要错误、安全问题或其他管理员应当注意的类似问题的最新信息。

- 有关安装说明，请参见文件 **INSTALL.TXT** 和 **HARDWARE.TXT**。

有关 RELENG_2_2 分支（目前正朝 2.2.6 版本推进）的最新发行版，请从以下位置安装：

```sh
ftp://releng22.FreeBSD.org/pub/FreeBSD/
```

或者，如需最新的 3.0-current（HEAD 分支）快照发行版，请从以下位置安装：

```sh
ftp://current.FreeBSD.org/pub/FreeBSD
```

## 1. 自 2.2.2 以来的新内容

- 更好地支持 Cyrix 和 AMD 处理器。

- **/usr/src/Makefile** 中的 `world` 目标经过改进，更加独立于主机系统，从而可以更轻松地从非常旧的系统通过源代码进行引导。

- 对文档进行了大量修复。

- 根据 CERT 和其他计算机安全组织的报告，进行了大量安全增强。

- 安装程序得到进一步更新和修复，一些存在多年的疑难问题终于在 2.2.5 中消除。

- BIND 和 sendmail 等重要子系统得到更新。

- 支持以太网介质选择。`ifconfig` 新增的 `media` 标志取代了更为晦涩的 `link` 标志用法，允许按名称选择多端口以太网卡上的特定接口（详情请参阅 `man ifconfig`）。

- AHC（Adaptec 394x/294X）驱动程序和 AIC7xxx 汇编器得到显著改进。

- 串行引导代码和 GDB 远程支持得到增强。

- 为 CMD640 芯片组提供变通方案（请参见 **/sys/i386/conf/LINT**）。

- 现在支持更新的 3Com 3c589D PCMCIA 卡。

- 新增 VGA 库（**/usr/src/lib/libvgl**），用于在 syscons tty 上进行简单的 VGA 图形显示（有点类似 Linux 的 libSVGA）。

- 现在可以通过 **printcap(5)** 功能指定 `lpd` 及相关程序的 TCP 连接超时，避免在拥有大量网络打印服务器的环境中挂起过久。

- 用户模式 `ppp` 引入了来自 3.0-current 的多项修复和增强。由于以下部分变更可能会打乱人们当前的配置，值得重新阅读手册页：

  - `set debug` 命令现在改为 `set log`。
  - LCP 日志拆分为 LCP、IPCP 和 CCP 日志，因此任何 `set log LCP` 行都需要改为 `set log LCP IPCP CCP`，才能看到与以前相同的输出。
  - `ppp` 现在使用 `syslogd` 写入日志文件。
  - `ppp` 现在默认将 LQR 设为禁用，并将 openmode 设为 active。
  - `ppp` 现在以 `network` 组安装，模式为 4550。你必须把 69 组（network）加入 **/etc/group**。如果你希望允许用户运行 `ppp -direct ...`，必须让他们成为 `network` 组成员来启用该权限。客户端 `ppp` 现在要求用户 ID 为 0。

完整细节请参阅 **ppp(8)** 手册页和手册中的相关章节。

## 2. 支持的配置

FreeBSD 当前可在多种基于 ISA、VLB、EISA 和 PCI 总线的 PC 上运行，范围从 386sx 到 Pentium 级机器（不过不推荐 386sx）。同时支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网络卡和串行卡。

以下列出当前已知可与 FreeBSD 配合工作的所有外设。其他配置也可能正常工作，只是我们尚未收到相关确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器（标准模式和增强模式）
- Adaptec 274X/284X/2940/3940（Narrow/Wide/Twin）系列 ISA/EISA/PCI SCSI 控制器
- Adaptec AIC7850 板载 SCSI 控制器

对以下控制器的支持较弱：

- Adaptec 1510 系列 ISA SCSI 控制器（不能用于可引导设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡

**注意：**你不能从 SoundBlaster 卡引导，因为它们没有板载 BIOS，而板载 BIOS 是将引导设备映射到系统 BIOS I/O 向量所必需的。不过，这些卡完全可以用于外部磁带、CD-ROM 等设备。对于任何没有引导 ROM 的基于 AIC-6x60 的卡也是如此。有些系统确实带有引导 ROM，通常会在系统首次开机或重置时显示某种信息；在这种情况下，你也*可以*从这些卡引导。详情请查阅你的系统或板卡文档。

- Buslogic 545S 和 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器
- Buslogic 946c PCI SCSI 控制器
- Buslogic 956c PCI SCSI 控制器

- SymBios（原 NCR）53C810、53C825、53c860 和 53c875 PCI SCSI 控制器：

  - ASUS SC-200
  - Data Technology DTC3130（所有变体）
  - NCR 卡（所有）
  - Symbios 卡（所有）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- Tekram DC390 和 DC390T 控制器（可能还包括其他基于 AMD 53c974 的卡）。

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

- DTC 3290 EISA SCSI 控制器（1542 模拟模式）。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

- WD7000 SCSI 控制器。

FreeBSD 2.2.5 将附带外部贡献的驱动程序，用于 Future Domain 36C20 / Adaptec AHA2920 控制器。该驱动程序（尚）未得到完全支持，但基本可用。请查看 CD-ROM 的 **/xperimnt** 部分。

对于所有受支持的 SCSI 控制器，均提供对 SCSI-I 和 SCSI-II 外设的完整支持，包括磁盘、磁带驱动器（包括 DAT 和 8mm Exabyte）以及 CD-ROM 驱动器。

目前支持以下 CD-ROM 类型：

- `(cd)`：SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- `(mcd)`：Mitsumi 专有接口（所有型号，驱动程序相当陈旧）
- `(matcd)`：Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- `(scd)`：Sony 专有接口（所有型号）
- `(wcd)`：ATAPI IDE 接口。

### 2.2. 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡
- AMD PCnet/PCI（79c970 和 53c974 或 79c974）
- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容卡。SMC Elite Ultra 也受支持。
- DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）
- DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的网卡（SMC Etherpower 8432T、DE245 等）
- DEC FDDI（DEFPA/DEFEA）网卡
- Fujitsu MB86960A/MB86965A
- HP PC Lan+ 卡（型号：27247B 和 27252A）。
- Intel EtherExpress（由于驱动程序不稳定，不推荐使用）
- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/100B PCI 快速以太网
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- Novell NE1000、NE2000 和 NE2100 以太网接口。
- 3Com 3C501 卡
- 3Com 3C503 Etherlink II
- 3Com 3c505 Etherlink/+
- 3Com 3C507 Etherlink 16/TP
- 3Com 3C509、3C579、3C589（PCMCIA）、3C590/592/595/900/905 PCI 和 EISA（Fast）Etherlink III /（Fast）Etherlink XL
- Toshiba 以太网卡
- IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前**不**支持任何令牌环卡，因为我们仍在等待有人捐赠其中某款卡的驱动程序。有人愿意吗？

### 2.3. 其他硬件

- 使用共享 IRQ 的 AST 4 端口串行卡。
- 使用共享 IRQ 的 ARNET 8 端口串行卡。
- ARNET（现为 Digiboard）Sync 570/i 高速串行卡。
- Boca BB1004 4 端口串行卡（不支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（不支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）
- Cyclades Cyclom-y 串行板。
- 使用共享 IRQ 的 STB 4 端口卡。
- SDL Communications Riscom/8 串行板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串行板。
- Stallion 多端口串行板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。
- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。
- Connectix QuickCam
- Matrox Meteor 视频帧采集卡
- Creative Labs Video Spigot 帧采集卡
- Cortex1 帧采集卡
- 各种基于 Brooktree Bt848 芯片的帧采集卡。
- HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。
- PS/2 鼠标
- 标准 PC 游戏杆
- X-10 电源控制器
- GPIB 和 Transputer 驱动程序。
- Genius 和 Mustek 手持扫描仪。
- 软盘磁带驱动器（仅限一些相当旧的型号，驱动程序相当陈旧）

FreeBSD 当前**不**支持 IBM 的微通道（MCA）总线。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从官方 FreeBSD 发行站点 `ftp.FreeBSD.org` 通过 FTP 获取 FreeBSD 及其任意或全部可选软件包。

有关镜像 FreeBSD 软件的其他位置，请参见文件 **MIRROR.SITES**。请从（从网络角度）距离你最近的站点通过 FTP 下载发行版。我们始终欢迎更多镜像站点！如果你希望成为官方镜像站点，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org) 了解详情。

如果你无法访问互联网，只能依靠电子邮件，仍可通过向 `ftpmail@ftpmail.vix.com` 发送邮件来获取文件：在邮件中写入关键字“help”，即可获得有关如何使用此机制获取文件的更多信息。但请注意，这样做会通过邮件传送多达*数十 MB* 的数据，只应作为绝对的最后手段使用！

### 3.2. CD-ROM

可通过 CD-ROM 向以下地址订购 FreeBSD 2.2.5-RELEASE 和 3.0-SNAPSHOT CD：

```sh
Walnut Creek CDROM
4041 Pike Lane, Suite D
Concord CA  94520
1-800-786-9907, +1-510-674-0783, +1-510-674-0821 (fax)
```

也可通过互联网从 [orders@cdrom.com](mailto:orders@cdrom.com) 或 [http://www.cdrom.com](http://www.cdrom.com) 订购。当前目录可通过 FTP 从以下地址获取：

```sh
ftp://ftp.cdrom.com/cdrom/catalog
```

每张 `-RELEASE` CD 的价格为 39.95 美元，若订阅 FreeBSD 则为 24.95 美元。FreeBSD 3.0-SNAP CD 的价格为 29.95 美元，若订阅 FreeBSD-SNAP 则为 14.95 美元（`-RELEASE` 与 `-SNAP` 订阅完全独立）。订阅后，你会在更新发布时自动收到。每张光盘发货时将从你的信用卡扣款，你可以随时取消订阅，无需承担进一步义务。

运费（按订单而非按光盘计）在美国、加拿大或墨西哥为 5 美元，海外为 9 美元。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，CD 享有无条件退货政策。

## 4. 报告问题、提出建议、提交代码

我们始终重视你的建议、错误报告和代码贡献。请随时报告你发现的任何问题（如果可以，最好附带修复）！

在具备互联网邮件连接的机器上，提交错误报告的首选方法是使用 `send-pr` 命令，或使用 [http://www.FreeBSD.org/send-pr.html](http://www.FreeBSD.org/send-pr.html) 处的 CGI 脚本。我们忠实的 bugfiler 程序会认真归档错误报告，你可以放心，我们会尽最大努力尽快响应所有报告的错误。以这种方式提交的错误也会显示在我们网站的支持部分，因此它们既是错误报告，也是提醒其他用户留意潜在问题的“路标”。

如果由于某种原因你无法使用 `send-pr` 命令提交错误报告，可以尝试将其发送至：

```sh
freebsd-bugs@FreeBSD.org
```

请注意，`send-pr` 本身是一个 shell 脚本，即使迁移到完全不同的系统也应当很容易。我们更希望你使用此接口，因为它便于跟踪问题报告。不过，在提交之前，请尽量确认该问题是否可能已经修复。

否则，如有任何问题或建议，请发送邮件至：

```sh
freebsd-questions@FreeBSD.org
```

此外，作为一个志愿者项目，我们始终欢迎愿意帮忙的额外人手。我们期望的增强功能远远超过我们自身能够管理的数量！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

```sh
freebsd-hackers@FreeBSD.org
```

请注意，这些邮件列表的流量可能*相当大*。如果你的邮件访问较慢或费用较高，并且只想跟进重要的 FreeBSD 事件，订阅以下列表可能更合适：

```sh
freebsd-announce@FreeBSD.org
```

除 freebsd-bugs 组外，任何有意加入的人都可以自由加入其他各组。请向 [MajorDomo@FreeBSD.org](mailto:MajorDomo@FreeBSD.org) 发送邮件，并在邮件正文中单独一行写入关键字 `help`。你将会收到有关加入各种列表、访问存档等更多信息。还有一些面向特殊兴趣小组的邮件列表未在此提及，你可以向 majordomo 发送邮件询问它们！

## 5. 致谢

FreeBSD 凝聚了世界各地数十甚至数百人的累积工作，他们为给你带来这个版本付出了艰辛努力。完整的 FreeBSD 项目工作人员名单请参见：

```sh
http://www.FreeBSD.org/handbook/staff.html
```

或者，如果你加载了文档分发包：

```sh
file:/usr/share/doc/handbook/staff.html
```

其他 FreeBSD 帮助者和 Beta 测试人员：

```sh
Coranth Gryphon            Dave Rivers
Kaleb S. Keithley          Terry Lambert
David Dawes                Don Lewis
```

特别感谢：

- Walnut Creek CDROM：没有他们的帮助（以及持续支持），这个版本根本无法发布。
- Dermot McDonnell：捐赠 Toshiba XM3401B CD-ROM 驱动器。
- Chuck Robey：捐赠软盘磁带流设备用于测试。
- Larry Altneu 和 Wilko Bulte：提供 Wangtek 和 Archive QIC-02 磁带驱动器，用于测试和驱动程序开发。
- 蒙大拿州立大学的每一位成员：感谢他们最初的支持。
- 以及遍布全球的成千上万 FreeBSD 用户和测试人员：没有他们，这个版本根本不可能发布。

我们真诚希望你喜爱这个 FreeBSD 版本！

**FreeBSD 项目**

[发行版主页](https://www.freebsd.org/releases/)
