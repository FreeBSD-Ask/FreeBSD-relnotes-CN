# FreeBSD 6.3-RELEASE sparc64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 6.3-RELEASE 在 UltraSPARC 硬件平台（也称为 FreeBSD/sparc64 6.3-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意**
>
> 本文档包含特定于 UltraSPARC 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的系统

本节描述目前已知 FreeBSD 在 UltraSPARC 平台上支持的系统。有关各种硬件设计的背景信息，请参阅 [Sun 系统手册](http://sunsolve.sun.com/handbook_pub/)。

所有处理器超过 1 个的系统均支持 SMP。

如果你有此处未列出的系统，它可能尚未经过 FreeBSD 6.3-RELEASE 的测试。我们鼓励你尝试，并将结果（包括哪些设备可用、哪些不可用）发送至 [FreeBSD SPARC 移植邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-sparc64)。

### 2.1 完全支持的系统

以下系统受到 FreeBSD 的完全支持。

- Blade 100
- Blade 150
- Enterprise 220R
- Enterprise 250
- Enterprise 420R
- Enterprise 450
- Fire V100
- Fire V120
- Netra t1 105
- Netra T1 AC200/DC200
- Netra t 1100
- Netra t 1120
- Netra t 1125
- Netra t 1400/1405
- Netra 120
- Netra X1
- SPARCEngine Ultra AXi
- SPARCEngine Ultra AXmp
- Ultra 1
- Ultra 1E
- Ultra 2
- Ultra 5
- Ultra 10
- Ultra 30
- Ultra 60
- Ultra 80

### 2.2 部分支持的系统

以下系统受到 FreeBSD 的部分支持。特别是 sbus 系统中的板载 SCSI 控制器不受支持。

- Enterprise 3500
- Enterprise 4500

### 2.3 不支持的系统

以下系统不受 FreeBSD 支持。原因可能是缺乏处理器支持（UltraSPARC III）、系统设计中的某个怪癖导致 FreeBSD 不稳定，或缺乏对足够板载设备的支持而使 FreeBSD 无法普遍实用。

- 所有包含 UltraSPARC III 处理器的系统。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.282.2.17 2007/09/13 16:25:43 brueffer Exp $
```

本节描述目前已知 FreeBSD 在 UltraSPARC 平台上支持的设备。其他配置也可能工作，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。有关受支持的特定设备型号、控制器等的详细信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表是从 FreeBSD 手册页自动生成的。这意味着某些受多个驱动支持的设备可能会出现多次。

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
- NEC PC-9821Xt13（PC-98）
- NEC RvII26（PC-98）
- NEC PC-9821X-B02L/B09（PC-98）
- NEC SV-98/2-B03（PC-98）
- 许多带有板载 SCSI 支持的主板

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下内容：

- Adaptec AIC7901 主机适配器芯片
- Adaptec AIC7901A 主机适配器芯片
- Adaptec AIC7902 主机适配器芯片
- Adaptec 29320 主机适配器
- Adaptec 39320 主机适配器
- 许多带有板载 SCSI 支持的主板

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持的控制器包括：

- MegaRAID SATA 150-4
- MegaRAID SATA 150-6
- MegaRAID SATA 300-4X
- MegaRAID SATA 300-8X
- MegaRAID SCSI 320-1E
- MegaRAID SCSI 320-2E
- MegaRAID SCSI 320-4E
- MegaRAID SCSI 320-0X
- MegaRAID SCSI 320-2X
- MegaRAID SCSI 320-4X
- MegaRAID SCSI 320-0
- MegaRAID SCSI 320-1
- MegaRAID SCSI 320-2
- MegaRAID SCSI 320-4
- MegaRAID Series 418
- MegaRAID i4 133 RAID
- MegaRAID Elite 1500（Series 467）
- MegaRAID Elite 1600（Series 493）
- MegaRAID Elite 1650（Series 4xx）
- MegaRAID Enterprise 1200（Series 428）
- MegaRAID Enterprise 1300（Series 434）
- MegaRAID Enterprise 1400（Series 438）
- MegaRAID Enterprise 1500（Series 467）
- MegaRAID Enterprise 1600（Series 471）
- MegaRAID Express 100（Series 466WS）
- MegaRAID Express 200（Series 466）
- MegaRAID Express 300（Series 490）
- MegaRAID Express 500（Series 475）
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
- HP NetRAID-3/Si（D4943A）
- HP Embedded NetRAID
- Intel RAID Controller SRCS16
- Intel RAID Controller SRCU42X

[esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动为各种系统和外围板中常见的 Qlogic FAS216 和 FAS408 SCSI 控制器芯片提供支持。这包括大多数 Sun Ultra 1e 和 Ultra 2 机器中的 Qlogic SCSI 卡。对于 Qlogic PCI SCSI 主机适配器，应使用 [isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动代替 [esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动。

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
- Qlogic 2422
- Qlogic 2432

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持以下控制器：

- LSI Logic 53c1030、LSI Logic LSI2x320-X（单通道和双通道 Ultra320 SCSI）
- LSI Logic AS1064、LSI Logic AS1068
- LSI Logic FC909（1Gb/s 光纤通道）
- LSI Logic FC909A（双通道 1Gb/s 光纤通道）
- LSI Logic FC919、LSI Logic 7102XP-LC（单通道 2Gb/s 光纤通道）
- LSI Logic FC929、LSI Logic FC929X、LSI Logic 7202XP-LC（双通道 2Gb/s 光纤通道）
- LSI Logic FC949X（双通道 4Gb/s 光纤通道）
- LSI Logic FC949ES（双通道 4Gb/s 光纤通道 PCI-Express）

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片可见于许多系统的板载设备中，包括：

- Dell PowerEdge 1750 至 2850
- IBM eServer xSeries 335

这些系统还包含 Integrated Raid Mirroring 和 Integrated Raid Mirroring Enhanced，此驱动也支持它们。SAS 控制器芯片也出现在许多基于 AMD/Opteron 的新系统中，例如 Sun 4100。请注意，此控制器可以同时驱动 SAS 和 SATA 磁盘，或两者的混合。这些控制器可用的 Integrated Raid Mirroring 至多只能算支持不佳。光纤通道控制器芯片组在多种速度和系统上受到支持。Apple Fibre Channel HBA 实际上就是 FC949ES 卡。此驱动还支持光纤通道卡的目标模式。可以通过 LSI Logic 固件工具设置核心所需角色来启用此支持，该工具确定卡可以承担的角色——不需要单独编译。

[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动为以下 NCR/Symbios SCSI 控制器芯片提供支持：

- 53C810
- 53C810A
- 53C815
- 53C820
- 53C825A
- 53C860
- 53C875
- 53C875J
- 53C885
- 53C895
- 53C895A
- 53C896
- 53C1510D

已知支持以下附加卡：

- I-O DATA SC-98/PCI（PC-98）
- I-O DATA SC-PCI（PC-98）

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以嵌入主板上，也可以位于以下附加卡之一：

- ASUS SC-200、SC-896
- Data Technology DTC3130（所有变体）
- DawiControl DC2976UW
- Diamond FirePort（全部）
- I-O DATA SC-UPCI（PC-98）
- Logitec LHA-521UA（PC-98）
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W、390U、390F、390U2B、390U2W、390U3D 和 390U3W
- Tyan S1365

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外围设备，包括硬盘、光盘、磁带驱动器（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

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
- Compaq Presario 7900 系列台式机上的内置仅 10Mbps 以太网（21143，非 MII）
- DEC Alpha 工作站上的内置 DE500-BA（21143，非 MII）
- Sun Netra X1 和 Sun Fire V100 上的内置 Sun DMFE 10/100 Mbps 以太网（DM9102A，MII）
- LinkSys EtherFast 10/100 Instant GigaDrive 上的内置以太网（DM9102，MII）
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

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter
- Intel PRO/100+ Management Adapter
- Intel PRO/100 VE Desktop Adapter
- Intel PRO/100 M Desktop Adapter
- Intel PRO/100 S Desktop、Server 和 Dual-Port Server Adapters
- Contec C-NET(PI)-100TX（PC-98）
- NEC PC-9821Ra20、Rv20、Xv13、Xv20 内置 100Base-TX（PC-98）
- NEC PC-9821X-B06（PC-98）
- Intel 主板上的许多板载网络接口

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动支持的芯片包括：

- Apple GMAC
- Sun ERI 10/100 Mbps Ethernet
- Sun GEM Gigabit Ethernet

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter “( hme”和“SUNW,hme”）
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS 和 RTL8101E 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100（8139C+）
- Compaq Evo N1015v Integrated Ethernet（8139C+）
- Corega CG-LAPCIGT Gigabit Ethernet（8169S）
- D-Link DGE-528(T) Gigabit Ethernet（8169S）
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet（8110S）
- LevelOne GNC-0105T（8169S）
- LinkSys EG1032（32 位 PCI）
- PLANEX COMMUNICATIONS Inc. GN-1200TC（8169S）
- Xterasys XN-152 10/100/1000 NIC（8169）

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton“Cheetah”EN1207D（MPX 5030/5038；RealTek 8139 兼容）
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
- KTX-9130TX 10/100 Fast Ethernet
- LevelOne FPC-0106TX
- Longshine LCS-8038TX-R
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- Nortel Networks 10/100BaseTX
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- Peppercon AG ROL-F
- Planex FNW-3603-TX
- Planex FNW-3800-TX
- SMC EZ Card 10/100 PCI 1211-TX
- SOHO（PRAGMATIC）UE-1211C

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动为基于 Sundance/Tamarack TC9021 千兆以太网控制器芯片的各种网卡提供支持，包括：

- Antares Microsystems Gigabit Ethernet
- ASUS NX1101 Gigabit Ethernet
- D-Link DL-4000 Gigabit Ethernet
- IC Plus IP1000A Gigabit Ethernet
- Sundance ST-2021 Gigabit Ethernet
- Sundance ST-2023 Gigabit Ethernet
- Sundance TC9021 Gigabit Ethernet
- Tamarack TC9021 Gigabit Ethernet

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

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都带有内置的专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他任何驱动都不支持此调制解调器。

### 3.3 令牌环接口

### 3.4 FDDI 接口

### 3.5 ATM 接口

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

FORE Systems, Inc. HE155 和 HE622 ATM 接口（[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

### 3.6 无线网络接口

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus 或 PCI 卡，但基于 AR5005VL 芯片组的卡除外。受支持卡的列表可在 [http://customerproducts.atheros.com/customerproducts/default.asp](http://customerproducts.atheros.com/customerproducts/default.asp) 找到。

[i386, amd64] Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

### 3.7 其他网络接口

### 3.8 ISDN 接口

### 3.9 串行接口

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件
- SAB82532：异步模式下基于 Siemens SAB 82532 的串行通信控制器。
- Z8530：异步模式下基于 Zilog 8530 的串行通信控制器。

### 3.10 声音设备

[snd_audiocs(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_audiocs&sektion=4&format=html) 驱动支持以下音频设备：

- 基于 SBus 的 UltraSPARC 上的 CS4231
- 基于 PCI/EBus 的 UltraSPARC 上的 CS4231

[snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html) 驱动支持以下声卡：

- Creative CT5880-A
- Creative CT5880-C
- Creative CT5880-D
- Creative CT5880-E
- Creative SB AudioPCI CT4730
- Ensoniq AudioPCI ES1370
- Ensoniq AudioPCI ES1371-A
- Ensoniq AudioPCI ES1371-B
- Ensoniq AudioPCI ES1373-A
- Ensoniq AudioPCI ES1373-B
- Ensoniq AudioPCI ES1373-8

### 3.11 摄像头和视频采集设备

### 3.12 USB 设备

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
- Sony i.LINK（CXD1947）
- Sony i.LINK（CXD3222）
- Sun PCIO-2（RIO 1394）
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
- VIA Fire II（VT6306）

串行总线协议 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 杂项

OpenFirmware 控制台（ofwcons 驱动）

本文档及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

有关本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
