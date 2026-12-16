# FreeBSD 6.3-RELEASE powerpc 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#PROC-POWERPC)
- [3 支持的设备](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#DISK)
  - [3.2 以太网接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#ETHERNET)
  - [3.3 令牌环接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#TOKENRING)
  - [3.4 FDDI 接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#FDDI)
  - [3.5 ATM 接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#ATM)
  - [3.6 无线网络接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#WLAN)
  - [3.7 其他网络接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#MISC-NETWORK)
  - [3.8 ISDN 接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#ISDN)
  - [3.9 串行接口](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#SERIAL)
  - [3.10 声音设备](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#SOUND)
  - [3.11 摄像头与视频采集设备](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#CAMERA)
  - [3.12 USB 设备](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#USB)
  - [3.13 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#FIREWIRE)
  - [3.14 蓝牙设备](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#BLUETOOTH)
  - [3.15 加密加速器](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#CRYPTO-ACCEL)
  - [3.16 杂项](https://www.freebsd.org/releases/6.3R/hardware-powerpc.html#MISC)

本文档为初步文档，尚不完整，仍需补充内容。

## 1 引言

本文档包含 FreeBSD 6.3-RELEASE 在 PowerPC 硬件平台（也称为 FreeBSD/powerpc 6.3-RELEASE）上的硬件兼容性说明。文中列出了已知可在该平台上工作的设备，并附有一些引导时内核定制说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含 PowerPC 硬件平台特有的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

本节所需的信息尚待汇编。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.282.2.17 2007/09/13 16:25:43 brueffer Exp $
```

本节描述目前已知 FreeBSD 在 PowerPC 平台上支持的设备。其他配置也可能工作，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

文中尽可能列出适用于各设备或各类设备的驱动。如果该驱动在 FreeBSD 基本发行版中配有手册页（大多数应当如此），此处会给出引用。有关特定设备型号、控制器等的受支持情况，可查阅手册页。

> **注意**
>
> 本文档中的设备列表由 FreeBSD 手册页自动生成。因此，受多个驱动支持的设备可能会重复出现。

### 3.1 磁盘控制器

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

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片常见于许多系统的板载设备中，包括：

- Dell PowerEdge 1750 至 2850
- IBM eServer xSeries 335

这些系统还带有 Integrated Raid Mirroring 与 Integrated Raid Mirroring Enhanced，本驱动同样支持。SAS 控制器芯片也见于许多基于 AMD/Opteron 的新系统，例如 Sun 4100。注意，该控制器可同时驱动 SAS 与 SATA 磁盘，也可混用两者。这些控制器提供的 Integrated Raid Mirroring 支持至多只能算不完善。光纤通道控制器芯片组在多种速率和系统中均有支持。Apple Fibre Channel HBA 实际上就是 FC949ES 卡。本驱动还支持光纤通道卡的目标模式。启用该支持时，可通过 LSI Logic 固件工具设定核心所需的角色，该工具决定卡能承担哪些角色，无需单独编译。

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可嵌入主板，也可位于下列附加卡上：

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

所有受支持的 SCSI 控制器均完整支持 SCSI-I、SCSI-II 和 SCSI-III 外围设备，包括硬盘、光盘、磁带驱动器（含 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下类型的 CD-ROM 系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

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
- Netgear FA101
- Planex UE-200TX
- Sandberg USB to Network Link（型号 133-06）
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172 的 USB 以太网适配器，包括：

- Buffalo（Melco Inc.）LUA-U2-KTX
- D-Link DUB-E100，修订版 A
- LinkSys USB200M
- Netgear FA120
- Sitecom LN-029
- System TALKS Inc. SGC-X2UL

[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

- Belkin F5U011/F5U111
- CATC Netmate
- CATC Netmate II
- SmartBridges SmartLink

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
- Compaq Presario 7900 系列台式机上仅支持 10Mbps 的内置以太网（21143，非 MII）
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

[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

- 3Com 3c19250
- 3Com 3c460 HomeConnect Ethernet USB Adapter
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
- Peracom USB Ethernet Adapter
- Psion Gold Port USB Ethernet adapter
- SMC 2102USB、2104USB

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

- Accton“Cheetah”EN1207D（MPX 5030/5038；RealTek 8139 克隆）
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

3C656 系列 CardBus 卡与 3C556 系列 MiniPCI 卡均内置专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动及其他任何驱动都不支持该调制解调器。

### 3.3 令牌环接口

### 3.4 FDDI 接口

### 3.5 ATM 接口

### 3.6 无线网络接口

[i386, amd64] Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

### 3.7 其他网络接口

### 3.8 ISDN 接口

### 3.9 串行接口

### 3.10 声音设备

### 3.11 摄像头与视频采集设备

### 3.12 USB 设备

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237（Aladdin-V）
- AMD-756
- OPTi 82C861（FireLink）
- NEC uPD 9210
- CMD Tech 670（USB0670）
- CMD Tech 673（USB0673）
- NVIDIA nForce3
- Sun PCIO-2（RIO USB）

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB（PIIX4）
- Intel 82371SB（PIIX3）
- VIA 83C572

[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持以下设备：

- Diamond MultiMedia Rio 500
- Diamond MultiMedia Rio 600
- Diamond MultiMedia Rio 800

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转换线缆提供支持，包括以下内容：

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Canon BJ F850、S600
- Canon LBP-1310、350
- Entrega USB 转并口打印机适配器
- Hewlett-Packard HP Deskjet 3420（P/N：C8947A #ABJ）
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C、880C、820C、730C

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

由于 USB 扫描仪没有标准设备类别，本驱动只能识别 USB ID 明确列于驱动自身表格中的设备。迄今支持以下设备：

- Acer Acerscan：320U、620U、640U、640BT、1240U、C310U；
- AGFA SnapScan：1212U、1236U、e20、e25、e26、e40、e50、e52、SnapScan Touch；
- Avision 1200U
- Canon CanoScan：D660U、N656U、N676U、N1220U、LIDE 20、LIDE 25、LIDE 30；
- Epson Perfection：610、636U / 636Photo、640U、1200U / 1200Photo、1240U / 1240Photo、1250、1260、1270、1600、1640SU、1650、1660、1670、2480、3200、3500、3590、4200、4990；
- Epson：GT-8400UF、GT-9300UF、GT-9700F；
- Epson Stylus：Photo RX425、CX3650、DX-5000、DX-5050、DX-6000、DX-6050（可能还有 CX-5000 和 DX-3800..DX-7000 系列中的更多型号）；
- Hewlett Packard：Photosmart S20
- Hewlett Packard Scanjet：2200C、3300C、3400CSE、4100C、4200C、4300C、5200C、5300C、5400C、6200C、6300C、8200C、8250C、8290C；
- KYE ColorPage Vivid-Pro
- Microtek Phantom：336CX、C6；
- Microtek ScanMaker：V6UL V6USL、X6U；
- Minolta 5400
- Mustek：600 CU、1200 CU、1200 UB、1200 USB；
- Mustek BearPaw：1200F、1200TA；
- NatSemi BearPaw 1200
- Nikon CoolScan LS40 ED
- Primax 6200
- Primax Colorado：1200u、600u、USB 19200、USB 9600；
- Primax：G2-200、G2-300、G2-600、G2600、G2E-300、G2E-3002、G2E-600、G2E600、G2X-300、G600、ReadyScan 636i；
- Ultima 1200 UB Plus
- UMAX Astra：1220U、1236U、2000U、2100U、2200U、3400；
- Visioneer OneTouch：3000、5300、7600、6100、6200、8100、8600；

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持 USB 大容量存储设备，包括：

- ADTEC Stick Drive AD-UST32M、64M、128M、256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory "PicoDrive" GH-UFD32M、64M、128M
- IBM 32MB USB Memory Key（P/N 22P5296）
- IBM 256MB USB Drive（MSYSTEM DiskOnKey2）
- IBM ThinkPad USB Portable CD-ROM Drive（P/N 33L5151）
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM Drive DVR-iUH2（仅 CDROM、DVD-RAM）
- I-O DATA USB x6 CD-RW Drive CDRW-i64/USB（仅 CDROM）
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI、HDP-i40P/CI
- Iomega USB Zip 100/250 驱动器
- Iomega Zip750 USB2.0 驱动器
- Keian USB1.1/2.0 3.5 英寸 HDD Case KU350A
- Kurouto Shikou USB 2.5 英寸 HDD Case GAWAP2.5PS-USB2.0
- LaCie P3 HardDrive USB 200GB
- Logitec LDR-H443U2 DVD-RAM/-R/+R/-RW/+RW 驱动器
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW Unit LDR-N21FU2（仅 CDROM）
- MELCO USB Flash Disk "ClipDrive"，RUF-C32M、-C64M、-C128M、-C256M、-C512M
- MELCO USB Flash Disk "PetitDrive"，RUF-32M、-64M、-128M、-256Mm
- MELCO USB2.0 Flash Disk "PetitDrive2"，RUF-256M/U2、-512M/U2
- MELCO USB2.0 MO Drive MO-CH640U2
- Matshita CF-VFDU03 软驱
- Merlin SM300 MP3/WMA 播放器（256Mb）
- Microtech International, Inc. USB-SCSI-HD 50 USB 转 SCSI 线缆
- Motorola E398 手机（TransFlash 存储卡）
- NOVAC USB2.0 2.5/3.5 英寸 HDD Case NV-HD351U
- PNY Attache Flash Drive
- Panasonic（“Matshita FDD CF-VFDU03”）
- Panasonic KXL-CB20AN Portable DVD-ROM/CD-R/RW
- Panasonic KXL-CB35AN（DVD-ROM 和 CD-R/RW）
- Panasonic USB2.0 Portable CD-RW Drive KXL-RW40AN（仅 CDROM）
- Panasonic 软驱
- Qware BeatZkey! Pro
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1、U2-MDK1B
- SanDisk SDDR-31（Compact Flash）
- SanDisk SDDR-75（仅 Compact Flash 端口可用）
- Sitecom CN-300 MultiFlash（MMC/SD、SmartMedia、CF、MemoryStick）
- Sony Portable CD-R/RW Drive CRX10U（仅 CDROM）
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Time DPA20B MP3 播放器（1Gb）
- Trek Thumbdrive 8MB
- VAIO 软驱（包括 Y-E Data Flashbuster-U）
- Y-E Data 软驱（720/1.44/2.88Mb）

支持的数字相机包括：

- Asahi Optical（PENTAX）Optio 230 和 330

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

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 杂项

本文档及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

有关本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
