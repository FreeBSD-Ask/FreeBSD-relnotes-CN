# FreeBSD 5.5-RELEASE ia64 硬件兼容列表

原文链接：[FreeBSD/ia64 5.5-RELEASE Hardware Notes](https://www.freebsd.org/releases/5.5R/hardware-ia64/)

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

> 本文档为初步文档，尚不完整，仍需补充内容。请将有关 IA-64 处理器、主板以及各种在 FreeBSD 上工作的设备的更多信息发送至 [FreeBSD IA64 移植邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-ia64)。

## 1 引言

本文档包含 FreeBSD 5.5-RELEASE 在 IA-64 硬件平台（也称为 FreeBSD/ia64 5.5-RELEASE）上的硬件兼容性说明。它列出了已知可在该平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核定制说明。

> **注意**
>
> 本文档包含特定于 IA-64 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

有关 FreeBSD/ia64 的更多信息，请参见 [FreeBSD/ia64 项目](https://www.freebsd.org/platforms/ia64/index.html)页面。

## 2 支持的处理器和主板

目前支持的处理器是 [Itanium](http://www.intel.com/design/itanium/itanium/index.htm) 和 [Itanium 2](http://www.intel.com/design/itanium2/index.htm)。

支持的芯片组包括：

- HP zx1（仅开发分支，见 [Perforce 仓库](http://perforce.freebsd.org/)）
- HP i2000
- Intel 460GX
- Intel E8870

单处理器（UP）和对称多处理器（SMP）配置都在积极开发中。目前，启用 SMP 的系统被认为稳定性较差。当前的重点是修复 UP 相关问题以提高稳定性。

### 2.1 支持的设备概述

本节包含有关 FreeBSD/ia64 可能支持或不支持哪些设备的额外信息。

除了 PC 芯片组内嵌的 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 控制器外，大多数设备应该开箱即用。最终有望完全支持所有兼容 ia64 的 ATA 控制器。各种磁盘控制器及其当前状态请参阅后续各节。

一般来说，[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动支持的“PC 标准”串口预计可在 Intel legacy 机器上工作，但在 PA legacy 机器上不行。原因是 HP 机器上的所有设备都是内存映射的，除了 PCI 规定的 VGA legacy 之外，没有 ISA 设备支持。

除了 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 设备之外，以下设备在非 Intel legacy 机器上会失败（但在具有 Intel legacy 的机器上应该可以工作），因为它们的驱动做出了不成立的 ISA 特定假设：

**sio(4)**

不支持内存映射 I/O。

**syscons(4)**

期望存在 BIOS、VGA 探测等。

**pcm(4)**

无休止地探测 MSS ISA 端口。

**atkbd(4)、psm(4)**

固定的 ISA 端口位置。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.227.2.35 2006/03/12 23:43:59 rik Exp $
```

本节介绍目前已知 FreeBSD 在 IA-64 平台上支持的设备。其他配置也可能工作，只是尚未测试。欢迎对本列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每种设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都应该有），此处会给出引用。有关受支持设备、控制器等具体型号的信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表由 FreeBSD 手册页自动生成。这意味着某些受多个驱动支持的设备可能会出现多次。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器芯片和 SCSI 控制器卡：

- Adaptec AIC7770 主机适配器芯片
- Adaptec AIC7850 主机适配器芯片
- Adaptec AIC7860 主机适配器芯片
- Adaptec AIC7870 主机适配器芯片
- Adaptec AIC7880 主机适配器芯片
- Adaptec AIC7890 主机适配器芯片
- Adaptec AIC7891 主机适配器芯片
- Adaptec AIC7892 主机适配器芯片
- Adaptec AIC7895 主机适配器芯片
- Adaptec AIC7896 主机适配器芯片
- Adaptec AIC7897 主机适配器芯片
- Adaptec AIC7899 主机适配器芯片
- Adaptec 274X(W)
- Adaptec 274X(T)
- Adaptec 284X
- Adaptec 2910
- Adaptec 2915
- Adaptec 2920
- Adaptec 2930C
- Adaptec 2930U2
- Adaptec 2940
- Adaptec 2940J
- Adaptec 2940N
- Adaptec 2940U
- Adaptec 2940AU
- Adaptec 2940UW
- Adaptec 2940UW Dual
- Adaptec 2940UW Pro
- Adaptec 2940U2W
- Adaptec 2940U2B
- Adaptec 2950U2W
- Adaptec 2950U2B
- Adaptec 19160B
- Adaptec 29160B
- Adaptec 29160N
- Adaptec 3940
- Adaptec 3940U
- Adaptec 3940AU
- Adaptec 3940UW
- Adaptec 3940AUW
- Adaptec 3940U2W
- Adaptec 3950U2
- Adaptec 3960
- Adaptec 39160
- Adaptec 3985
- Adaptec 4944UW
- NEC PC-9821Xt13 (PC-98)
- NEC RvII26 (PC-98)
- NEC PC-9821X-B02L/B09 (PC-98)
- NEC SV-98/2-B03 (PC-98)
- 许多带板载 SCSI 支持的主板

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下设备：

- Adaptec AIC7901 主机适配器芯片
- Adaptec AIC7901A 主机适配器芯片
- Adaptec AIC7902 主机适配器芯片
- Adaptec 29320 主机适配器
- Adaptec 39320 主机适配器
- 许多带板载 SCSI 支持的主板

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持的控制器包括：

- Adaptec AAC-364
- Adaptec SATA RAID 2410SA
- Adaptec SATA RAID 2810SA
- Adaptec SATA RAID 21610SA
- Adaptec SCSI RAID 2120S
- Adaptec SCSI RAID 2130S
- Adaptec SCSI RAID 2200S
- Adaptec SCSI RAID 2130SLP
- Adaptec SCSI RAID 2230SLP
- Adaptec SCSI RAID 5400S
- Dell CERC SATA RAID 2
- Dell PERC 2/Si
- Dell PERC 2/QC
- Dell PERC 3/Si
- Dell PERC 3/Di
- Dell PERC 320/DC
- HP NetRAID 4M

[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动为以下 RAID 适配器提供支持：

- DPT Smart Cache Plus
- Smart Cache II（PM2?2?、PM2022 [EISA]、PM2024/PM2124 [PCI]）（第二代）
- Smart RAID II（PM3?2?、PM3021、PM3222）
- Smart Cache III（PM2?3?）
- Smart RAID III（PM3?3?、PM3332 [EISA]、PM3334UW [PCI]）（第三代）
- Smart Cache IV（PM2?4?、PM2042 [EISA]、PM2044/PM2144 [PCI]）（第四代）
- Smart RAID IV

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持的控制器包括：

- MegaRAID SCSI 320-1E
- MegaRAID SCSI 320-2E
- MegaRAID SCSI 320-4E
- MegaRAID SCSI 320-0X
- MegaRAID SCSI 320-2X
- MegaRAID SCSI 320-4X
- MegaRAID SATA 300-4X
- MegaRAID SATA 300-8X
- MegaRAID SATA 150-4
- MegaRAID SATA 150-6
- MegaRAID i4 133 RAID
- MegaRAID SCSI 320-0
- MegaRAID SCSI 320-1
- MegaRAID SCSI 320-2
- MegaRAID SCSI 320-4
- MegaRAID 418 系列
- MegaRAID Enterprise 1200（428 系列）
- MegaRAID Enterprise 1300（434 系列）
- MegaRAID Enterprise 1400（438 系列）
- MegaRAID Enterprise 1500（467 系列）
- MegaRAID Enterprise 1600（471 系列）
- MegaRAID Elite 1500（467 系列）
- MegaRAID Elite 1600（493 系列）
- MegaRAID Elite 1650（4xx 系列）
- MegaRAID Express 100（466WS 系列）
- MegaRAID Express 200（466 系列）
- MegaRAID Express 300（490 系列）
- MegaRAID Express 500（475 系列）
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- Dell PERC 3/QC
- Dell PERC 4/DC
- Dell PERC 4/IM
- Dell PERC 4/SC
- Dell PERC 4/Di
- Dell PERC 4e/DC
- Dell PERC 4e/Di
- Dell PERC 4e/Si
- Dell PERC 4ei
- HP NetRAID-1/Si
- HP NetRAID-3/Si (D4943A)
- HP Embedded NetRAID
- Intel RAID 控制器 SRCS16
- Intel RAID 控制器 SRCU42X

[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持的控制器包括：

- Mylex DAC960P
- Mylex DAC960PD / DEC KZPSC（Fast Wide）
- Mylex DAC960PDU
- Mylex DAC960PL
- Mylex DAC960PJ
- Mylex DAC960PG
- Mylex DAC960PU / DEC PZPAC（Ultra Wide）
- Mylex AcceleRAID 150 (DAC960PRL)
- Mylex AcceleRAID 250 (DAC960PTL1)
- Mylex eXtremeRAID 1100 (DAC1164P)
- RAIDarray 230 控制器，即 Ultra-SCSI DEC KZPAC-AA（单通道，4MB 缓存）、KZPAC-CA（3 通道，4MB）、KZPAC-CB（3 通道，8MB 缓存）

所有主要固件版本（2.x、3.x、4.x 和 5.x）都受支持，不过始终建议将控制器升级到最新的可用固件。未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动支持的控制器包括：

- Mylex AcceleRAID 160
- Mylex AcceleRAID 170
- Mylex AcceleRAID 352
- Mylex eXtremeRAID 2000
- Mylex eXtremeRAID 3000

未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动为以下 Symbios/LSI Logic PCI SCSI 控制器提供支持：

- 53C810
- 53C810A
- 53C815
- 53C825
- 53C825A
- 53C860
- 53C875
- 53C876
- 53C895
- 53C895A
- 53C896
- 53C897
- 53C1000
- 53C1000R
- 53C1010-33
- 53C1010-66
- 53C1510D

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器既可以内嵌在主板上，也可以位于以下附加卡之一上：

- ASUS SC-200、SC-896
- Data Technology DTC3130（所有变体）
- DawiControl DC2976UW
- Diamond FirePort（全部）
- I-O DATA SC-UPCI (PC-98)
- Logitec LHA-521UA (PC-98)
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W、390U、390F、390U2B、390U2W、390U3D 和 390U3W
- Tyan S1365

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持的卡包括：

- ISP1000
- ISP1020
- ISP1040
- Qlogic 1240
- Qlogic 1020
- Qlogic 1040
- Qlogic 1080
- Qlogic 1280
- Qlogic 12160
- Qlogic 210X
- Qlogic 220X
- Qlogic 2300
- Qlogic 2312
- Qlogic 234X
- Qlogic 2322
- Qlogic 200

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持的控制器包括：

- Compaq Smart Array 5300
- Compaq Smart Array 532
- Compaq Smart Array 5i
- HP Smart Array 5312
- HP Smart Array 6i
- HP Smart Array 641
- HP Smart Array 642
- HP Smart Array 6400
- HP Smart Array 6400 EM
- HP Smart Array 6422
- HP Smart Array V100
- HP 模块化 Smart Array 20 (MSA20)
- HP 模块化 Smart Array 500 (MSA500)

[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动支持的控制器包括：

- Intel RAID 控制器 SRCMR
- Intel 服务器 RAID 控制器 U3-l (SRCU31a)
- Intel 服务器 RAID 控制器 U3-1L (SRCU31La)
- Intel 服务器 RAID 控制器 U3-2 (SRCU32)
- Intel 和 ICP RAID 控制器过去和将来的所有版本。

- Intel RAID 控制器 SRCU21（已停产）
- Intel RAID 控制器 SRCU31（较旧版本，不兼容）
- Intel RAID 控制器 SRCU31L（较旧版本，不兼容）

SRCU31 和 SRCU31L 可以通过 Intel 提供的固件更新进行升级。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持以下控制器：

- LSI Logic 53c1030（双通道 Ultra320 SCSI）
- LSI Logic FC909（1Gb/s 光纤通道）
- LSI Logic FC909A（双通道 1Gb/s 光纤通道）
- LSI Logic FC919（2Gb/s 光纤通道）
- LSI Logic FC929、LSI Logic FC929X（双通道 2Gb/s 光纤通道）

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 SCSI 控制器芯片可见于许多系统的板载设备，包括：

- Dell PowerEdge 1750
- IBM eServer xSeries 335

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带驱动器（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.freebsd.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动支持的适配器包括：

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST+
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD Am79C978 PCnet-Home
- Allied-Telesis LA-PCI
- NEC SV-98/2-B05, B06

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 兼容型号）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO（Melco INC.）LPC-CB-CLX（CardBus）
- Compaq HNE-300
- CompUSA 无名 10/100 PCI 以太网卡
- Corega FEther CB-TXD
- Corega FEtherII CB-TXD
- D-Link DFE-528TX
- D-Link DFE-530TX+
- D-Link DFE-538TX
- D-Link DFE-690TXD
- Edimax EP-4103DL CardBus
- Encore ENL832-TX 10/100 M PCI
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR
- GigaFast Ethernet EE100-AXP
- KTX-9130TX 10/100 快速以太网
- LevelOne FPC-0106TX
- Longshine LCS-8038TX-R
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- Nortel Networks 10/100BaseTX
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- Peppercon AG ROL-F
- Planex FNW-3800-TX
- SMC EZ Card 10/100 PCI 1211-TX
- SOHO（PRAGMATIC）UE-1211C

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630、635 和 735 主板芯片组

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet、AN985 Centaur、ADM9511 Centaur II 和 ADM9513 Centaur II
- ASIX Electronics AX88140A 和 AX88141
- Conexant LANfinity RS7112（miniPCI）
- Davicom DM9009、DM9100、DM9102 和 DM9102A
- Lite-On 82c168 和 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713、98713A、98715、98715A、98715AEC-C、98725、98727 和 98732
- Xircom X3201（仅 cardbus）

目前已知以下网卡可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动配合工作：

- 3Com OfficeConnect 10/100B（ADMtek AN985 Centaur-P）
- Abocom FE2500
- Accton EN1217（98715A）
- Accton EN2242 MiniPCI
- Adico AE310TX（98715A）
- Alfa Inc GFC2204（ASIX AX88140A）
- Compaq Presario 7900 系列台式机内置的仅 10Mbps 以太网（21143，非 MII）
- DEC Alpha 工作站内置的 DE500-BA（21143，非 MII）
- Sun Netra X1 和 Sun Fire V100 上内置的 Sun DMFE 10/100 Mbps 以太网（DM9102A，MII）
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网（DM9102，MII）
- CNet Pro110B（ASIX AX88140A）
- CNet Pro120A（98715A 或 98713A）和 CNet Pro120B（98715）
- Compex RL100-TX（98713 或 98713A）
- D-Link DFE-570TX（21143，MII，四端口）
- Digital DE500-BA 10/100（21143，非 MII）
- ELECOM Laneed LD-CBL/TXA（ADMtek AN985）
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
- Jaton XpressNet（Davicom DM9102）
- Kingston KNE100TX（21143，MII）
- Kingston KNE110TX（PNIC 82c169）
- LinkSys LNE100TX（PNIC 82c168、82c169）
- LinkSys LNE100TX v2.0（PNIC II 82c115）
- LinkSys LNE100TX v4.0/4.1（ADMtek AN985 Centaur-P）
- Matrox FastNIC 10/100（PNIC 82c168、82c169）
- Melco LGY-PCI-TXL
- Microsoft MN-120 10/100 CardBus（ADMTek Centaur-C）
- Microsoft MN-130 10/100 PCI（ADMTek Centaur-P）
- NDC SOHOware SFA110A（98713A）
- NDC SOHOware SFA110A Rev B4（98715AEC-C）
- NetGear FA310-TX Rev. D1、D2 或 D3（PNIC 82c169）
- Netgear FA511
- PlaneX FNW-3602-T（ADMtek AN985）
- SMC EZ Card 10/100 1233A-TX（ADMtek AN985）
- SVEC PN102-TX（98713）
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持的适配器包括：

- Abocom UFE1000、DSB650TX_NA
- Accton USB320-EC、SpeedStream
- ADMtek AN986、AN8511
- Billionton USB100、USB100LP、USB100EL、USBE100
- Corega Ether FEther USB-T、FEther USB-TX、FEther USB-TXS
- D-Link DSB-650、DSB-650TX、DSB-650TX-PNA
- Elecom LD-USBL/TX
- Elsa Microlink USB2Ethernet
- HP hn210e
- I-O Data USB ETTX
- Kingston KNU101TX
- 包含 AN986 Pegasus 芯片组的 LinkSys USB10T 适配器、USB10TA、USB10TX、USB100TX、USB100H1
- MELCO LUA-TX、LUA2-TX
- Planex UE-200TX
- Sandberg USB to Network Link（型号 133-06）
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

- Belkin F5U011/F5U111
- CATC Netmate
- CATC Netmate II
- SmartBridges SmartLink

[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

- 3Com 3c19250
- 3Com 3c460 HomeConnect Ethernet USB 适配器
- ADS Technologies USB-10BT
- AOX USB101
- ATen UC10T
- Abocom URE 450
- Corega USB-T
- D-Link DSB-650C
- Entrega NET-USB-E45、NET-HUB-3U1E
- I/O Data USB ETT
- Kawasaki DU-H3E
- LinkSys USB10T
- Netgear EA101
- Peracom USB 以太网适配器
- SMC 2102USB、2104USB

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX 和 EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435、DE425、DEC DE450 和 DEC DE500
- ELECOM LD-PCI2T、LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432、9332 和 9334
- ZNYX ZX3xx

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI 适配器
- Intel PRO/100+ 管理适配器
- Intel PRO/100 VE 台式机适配器
- Intel PRO/100 M 台式机适配器
- Intel PRO/100 S 台式机、服务器和双端口服务器适配器
- Contec C-NET(PI)-100TX (PC-98)
- NEC PC-9821Ra20、Rv20、Xv13、Xv20 内置 100Base-TX (PC-98)
- NEC PC-9821X-B06 (PC-98)
- Intel 主板上的许多板载网络接口

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动支持以下硬件：

- 3Com 3c900-TPO
- 3Com 3c900-COMBO
- 3Com 3c905-TX
- 3Com 3c905-T4
- 3Com 3c900B-TPO
- 3Com 3c900B-TPC
- 3Com 3c900B-FL
- 3Com 3c900B-COMBO
- 3Com 3c905B-T4
- 3Com 3c905B-TX
- 3Com 3c905B-FX
- 3Com 3c905B-COMBO
- 3Com 3c905C-TX
- 3Com 3c980、3c980B 和 3c980C 服务器适配器
- 3Com 3cSOHO100-TX OfficeConnect 适配器
- 3Com 3c450 HomeConnect 适配器
- 3Com 3c555、3c556 和 3c556B mini-PCI 适配器
- 3Com 3C3SH573BT、3C575TX、3CCFE575BT、3CXFE575BT、3CCFE575CT、3CXFE575CT、3CCFEM656、3CCFEM656B 和 3CCFEM656C、3CXFEM656、3CXFEM656B 和 3CXFEM656C CardBus 适配器
- 3Com 3c905-TX、3c905B-TX、3c905C-TX、3c920B-EMB 和 3c920B-EMB-WNM 嵌入式适配器

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他任何驱动都不支持该调制解调器。

[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3c590 EtherLink III PCI
- 3Com 3c592 EtherLink III EISA
- 3Com 3c595 Fast EtherLink III PCI（10 Mbps 模式）
- 3Com 3c597 Fast EtherLink III EISA（10 Mbps 模式）

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3cR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
- 3Com 3cR990B-SRV

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动为基于 Broadcom BCM570x 系列千兆以太网控制器芯片的各种网卡提供支持，包括：

- 3Com 3c996-T（10/100/1000baseTX）
- Dell PowerEdge 1750 集成的 BCM5704C 网卡（10/100/1000baseTX）
- Dell PowerEdge 2550 集成的 BCM5700 网卡（10/100/1000baseTX）
- Dell PowerEdge 2650 集成的 BCM5703 网卡（10/100/1000baseTX）
- IBM x235 服务器集成的 BCM5703x 网卡（10/100/1000baseTX）
- HP Compaq dc7600 集成的 BCM5752 网卡（10/100/1000baseTX）
- HP ProLiant NC7760 嵌入式千兆网卡（10/100/1000baseTX）
- HP ProLiant NC7770 PCI-X 千兆网卡（10/100/1000baseTX）
- HP ProLiant NC7781 嵌入式 PCI-X 千兆网卡（10/100/1000baseTX）
- Netgear GA302T（10/100/1000baseTX）
- SysKonnect SK-9D21（10/100/1000baseTX）
- SysKonnect SK-9D41（1000baseSX）

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB 和 82547 控制器芯片的千兆以太网适配器：

- Intel PRO/1000 CT 网络连接（82547）
- Intel PRO/1000 F 服务器适配器（82543）
- Intel PRO/1000 千兆服务器适配器（82542）
- Intel PRO/1000 GT 台式机适配器（82541PI）
- Intel PRO/1000 MF 双端口服务器适配器（82546）
- Intel PRO/1000 MF 服务器适配器（82545）
- Intel PRO/1000 MF 服务器适配器（LX）（82545）
- Intel PRO/1000 MT 台式机适配器（82540）
- Intel PRO/1000 MT 台式机适配器（82541）
- Intel PRO/1000 MT 双端口服务器适配器（82546）
- Intel PRO/1000 MT 四端口服务器适配器（82546EB）
- Intel PRO/1000 MT 服务器适配器（82545）
- Intel PRO/1000 T 台式机适配器（82544）
- Intel PRO/1000 T 服务器适配器（82543）
- Intel PRO/1000 XF 服务器适配器（82544）
- Intel PRO/1000 XT 服务器适配器（82544）

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

- Sun PCI SunSwift 适配器
- Sun SBus SunSwift 适配器（“hme”和“SUNW,hme”）
- Sun PCI Sun100BaseT 适配器 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI 四端口快速以太网控制器
- Sun SBus 四端口快速以太网控制器

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100（8139C+）
- Compaq Evo N1015v 集成以太网（8139C+）
- Corega CG-LAPCIGT 千兆以太网（8169S）
- Gigabyte 7N400 Pro2 集成千兆以太网（8110S）
- LevelOne GNC-0105T（8169S）
- PLANEX COMMUNICATIONS Inc. GN-1200TC（8169S）
- Xterasys XN-152 10/100/1000 网卡（8169）

### 3.3 令牌环接口

### 3.4 FDDI 接口

### 3.5 ATM 接口

### 3.6 无线网络接口

### 3.7 其他网络

### 3.8 ISDN 接口

### 3.9 串行接口

“PC 标准”的基于 8250、16450 和 16550 的串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- Diva Serial (GSP) Multiport UART（仅开发分支）

### 3.10 声音设备

### 3.11 摄像头与视频采集设备

### 3.12 USB 设备

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

### 3.13 IEEE 1394（Firewire）设备

[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动为 PCI/CardBus FireWire 接口卡提供支持。该驱动支持以下 IEEE 1394 OHCI 芯片组：

- Adaptec AHA-894x/AIC-5800
- Apple Pangea
- Apple UniNorth
- Intel 82372FB
- IOGEAR GUF320
- Lucent / Agere FW322/323
- NEC uPD72861
- NEC uPD72870
- NEC uPD72871/2
- NEC uPD72873
- NEC uPD72874
- National Semiconductor CS4210
- Ricoh R5C551
- Ricoh R5C552
- Sony CX3022
- Sony i.LINK (CXD1947)
- Sony i.LINK (CXD3222)
- Texas Instruments PCI4410A
- Texas Instruments PCI4450
- Texas Instruments PCI4451
- Texas Instruments TSB12LV22
- Texas Instruments TSB12LV23
- Texas Instruments TSB12LV26
- Texas Instruments TSB43AA22
- Texas Instruments TSB43AB21/A/AI/A-EP
- Texas Instruments TSB43AB22/A
- Texas Instruments TSB43AB23
- Texas Instruments TSB82AA2
- VIA Fire II (VT6306)

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 其他

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> 有关特定显卡及其与 **Xorg** 兼容性的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

键盘包括：

- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）

定位设备包括：

- PS/2 鼠标及兼容设备，包括许多笔记本电脑的定位设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串口鼠标及兼容设备

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用定位设备的更多信息。有关在 **Xorg** 中使用定位设备的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

此文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
