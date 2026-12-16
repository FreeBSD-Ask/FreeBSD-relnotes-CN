# FreeBSD 5.2-RELEASE amd64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#PROC)
- [3 支持的设备](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN35)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN756)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN766)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN785)
  - [3.6 其他网络](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN811)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN834)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN898)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN1071)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN1193)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN1421)
  - [3.15 其他](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#AEN1439)

## 1 引言

本文档包含 FreeBSD 5.2-RELEASE 在 AMD64 硬件平台（也称为 FreeBSD/amd64 5.2-RELEASE）上的硬件兼容说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核定制说明。

> **注意：** 本文档包含特定于 AMD64 硬件平台的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的处理器和主板

自 2003 年中期以来，FreeBSD/amd64 一直支持 AMD64（“Hammer”）架构。它作为基于 FreeBSD 5.1-RELEASE 的实验性版本首次亮相。

截至撰写时，此移植支持 Athlon64（“Clawhammer”）和 Opteron（“Sledgehammer”）机器。迄今测试过的最大内存配置为 8GB。SMP 支持最近已完成，并且相当健壮。

在许多方面，就支持的驱动而言，FreeBSD/amd64 与 FreeBSD/i386 相似。一些（尤其是较旧的）驱动在 64 位兼容性方面可能存在问题。一般来说，已在其他 64 位平台上正常工作的驱动应该可以工作。

FreeBSD/amd64 是 FreeBSD 上非常年轻的平台。虽然核心 FreeBSD 内核和基本系统组件通常相当健壮，但仍可能有粗糙之处，尤其是第三方软件包。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.209 2003/12/07 00:54:22 bmah Exp $
```

本节介绍目前在 AMD64 平台上已知受 FreeBSD 支持的设备。其他配置也可能工作，只是尚未测试。我们欢迎对此列表的反馈、更新和更正。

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

基于 Adaptec AIC-6260 和 AIC-6360 的板卡（[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动）

基于 Adaptec AIC-7770、AIC-7850、AIC-7860、AIC-7870、AIC-7880 和 AIC789x 的 SCSI 主机适配器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

基于 Adaptec AIC7901、AIC7901A 和 AIC7902 Ultra320 控制器芯片的 Ultra-320 SCSI 控制器（[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动）

Adaptec FSA 系列 RAID 控制器（[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动）

AdvanSys SCSI 控制器（所有型号，[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 和 [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动）

BusLogic MultiMaster “W”、“C”、“S”和“A”系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）

DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器（[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动）

Adaptec 21x0S/32x0S/34x0S SCSI RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec 2000S/2005S 零通道 RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec 2400A ATA-100 RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

DPT SmartRAID V 和 VI SCSI RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

> **注意：** 支持从这些控制器引导。不支持 EISA 适配器。

带有 2.x、3.x、4.x 和 5.x 固件的 Mylex DAC 系列 RAID 控制器（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

> **注意：** 支持从这些控制器引导。不支持 EISA 适配器。

带有 6.x 固件的 Mylex AcceleRAID/eXtremeRAID 系列 PCI 转 SCSI RAID 控制器（[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动）

LSI/Symbios（原 NCR）53C8*XX* 和 53C10*XX* PCI SCSI 控制器，板载于主板或附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

处于 1542 仿真模式的 DTC 3290 EISA SCSI 控制器。

Tekram DC390 和 DC390T 控制器，可能还有其他基于 AMD 53c974 的卡（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动）

使用 SCSI-3 支持命令接口的 SCSI 适配器（[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动）

Intel 集成 RAID 控制器（[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动）

IBM / Adaptec ServeRAID 系列（[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动）

LSI Logic Fusion/MP 架构光纤通道控制器（[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动）

使用 Tekram TRM-S1040 SCSI 芯片组的 PCI SCSI 主机适配器（[trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) 驱动）

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网 NIC（[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动）

AMD PCnet NIC（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）
- AMD PCnet/FAST
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

基于 SMC 83c17x（EPIC）的以太网 NIC（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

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
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网 NIC。

基于 Intel 82595 的以太网 NIC（[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动）

3Com 3C5x9 Etherlink III NIC（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动）

基于 3Com Etherlink XL 的 NIC（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

3Com 3C59X 系列 NIC（[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动）

基于 Crystal Semiconductor CS89x0 的 NIC（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

Megahertz X-Jack 以太网 PC-Card CC-10BT（[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动）

Xircom CreditCard 适配器（16 位）及类似产品（[xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) 驱动）

基于 Level 1 LXT1001 NetCellerator 控制器的千兆以太网卡（[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动）

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网 NIC（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

基于 Broadcom BCM570x 的千兆以太网 NIC（[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动）

基于 Intel 82542 和 82543 控制器芯片的千兆以太网 NIC（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及由 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的 NIC（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

基于 Broadcom BCM4401 的快速以太网适配器（[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动）

基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的 PCI 快速以太网与千兆以太网控制器（[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动）

### 3.3 FDDI 接口

### 3.4 ATM 接口

### 3.5 无线网络接口

使用 Lucent Hermes、Intersil PRISM-II、Intersil PRISM-2.5、Intersil Prism-3 和 Symbol Spectrum24 芯片组的 Lucent Technologies WaveLAN/IEEE 802.11b 无线网络适配器及类似产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

Cisco/Aironet 802.11b 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

基于 AMD Am79C930 和 Harris（Intersil）的 802.11b 卡（[awi(4)](https://man.freebsd.org/cgi/man.cgi?query=awi&sektion=4&format=html) 驱动）

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

“PC 标准”的基于 8250、16450 和 16550 的串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

使用共享 IRQ 的 AST 4 端口串行卡

基于 PCI 的多端口串行板卡（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- Actiontech 56K PCI
- Avlab Technology, PCI IO 2S 和 PCI IO 4S
- Comtrol RocketPort 550
- Decision Computers PCCOM 4 端口串行和双端口 RS232/422/485
- Dolphin Peripherals 4025/4035/4036
- IC Book Labs Dreadnought 16x Lite 和 Pro
- Lava Computers 2SP-PCI/DSerial-PCI/Quattro-PCI/Octopus-550
- Middle Digital, Weasle 串行端口
- Moxa Industio CP-114、Smartio C104H-PCI 和 C168H/PCI
- NEC PK-UG-X001 和 PK-UG-X008
- Netmos NM9835 PCI-2S-550
- Oxford Semiconductor OX16PCI954 PCI UART
- Syba Tech SD-LAB PCI-4S2P-550-ECP
- SIIG Cyber I/O PCI 16C550/16C650/16C850
- SIIG Cyber 2P1S PCI 16C550/16C650/16C850
- SIIG Cyber 2S1P PCI 16C550/16C650/16C850
- SIIG Cyber 4S PCI 16C550/16C650/16C850
- SIIG Cyber Serial（单端口和双端口）PCI 16C550/16C650/16C850
- Syba Tech Ltd. PCI-4S2P-550-ECP
- Titan PCI-200H 和 PCI-800H
- US Robotics（3Com）3CP5609 调制解调器
- VScom PCI-400 和 PCI-800

Specialix SI/XIO/SX 多端口串行卡，同时支持较旧的 SIHOST2.x 和新的“增强型”（基于 transputer，又称 JET）主机卡（支持 ISA、EISA 和 PCI）（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动）

### 3.9 音频设备

Advance（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- Asound 100 和 110
- Logic ALS120 和 ALS4000

CMedia 声音芯片

- CMI8338/CMI8738

Crystal Semiconductor（[csa(4)](https://man.freebsd.org/cgi/man.cgi?query=csa&sektion=4&format=html) 驱动）

- CS461x/462x 音频加速器
- CS428x 音频控制器

ENSONIQ（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

- AudioPCI ES1370/1371

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro
  > **注意：** 由于许可证限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：
  >
  > ```sh
  > snd_maestro3_load="YES"
  > ```

ForteMedia fm801

Gravis（[gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=gusc&sektion=4&format=html) 驱动）

- UltraSound MAX
- UltraSound PnP

Intel 443MX、810、815 和 815E 集成声音设备（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

兼容 MSS/WSS 的 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

NeoMagic 256AV/ZX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

OPTi 931/82C931（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

S3 Sonicvibes

Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

Creative Technologies Sound Blaster Live! 系列（emu10k1 驱动）

Trident 4DWave DX/NX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

VIA Technologies VT82C686A

Yamaha

- DS1
- DS1e

### 3.10 摄像头与视频采集设备

### 3.11 USB 设备

支持一系列 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备的通用性，除少数例外，给定类别的任何设备都会受到支持，即使此处未明确列出。

> **注意：** USB 以太网适配器见[以太网接口](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#ETHERNET)一节。

> **注意：** USB 蓝牙适配器见 [Bluetooth](https://www.freebsd.org/releases/5.2R/hardware-amd64.html#BLUETOOTH) 一节。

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

主机控制器（[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动）

串行总线协议 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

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

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关具体显卡及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

键盘，包括：

- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

定点设备，包括：

- 总线鼠标及兼容设备（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动）
- PS/2 鼠标及兼容设备，包括许多笔记本电脑的定点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用定点设备的更多信息。有关在 **XFree86** 中使用定点设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC 标准”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

PC 兼容的游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
