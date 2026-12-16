# FreeBSD 5.2-RELEASE pc98 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#INTRO)
- [2 支持的系统](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#SUPPORT-SYS)
- [3 支持的设备](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN34)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN755)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN765)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN784)
  - [3.6 其他网络](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN810)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN833)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN897)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN1070)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN1192)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN1420)
  - [3.15 其他](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#AEN1438)

## 1 引言

本文档包含 FreeBSD 5.2-RELEASE 在 NEC PC-98x1 硬件平台（也称为 FreeBSD/pc98 5.2-RELEASE）上的硬件兼容说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核定制说明。

> **注意：** 本文档包含特定于 NEC PC-98x1 硬件平台的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的系统

NEC PC-9801/9821 系列，配备几乎所有兼容 i386 的处理器，包括 80386、80486、Pentium、Pentium Pro、Pentium II 及其变体。AMD、Cyrix、IBM 和 IDT 的所有兼容 i386 的处理器也受支持。

NEC FC-9801/9821 系列和 NEC SV-98 系列（两者都与 PC-9801/9821 系列兼容）应该受支持。

与 NEC PC-9801 系列兼容的 EPSON PC-386/486/586 系列受支持。

不支持高分辨率模式。NEC PC-98XA/XL/RL/XL^2 和 NEC PC-H98 系列仅在普通（兼容 PC-9801）模式下受支持。

虽然有一些多处理器系统（如 Rs20/B20），但尚不支持 FreeBSD 的 SMP 相关特性。

支持 PC-9801/9821 标准总线（称为 C-Bus）、PC-9801NOTE 扩展总线（110 针）和 PCI 总线。不支持新的扩展标准架构（NESA）总线（用于 PC-H98、SV-H98 和 FC-H98 系列）。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.209 2003/12/07 00:54:22 bmah Exp $
```

本节介绍目前在 NEC PC-98x1 平台上已知受 FreeBSD 支持的设备。其他配置也可能工作，只是尚未测试。我们欢迎对此列表的反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），会在此引用。有关受支持设备、控制器等的具体型号信息，可在手册页中找到。

> **注意：** 为了减少文档中包含的重复（且可能过时）信息，具体受支持设备的列表正逐渐从本文档中移除。此过程完成后，应查阅每个驱动的手册页，以获取该驱动所支持设备的权威列表。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acard ATP850 UDMA2、ATP860 UDMA4、ATP865 UDMA6
- AMD 756 ATA66、766 ATA100、768 ATA100
- Cenatek Rocket Drive
- CMD 646、648 ATA66 和 649 ATA100
- Cypress 82C693
- Cyrix 5530 ATA33
- HighPoint HPT366 ATA66、HPT370 ATA100、HPT372 ATA133、HPT374 ATA133
- Intel PIIX、PIIX3、PIIX4
- Intel ICH ATA66、ICH2 ATA100、ICH3 ATA100、ICH4 ATA100
- nVidia nForce ATA100、nForce2 ATA133
- Promise ATA100 OEM 芯片（pdc20265）
- Promise ATA133 OEM 芯片（pdc20269）
- Promise Fasttrak-33、-66、-100、-100 TX2/TX4、-133 TX2/TX2000
- Promise SATA150 TX2/TX4 Serial ATA/150
- Promise Ultra-33、-66、-100、-133 TX2/TX2000/TX4000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 和 CSB6 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530、540、550、620
- SiS 630、630S、633、635、640、645、645DX、648、650、651、652、655、658、730、733、735、740、745、746、748、750、751、752、755
- SiS 5591 ATA100
- VIA 82C586 ATA33、82C596 ATA66、82C686a ATA66、82C686b ATA100
- VIA 8233、8235 ATA133

IDE/ATA 控制器（wdc 驱动）

- 板载 IDE 控制器

基于 Adaptec AIC-6260 和 AIC-6360 的板卡（[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动）

基于 Adaptec AIC-7770、AIC-7850、AIC-7860、AIC-7870、AIC-7880 和 AIC789x 的 SCSI 主机适配器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

NEC PC-9801-55、92 及其兼容的 C-Bus SCSI 接口（ct 驱动）

- NEC PC-9801-55、92 及其兼容产品

  ICM IF-2660

  Midori-Denshi MDC-554NA

  Logitec LHA-N151

  > **注意：** DMA 传输模式需要在内核配置中设置 `flags 0x00000`。
- I-O DATA SC-98II

  > **注意：** DMA 传输模式需要在内核配置中设置 `flags 0x10000`。
- TEXA HA-55BS2 及更高版本

  Midori-Denshi MDC-926Rs

  > **注意：** 总线主控传输模式需要在内核配置中设置 `flags 0x20000`。
- ELECOM 总线主控 SCSI 接口

  > **注意：** 总线主控传输模式需要在内核配置中设置 `flags 0x30000`。
- 所有 SMIT 传输类型的 SCSI 接口

  > **注意：** SMIT 传输模式需要在内核配置中设置 `flags 0x40000`。
- Logitec LHA-20x 系列

  ICM IF-2766、IF-2766ET、IF-2767 和 IF-2769

  > **注意：** 总线主控传输模式需要在内核配置中设置 `flags 0x50000`。

NEC PC-9801-55、92 及其兼容的 C-Bus SCSI 接口（bs 驱动）

- NEC PC-9801-55、92 及其兼容产品

  ICM IF-2660

  Midori-Denshi MDC-554NA

  Logitec LHA-N151

  > **注意：** DMA 传输模式需要在内核配置中设置 `flags 0x00000`。
- I-O DATA SC-98II

  > **注意：** DMA 传输模式需要在内核配置中设置 `flags 0x10000`。
- TEXA HA-55BS2 及更高版本

  Midori-Denshi MDC-926Rs

  > **注意：** 总线主控传输模式需要在内核配置中设置 `flags 0x20000`。
- ELECOM 总线主控 SCSI 接口

  > **注意：** 总线主控传输模式需要在内核配置中设置 `flags 0x30000`。
- 所有 SMIT 传输类型的 SCSI 接口

  > **注意：** SMIT 传输模式需要在内核配置中设置 `flags 0x40000`。
- Logitec LHA-20x 系列

  ICM IF-2766、IF-2766ET、IF-2767 和 IF-2769

  > **注意：** 总线主控传输模式需要在内核配置中设置 `flags 0x50000`。

AdvanSys SCSI 控制器（所有型号，[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 和 [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动）

- MELCO IFC-USP、RATOC REX-PCI30 和 @Nifty FNECHARD IFC-USUP-TX（[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 驱动）

LSI/Symbios（原 NCR）53C8*XX* 和 53C10*XX* PCI SCSI 控制器，板载于主板或附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

基于 NCR 53C500 的 PC-Card SCSI 主机适配器（[ncv(4)](https://man.freebsd.org/cgi/man.cgi?query=ncv&sektion=4&format=html) 驱动）

基于 TMC 18C30、18C50 和 36C70（AIC-6820）的 ISA/PC-Card SCSI 主机适配器（[stg(4)](https://man.freebsd.org/cgi/man.cgi?query=stg&sektion=4&format=html) 驱动）

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

Tekram DC390 和 DC390T 控制器，可能还有其他基于 AMD 53c974 的卡（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动）

- MELCO IFC-DP

基于 Workbit Ninja SCSI-3 的 PC-Card SCSI 主机适配器（[nsp(4)](https://man.freebsd.org/cgi/man.cgi?query=nsp&sektion=4&format=html) 驱动）

LSI Logic Fusion/MP 架构光纤通道控制器（[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动）

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网 NIC（[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动）

AMD PCnet NIC（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- Contec C-NET(98)S
- 使用 AMD AM79C97x（PCnet-PCI/Fast）的 PCI NIC
- NEC SV-98/2-B05、B06（PCI）
- Allied-Telesis LA-PCI（PCI）

基于 SMC 83c17x（EPIC）的以太网 NIC（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

基于 National Semiconductor DS8390 的以太网 NIC，包括 Novell NE2000 及克隆（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

> **注意：** 在内核配置中，需要为非 PCI 设备设置 flag。

- Novell NE1000、NE2000 和 NE2100
- RealTek 8029
- I-O DATA ET2/T-PCI
- MELCO LGY-PCI-TR
- PLANEX ENW-8300-T
- Allied Telesis LA-98（flags 0x000000）
- Corega Ether98-T（flags 0x000000）
- SMC EtherEZ98（flags 0x000000）
- ELECOM LD-BDN、LD-NW801G（flags 0x200000）
- PLANEX EN-2298-C（flags 0x200000）
- MELCO EGY-98（flags 0x300000）
- Contec C-NET(98)E-A、C-NET(98)L-A、C-NET(98)P（flags 0x300000）
- MELCO LGY-98、LGH-98、IND-SP、IND-SS、LGY-98-N（110 针）（flags 0x400000）
- MACNICA NE2098（flags 0x400000）
- ICM IF-2766ET、IF-2771ET、AD-ET2-T、DT-ET-25、DT-ET-T5、NB-ET-T（110 针）（flags 0x500000）
- D-Link DE-298、DE-298P（flags 0x500000）
- ELECOM LD-98P（flags 0x500000）
- PLANEX EN-2298-T、EN-2298P-T（flags 0x500000）
- Allied Telesis SIC-98、SIU-98、SIC-98NOTE（110 针）（flags 0x600000）
- Allied Telesis SIU-98-D（flags 0x610000）
- NEC PC-9801-107、108（flags 0x800000）
- I-O DATA LA/T-98、LA/T-98SB、LA2/T-98、ET/T-98（flags 0x900000）
- MACNICA ME98（flags 0x900000）
- Kansai KLA-98C/T（flags 0x900000）
- NEC PC-9801-77、78（flags 0x910000）
- Contec C-NET(98)、RT-1007(98)、C-NET(9N)（110 针）（flags 0xa00000）
- Contec C-NET(98)E、C-NET(98)L、C-NET(9N)L（110 针）（flags 0xb00000）
- Logitec LAN-98T（flags 0xb00000）
- Networld 98X3（flags 0xd00000）
- Accton EN1644（旧型号）、EN1646（旧型号）、EN2203（旧型号）（110 针）（flags 0xd00000）
- Networld EC-98X、EP-98X（flags 0xd10000）

兼容 NE2000 的 PC-Card（PCMCIA）以太网和快速以太网卡（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- AR-P500 以太网
- Accton EN2212/EN2216/UE2216
- Allied Telesis CentreCOM LA100-PCM_V2
- AmbiCom 10BaseT 卡
- BayNetworks NETGEAR FA410TXC 快速以太网
- CNet BC40 适配器
- COREGA Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD
- Compex Net-A 适配器
- CyQ've ELA-010
- D-Link DE-650/660
- Danpex EN-6200P2
- Elecom Laneed LD-CDL/TX、LD-CDF、LD-CDS、LD-10/100CD、LD-CDWA（DP83902A）、用于 JEIDA 的 MACNICA Ethernet ME1
- IO DATA PCLATE
- IBM Creditcard Ethernet I/II
- IC-CARD 以太网卡/IC-CARD+ 以太网卡
- Kingston KNE-PC2、KNE-PCM/x 以太网
- Linksys EC2T/PCMPC100/PCM100、PCMLM56、EtherFast 10/100 PC 卡、Combo PCMCIA 以太网卡（PCMPC100 V2）
- MELCO LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX
- NDC Ethernet Instant-Link
- National Semiconductor InfoMover NE4100
- NetGear FA-410TX
- Network Everywhere 以太网 10BaseT PC 卡
- Planex FNW-3600-T
- Socket LP-E
- Surecom EtherPerfect EP-427
- TDK LAK-CD031、Grey Cell GCS2000 以太网卡
- Telecom Device SuperSocket RE450T

RealTek 8129/8139 快速以太网 NIC（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

Winbond W89C840F 快速以太网 NIC（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

VIA Technologies VT3043 “Rhine I”、VT86C100A “Rhine II”和 VT6105/VT6105M “Rhine III”快速以太网 NIC（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网 NIC（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

National Semiconductor DP83815 快速以太网 NIC（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

National Semiconductor DP83820 和 DP83821 千兆以太网 NIC（[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动）

Sundance Technologies ST201 PCI 快速以太网 NIC（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

Texas Instruments ThunderLAN PCI NIC（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

DEC/Intel 21143 快速以太网 NIC 及其克隆，适用于 PCI、MiniPCI 和 CardBus（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 ADMtek Inc. AN986 的 USB 以太网 NIC（[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动）

基于 CATC USB-EL1210A 的 USB 以太网 NIC（[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动）

基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网 NIC（[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动）

基于 ASIX Electronics AX88172 的 USB 以太网 NIC（[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动）

基于 RealTek RTL8150 的 USB 以太网 NIC（[rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动）

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的 NIC（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

基于 Fujitsu MB86960A/MB86965A 的快速以太网 NIC（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动）

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网 NIC（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- NEC PC-9821Ra20、Rv20、Xv13、Xv20 内置 100Base-TX（PCI）
- NEC PC-9821X-B06（PCI）
- Contec C-NET(PI)-100TX（PCI）

3Com 3C5x9 Etherlink III NIC（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动）

基于 3Com Etherlink XL 的 NIC（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

3Com 3C59X 系列 NIC（[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动）

National Semiconductor DP8393X（SONIC）以太网卡（snc 驱动）

- NEC PC-9801-83、-84、-103 和 -104
- NEC PC-9801N-25 和 -J02R

基于 Level 1 LXT1001 NetCellerator 控制器的千兆以太网卡（[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动）

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网 NIC（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

基于 Broadcom BCM570x 的千兆以太网 NIC（[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动）

基于 Intel 82542 和 82543 控制器芯片的千兆以太网 NIC（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及由 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的 NIC（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

Myson 以太网 NIC（[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动）

基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的 PCI 快速以太网与千兆以太网控制器（[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动）

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI 适配器（hea 驱动）

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

基于 IDT NICStAR 77201/211 的 ATM 适配器（[idt(4)](https://man.freebsd.org/cgi/man.cgi?query=idt&sektion=4&format=html) 驱动）

FORE Systems, Inc. HE155 和 HE622 ATM 接口（[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

基于 IDT77252 的 ATM 卡（[patm(4)](https://man.freebsd.org/cgi/man.cgi?query=patm&sektion=4&format=html) 驱动）

### 3.5 无线网络接口

使用 Lucent Hermes、Intersil PRISM-II、Intersil PRISM-2.5、Intersil Prism-3 和 Symbol Spectrum24 芯片组的 Lucent Technologies WaveLAN/IEEE 802.11b 无线网络适配器及类似产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

Cisco/Aironet 802.11b 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

Raytheon Raylink 2.4GHz 无线适配器（[ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) 驱动）

基于 AMD Am79C930 和 Harris（Intersil）的 802.11b 卡（[awi(4)](https://man.freebsd.org/cgi/man.cgi?query=awi&sektion=4&format=html) 驱动）

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

内部串行接口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- PC-9801 板载
- PC-9821 第二个 CCU（flags 0x12000000）

NEC PC-9861K、PC-9801-101 和 Midori-Denshi MDC-926Rs（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- COM2（flags 0x01000000）
- COM3（flags 0x02000000）

NEC PC-9801-120（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意：** 内核配置中需要 `flags 0x11000000`。

Microcore MC-16550、MC-16550II、MC-RS98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意：** 内核配置中需要 `flags 0x14000?01`。

Media Intelligent RSB-2000、RSB-3000 和 AIWA B98-02（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意：** 内核配置中需要 `flags 0x15000?01`。

Media Intelligent RSB-384（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意：** 内核配置中需要 `flags 0x16000001`。

I-O DATA RSA-98III（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意：** 内核配置中需要 `flags 0x18000?01`。

Hayes ESP98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意：** 内核配置中需要“options COM_ESP”和“flags 0x19000000”。

### 3.9 音频设备

NEC PC-9801-73、86 及其兼容产品（nss 驱动）

- NEC A-MATE 内置声音
- Q-Vision WaveStar、WaveMaster

NEC X-MATE、CanBe、ValueStar 内置（mss 驱动）

Creative Technologies SoundBlaster(98)（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

I-O DATA CD-BOX（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

MPU-401 及兼容接口（mpu 驱动）

- Q-Vision WaveStar

### 3.10 摄像头与视频采集设备

基于 Brooktree Bt848/849/878/879 的帧捕获卡（[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动）

### 3.11 USB 设备

支持一系列 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备的通用性，除少数例外，给定类别的任何设备都会受到支持，即使此处未明确列出。

> **注意：** USB 以太网适配器见[以太网接口](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#ETHERNET)一节。

> **注意：** USB 蓝牙适配器见 [Bluetooth](https://www.freebsd.org/releases/5.2R/hardware-pc98.html#BLUETOOTH) 一节。

兼容 OHCI 1.0 的主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动）

兼容 UHCI 1.1 的主机控制器（[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

其他

- Assist Computer Systems PC Camera C-M1
- ActiveWire I/O 板
- Creative Technology Video Blaster WebCam Plus
- Diamond Rio 500、600 和 800 MP3 播放器（[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动）
- D-Link DSB-R100 USB 收音机（[ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) 驱动）
- Mirunet AlphaCam Plus

调制解调器（[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动）

- 3Com 5605
- Metricom Ricochet GS USB 无线调制解调器
- Yamaha 宽带无线路由器 RTW65b

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

打印机和并行打印机转换线缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen 并行打印机适配器
- Belkin F5U002 并行打印机适配器
- Canon BJ F850、S600
- Canon LBP-1310、350
- Entrega USB 转并行打印机适配器
- Hewlett-Packard HP Deskjet 3420（P/N: C8947A #ABJ）
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C、880C、820C、730C

串行设备（[ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html)、[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 和 [uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动）

扫描仪（通过 **SANE**）（[uscanner(4)](https://man.freebsd.org/cgi/man.cgi?query=uscanner&sektion=4&format=html) 驱动）

存储（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- ADTEC Stick Drive AD-UST32M、64M、128M、256M
- Denno FireWire/USB2 可移动 2.5 英寸 HDD 盒 MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB 闪存“PicoDrive”GH-UFD32M、64M、128M
- IBM 32MB USB Memory Key（P/N 22P5296）
- IBM ThinkPad USB 便携式 CD-ROM 驱动器（P/N 33L5151）
- I-O DATA USB x6 CD-RW 驱动器 CDRW-i64/USB（仅 CDROM）
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM 驱动器 DVR-iUH2（仅 CDROM、DVD-RAM）
- Iomega USB Zip 100Mb（仍仅提供初步支持）
- Iomega Zip750 USB2.0 驱动器
- Keian USB1.1/2.0 3.5 英寸 HDD 盒 KU350A
- Kurouto Shikou USB 2.5 英寸 HDD 盒 GAWAP2.5PS-USB2.0
- Logitec USB1.1/2.0 HDD 单元 SHD-E60U2
- Logitec 移动 USB 存储器 LMC-256UD
- Logitec USB 双速软盘驱动器 LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW 单元 LDR-N21FU2（仅 CDROM）
- Matshita CF-VFDU03 软盘驱动器
- MELCO USB2.0 MO 驱动器 MO-CH640U2
- I-O DATA USB/IEEE1394 便携式 HD 驱动器 HDP-i30P/CI、HDP-i40P/CI
- MELCO USB 闪存盘“PetitDrive”，RUF-32M、-64M、-128M、-256M
- MELCO USB2.0 闪存盘“PetitDrive2”，RUF-256M/U2、-512M/U2
- MELCO USB 闪存盘“ClipDrive”，RUF-C32M、-C64M、-C128M、-C256M、-C512M
- Microtech USB-SCSI-HD 50 USB 转 SCSI 线缆
- NOVAC USB2.0 2.5/3.5 英寸 HDD 盒 NV-HD351U
- Panasonic 软盘驱动器
- Panasonic USB2.0 便携式 CD-RW 驱动器 KXL-RW40AN（仅 CDROM）
- RATOC Systems USB2.0 可移动 HDD 盒 U2-MDK1、U2-MDK1B
- Sony 便携式 CD-R/RW 驱动器 CRX10U（仅 CDROM）
- TEAC 便携式 USB CD-ROM 单元 CD-110PU/210PU
- Y-E Data 软盘驱动器（720/1.44/2.88Mb）

音频设备（[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动）

Handspring Visor 及其他 PalmOS 设备（[uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动）

- Handspring Visor
- Palm M125、M500、M505
- Sony Clie 4.0 和 4.1

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

PCCARD 主机控制器（[ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动）

- 3Com/HP 3CRWB6096-A PCCARD 适配器

USB 主机控制器（[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动）

- 3Com 3CREB96
- EPoX BT-DG02
- Mitsumi USB 蓝牙适配器
- MSI MS-6967
- TDK 蓝牙 USB 适配器

### 3.14 加密加速器

基于 Hifn 7751、7811 或 7951 芯片组的加速器（[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动）

基于 SafeNet 1141 或 1741 加密加速器芯片组的加速器（[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动）

基于 Bluesteel 5501 或 5601 芯片组的加速器（[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动）

基于 Broadcom BCM5801、BCM5802、BCM5805、BCM5820、BCM 5821、BCM5822 芯片组的加速器（[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动）

### 3.15 其他

FAX-Modem/PCCARD

- MELCO IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0（gsm900/dcs1800 HSCSD 终端）

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

键盘，包括：

- 标准键盘
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

定点设备，包括：

- 总线鼠标及兼容设备（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用定点设备的更多信息。有关在 **XFree86** 中使用定点设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC-9821 标准”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

SoundBlaster(98) 的游戏杆端口（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

NEC PC-98 Note 的电源管理控制器（pmc 驱动）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
