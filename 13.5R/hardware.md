# FreeBSD 13.5-RELEASE 硬件兼容列表

## 引言

本文档包含 FreeBSD 13.5 的硬件兼容性说明。其中列出了 FreeBSD 支持的硬件平台，以及各类硬件设备（存储控制器、网络接口等），并给出这些设备的已知可用型号。

## 支持的处理器和系统板

本节提供关于各架构所支持的具体处理器和系统的架构专属信息。

### 64 位 x86（amd64）架构支持

FreeBSD 支持 AMD64（“Hammer”）和 Intel EM64T 架构。AMD64（又称 x86-64）是受完全支持的 Tier 1 架构。AMD64 支持所有现代 x86 处理器。本发行版整合了多项优化和增强功能，以充分发挥基于 FreeBSD/amd64 系统的全部能力，在各类工作负载下提供更佳性能。

### 32 位 x86（i386）架构支持

在 FreeBSD 持续演进并为现代架构优化的同时，我们仍致力于在本发行版中维护对老牌 i386（x86）架构的支持。尽管 i386 硬件日益少见，但对于仍依赖该架构的用户而言，无论是在遗留系统中还是在特定应用场景下，FreeBSD 仍是一个可靠且通用的选择。

### 64 位 ARM（aarch64）架构支持

FreeBSD 将 64 位 ARM（又称 arm64 或 AArch64）作为 Tier-1 架构予以支持。

FreeBSD 目前支持以下设备：

Ampere Computing：

- Altra
- eMAG

Allwinner（64 位），更多支持信息请参阅 [Allwinner Wiki 页面](https://wiki.freebsd.org/arm/Allwinner)：

- Allwinner A64 SoC
- A64-Olinuxino
- Orange Pi PC2
- Pine A64
- Pine A64+
- Pine A64+ 2GB
- Pine A64-LTS
- SOPINE
- NanoPi A64
- OrangePi PC2
- NanoPI K1 Plus
- Pine H64
- Orange Pi 3 LTS

AWS / Annapurna Labs：

- Graviton
- Graviton 2
- Graviton 3

Microsoft：

- Windows Dev Kit 2023

NXP Semiconductors：

- LS1028A SoC
- LS1046A SoC
- LS1088A SoC
- LX2160A SoC
- Conclusive Engineering WHLE-LS1
- SolidRun HoneyComb LX2
- Traverse Technologies Ten64

Raspberry Pi，更多支持信息请参阅 [Raspberry Pi Wiki 页面](https://wiki.freebsd.org/arm/Raspberry%20Pi)：

- Raspberry Pi 3
- Raspberry Pi 4

RockChip（64 位），更多支持信息请参阅 [RockChip Wiki 页面](https://wiki.freebsd.org/arm/RockChip)：

- RK3328 SoC
- RK3399 SoC
- NanoPC-T4
- NanoPi R2S
- NanoPi R2S-Plus
- NanoPi R4S
- Radxa
- Pinebook Pro
- Rock64
- RockPro64

Zedboard Zynq 7000 SoC

### 32 位 ARM（armv6、armv7）架构支持

FreeBSD 目前支持以下设备：

Allwinner（32 位），更多支持信息请参阅 [Allwinner Wiki 页面](https://wiki.freebsd.org/arm/Allwinner)：

- Allwinner A10 SoC
- Allwinner A13/R8 SoC
- Allwinner A20 SoC
- Allwinner A31 & A31s SoC
- Allwinner A83T SoC
- Allwinner H3 & H2+ SoC
- Allwinner H5 SoC
- Allwinner H6 SoC
- Cubieboard
- A10-OlinuXino-Lime
- A13-OLinuXino
- Banana Pi
- CubieBoard 2
- Lamobo R1
- Olimex A20 SOM
- PCDuino3
- BananaPi M3
- Orange Pi +2E
- OrangePi One
- Orange Pi One Lite
- Orange Pi PC
- Orange Pi Zero
- NanoPI NEO

NXP i.MX6（32 位），更多支持信息请参阅 [NXP i.MX6 Wiki 页面](https://wiki.freebsd.org/arm/imx6)：

- Wandboard
- CuBox i
- HummingBoard

Raspberry Pi，更多支持信息请参阅 [Raspberry Pi Wiki 页面](https://wiki.freebsd.org/arm/Raspberry%20Pi)：

- Raspberry Pi 1
- Raspberry Pi 2
- Raspberry Pi Zero
- RPi Zero W

### RISC-V 架构支持

FreeBSD 对 RISC-V 的支持标志着这款开源操作系统发展中的一个重要里程碑。FreeBSD 是首个在源码树内提供可引导 RISC-V 支持的操作系统，彰显了其拥抱新兴硬件架构的承诺。

FreeBSD 目前支持以下平台：

- HiFive Unleashed (SiFive FU540)
- HiFive Unmatched (SiFive FU740)
- Spike
- QEMU

更多支持信息请参阅 [RISC-V Wiki 页面](https://wiki.freebsd.org/riscv)。

### PowerPC 架构支持

许多 PowerPC 平台受到支持，包括但不限于：

- Apple PowerMac G4 及更新型号。
- IBM POWER4 及更新型号（使用 pseries VM 平台）。
- IBM POWER8 及更新型号（裸机 powernv）
  - 大部分开发工作使用 Raptor TALOS-II 完成
- 嵌入式 NXP QorIQ 和 PowerQUICC III（MPC85XX、Pxxx）
  - 在 AmigaOne X5000 和 AmigaOne A1222 上测试完成

## 支持的设备

本节介绍当前已知受 FreeBSD 支持的设备。其他配置也可能可用，但尚未经过测试。欢迎对本列表提出反馈、更新和修正。

在可能的情况下，列出适用于每个设备或每类设备的驱动。如果相关驱动在 FreeBSD 基本发行版中拥有手册页（多数驱动都有），此处会给出引用。关于所支持设备、控制器等具体型号的信息，可在手册页中查阅。

> **注意**：
>
> 本文档中的设备列表由 FreeBSD 手册页自动生成。这意味着部分由多个驱动支持的设备可能会出现多次。

### 磁盘控制器

[amd64、i386] IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持的控制器包括：

- Adaptec AAC-364
- Adaptec RAID 2045
- Adaptec RAID 2405
- Adaptec RAID 2445
- Adaptec RAID 2805
- Adaptec RAID 3085
- Adaptec RAID 31205
- Adaptec RAID 31605
- Adaptec RAID 5085
- Adaptec RAID 51205
- Adaptec RAID 51245
- Adaptec RAID 51605
- Adaptec RAID 51645
- Adaptec RAID 52445
- Adaptec RAID 5405
- Adaptec RAID 5445
- Adaptec RAID 5805
- Adaptec SAS RAID 3405
- Adaptec SAS RAID 3805
- Adaptec SAS RAID 4000SAS
- Adaptec SAS RAID 4005SAS
- Adaptec SAS RAID 4800SAS
- Adaptec SAS RAID 4805SAS
- Adaptec SATA RAID 2020SA ZCR
- Adaptec SATA RAID 2025SA ZCR
- Adaptec SATA RAID 2026ZCR
- Adaptec SATA RAID 2410SA
- Adaptec SATA RAID 2420SA
- Adaptec SATA RAID 2610SA
- Adaptec SATA RAID 2620SA
- Adaptec SATA RAID 2810SA
- Adaptec SATA RAID 2820SA
- Adaptec SATA RAID 21610SA
- Adaptec SCSI RAID 2020ZCR
- Adaptec SCSI RAID 2025ZCR
- Adaptec SCSI RAID 2120S
- Adaptec SCSI RAID 2130S
- Adaptec SCSI RAID 2130SLP
- Adaptec SCSI RAID 2230SLP
- Adaptec SCSI RAID 2200S
- Adaptec SCSI RAID 2240S
- Adaptec SCSI RAID 3230S
- Adaptec SCSI RAID 3240S
- Adaptec SCSI RAID 5400S
- Dell CERC SATA RAID 2
- Dell PERC 2/Si
- Dell PERC 2/QC
- Dell PERC 3/Si
- Dell PERC 3/Di
- Dell PERC 320/DC
- HP ML110 G2 (Adaptec SATA RAID 2610SA)
- HP NetRAID 4M
- IBM ServeRAID 8i
- IBM ServeRAID 8k
- IBM ServeRAID 8s
- ICP RAID ICP5045BL
- ICP RAID ICP5085BL
- ICP RAID ICP5085SL
- ICP RAID ICP5125BR
- ICP RAID ICP5125SL
- ICP RAID ICP5165BR
- ICP RAID ICP5165SL
- ICP RAID ICP5445SL
- ICP RAID ICP5805BL
- ICP RAID ICP5805SL
- ICP ICP5085BR SAS RAID
- ICP ICP9085LI SAS RAID
- ICP ICP9047MA SATA RAID
- ICP ICP9067MA SATA RAID
- ICP ICP9087MA SATA RAID
- ICP ICP9014RO SCSI RAID
- ICP ICP9024RO SCSI RAID
- Legend S220
- Legend S230
- Sun STK RAID REM
- Sun STK RAID EM
- SG-XPCIESAS-R-IN
- SG-XPCIESAS-R-EX
- AOC-USAS-S4i
- AOC-USAS-S8i
- AOC-USAS-S4iR
- AOC-USAS-S8iR
- AOC-USAS-S8i-LP
- AOC-USAS-S8iR-LP

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 驱动支持的控制器包括：

- Adaptec ASR-6405(T|E)
- Adaptec ASR-6445
- Adaptec ASR-6805(T|E|Q|TQ)
- Adaptec ASR-7085
- Adaptec ASR-7805(Q)
- Adaptec ASR-70165
- Adaptec ASR-71605(E|Q)
- Adaptec ASR-71685
- Adaptec ASR-72405
- Adaptec Series 8 系列卡

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 `SCSI` 主适配器芯片和 `SCSI` 控制器卡：

- Adaptec `AIC7770` 主适配器芯片
- Adaptec `AIC7850` 主适配器芯片
- Adaptec `AIC7860` 主适配器芯片
- Adaptec `AIC7870` 主适配器芯片
- Adaptec `AIC7880` 主适配器芯片
- Adaptec `AIC7890` 主适配器芯片
- Adaptec `AIC7891` 主适配器芯片
- Adaptec `AIC7892` 主适配器芯片
- Adaptec `AIC7895` 主适配器芯片
- Adaptec `AIC7896` 主适配器芯片
- Adaptec `AIC7897` 主适配器芯片
- Adaptec `AIC7899` 主适配器芯片
- Adaptec `274X(W)`
- Adaptec `274X(T)`
- Adaptec `2910`
- Adaptec `2915`
- Adaptec `2920C`
- Adaptec `2930C`
- Adaptec `2930U2`
- Adaptec `2940`
- Adaptec `2940J`
- Adaptec `2940N`
- Adaptec `2940U`
- Adaptec `2940AU`
- Adaptec `2940UW`
- Adaptec `2940UW Dual`
- Adaptec `2940UW Pro`
- Adaptec `2940U2W`
- Adaptec `2940U2B`
- Adaptec `2950U2W`
- Adaptec `2950U2B`
- Adaptec `19160B`
- Adaptec `29160B`
- Adaptec `29160N`
- Adaptec `3940`
- Adaptec `3940U`
- Adaptec `3940AU`
- Adaptec `3940UW`
- Adaptec `3940AUW`
- Adaptec `3940U2W`
- Adaptec `3950U2`
- Adaptec `3960`
- Adaptec `39160`
- Adaptec `3985`
- Adaptec `4944UW`
- 许多带有板载 `SCSI` 支持的主板

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动支持具有 PCI 类别 1（大容量存储）、子类 6（SATA）和编程接口 1（AHCI）的 AHCI 兼容控制器。

此外，它与 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 的 atamarvell 和 atajmicron 驱动协作，支持传统 PATA + AHCI-SATA 组合控制器的 AHCI 部分，例如 JMicron JMB36x 和 Marvell 88SE61xx。

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动还支持使用 Intel Rapid Storage Technology（RST）充当 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 的 PCI 桥的 AHCI 设备。要使用 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 设备，必须将 BIOS 中的 SATA 模式从 RST 设为 AHCI，或者接受因中断共享而在启用 RST 时的性能表现。FreeBSD 会自动检测处于 RST 模式且带有此扩展的 AHCI 设备。此时，[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 会将 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 子设备挂接到 [ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 设备上。

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下设备：

- Adaptec `AIC7901` 主适配器芯片
- Adaptec `AIC7901A` 主适配器芯片
- Adaptec `AIC7902` 主适配器芯片
- Adaptec `29320` 主适配器
- Adaptec `39320` 主适配器
- 许多带有板载 `SCSI` 支持的主板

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
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Elite 1650 (Series 4xx)
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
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
- Intel RAID Controller SRCS16
- Intel RAID Controller SRCU42X

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动支持以下卡：

- ARC-1110
- ARC-1120
- ARC-1130
- ARC-1160
- ARC-1170
- ARC-1110ML
- ARC-1120ML
- ARC-1130ML
- ARC-1160ML
- ARC-1200
- ARC-1201
- ARC-1203
- ARC-1210
- ARC-1212
- ARC-1213
- ARC-1214
- ARC-1216
- ARC-1220
- ARC-1222
- ARC-1223
- ARC-1224
- ARC-1226
- ARC-1230
- ARC-1231
- ARC-1260
- ARC-1261
- ARC-1270
- ARC-1280
- ARC-1210ML
- ARC-1220ML
- ARC-1231ML
- ARC-1261ML
- ARC-1280ML
- ARC-1380
- ARC-1381
- ARC-1680
- ARC-1681
- ARC-1880
- ARC-1882
- ARC-1883
- ARC-1884
- ARC-1886

当前受支持的 ATA/SATA 控制器芯片如下：

Acard：

> ATP850P, ATP860A, ATP860R, ATP865A, ATP865R.

ALI：

> M5228, M5229, M5281, M5283, M5287, M5288, M5289.

AMD：

> AMD756, AMD766, AMD768, AMD8111, CS5536.

ATI：

> IXP200, IXP300, IXP400, IXP600, IXP700, IXP800.

CMD：

> CMD646, CMD646U2, CMD648, CMD649.

Cypress：

> Cypress 82C693.

Cyrix：

> Cyrix 5530.

HighPoint：

> HPT302, HPT366, HPT368, HPT370, HPT371, HPT372, HPT372N, HPT374.

Intel：

> 6300ESB, 31244, PIIX, PIIX3, PIIX4, ESB2, ICH, ICH0, ICH2, ICH3, ICH4, ICH5, ICH6, ICH7, ICH8, ICH9, ICH10, SCH, PCH.

ITE：

> IT8211F, IT8212F, IT8213F.

JMicron：

> JMB360, JMB361, JMB363, JMB365, JMB366, JMB368.

Marvell：

> 88SE6101, 88SE6102, 88SE6111, 88SE6121, 88SE6141, 88SE6145.

National：

> SC1100.

NetCell：

> NC3000, NC5000.

nVidia：

> nForce, nForce2, nForce2 MCP, nForce3, nForce3 MCP, nForce3 Pro, nForce4, MCP51, MCP55, MCP61, MCP65, MCP67, MCP73, MCP77, MCP79, MCP89.

Promise：

> PDC20246, PDC20262, PDC20263, PDC20265, PDC20267, PDC20268, PDC20269, PDC20270, PDC20271, PDC20275, PDC20276, PDC20277, PDC20318, PDC20319, PDC20371, PDC20375, PDC20376, PDC20377, PDC20378, PDC20379, PDC20571, PDC20575, PDC20579, PDC20580, PDC20617, PDC20618, PDC20619, PDC20620, PDC20621, PDC20622, PDC40518, PDC40519, PDC40718, PDC40719.

ServerWorks：

> HT1000, ROSB4, CSB5, CSB6, K2, Frodo4, Frodo8.

Silicon Image：

> SiI0680, SiI3112, SiI3114, SiI3512.

SiS：

> SIS180, SIS181, SIS182, SIS5513, SIS530, SIS540, SIS550, SIS620, SIS630, SIS630S, SIS633, SIS635, SIS730, SIS733, SIS735, SIS745, SIS961, SIS962, SIS963, SIS964, SIS965.

VIA：

> VT6410, VT6420, VT6421, VT82C586, VT82C586B, VT82C596, VT82C596B, VT82C686, VT82C686A, VT82C686B, VT8231, VT8233, VT8233A, VT8233C, VT8235, VT8237, VT8237A, VT8237S, VT8251, CX700, VX800, VX855, VX900.

上述部分芯片可配置为 AHCI 模式。此时它们改由 [ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动支持。

未知的 ATA 芯片组以 PIO 模式支持；如果存在标准的 busmaster DMA 寄存器且其中包含有效的设置，DMA 也会启用，但最高模式限制为 UDMA33，因为无法得知芯片组的能力以及如何对其进行编程。

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持的控制器包括：

- Compaq Smart Array 5300（仅简单模式）
- Compaq Smart Array 532
- Compaq Smart Array 5i
- HP Smart Array 5312
- HP Smart Array 6i
- HP Smart Array 641
- HP Smart Array 642
- HP Smart Array 6400
- HP Smart Array 6400 EM
- HP Smart Array E200
- HP Smart Array E200i
- HP Smart Array P212
- HP Smart Array P220i
- HP Smart Array P222
- HP Smart Array P230i
- HP Smart Array P400
- HP Smart Array P400i
- HP Smart Array P410
- HP Smart Array P410i
- HP Smart Array P411
- HP Smart Array P420
- HP Smart Array P420i
- HP Smart Array P421
- HP Smart Array P430
- HP Smart Array P430i
- HP Smart Array P431
- HP Smart Array P530
- HP Smart Array P531
- HP Smart Array P600
- HP Smart Array P721m
- HP Smart Array P731m
- HP Smart Array P800
- HP Smart Array P812
- HP Smart Array P830
- HP Smart Array P830i
- HP Modular Smart Array 20 (MSA20)
- HP Modular Smart Array 500 (MSA500)

> **注意**：
>
> [amd64、i386] 支持从这些控制器引导。不支持 EISA 适配器。

[esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动支持的控制器包括：

- Tekram DC390
- Tekram DC390T

[hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动支持以下 SAS 控制器：

- HighPoint RocketRAID 271x 系列
- HighPoint RocketRAID 272x 系列
- HighPoint RocketRAID 274x 系列
- HighPoint RocketRAID 276x 系列
- HighPoint RocketRAID 278x 系列

[hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动支持以下 SAS 和 SATA RAID 控制器：

- HighPoint RocketRAID 4522
- HighPoint RocketRAID 4521
- HighPoint RocketRAID 4520
- HighPoint RocketRAID 4322
- HighPoint RocketRAID 4321
- HighPoint RocketRAID 4320
- HighPoint RocketRAID 4311
- HighPoint RocketRAID 4310
- HighPoint RocketRAID 3640
- HighPoint RocketRAID 3622
- HighPoint RocketRAID 3620

[hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动还支持以下已停止生命周期（End-of-Life）的 SAS 和 SATA RAID 控制器：

- HighPoint RocketRAID 4211
- HighPoint RocketRAID 4210
- HighPoint RocketRAID 3560
- HighPoint RocketRAID 3540
- HighPoint RocketRAID 3530
- HighPoint RocketRAID 3522
- HighPoint RocketRAID 3521
- HighPoint RocketRAID 3520
- HighPoint RocketRAID 3511
- HighPoint RocketRAID 3510
- HighPoint RocketRAID 3410
- HighPoint RocketRAID 3320
- HighPoint RocketRAID 3220
- HighPoint RocketRAID 3122
- HighPoint RocketRAID 3120
- HighPoint RocketRAID 3020

[hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动支持以下 ATA RAID 控制器：

- HighPoint RocketRAID 182x 系列

[hptnr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptnr&sektion=4&format=html) 驱动支持以下 SATA 控制器：

- HighPoint DC7280 系列
- HighPoint Rocket R750 系列

[hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动支持以下 RAID 控制器：

- RocketRAID 172x 系列
- RocketRAID 174x 系列
- RocketRAID 2210
- RocketRAID 222x 系列
- RocketRAID 2240
- RocketRAID 230x 系列
- RocketRAID 231x 系列
- RocketRAID 232x 系列
- RocketRAID 2340
- RocketRAID 2522

以下控制器由 [ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动支持：

- Compaq SMART Array 221
- Compaq Integrated SMART Array Controller
- Compaq SMART Array 4200
- Compaq SMART Array 4250ES
- Compaq SMART 3200 Controller
- Compaq SMART 3100ES Controller
- Compaq SMART-2/DH Controller
- Compaq SMART-2/SL Controller
- Compaq SMART-2/P Controller

[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动支持的控制器包括：

- Intel RAID Controller SRCMR
- Intel Server RAID Controller U3-l (SRCU31a)
- Intel Server RAID Controller U3-1L (SRCU31La)
- Intel Server RAID Controller U3-2 (SRCU32)
- 所有过去和未来版本的 Intel 和 ICP RAID 控制器。

- Intel RAID Controller SRCU21（已停产）
- Intel RAID Controller SRCU31（旧版本，不兼容）
- Intel RAID Controller SRCU31L（旧版本，不兼容）

SRCU31 和 SRCU31L 可通过 Intel 提供的固件更新进行升级。

[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动支持的控制器包括：

- IBM ServeRAID 3H
- ServeRAID 4L/4M/4H
- ServeRAID Series 5
- ServeRAID 6i/6M
- ServeRAID 7t/7k/7M

较新的 ServeRAID 控制器由 [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 或 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持。

[isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动为 Intel C600 `SAS` 控制器提供支持。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持的卡包括：

Qlogic 2422

> 光纤 4Gb Fibre Channel PCI-X 卡。

Qlogic 246x（又名 2432）

> 光纤 4Gb Fibre Channel PCIe 卡。

Qlogic 256x（又名 2532）

> 光纤 8Gb Fibre Channel PCIe 卡。

Qlogic 267x/836x（又名 2031/8031）

> 光纤 16Gb FC/FCoE PCIe 卡。

Qlogic 2690/2692/2694（又名 2684/2692）

> 光纤 16Gb Fibre Channel PCIe 卡。

Qlogic 2740/2742/2764（又名 2722/2714）

> 光纤 32Gb Fibre Channel PCIe 卡。

Qlogic QLE2770/QLE2772（又名 2812）

> 光纤 32Gb Fibre Channel PCIe 卡。

Qlogic QLE2774（又名 2814）

> 光纤 32Gb Fibre Channel PCIe 卡。

Qlogic QLE2870/QLE2872（又名 2812）

> 光纤 64Gb Fibre Channel PCIe 卡。

Qlogic QLE2874（又名 2814）

> 光纤 64Gb Fibre Channel PCIe 卡。

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 1078
- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- LSI MegaRAID SAS 9240
- LSI MegaRAID SAS 9260
- Dell PERC5
- Dell PERC6
- IBM ServeRAID M1015 SAS/SATA
- IBM ServeRAID M1115 SAS/SATA
- IBM ServeRAID M5015 SAS/SATA
- IBM ServeRAID M5110 SAS/SATA
- IBM ServeRAID-MR10i
- Intel RAID Controller SRCSAS18E
- Intel RAID Controller SROMBSAS18E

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
- RAIDarray 230 控制器，即 Ultra-SCSI DEC KZPAC-AA（1 通道，4MB 缓存）、KZPAC-CA（3 通道，4MB）、KZPAC-CB（3 通道，8MB 缓存）

支持所有主要的固件版本（2.x、3.x、4.x 和 5.x），但始终建议将控制器升级到可用的最新固件。

未列出的兼容 Mylex 控制器应可工作，但尚未验证。

> **注意**：
>
> [amd64、i386] 支持从这些控制器引导。不支持 EISA 适配器。

[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动支持的控制器包括：

- Mylex AcceleRAID 160
- Mylex AcceleRAID 170
- Mylex AcceleRAID 352
- Mylex eXtremeRAID 2000
- Mylex eXtremeRAID 3000

未列出的兼容 Mylex 控制器应可工作，但尚未验证。

以下控制器由 [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 驱动支持：

- Broadcom Ltd./Avago Tech (LSI) SAS 3004（4 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3008（8 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3108（8 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3216（16 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3224（24 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3316（16 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3324（24 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 3408（8 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3416（16 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3508（8 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3516（16 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3616（16 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3708（8 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3716（16 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3816（16 端口 SAS/PCIe）
- Broadcom Ltd./Avago Tech (LSI) SAS 3916（16 端口 SAS/PCIe）

以下控制器由 [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动支持：

- Broadcom Ltd./Avago Tech (LSI) SAS 2004（4 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 2008（8 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 2108（8 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 2116（16 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 2208（8 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SAS 2308（8 端口 SAS）
- Broadcom Ltd./Avago Tech (LSI) SSS6200 固态存储
- Intel Integrated RAID Module RMS25JB040
- Intel Integrated RAID Module RMS25JB080
- Intel Integrated RAID Module RMS25KB040
- Intel Integrated RAID Module RMS25KB080

以下控制器由 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持：

- LSI Logic 53c1030、LSI Logic LSI2x320-X（单通道和双通道 Ultra320 `SCSI`）
- LSI Logic AS1064、LSI Logic AS1068（`SAS/SATA`）
- LSI Logic FC909（1Gb/s `Fibre Channel`）
- LSI Logic FC909A（双通道 1Gb/s `Fibre Channel`）
- LSI Logic FC919、LSI Logic 7102XP-LC（单通道 2Gb/s `Fibre Channel`）
- LSI Logic FC929、LSI Logic FC929X、LSI Logic 7202XP-LC（双通道 2Gb/s `Fibre Channel`）
- LSI Logic FC949X（双通道 4Gb/s `Fibre Channel`）
- LSI Logic FC949E、LSI Logic FC949ES（双通道 4Gb/s `Fibre Channel PCI-Express`）

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 `Ultra 320 SCSI` 控制器芯片可见于许多系统的板载设备，包括：

- Dell PowerEdge 1750 至 2850
- IBM eServer xSeries 335

这些系统还包含 Integrated RAID Mirroring 和 Integrated RAID Mirroring Enhanced，本驱动同样支持。

`SAS` 控制器芯片也出现在许多基于 AMD/Opteron 的新系统中，例如 Sun 4100。请注意，该控制器可同时驱动 SAS 和 SATA 驱动器，或两者的混合。这些控制器可用的 Integrated RAID Mirroring 支持最多只能算差强人意。

`Fibre Channel` 控制器芯片组支持多种速度和系统。`Apple` Fibre Channel HBA 实际上就是 `FC949ES` 卡。

本驱动还支持 Fibre Channel 卡的目标模式。可通过 LSI Logic 固件工具设置核心的所需角色来启用此支持，该工具用于确定卡可承担的角色——无需单独编译。

[mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 驱动支持以下硬件：

[ Thunderbolt 6Gb/s MR 控制器 ]

- LSI MegaRAID SAS 9265
- LSI MegaRAID SAS 9266
- LSI MegaRAID SAS 9267
- LSI MegaRAID SAS 9270
- LSI MegaRAID SAS 9271
- LSI MegaRAID SAS 9272
- LSI MegaRAID SAS 9285
- LSI MegaRAID SAS 9286
- DELL PERC H810
- DELL PERC H710/P

[ Invader/Fury 12Gb/s MR 控制器 ]

- LSI MegaRAID SAS 9380
- LSI MegaRAID SAS 9361
- LSI MegaRAID SAS 9341
- DELL PERC H830
- DELL PERC H730/P
- DELL PERC H330

[mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) 驱动支持以下控制器：

Gen-I（SATA 1.5Gbps）：

- 88SX5040
- 88SX5041
- 88SX5080
- 88SX5081

Gen-II（SATA 3Gbps、NCQ、PMP）：

- 88SX6040
- 88SX6041（包括 Adaptec 1420SA）
- 88SX6080
- 88SX6081

Gen-IIe（SATA 3Gbps、NCQ、带 FBS 的 PMP）：

- 88SX6042
- 88SX7042（包括 Adaptec 1430SA）
- 88F5182 SoC
- 88F6281 SoC
- MV78100 SoC

请注意，此硬件仅对 ATA DMA 命令支持命令队列和基于 FIS 的交换。ATAPI 和非 DMA ATA 命令则按端口逐个执行。

[ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 驱动支持以下 Fibre Channel 适配器：

Emulex 16/8G FC GEN 5 HBA

> > LPe15004 FC Host Bus Adapter
> > LPe160XX FC Host Bus Adapter

Emulex 32/16G FC GEN 6 HBA

> > LPe3100X FC Host Bus Adapter
> > LPe3200X FC Host Bus Adapter

Emulex 64/32G FC GEN 7 HBA

> > LPe3500X FC Host Bus Adapter

[pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 驱动支持以下硬件：

- Tachyon TS Fibre Channel 卡
- Tachyon TL Fibre Channel 卡
- Tachyon XL2 Fibre Channel 卡
- Tachyon DX2 Fibre Channel 卡
- Tachyon DX2+ Fibre Channel 卡
- Tachyon DX4+ Fibre Channel 卡
- Tachyon QX2 Fibre Channel 卡
- Tachyon QX4 Fibre Channel 卡
- Tachyon DE4 Fibre Channel 卡
- Tachyon QE4 Fibre Channel 卡
- Tachyon XL10 Fibre Channel 卡
- PMC Sierra SPC SAS-SATA 卡
- PMC Sierra SPC-V SAS-SATA 卡
- PMC Sierra SPC-VE SAS-SATA 卡
- PMC Sierra SPC-V 16 端口 SAS-SATA 卡
- PMC Sierra SPC-VE 16 端口 SAS-SATA 卡
- PMC Sierra SPC-V SAS-SATA 卡 12Gig
- PMC Sierra SPC-VE SAS-SATA 卡 12Gig
- PMC Sierra SPC-V 16 端口 SAS-SATA 卡 12Gig
- PMC Sierra SPC-VE 16 端口 SAS-SATA 卡 12Gig
- Adaptec Hialeah 4/8 端口 SAS-SATA HBA 卡 6Gig
- Adaptec Hialeah 4/8 端口 SAS-SATA RAID 卡 6Gig
- Adaptec Hialeah 8/16 端口 SAS-SATA HBA 卡 6Gig
- Adaptec Hialeah 8/16 端口 SAS-SATA RAID 卡 6Gig
- Adaptec Hialeah 8/16 端口 SAS-SATA HBA 加密卡 6Gig
- Adaptec Hialeah 8/16 端口 SAS-SATA RAID 加密卡 6Gig
- Adaptec Delray 8 端口 SAS-SATA HBA 卡 12Gig
- Adaptec Delray 8 端口 SAS-SATA HBA 加密卡 12Gig
- Adaptec Delray 16 端口 SAS-SATA HBA 卡 12Gig
- Adaptec Delray 16 端口 SAS-SATA HBA 加密卡 12Gig

[pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动支持 Promise Supertrak SX6000 ATA 硬件 RAID 控制器。

[siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动支持以下控制器芯片：

- SiI3124（PCI-X 133MHz/64bit，4 端口）
- SiI3131（PCIe 1.0 x1，1 端口）
- SiI3132（PCIe 1.0 x1，2 端口）
- SiI3531（PCIe 1.0 x1，1 端口）

[smartpqi(4)](https://man.freebsd.org/cgi/man.cgi?query=smartpqi&sektion=4&format=html) 驱动支持的控制器包括：

- HPE Gen10 Smart Array 控制器系列
- 基于 Microsemi 芯片组的 OEM 控制器

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动为以下 Symbios/LSI Logic PCI SCSI 控制器提供支持：

- `53C810`
- `53C810A`
- `53C815`
- `53C825`
- `53C825A`
- `53C860`
- `53C875`
- `53C876`
- `53C895`
- `53C895A`
- `53C896`
- `53C897`
- `53C1000`
- `53C1000R`
- `53C1010-33`
- `53C1010-66`
- `53C1510D`

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以内嵌于主板，也可以位于以下附加卡之一：

- ASUS SC-200, SC-896
- Data Technology DTC3130（所有变体）
- DawiControl DC2976UW
- Diamond FirePort（全部）
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, 和 390U3W
- Tyan S1365

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动支持以下 SATA RAID 控制器：

- AMCC 的 3ware 9500S-4LP
- AMCC 的 3ware 9500S-8
- AMCC 的 3ware 9500S-8MI
- AMCC 的 3ware 9500S-12
- AMCC 的 3ware 9500S-12MI
- AMCC 的 3ware 9500SX-4LP
- AMCC 的 3ware 9500SX-8LP
- AMCC 的 3ware 9500SX-12
- AMCC 的 3ware 9500SX-12MI
- AMCC 的 3ware 9500SX-16ML
- AMCC 的 3ware 9550SX-4LP
- AMCC 的 3ware 9550SX-8LP
- AMCC 的 3ware 9550SX-12
- AMCC 的 3ware 9550SX-12MI
- AMCC 的 3ware 9550SX-16ML
- AMCC 的 3ware 9650SE-2LP
- AMCC 的 3ware 9650SE-4LPML
- AMCC 的 3ware 9650SE-8LPML
- AMCC 的 3ware 9650SE-12ML
- AMCC 的 3ware 9650SE-16ML
- AMCC 的 3ware 9650SE-24M8

[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动支持以下 PATA/SATA RAID 控制器：

- AMCC 的 3ware 5000 系列
- AMCC 的 3ware 6000 系列
- AMCC 的 3ware 7000-2
- AMCC 的 3ware 7006-2
- AMCC 的 3ware 7500-4LP
- AMCC 的 3ware 7500-8
- AMCC 的 3ware 7500-12
- AMCC 的 3ware 7506-4LP
- AMCC 的 3ware 7506-8
- AMCC 的 3ware 7506-12
- AMCC 的 3ware 8006-2LP
- AMCC 的 3ware 8500-4LP
- AMCC 的 3ware 8500-8
- AMCC 的 3ware 8500-12
- AMCC 的 3ware 8506-4LP
- AMCC 的 3ware 8506-8
- AMCC 的 3ware 8506-8MI
- AMCC 的 3ware 8506-12
- AMCC 的 3ware 8506-12MI

[tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动支持以下 SATA/SAS RAID 控制器：

- LSI 的 3ware SAS 9750 系列

在所有受支持的 SCSI 控制器上，均完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 `sysutils/cdrtools` Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 以太网接口

[ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动支持 Attansic/Atheros L2 PCIe FastEthernet 控制器，已知支持以下硬件：

- ASUS EeePC 701
- ASUS EeePC 900

其他硬件可能可用，也可能无法使用此驱动。

[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 驱动为基于 Attansic/Atheros L1 千兆以太网控制器芯片的 LOM 提供支持，包括：

- ASUS M2N8-VMX
- ASUS M2V
- ASUS M3A
- ASUS P2-M2A590G
- ASUS P5B-E
- ASUS P5B-MX/WIFI-AP
- ASUS P5B-VMSE
- ASUS P5K
- ASUS P5KC
- ASUS P5KPL-C
- ASUS P5KPL-VM
- ASUS P5K-SE
- ASUS P5K-V
- ASUS P5L-MX
- ASUS P5DL2-VM
- ASUS P5L-VM 1394
- ASUS G2S

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- Atheros AR8131 PCI Express 千兆以太网控制器
- Atheros AR8132 PCI Express 快速以太网控制器
- Atheros AR8151 v1.0 PCI Express 千兆以太网控制器
- Atheros AR8151 v2.0 PCI Express 千兆以太网控制器
- Atheros AR8152 v1.1 PCI Express 快速以太网控制器
- Atheros AR8152 v2.0 PCI Express 快速以太网控制器
- Atheros AR8161 PCI Express 千兆以太网控制器
- Atheros AR8162 PCI Express 快速以太网控制器
- Atheros AR8171 PCI Express 千兆以太网控制器
- Atheros AR8172 PCI Express 快速以太网控制器
- Killer E2200 千兆以太网控制器
- Killer E2400 千兆以太网控制器
- Killer E2500 千兆以太网控制器

[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- Atheros AR8113 PCI Express 快速以太网控制器
- Atheros AR8114 PCI Express 快速以太网控制器
- Atheros AR8121 PCI Express 千兆以太网控制器

当前版本的 [atse(4)](https://man.freebsd.org/cgi/man.cgi?query=atse&sektion=4&format=html) 驱动支持 Altera 文档 11.1 版所述、配置了内部 FIFO 的设备中的 Ethernet MegaCore。

[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持的适配器包括：

- Abocom UFE1000, DSB650TX_NA
- Accton USB320-EC, SpeedStream
- ADMtek AN986, AN8511
- Billionton USB100, USB100LP, USB100EL, USBE100
- Corega Ether FEther USB-T, FEther USB-TX, FEther USB-TXS
- D-Link DSB-650, DSB-650TX, DSB-650TX-PNA
- Elecom LD-USBL/TX
- Elsa Microlink USB2Ethernet
- HP hn210e
- I-O Data USB ETTX
- Kingston KNU101TX
- 含有 AN986 Pegasus 芯片组的 LinkSys USB10T 适配器，USB10TA, USB10TX, USB100TX, USB100H1
- MELCO LUA-TX, LUA2-TX
- Netgear FA101
- Planex UE-200TX
- Sandberg USB to Network Link（型号 133-06）
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172/AX88178/AX88772/AX88772A/AX88772B/AX88760 的 USB 以太网适配器，包括：

AX88172：

- AboCom UF200
- Acer Communications EP1427X2
- ASIX AX88172
- ATen UC210T
- Billionton SnapPort
- Billionton USB2AR
- Buffalo (Melco Inc.) LUA-U2-KTX
- Corega USB2_TX
- D-Link DUBE100
- Goodway GWUSB2E
- JVC MP_PRX1
- LinkSys USB200M
- Netgear FA120
- Sitecom LN-029
- System TALKS Inc. SGC-X2UL

AX88178：

- ASIX AX88178
- Belkin F5D5055
- Logitec LAN-GTJ/U2A
- Buffalo (Melco Inc.) LUA3-U2-AGT
- Planex Communications GU1000T
- Sitecom Europe LN-028

AX88772：

- ASIX AX88772
- Buffalo (Melco Inc.) LUA3-U2-ATX
- D-Link DUBE100B1
- Planex UE-200TX-G
- Planex UE-200TX-G2

AX88772A：

- ASIX AX88772A
- Cisco-Linksys USB200Mv2

AX88772B：

- ASIX AX88772B
- Lenovo USB 2.0 Ethernet

AX88760：

- ASIX AX88760

ASIX Electronics AX88178A/AX88179 USB 千兆以太网适配器（[axge(4)](https://man.freebsd.org/cgi/man.cgi?query=axge&sektion=4&format=html) 驱动）

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动为基于 QLogic NetXtreme II 系列千兆以太网控制器的各种网卡提供支持，包括：

- QLogic NetXtreme II BCM5706 1000Base-SX
- QLogic NetXtreme II BCM5706 1000Base-T
- QLogic NetXtreme II BCM5708 1000Base-SX
- QLogic NetXtreme II BCM5708 1000Base-T
- QLogic NetXtreme II BCM5709 1000Base-SX
- QLogic NetXtreme II BCM5709 1000Base-T
- QLogic NetXtreme II BCM5716 1000Base-T
- Dell PowerEdge 1950 集成 BCM5708 网卡
- Dell PowerEdge 2950 集成 BCM5708 网卡
- Dell PowerEdge R710 集成 BCM5709 网卡
- HP NC370F 多功能千兆服务器适配器
- HP NC370T 多功能千兆服务器适配器
- HP NC370i 多功能千兆服务器适配器
- HP NC371i 多功能千兆服务器适配器
- HP NC373F PCIe 多功能千兆服务器适配器
- HP NC373T PCIe 多功能千兆服务器适配器
- HP NC373i 多功能千兆服务器适配器
- HP NC373m 多功能千兆服务器适配器
- HP NC374m PCIe 多功能适配器
- HP NC380T PCIe DP 多功能千兆服务器适配器
- HP NC382T PCIe DP 多功能千兆服务器适配器
- HP NC382i DP 多功能千兆服务器适配器
- HP NC382m DP 1GbE 多功能 BL-c 适配器

[amd64、i386] 基于 Broadcom BCM4401 的快速以太网适配器（[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动）

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动为基于 Broadcom BCM570x 系列千兆以太网控制器芯片的各种网卡提供支持，包括：

- 3Com 3c996-SX (1000baseSX)
- 3Com 3c996-T (10/100/1000baseTX)
- Apple Thunderbolt Display (10/100/1000baseTX)
- Apple Thunderbolt to Gigabit Ethernet Adapter (10/100/1000baseTX)
- Dell PowerEdge 1750 集成 BCM5704C 网卡 (10/100/1000baseTX)
- Dell PowerEdge 2550 集成 BCM5700 网卡 (10/100/1000baseTX)
- Dell PowerEdge 2650 集成 BCM5703 网卡 (10/100/1000baseTX)
- Dell PowerEdge R200 集成 BCM5750 网卡 (10/100/1000baseTX)
- Dell PowerEdge R300 集成 BCM5722 网卡 (10/100/1000baseTX)
- IBM x235 服务器集成 BCM5703x 网卡 (10/100/1000baseTX)
- HP Compaq dc7600 集成 BCM5752 网卡 (10/100/1000baseTX)
- HP ProLiant NC7760 嵌入式千兆网卡 (10/100/1000baseTX)
- HP ProLiant NC7770 PCI-X 千兆网卡 (10/100/1000baseTX)
- HP ProLiant NC7771 PCI-X 千兆网卡 (10/100/1000baseTX)
- HP ProLiant NC7781 嵌入式 PCI-X 千兆网卡 (10/100/1000baseTX)
- Netgear GA302T (10/100/1000baseTX)
- SysKonnect SK-9D21 (10/100/1000baseTX)
- SysKonnect SK-9D41 (1000baseSX)

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html) 驱动为基于 Broadcom NetXtreme-C 和 NetXtreme-E 系列千兆以太网控制器芯片的各种网卡提供支持，包括：

- Broadcom BCM57301 NetXtreme-C 10Gb 以太网控制器
- Broadcom BCM57302 NetXtreme-C 10Gb/25Gb 以太网控制器
- Broadcom BCM57304 NetXtreme-C 10Gb/25Gb/40Gb/50Gb 以太网控制器
- Broadcom BCM57304 NetXtreme-C 以太网虚拟功能
- Broadcom BCM57314 NetXtreme-C 以太网虚拟功能
- Broadcom BCM57402 NetXtreme-E 10Gb 以太网控制器
- Broadcom BCM57402 NetXtreme-E 以太网分区
- Broadcom BCM57404 NetXtreme-E 10Gb/25Gb 以太网控制器
- Broadcom BCM57404 NetXtreme-E 以太网虚拟功能
- Broadcom BCM57404 NetXtreme-E 分区
- Broadcom BCM57406 NetXtreme-E 10GBASE-T 以太网控制器
- Broadcom BCM57406 NetXtreme-E 分区
- Broadcom BCM57407 NetXtreme-E 10GBase-T 以太网控制器
- Broadcom BCM57407 NetXtreme-E 25Gb 以太网控制器
- Broadcom BCM57407 NetXtreme-E 分区
- Broadcom BCM57412 NetXtreme-E 分区
- Broadcom BCM57414 NetXtreme-E 以太网虚拟功能
- Broadcom BCM57414 NetXtreme-E 分区
- Broadcom BCM57416 NetXtreme-E 分区
- Broadcom BCM57417 NetXtreme-E 以太网分区
- Broadcom BCM57454 NetXtreme-E 10Gb/25Gb/40Gb/50Gb/100Gb 以太网

[bxe(4)](https://man.freebsd.org/cgi/man.cgi?query=bxe&sektion=4&format=html) 驱动为基于 QLogic NetXtreme II 系列 10Gb 以太网控制器芯片的各种网卡提供支持，包括：

- QLogic NetXtreme II BCM57710 10Gb
- QLogic NetXtreme II BCM57711 10Gb
- QLogic NetXtreme II BCM57711E 10Gb
- QLogic NetXtreme II BCM57712 10Gb
- QLogic NetXtreme II BCM57712-MF 10Gb
- QLogic NetXtreme II BCM57800 10Gb
- QLogic NetXtreme II BCM57800-MF 10Gb
- QLogic NetXtreme II BCM57810 10Gb
- QLogic NetXtreme II BCM57810-MF 10Gb
- QLogic NetXtreme II BCM57840 10Gb / 20Gb
- QLogic NetXtreme II BCM57840-MF 10Gb

[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动支持的芯片包括：

- National Semiconductor DP83065 Saturn 千兆以太网
- Sun Cassini 千兆以太网
- Sun Cassini+ 千兆以太网

目前已知可与 [cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动配合工作的附加卡包括：

- Sun GigaSwift Ethernet 1.0 MMF (Cassini Kuheen)（部件号 501-5524）
- Sun GigaSwift Ethernet 1.0 UTP (Cassini)（部件号 501-5902）
- Sun GigaSwift Ethernet UTP (GCS)（部件号 501-6719）
- Sun Quad GigaSwift Ethernet UTP (QGE)（部件号 501-6522）
- Sun Quad GigaSwift Ethernet PCI-X (QGE-X)（部件号 501-6738）

[cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动支持以下设备：

- Prolific PL-2501 Host-to-Host Bridge Controller
- Sharp Zaurus PDA
- Terayon TJ-715 DOCSIS Cable Modem
- Huawei 3G/4G LTE（例如 E3372、E5573）及其他移动网络设备

[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

- Belkin F5U011/F5U111
- CATC Netmate
- CATC Netmate II
- SmartBridges SmartLink

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动支持基于 T3 和 T3B 芯片组的 10 千兆和 1 千兆以太网适配器：

- Chelsio 10GBase-CX4
- Chelsio 10GBase-LR
- Chelsio 10GBase-SR

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动支持基于 T6 ASIC 的 100Gb 和 25Gb 以太网适配器：

- Chelsio T6225-CR
- Chelsio T6225-SO-CR
- Chelsio T62100-LP-CR
- Chelsio T62100-SO-CR
- Chelsio T62100-CR

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动支持基于 T5 ASIC 的 40Gb、10Gb 和 1Gb 以太网适配器：

- Chelsio T580-CR
- Chelsio T580-LP-CR
- Chelsio T580-LP-SO-CR
- Chelsio T560-CR
- Chelsio T540-CR
- Chelsio T540-LP-CR
- Chelsio T522-CR
- Chelsio T520-LL-CR
- Chelsio T520-CR
- Chelsio T520-SO
- Chelsio T520-BT
- Chelsio T504-BT

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动支持基于 T4 ASIC 的 10Gb 和 1Gb 以太网适配器：

- Chelsio T420-CR
- Chelsio T422-CR
- Chelsio T440-CR
- Chelsio T420-BCH
- Chelsio T440-BCH
- Chelsio T440-CH
- Chelsio T420-SO
- Chelsio T420-CX
- Chelsio T420-BT
- Chelsio T404-BT

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动支持基于 T6 ASIC 的 100Gb 和 25Gb 以太网适配器上的虚拟功能：

- Chelsio T6225-CR
- Chelsio T6225-SO-CR
- Chelsio T62100-LP-CR
- Chelsio T62100-SO-CR
- Chelsio T62100-CR

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动支持基于 T5 ASIC 的 40Gb、10Gb 和 1Gb 以太网适配器上的虚拟功能：

- Chelsio T580-CR
- Chelsio T580-LP-CR
- Chelsio T580-LP-SO-CR
- Chelsio T560-CR
- Chelsio T540-CR
- Chelsio T540-LP-CR
- Chelsio T522-CR
- Chelsio T520-LL-CR
- Chelsio T520-CR
- Chelsio T520-SO
- Chelsio T520-BT
- Chelsio T504-BT

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动支持基于 T4 ASIC 的 10Gb 和 1Gb 以太网适配器上的虚拟功能：

- Chelsio T420-CR
- Chelsio T422-CR
- Chelsio T440-CR
- Chelsio T420-BCH
- Chelsio T440-BCH
- Chelsio T440-CH
- Chelsio T420-SO
- Chelsio T420-CX
- Chelsio T420-BT
- Chelsio T404-BT

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet、AN985 Centaur、ADM9511 Centaur II 和 ADM9513 Centaur II
- ALi/ULi M5261 和 M5263
- ASIX Electronics AX88140A 和 AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009、DM9100、DM9102 和 DM9102A
- Lite-On 82c168 和 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713、98713A、98715、98715A、98715AEC-C、98725、98727 和 98732
- Xircom X3201（仅 CardBus）

目前已知可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动配合工作的网卡包括：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Compaq Presario 7900 系列台式机内置的仅 10Mbps 以太网 (21143, non-MII)
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网 (DM9102, MII)
- CNet Pro110B (ASIX AX88140A)
- CNet Pro120A (98715A 或 98713A) 和 CNet Pro120B (98715)
- Compex RL100-TX (98713 或 98713A)
- D-Link DFE-570TX (21143, MII, 四端口)
- Digital DE500-BA 10/100 (21143, non-MII)
- ELECOM Laneed LD-CBL/TXA (ADMtek AN985)
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
- Jaton XpressNet (Davicom DM9102)
- Kingston KNE100TX (21143, MII)
- Kingston KNE110TX (PNIC 82c169)
- LinkSys LNE100TX (PNIC 82c168, 82c169)
- LinkSys LNE100TX v2.0 (PNIC II 82c115)
- LinkSys LNE100TX v4.0/4.1 (ADMtek AN985 Centaur-P)
- Matrox FastNIC 10/100 (PNIC 82c168, 82c169)
- Melco LGY-PCI-TXL
- Microsoft MN-120 10/100 CardBus (ADMTek Centaur-C)
- Microsoft MN-130 10/100 PCI (ADMTek Centaur-P)
- NDC SOHOware SFA110A (98713A)
- NDC SOHOware SFA110A Rev B4 (98715AEC-C)
- NetGear FA310-TX Rev. D1, D2 或 D3 (PNIC 82c169)
- Netgear FA511
- PlaneX FNW-3602-T (ADMtek AN985)
- SMC EZ Card 10/100 1233A-TX (ADMtek AN985)
- SVEC PN102-TX (98713)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

以下 Freescale 片上系统设备中内置的千兆以太网控制器已知可与 [dtsec(4)](https://man.freebsd.org/cgi/man.cgi?query=dtsec&sektion=4&format=html) 驱动配合工作：

- P2041, P3041
- P5010, P5020

此外，以下设备预期可用，但尚未测试：

- P4080, P4040
- P5040

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572、82573、82574、82575、82576 和 82580 控制器芯片的千兆以太网适配器：

- Intel Gigabit ET 双端口服务器适配器 (82576)
- Intel Gigabit VT 四端口服务器适配器 (82575)
- Intel 单端口、双端口和四端口千兆以太网控制器 (82580)
- Intel i210 和 i211 千兆以太网控制器
- Intel i350 和 i354 千兆以太网控制器
- Intel PRO/1000 CT 网络连接 (82547)
- Intel PRO/1000 F 服务器适配器 (82543)
- Intel PRO/1000 千兆服务器适配器 (82542)
- Intel PRO/1000 GT 桌面适配器 (82541PI)
- Intel PRO/1000 MF 双端口服务器适配器 (82546)
- Intel PRO/1000 MF 服务器适配器 (82545)
- Intel PRO/1000 MF 服务器适配器 (LX) (82545)
- Intel PRO/1000 MT 桌面适配器 (82540)
- Intel PRO/1000 MT 桌面适配器 (82541)
- Intel PRO/1000 MT 双端口服务器适配器 (82546)
- Intel PRO/1000 MT 四端口服务器适配器 (82546EB)
- Intel PRO/1000 MT 服务器适配器 (82545)
- Intel PRO/1000 PF 双端口服务器适配器 (82571)
- Intel PRO/1000 PF 四端口服务器适配器 (82571)
- Intel PRO/1000 PF 服务器适配器 (82572)
- Intel PRO/1000 PT 桌面适配器 (82572)
- Intel PRO/1000 PT 双端口服务器适配器 (82571)
- Intel PRO/1000 PT 四端口服务器适配器 (82571)
- Intel PRO/1000 PT 服务器适配器 (82572)
- Intel PRO/1000 T 桌面适配器 (82544)
- Intel PRO/1000 T 服务器适配器 (82543)
- Intel PRO/1000 XF 服务器适配器 (82544)
- Intel PRO/1000 XT 服务器适配器 (82544)

用于 Elastic Network Adapter（ENA）系列的 FreeBSD 内核驱动（[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动）

Agere ET1310 千兆以太网适配器（[et(4)](https://man.freebsd.org/cgi/man.cgi?query=et&sektion=4&format=html) 驱动）

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI 适配器
- Intel PRO/100+ 管理适配器
- Intel PRO/100 VE 桌面适配器
- Intel PRO/100 VM 网络连接
- Intel PRO/100 M 桌面适配器
- Intel PRO/100 S 桌面、服务器和双端口服务器适配器
- Intel 主板上的许多板载网络接口

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动支持的芯片包括：

- Apple GMAC
- Sun GEM 千兆以太网

目前已知可与 [gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动配合工作的附加卡包括：

- Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P)（部件号 501-4373）

[genet(4)](https://man.freebsd.org/cgi/man.cgi?query=genet&sektion=4&format=html) 驱动支持 Raspberry Pi 4 Model B 及相关系统上 Broadcom BCM2711 的以太网控制器部分。它使用 BCM54213PE PHY。

[gve(4)](https://man.freebsd.org/cgi/man.cgi?query=gve&sektion=4&format=html) 驱动支持 Google Cloud Compute Engine（GCE）虚拟网卡（gVNIC）。

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动支持以下型号：

- I220-V
- I221-V
- I225-LM
- I225-LMvP(2)
- I225-V
- I225-IT, I225-IT(2)
- I225-K, I225-K(2)
- I226-LM
- I226-LMvP
- I226-V
- I226-IT
- I226-K

[ipheth(4)](https://man.freebsd.org/cgi/man.cgi?query=ipheth&sektion=4&format=html) 驱动支持以下设备：

- Apple iPhone 网络共享（所有型号）
- Apple iPad 网络共享（所有型号）

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持 Intel Ethernet 700 系列。该系列中大多数带有 SFP+/SFP28/QSFP+ 笼的适配器，其固件要求使用 Intel 认证模块；这些认证模块列于下方。驱动无法禁用此认证检查。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持配有这些 QSFP+ 模块的 40Gb 以太网适配器：

- Intel 4x10G/40G QSFP+ 40GBASE-SR4 E40GQSFPSR
- Intel 4x10G/40G QSFP+ 40GBASE-LR4 E40GQSFPLR

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持配有这些 SFP28 模块的 25Gb 以太网适配器：

- Intel 10G/25G SFP28 25GBASE-SR E25GSFP28SR
- Intel 10G/25G SFP28 25GBASE-SR E25GSFP28SRX（扩展温度）

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持配有这些 SFP+ 模块的 25Gb 和 10Gb 以太网适配器：

- Intel 1G/10G SFP+ SR FTLX8571D3BCV-IT
- Intel 1G/10G SFP+ SR AFBR-703SDZ-IN2
- Intel 1G/10G SFP+ LR FTLX1471D3BCV-IT
- Intel 1G/10G SFP+ LR AFCT-701SDZ-IN2
- Intel 1G/10G SFP+ 10GBASE-SR E10GSFPSR
- Intel 10G SFP+ 10GBASE-SR E10GSFPSRX（扩展温度）
- Intel 1G/10G SFP+ 10GBASE-LR E10GSFPLR

请注意，适配器还支持所有符合 SFF-8431 v4.1 和 SFF-8472 v10.4 规范的被动和主动限幅直接连接电缆。

这并非详尽列表；请查阅产品文档以获取最新的受支持介质列表。

[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- JMicron JMC250 PCI Express 千兆以太网控制器
- JMicron JMC251 PCI Express 千兆以太网带读卡器主机控制器
- JMicron JMC260 PCI Express 快速以太网控制器
- JMicron JMC261 PCI Express 千兆以太网带读卡器主机控制器

[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

- 3Com 3c19250
- 3Com 3c460 HomeConnect Ethernet USB Adapter
- ADS Technologies USB-10BT
- AOX USB101
- ATen UC10T
- Abocom URE 450
- Corega USB-T
- D-Link DSB-650C
- Entrega NET-USB-E45, NET-HUB-3U1E
- I/O Data USB ETT
- Kawasaki DU-H3E
- LinkSys USB10T
- Netgear EA101
- Peracom USB Ethernet Adapter
- Psion Gold Port USB Ethernet adapter
- SMC 2102USB, 2104USB

[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动支持的适配器包括：

- SMC TigerCard 1000 (SMC9462SX)
- D-Link DGE-500SX

[liquidio(4)](https://man.freebsd.org/cgi/man.cgi?query=liquidio&sektion=4&format=html) 驱动支持以下卡：

- LiquidIO II CN2350 210SV/225SV
- LiquidIO II CN2360 210SV/225SV

[mgb(4)](https://man.freebsd.org/cgi/man.cgi?query=mgb&sektion=4&format=html) 驱动支持：

- Microchip LAN7430 PCIe 千兆以太网控制器（带 PHY）
- Microchip LAN7431 PCIe 千兆以太网控制器（带 RGMII 接口）

[mlx4en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx4en&sektion=4&format=html) 驱动支持以下网络适配器：

- Mellanox ConnectX-2 (ETH)
- Mellanox ConnectX-3 (ETH)

[mlx4ib(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx4ib&sektion=4&format=html) 驱动支持以下网络适配器：

- Mellanox ConnectX-2 (IB)
- Mellanox ConnectX-3 (IB)

[mlx5en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5en&sektion=4&format=html) 驱动支持 200Gb、100Gb、50Gb、40Gb、25Gb 和 10Gb 以太网适配器。

- ConnectX-6 支持 10/20/25/40/50/56/100Gb/200Gb/s 速率。
- ConnectX-5 支持 10/20/25/40/50/56/100Gb/s 速率。
- ConnectX-4 支持 10/20/25/40/50/56/100Gb/s 速率。
- ConnectX-4 LX 支持 10/25/40/50Gb/s 速率，并降低功耗。

[mlx5ib(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5ib&sektion=4&format=html) 驱动支持 100Gb、50Gb、40Gb、25Gb 和 10Gb 网络适配器。ConnectX-4 支持：10/20/25/40/50/56/100Gb/s 速率。ConnectX-4 LX 支持：10/25/40/50Gb/s 速率（并降低功耗）：

- Mellanox MCX455A-ECAT
- Mellanox MCX456A-ECAT
- Mellanox MCX415A-CCAT
- Mellanox MCX416A-CCAT
- Mellanox MCX455A-FCAT
- Mellanox MCX456A-FCAT
- Mellanox MCX415A-BCAT
- Mellanox MCX416A-BCAT
- Mellanox MCX4131A-GCAT
- Mellanox MCX4131A-BCAT
- Mellanox MCX4121A-ACAT
- Mellanox MCX4111A-ACAT
- Mellanox MCX4121A-XCAT
- Mellanox MCX4111A-XCAT

[mos(4)](https://man.freebsd.org/cgi/man.cgi?query=mos&sektion=4&format=html) 驱动支持的适配器包括：

- Sitecom LN030

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动为基于 Marvell/SysKonnect Yukon II 千兆以太网控制器芯片的各种网卡提供支持，包括：

- D-Link 550SX 千兆以太网
- D-Link 560SX 千兆以太网
- D-Link 560T 千兆以太网
- Marvell Yukon 88E8021CU 千兆以太网
- Marvell Yukon 88E8021 SX/LX 千兆以太网
- Marvell Yukon 88E8022CU 千兆以太网
- Marvell Yukon 88E8022 SX/LX 千兆以太网
- Marvell Yukon 88E8061CU 千兆以太网
- Marvell Yukon 88E8061 SX/LX 千兆以太网
- Marvell Yukon 88E8062CU 千兆以太网
- Marvell Yukon 88E8062 SX/LX 千兆以太网
- Marvell Yukon 88E8035 快速以太网
- Marvell Yukon 88E8036 快速以太网
- Marvell Yukon 88E8038 快速以太网
- Marvell Yukon 88E8039 快速以太网
- Marvell Yukon 88E8040 快速以太网
- Marvell Yukon 88E8040T 快速以太网
- Marvell Yukon 88E8042 快速以太网
- Marvell Yukon 88E8048 快速以太网
- Marvell Yukon 88E8050 千兆以太网
- Marvell Yukon 88E8052 千兆以太网
- Marvell Yukon 88E8053 千兆以太网
- Marvell Yukon 88E8055 千兆以太网
- Marvell Yukon 88E8056 千兆以太网
- Marvell Yukon 88E8057 千兆以太网
- Marvell Yukon 88E8058 千兆以太网
- Marvell Yukon 88E8059 千兆以太网
- Marvell Yukon 88E8070 千兆以太网
- Marvell Yukon 88E8071 千兆以太网
- Marvell Yukon 88E8072 千兆以太网
- Marvell Yukon 88E8075 千兆以太网
- SysKonnect SK-9Sxx 千兆以太网
- SysKonnect SK-9Exx 千兆以太网

[muge(4)](https://man.freebsd.org/cgi/man.cgi?query=muge&sektion=4&format=html) 驱动支持：

- Microchip LAN7800 USB 3.1 千兆以太网控制器（带 PHY）
- Microchip LAN7850 USB 2.0 千兆以太网控制器（带 PHY）
- Microchip LAN7515 USB 2 集线器和千兆以太网控制器（带 PHY）

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持基于 Myricom LANai Z8E 芯片的 10 千兆以太网适配器：

- Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)
- Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)
- Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动为基于 Myson 芯片组的各种网卡提供支持。支持的型号包括：

- Myson MTD800 PCI 快速以太网芯片
- Myson MTD803 PCI 快速以太网芯片
- Myson MTD89X PCI 千兆以太网芯片

[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动支持以下 NVIDIA MCP 板载适配器：

- NVIDIA nForce MCP 网络适配器
- NVIDIA nForce MCP04 网络适配器
- NVIDIA nForce 430 MCP12 网络适配器
- NVIDIA nForce 430 MCP13 网络适配器
- NVIDIA nForce MCP51 网络适配器
- NVIDIA nForce MCP55 网络适配器
- NVIDIA nForce MCP61 网络适配器
- NVIDIA nForce MCP65 网络适配器
- NVIDIA nForce MCP67 网络适配器
- NVIDIA nForce MCP73 网络适配器
- NVIDIA nForce MCP77 网络适配器
- NVIDIA nForce MCP79 网络适配器
- NVIDIA nForce2 MCP2 网络适配器
- NVIDIA nForce2 400 MCP4 网络适配器
- NVIDIA nForce2 400 MCP5 网络适配器
- NVIDIA nForce3 MCP3 网络适配器
- NVIDIA nForce3 250 MCP6 网络适配器
- NVIDIA nForce3 MCP7 网络适配器
- NVIDIA nForce4 CK804 MCP8 网络适配器
- NVIDIA nForce4 CK804 MCP9 网络适配器

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- Addtron AEG320T
- Ark PC SOHO-GA2500T（32 位 PCI）和 SOHO-GA2000T（64 位 PCI）
- Asante FriendlyNet GigaNIX 1000TA 和 1000TPC
- D-Link DGE-500T
- Linksys EG1032，版本 1
- Netgear GA621
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX（32 位 PCI）和 TEG-PCITX2（64 位 PCI）

[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动支持以下网络适配器：

- Emulex BladeEngine 2
- Emulex BladeEngine 3
- Emulex Lancer

[qlnxe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlnxe&sektion=4&format=html) 驱动支持基于以下芯片组的 25/40/100 千兆以太网和 CNA 适配器：

- QLogic 45000 系列
- QLogic 41000 系列

[qlxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgb&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网和 CNA 适配器：

- QLogic 3200 系列
- QLogic 8200 系列

[qlxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgbe&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网和 CNA 适配器：

- QLogic 8300 系列

[qlxge(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxge&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网和 CNA 适配器：

- QLogic 8100 系列

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS、RTL8168、RTL810xE 和 RTL8111 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v 集成以太网 (8139C+)
- Corega CG-LAPCIGT 千兆以太网 (8169S)
- D-Link DGE-528(T) 千兆以太网 (8169S)
- Gigabyte 7N400 Pro2 集成千兆以太网 (8110S)
- LevelOne GNC-0105T (8169S)
- LinkSys EG1032（32 位 PCI）
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- TP-Link TG-3468 v2 千兆以太网 (8168)
- USRobotics USR997902 千兆以太网 (8169S)
- Xterasys XN-152 10/100/1000 网卡 (8169)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)
- Compaq HNE-300
- CompUSA 无名 10/100 PCI 以太网卡
- Corega FEther CB-TXD
- Corega FEtherII CB-TXD
- D-Link DFE-520TX（rev. C1）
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
- Planex FNW-3603-TX
- Planex FNW-3800-TX
- SMC EZ Card 10/100 PCI 1211-TX
- SOHO (PRAGMATIC) UE-1211C

[rtwn_usb(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn_usb&sektion=4&format=html) 驱动支持基于 Realtek RTL8188CUS/RTL8188RU/RTL8188EU/RTL8192CU/RTL8192EU/RTL8812AU/RTL8821AU 的 USB 无线网络适配器，包括：

| 网卡 | 芯片 | 总线 |
| :--- | :--- | :--- |
| Alfa AWUS036NHR v2 | RTL8188RU | USB 2.0 |
| ASUS USB-AC56 | RTL8812AU | USB 3.0 |
| ASUS USB-N10 NANO | RTL8188CUS | USB 2.0 |
| ASUS USB-N10 NANO rev B1 | RTL8188EUS | USB 2.0 |
| Asus USB-N13, rev. B1 | RTL8192CU | USB 2.0 |
| Belkin F7D1102 Surf Wireless Micro | RTL8188CUS | USB 2.0 |
| Buffalo WI-U2-433DHP | RTL8821AU | USB 2.0 |
| Buffalo WI-U2-433DM | RTL8821AU | USB 2.0 |
| Buffalo WI-U3-866D | RTL8812AU | USB 3.0 |
| D-Link DWA-121 rev C1A (N150 Nano) | RTL8188EU | USB 2.0 |
| D-Link DWA-123 rev D1 | RTL8188EU | USB 2.0 |
| D-Link DWA-125 rev D1 | RTL8188EU | USB 2.0 |
| D-Link DWA-131 | RTL8192CU | USB 2.0 |
| D-Link DWA-131 rev E1 | RTL8192EU | USB 2.0 |
| D-Link DWA-171 rev A1 | RTL8821AU | USB 2.0 |
| D-Link DWA-172 rev A1 | RTL8821AU | USB 2.0 |
| D-Link DWA-180 rev A1 | RTL8812AU | USB 2.0 |
| D-Link DWA-182 rev C1 | RTL8812AU | USB 3.0 |
| Edimax EW-7811Un | RTL8188CUS | USB 2.0 |
| Edimax EW-7811UTC | RTL8821AU | USB 2.0 |
| Edimax EW-7822UAC | RTL8812AU | USB 3.0 |
| EDUP EP-AC1620 | RTL8821AU | USB 2.0 |
| Elecom WDC-150SU2M | RTL8188EU | USB 2.0 |
| EnGenius EUB1200AC | RTL8812AU | USB 3.0 |
| Foxconn WFUR6 | RTL8812AU | USB 2.0 |
| Hawking HD65U | RTL8821AU | USB 2.0 |
| Hercules Wireless N USB Pico | RTL8188CUS | USB 2.0 |
| I-O Data WN-AC867U | RTL8812AU | USB 3.0 |
| Linksys WUSB6300 | RTL8812AU | USB 3.0 |
| NEC AtermWL900U PA-WL900U | RTL8812AU | USB 3.0 |
| Netgear A6100 | RTL8821AU | USB 2.0 |
| Netgear WNA1000M | RTL8188CUS | USB 2.0 |
| Mercusys MW150US | RTL8188EU | USB 2.0 |
| Planex GW-900D | RTL8812AU | USB 3.0 |
| Realtek RTL8192CU | RTL8192CU | USB 2.0 |
| Realtek RTL8188CUS | RTL8188CUS | USB 2.0 |
| Sitecom WLA-7100 | RTL8812AU | USB 3.0 |
| TP-Link Archer T2U Nano | RTL8821AU | USB 2.0 |
| TP-Link Archer T2U v3 | RTL8821AU | USB 2.0 |
| TP-Link Archer T4U | RTL8812AU | USB 3.0 |
| TP-Link Archer T4U v2 | RTL8812AU | USB 3.0 |
| TP-Link Archer T4UH v1 | RTL8812AU | USB 3.0 |
| TP-Link Archer T4UH v2 | RTL8812AU | USB 3.0 |
| TP-Link TL-WN722N v2 | RTL8188EU | USB 2.0 |
| TP-LINK TL-WN723N v3 | RTL8188EU | USB 2.0 |
| TP-LINK TL-WN725N v2 | RTL8188EU | USB 2.0 |
| TP-LINK TL-WN727N v5 | RTL8188EU | USB 2.0 |
| TP-LINK TL-WN821N v4 | RTL8192CU | USB 2.0 |
| TP-LINK TL-WN821N v5 | RTL8192EU | USB 2.0 |
| TP-LINK TL-WN822N v4 | RTL8192EU | USB 2.0 |
| TP-LINK TL-WN823N v1 | RTL8192CU | USB 2.0 |
| TP-LINK TL-WN823N v2 | RTL8192EU | USB 2.0 |
| TRENDnet TEW-805UB | RTL8812AU | USB 3.0 |
| ZyXEL NWD6605 | RTL8812AU | USB 3.0 |

[rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动支持基于 RealTek RTL8150 的 USB 以太网适配器，包括：

- Buffalo (Melco Inc.) LUA-KTX
- Green House GH-USB100B
- LinkSys USB100M
- Billionton 10/100 FastEthernet USBKR2

[sfxge(4)](https://man.freebsd.org/cgi/man.cgi?query=sfxge&sektion=4&format=html) 驱动支持所有基于 Solarflare SFC9000 系列控制器的 10Gb 以太网适配器。

[sge(4)](https://man.freebsd.org/cgi/man.cgi?query=sge&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- SiS190 快速以太网控制器
- SiS191 快速/千兆以太网控制器

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器及嵌入式控制器，也支持基于 National Semiconductor DP83815 (MacPhyter) 和 DP83816 芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630、635 和 735 主板芯片组
- Soekris Engineering net45xx、net48xx、lan1621 和 lan1641

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

- 3Com 3C940 单端口 1000baseT 适配器
- 3Com 3C2000-T 单端口 1000baseT 适配器
- Belkin F5D5005 单端口 1000baseT 适配器
- D-Link DGE-530T 单端口 1000baseT 适配器
- Linksys（版本 2）单端口 1000baseT 适配器
- SK-9521 SK-NET GE-T 单端口 1000baseT 适配器
- SK-9821 SK-NET GE-T 单端口 1000baseT 适配器
- SK-9822 SK-NET GE-T 双端口 1000baseT 适配器
- SK-9841 SK-NET GE-LX 单端口单模光纤适配器
- SK-9842 SK-NET GE-LX 双端口单模光纤适配器
- SK-9843 SK-NET GE-SX 单端口多模光纤适配器
- SK-9844 SK-NET GE-SX 双端口多模光纤适配器
- SMC 9452TX 单端口 1000baseT 适配器

[smsc(4)](https://man.freebsd.org/cgi/man.cgi?query=smsc&sektion=4&format=html) 驱动支持以下设备：

- 基于 LAN9500、LAN9500A、LAN9505 和 LAN9505A 的以太网适配器
- 基于 LAN89530、LAN9530 和 LAN9730 的以太网适配器
- 带集成 USB 集线器的 LAN951x 以太网适配器

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器及嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动为基于 Sundance/Tamarack TC9021 千兆以太网控制器芯片的各种网卡提供支持，包括：

- Antares Microsystems 千兆以太网
- ASUS NX1101 千兆以太网
- D-Link DL-4000 千兆以太网
- IC Plus IP1000A 千兆以太网
- Sundance ST-2021 千兆以太网
- Sundance ST-2023 千兆以太网
- Sundance TC9021 千兆以太网
- Tamarack TC9021 千兆以太网

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动支持基于 Alteon Tigon I 和 II 芯片的千兆以太网适配器。[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动已在以下适配器上测试：

- 3Com 3c985-SX 千兆以太网适配器 (Tigon 1)
- 3Com 3c985B-SX 千兆以太网适配器 (Tigon 2)
- Alteon AceNIC V 千兆以太网适配器 (1000baseSX)
- Alteon AceNIC V 千兆以太网适配器 (1000baseT)
- Digital EtherWORKS 1000SX PCI 千兆适配器
- Netgear GA620 千兆以太网适配器 (1000baseSX)
- Netgear GA620T 千兆以太网适配器 (1000baseT)

以下适配器也应受支持，但尚未测试：

- Asante GigaNIX1000T 千兆以太网适配器
- Asante PCI 1000BASE-SX 千兆以太网适配器
- Farallon PN9000SX 千兆以太网适配器
- NEC 千兆以太网
- Silicon Graphics PCI 千兆以太网适配器

以下 Freescale 片上系统设备中内置的千兆以太网控制器已知可与 [tsec(4)](https://man.freebsd.org/cgi/man.cgi?query=tsec&sektion=4&format=html) 驱动配合工作：

- MPC8349
- MPC8533, MPC8541, MPC8555

该控制器的增强版本（eTSEC）集成于以下设备，同样受此驱动支持：

- MPC8548, MPC8572

[u3g(4)](https://man.freebsd.org/cgi/man.cgi?query=u3g&sektion=4&format=html) 驱动支持以下适配器：

- Option GT 3G Fusion、GT Fusion Quad 等（仅 3G 部分，不含 WLAN）
- Option GT 3G、GT 3G Quad 等
- Vodafone Mobile Connect Card 3G
- Vodafone Mobile Broadband K3772-Z
- Qualcomm Inc. CDMA MSM
- QUECTEL EC25, EM05, EM12-G, EP06-E。
- Huawei B190, E180v, E220, E3372, E3372v153, E5573Cs322, `('<Huawei Mobile>')`
- Novatel U740, MC950D, X950D 等
- Sierra MC875U, MC8775U 等

（完整支持卡列表请参阅 **/sys/dev/usb/serial/u3g.c**，其中按上述各厂商分别列出。）

受支持的 3G 卡提供 ppp 或 mpd 连接所需的调制解调器端口，并根据具体设备提供额外端口以实现其他功能（额外命令端口、诊断端口、SIM 工具包端口）。

其中一些设备还包含由 [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持的大容量存储设备，内含 Windows 和 Mac OS X 驱动。设备以磁盘模式（TruInstall、ZeroCD 等）启动，需要额外命令才能切换到调制解调器模式。如果你的设备没有自动切换，请尝试添加 quirk。请参阅 [usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 和 [usb_quirk(4)](https://man.freebsd.org/cgi/man.cgi?query=usb_quirk&sektion=4&format=html)。

[udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动支持以下适配器：

- Corega FEther USB-TXC
- ShanTou ST268 USB NIC

[ufoma(4)](https://man.freebsd.org/cgi/man.cgi?query=ufoma&sektion=4&format=html) 驱动支持的设备包括：

- SHARP FOMA SH902i
- KYOCERA PHS AH-K3001V（又名 Kyopon）
- SANYO Vodafone3G V801SA

[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动应可与大多数 Option 设备配合工作。以下设备已经过验证：

- Option GlobeSurfer iCON 7.2（新固件）
- Option GlobeTrotter Max 7.2（新固件）
- Option iCON 225
- Option iCON 452
- Option iCON 505

该设备具有一个称为“Zero-CD”的大容量存储设备，其中包含 Microsoft Windows 驱动；这是设备的默认模式。[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动会自动将设备从“Zero-CD”模式切换到调制解调器模式。可通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 将 *hw.usb.uhso.auto_switch* 设为 0 来禁用此行为。

[urndis(4)](https://man.freebsd.org/cgi/man.cgi?query=urndis&sektion=4&format=html) 驱动支持许多 Android 设备的“网络共享”（tethering）功能。

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动支持基于 VIA Networking VT6120、VT6122、VT6130 和 VT6132 的千兆以太网适配器，包括：

- VIA Networking 主板集成千兆以太网
- ZyXEL GN650-T 64 位 PCI 千兆以太网卡 (ZX1701)
- ZyXEL GN670-T 32 位 PCI 千兆以太网卡 (ZX1702)

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- AOpen/Acer ALN-320
- D-Link DFE520-TX
- D-Link DFE530-TX
- Hawking Technologies PN102TX
- Soekris Engineering net5501

[vte(4)](https://man.freebsd.org/cgi/man.cgi?query=vte&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- DM&P Vortex86 RDC R6040 快速以太网控制器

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
- 3Com 3c905-TX、3c905B-TX 3c905C-TX、3c920B-EMB 和 3c920B-EMB-WNM 嵌入式适配器

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动及任何其他 FreeBSD 驱动均不支持该调制解调器。

### 无线网络接口

[amd64、i386] Cisco/Aironet 802.11b 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus、ExpressCard、PCI 和 PCIe 卡，但基于 AR5005VL 芯片组的卡除外。

以下卡属于 [ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html) 模块支持的卡：

| 网卡 | 芯片 | 总线 | 标准 |
| :--- | :--- | :--- | :--- |
| Aztech WL830PC | AR5212 | CardBus | b/g |
| D-Link DWL-A650 | AR5210 | CardBus | a |
| D-Link DWL-AB650 | AR5211 | CardBus | a/b |
| D-Link DWL-A520 | AR5210 | PCI | a |
| D-Link DWL-AG520 | AR5212 | PCI | a/b/g |
| D-Link DWL-AG650 | AR5212 | CardBus | a/b/g |
| D-Link DWL-G520B | AR5212 | PCI | b/g |
| D-Link DWL-G650B | AR5212 | CardBus | b/g |
| Elecom LD-WL54AG | AR5212 | Cardbus | a/b/g |
| Elecom LD-WL54 | AR5211 | Cardbus | a |
| Fujitsu E5454 | AR5212 | Cardbus | a/b/g |
| Fujitsu FMV-JW481 | AR5212 | Cardbus | a/b/g |
| Fujitsu E5454 | AR5212 | Cardbus | a/b/g |
| HP NC4000 | AR5212 | PCI | a/b/g |
| I/O Data WN-AB | AR5212 | CardBus | a/b |
| I/O Data WN-AG | AR5212 | CardBus | a/b/g |
| I/O Data WN-A54 | AR5212 | CardBus | a |
| Linksys WMP55AG | AR5212 | PCI | a/b/g |
| Linksys WPC51AB | AR5211 | CardBus | a/b |
| Linksys WPC55AG | AR5212 | CardBus | a/b/g |
| NEC PA-WL/54AG | AR5212 | CardBus | a/b/g |
| Netgear WAG311 | AR5212 | PCI | a/b/g |
| Netgear WAB501 | AR5211 | CardBus | a/b |
| Netgear WAG511 | AR5212 | CardBus | a/b/g |
| Netgear WG311 (aka WG311v1) | AR5212 | PCI | b/g |
| Netgear WG311v2 | AR5212 | PCI | b/g |
| Netgear WG311T | AR5212 | PCI | b/g |
| Netgear WG511T | AR5212 | CardBus | b/g |
| Orinoco 8480 | AR5212 | CardBus | a/b/g |
| Orinoco 8470WD | AR5212 | CardBus | a/b/g |
| Proxim Skyline 4030 | AR5210 | CardBus | a |
| Proxim Skyline 4032 | AR5210 | PCI | a |
| Samsung SWL-5200N | AR5212 | CardBus | a/b/g |
| SMC SMC2735W | AR5210 | CardBus | a |
| Sony PCWA-C700 | AR5212 | Cardbus | a/b |
| Sony PCWA-C300S | AR5212 | Cardbus | b/g |
| Sony PCWA-C500 | AR5210 | Cardbus | a |
| 3Com 3CRPAG175 | AR5212 | CardBus | a/b/g |
| TP-LINK TL-WDN4800 | AR9380 | PCIe | a/b/g/n |

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

| 网卡 | 芯片 | 总线 | 标准 |
| :--- | :--- | :--- | :--- |
| Apple Airport Extreme | BCM4306 | PCI | b/g |
| Apple Airport Extreme | BCM4318 | PCI | b/g |
| ASUS WL-100g | BCM4306 | CardBus | b/g |
| ASUS WL-138g | BCM4318 | PCI | b/g |
| Buffalo WLI-CB-G54S | BCM4318 | CardBus | b/g |
| Buffalo WLI-PCI-G54S | BCM4306 | PCI | b/g |
| Compaq R4035 onboard | BCM4306 | PCI | b/g |
| Dell Wireless 1390 | BCM4311 | Mini PCI | b/g |
| Dell Wireless 1470 | BCM4318 | Mini PCI | b/g |
| Dell Truemobile 1300 r2 | BCM4306 | Mini PCI | b/g |
| Dell Truemobile 1400 | BCM4309 | Mini PCI | b/g |
| HP nx6125 | BCM4319 | PCI | b/g |
| Linksys WPC54G Ver 3 | BCM4318 | CardBus | b/g |
| Linksys WPC54GS Ver 2 | BCM4318 | CardBus | b/g |
| TRENDnet TEW-401PCplus | BCM4306 | CardBus | b/g |
| US Robotics 5411 | BCM4318 | CardBus | b/g |

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动使用 Broadcom 固件的旧 v3 版本。虽然此旧固件支持大多数 BCM43xx 部件，但 [bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动在其支持的新款芯片上表现更好。如果你使用的是较旧的 Broadcom 芯片组（BCM4301、BCM4303 和 BCM4306 rev 2），则必须使用 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动。[bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 使用的 v4 版固件不支持这些芯片。

[bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

| 网卡 | 芯片 | 总线 | 标准 |
| :--- | :--- | :--- | :--- |
| Apple Airport Extreme | BCM4318 | PCI | b/g |
| ASUS WL-138g | BCM4318 | PCI | b/g |
| Buffalo WLI-CB-G54S | BCM4318 | CardBus | b/g |
| Dell Wireless 1390 | BCM4311 | Mini PCI | b/g |
| Dell Wireless 1470 | BCM4318 | Mini PCI | b/g |
| Dell Truemobile 1400 | BCM4309 | Mini PCI | b/g |
| HP Compaq 6715b | BCM4312 | PCI | b/g |
| HP nx6125 | BCM4319 | PCI | b/g |
| Linksys WPC54G Ver 3 | BCM4318 | CardBus | b/g |
| Linksys WPC54GS Ver 2 | BCM4318 | CardBus | b/g |
| US Robotics 5411 | BCM4318 | CardBus | b/g |

使用较旧 Broadcom 芯片组（BCM4301、BCM4303 和 BCM4306 rev 2）的用户必须使用 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html)，因为 v4 版固件不支持这些芯片。较新的固件太大，无法装入这些旧芯片。

[i386、amd64] Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386、amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

[i386、amd64] Intel Dual Band Wireless AC 3160/7260/7265 IEEE 802.11ac 网络适配器（[iwm(4)](https://man.freebsd.org/cgi/man.cgi?query=iwm&sektion=4&format=html) 驱动）

[i386、amd64] Intel Wireless WiFi Link 4965AGN IEEE 802.11n PCI 网络适配器（[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动）

[i386、amd64] Marvell Libertas IEEE 802.11b/g PCI 网络适配器（[malo(4)](https://man.freebsd.org/cgi/man.cgi?query=malo&sektion=4&format=html) 驱动）

Marvell 88W8363 IEEE 802.11n 无线网络适配器（[mwl(4)](https://man.freebsd.org/cgi/man.cgi?query=mwl&sektion=4&format=html) 驱动）

[otus(4)](https://man.freebsd.org/cgi/man.cgi?query=otus&sektion=4&format=html) 驱动为 Atheros AR9170 USB IEEE 802.11b/g/n 无线网络适配器提供支持，包括：

3Com 3CRUSBN275

Arcadyan WN7512

CACE AirPcap Nx

D-Link DWA-130 rev D1

D-Link DWA-160 rev A1

D-Link DWA-160 rev A2

IO-Data WN-GDN/US2

NEC Aterm WL300NU-G

Netgear WNDA3100

Netgear WN111 v2

Planex GW-US300

SMC Networks SMCWUSB-N2

TP-Link TL-WN821N v1, v2

Ubiquiti SR71 USB

Unex DNUA-81

Z-Com UB81

Z-Com UB82

ZyXEL NWD-271N

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动支持基于 Ralink Technology 芯片组的 PCI/PCIe/CardBus 无线适配器，包括：

| 网卡 | MAC/BBP | 总线 |
| :--- | :------ | :--- |
| A-Link WL54H | RT2560 | PCI |
| A-Link WL54PC | RT2560 | CardBus |
| AirLink101 AWLC5025 | RT2661 | CardBus |
| AirLink101 AWLH5025 | RT2661 | PCI |
| Amigo AWI-914W | RT2560 | CardBus |
| Amigo AWI-922W | RT2560 | mini-PCI |
| Amigo AWI-926W | RT2560 | PCI |
| AMIT WL531C | RT2560 | CardBus |
| AMIT WL531P | RT2560 | PCI |
| AOpen AOI-831 | RT2560 | PCI |
| ASUS WL-107G | RT2560 | CardBus |
| ASUS WL-130g | RT2560 | PCI |
| Atlantis Land A02-PCI-W54 | RT2560 | PCI |
| Atlantis Land A02-PCM-W54 | RT2560 | CardBus |
| Belkin F5D7000 v3 | RT2560 | PCI |
| Belkin F5D7010 v2 | RT2560 | CardBus |
| Billionton MIWLGRL | RT2560 | mini-PCI |
| Canyon CN-WF511 | RT2560 | PCI |
| Canyon CN-WF513 | RT2560 | CardBus |
| CC&C WL-2102 | RT2560 | CardBus |
| CNet CWC-854 | RT2560 | CardBus |
| CNet CWP-854 | RT2560 | PCI |
| Compex WL54G | RT2560 | CardBus |
| Compex WLP54G | RT2560 | PCI |
| Conceptronic C54RC | RT2560 | CardBus |
| Conceptronic C54Ri | RT2560 | PCI |
| D-Link DWA-525 rev A2 | RT5392 | PCI |
| Digitus DN-7001G-RA | RT2560 | CardBus |
| Digitus DN-7006G-RA | RT2560 | PCI |
| E-Tech WGPC02 | RT2560 | CardBus |
| E-Tech WGPI02 | RT2560 | PCI |
| Edimax EW-7108PCg | RT2560 | CardBus |
| Edimax EW-7128g | RT2560 | PCI |
| Eminent EM3036 | RT2560 | CardBus |
| Eminent EM3037 | RT2560 | PCI |
| Encore ENLWI-G-RLAM | RT2560 | PCI |
| Encore ENPWI-G-RLAM | RT2560 | CardBus |
| Fiberline WL-400P | RT2560 | PCI |
| Fibreline WL-400X | RT2560 | CardBus |
| Gigabyte GN-WI01GS | RT2561S | mini-PCI |
| Gigabyte GN-WIKG | RT2560 | mini-PCI |
| Gigabyte GN-WMKG | RT2560 | CardBus |
| Gigabyte GN-WP01GS | RT2561S | PCI |
| Gigabyte GN-WPKG | RT2560 | PCI |
| Hawking HWC54GR | RT2560 | CardBus |
| Hawking HWP54GR | RT2560 | PCI |
| iNexQ CR054g-009 (R03) | RT2560 | PCI |
| JAHT WN-4054P | RT2560 | CardBus |
| JAHT WN-4054PCI | RT2560 | PCI |
| LevelOne WNC-0301 v2 | RT2560 | PCI |
| LevelOne WPC-0301 v2 | RT2560 | CardBus |
| Linksys WMP54G v4 | RT2560 | PCI |
| Micronet SP906GK | RT2560 | PCI |
| Micronet SP908GK V3 | RT2560 | CardBus |
| Minitar MN54GCB-R | RT2560 | CardBus |
| Minitar MN54GPC-R | RT2560 | PCI |
| MSI CB54G2 | RT2560 | CardBus |
| MSI MP54G2 | RT2560 | mini-PCI |
| MSI PC54G2 | RT2560 | PCI |
| OvisLink EVO-W54PCI | RT2560 | PCI |
| PheeNet HWL-PCIG/RA | RT2560 | PCI |
| Planex GW-NS300N | RT2860 | CardBus |
| Pro-Nets CB80211G | RT2560 | CardBus |
| Pro-Nets PC80211G | RT2560 | PCI |
| Repotec RP-WB7108 | RT2560 | CardBus |
| Repotec RP-WP0854 | RT2560 | PCI |
| SATech SN-54C | RT2560 | CardBus |
| SATech SN-54P | RT2560 | PCI |
| Sitecom WL-112 | RT2560 | CardBus |
| Sitecom WL-115 | RT2560 | PCI |
| SMC SMCWCB-GM | RT2661 | CardBus |
| SMC SMCWPCI-GM | RT2661 | PCI |
| SparkLAN WL-685R | RT2560 | CardBus |
| Surecom EP-9321-g | RT2560 | PCI |
| Surecom EP-9321-g1 | RT2560 | PCI |
| Surecom EP-9428-g | RT2560 | CardBus |
| Sweex LC500050 | RT2560 | CardBus |
| Sweex LC700030 | RT2560 | PCI |
| TekComm NE-9321-g | RT2560 | PCI |
| TekComm NE-9428-g | RT2560 | CardBus |
| Unex CR054g-R02 | RT2560 | PCI |
| Unex MR054g-R02 | RT2560 | CardBus |
| Zinwell ZWX-G160 | RT2560 | CardBus |
| Zinwell ZWX-G360 | RT2560 | mini-PCI |
| Zinwell ZWX-G361 | RT2560 | PCI |
| Zonet ZEW1500 | RT2560 | CardBus |
| Zonet ZEW1600 | RT2560 | PCI |

[rsu(4)](https://man.freebsd.org/cgi/man.cgi?query=rsu&sektion=4&format=html) 驱动为 Realtek RTL8188SU/RTL8192SU USB IEEE 802.11b/g/n 无线网络适配器提供支持，包括：

ASUS USB-N10

ASUS WL-167G V3

Belkin F7D1101 v1

D-Link DWA-131 A1

EDUP EP-MS150N(W)

Edimax EW-7622UMN

Hercules HWGUn-54

Hercules HWNUm-300

Planex GW-USNano

Sitecom WL-349 v1

Sitecom WL-353

Sweex LW154

TRENDnet TEW-646UBH

TRENDnet TEW-648UB

TRENDnet TEW-649UB

基于 Realtek RTL8192C、RTL8188E、RTL8812A 和 RTL8821A 的 PCIe IEEE 802.11b/g/n 无线网络适配器（[rtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn&sektion=4&format=html) 驱动）

[rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动支持基于 Ralink RT2501USB 和 RT2601USB 芯片组的 USB 2.0 无线适配器，包括：

| 网卡 | 总线 |
| :--- | :--- |
| 3Com Aolynk WUB320g | USB |
| Abocom WUG2700 Ta | USB |
| Airlink101 AWLL5025 | USB |
| ASUS WL-167g ver 2 | USB |
| Belkin F5D7050 ver 3 | USB |
| Belkin F5D9050 ver 3 | USB |
| Buffalo WLI-U2-SG54HP | USB |
| Buffalo WLI-U2-SG54HG | USB |
| Buffalo WLI-U2-G54HP | USB |
| Buffalo WLI-UC-G | USB |
| CNet CWD-854 ver F | USB |
| Conceptronic C54RU ver 2 | USB |
| Corega CG-WLUSB2GO | USB |
| D-Link DWA-110 | USB |
| D-Link DWA-111 | USB |
| D-Link DWL-G122 rev C1 | USB |
| D-Link WUA-1340 | USB |
| Digitus DN-7003GR | USB |
| Edimax EW-7318USG | USB |
| Gigabyte GN-WB01GS | USB |
| Gigabyte GN-WI05GS | USB |
| Hawking HWUG1 | USB |
| Hawking HWU54DM | USB |
| Hercules HWGUSB2-54-LB | USB |
| Hercules HWGUSB2-54V2-AP | USB |
| LevelOne WNC-0301USB v3 | USB |
| Linksys WUSB54G rev C | USB |
| Linksys WUSB54GR | USB |
| Planex GW-US54HP | USB |
| Planex GW-US54Mini2 | USB |
| Planex GW-USMM | USB |
| Senao NUB-3701 | USB |
| Sitecom WL-113 ver 2 | USB |
| Sitecom WL-172 | USB |
| Sweex LW053 | USB |
| TP-LINK TL-WN321G v1/v2/v3 | USB |

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动支持以下无线适配器：

Airlink101 AWLL6090

ASUS USB-N11

ASUS USB-N13 ver. A1

ASUS USB-N14

ASUS USB-N66

ASUS WL-160N

Belkin F5D8051 ver 3000

Belkin F5D8053

Belkin F5D8055

Belkin F6D4050 ver 1

Belkin F9L1103

Buffalo WLI-UC-AG300N

Buffalo WLI-UC-G300HP

Buffalo WLI-UC-G300N

Buffalo WLI-UC-G301N

Buffalo WLI-UC-GN

Buffalo WLI-UC-GNM

Buffalo WLI-UC-GNM2

Corega CG-WLUSB2GNL

Corega CG-WLUSB2GNR

Corega CG-WLUSB300AGN

Corega CG-WLUSB300GNM

D-Link DWA-130 rev B1

D-Link DWA-130 rev F1

D-Link DWA-140 rev B1, B2, B3, D1

D-Link DWA-160 rev B2

D-Link DWA-162

DrayTek Vigor N61

Edimax EW-7711UAn

Edimax EW-7711UTn

Edimax EW-7717Un

Edimax EW-7718Un

Edimax EW-7733UnD

Gigabyte GN-WB30N

Gigabyte GN-WB31N

Gigabyte GN-WB32L

Hawking HWDN1

Hawking HWUN1

Hawking HWUN2

Hercules HWNU-300

Linksys WUSB54GC v3

Linksys WUSB600N

Logitec LAN-W150N/U2

Mvix Nubbin MS-811N

Panda Wireless PAU06

Planex GW-USMicroN

Planex GW-US300MiniS

Sitecom WL-182

Sitecom WL-188

Sitecom WL-301

Sitecom WL-302

Sitecom WL-315

SMC SMCWUSBS-N2

Sweex LW303

Sweex LW313

TP-LINK TL-WDN3200

TP-LINK TL-WN321G v4

TP-LINK TL-WN727N v3

Unex DNUR-81

Unex DNUR-82

ZyXEL NWD2705

ZyXEL NWD210N

ZyXEL NWD270N

[uath(4)](https://man.freebsd.org/cgi/man.cgi?query=uath&sektion=4&format=html) 驱动应可与以下适配器配合工作：

| 适配器 | 芯片组 |
| :----- | :----- |
| `Compex WLU108AG` | AR5005UX |
| `Compex WLU108G` | AR5005UG |
| `D-Link DWL-G132` | AR5005UG |
| `IODATA WN-G54/US` | AR5005UG |
| `MELCO WLI-U2-KAMG54` | AR5005UX |
| `Netgear WG111T` | AR5005UG |
| `Netgear WG111U` | AR5005UX |
| `Netgear WPN111` | AR5005UG |
| `Olitec 000544` | AR5005UG |
| `PLANET WDL-U357` | AR5005UX |
| `Siemens Gigaset 108` | AR5005UG |
| `SMC SMCWUSBT-G` | AR5005UG |
| `SMC SMCWUSBT-G2` | AR5005UG |
| `SparkLAN WL-785A` | AR5005UX |
| `TP-Link TL-WN620G` | AR5005UG |
| `TRENDware International TEW-444UB` | AR5005UG |
| `TRENDware International TEW-504UB` | AR5005UX |
| `Unex Technology UR054ag` | AR5005UX |
| `ZyXEL XtremeMIMO M-202` | AR5005UX |

最新列表可在 [http://customerproducts.atheros.com/customerproducts/default.asp](http://customerproducts.atheros.com/customerproducts/default.asp) 找到。

[upgt(4)](https://man.freebsd.org/cgi/man.cgi?query=upgt&sektion=4&format=html) 驱动支持基于 GW3887 芯片组的 USB 2.0 Conexant/Intersil PrismGT 系列无线适配器，其中包括：

- Belkin F5D7050（版本 1000）
- Cohiba Proto Board
- D-Link DWL-G120 Cohiba
- FSC Connect2Air E-5400 USB D1700
- Gigaset USB Adapter 54
- Inventel UR045G
- Netgear WG111v1 (rev2)
- SMC EZ ConnectG SMC2862W-G
- Sagem XG703A
- Spinnaker DUT
- Spinnaker Proto Board

[ural(4)](https://man.freebsd.org/cgi/man.cgi?query=ural&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500USB 芯片组的 USB 2.0 无线适配器，包括：

| 网卡 | 总线 |
| :--- | :--- |
| AMIT WL532U | USB |
| ASUS WL-167g | USB |
| Belkin F5D7050 v2000 | USB |
| Buffalo WLI-U2-KG54-AI | USB |
| CNet CWD-854 | USB |
| Compex WLU54G 2A1100 | USB |
| Conceptronic C54RU | USB |
| D-Link DWL-G122 b1 | USB |
| Dynalink WLG25USB | USB |
| E-Tech WGUS02 | USB |
| Gigabyte GN-WBKG | USB |
| Hercules HWGUSB2-54 | USB |
| KCORP LifeStyle KLS-685 | USB |
| Linksys WUSB54G v4 | USB |
| Linksys WUSB54GP v4 | USB |
| MSI MS-6861 | USB |
| MSI MS-6865 | USB |
| MSI MS-6869 | USB |
| NovaTech NV-902 | USB |
| OvisLink Evo-W54USB | USB |
| SerComm UB801R | USB |
| SparkLAN WL-685R | USB |
| Surecom EP-9001-g | USB |
| Sweex LC100060 | USB |
| Tonze UW-6200C | USB |
| Zinwell ZWX-G261 | USB |
| Zonet ZEW2500P | USB |

最新列表可在 [http://ralink.rapla.net/](http://ralink.rapla.net/) 找到。

[urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动支持基于 Realtek RTL8187B/L 的无线网络设备，包括：

| 网卡 | 射频 | 总线 |
| :--- | :--- | :--- |
| Belkin F5D7050E | RTL8225 | USB |
| Linksys WUSB54GCv2 | RTL8225 | USB |
| Netgear WG111v2 | RTL8225 | USB |
| Netgear WG111v3 | RTL8225 | USB |
| Safehome WLG-1500SMA5 | RTL8225 | USB |
| Shuttle XPC Accessory PN20 | RTL8225 | USB |
| Sitecom WL168v1 | RTL8225 | USB |
| Sitecom WL168v4 | RTL8225 | USB |
| SureCom EP-9001-g(2A) | RTL8225 | USB |
| TRENDnet TEW-424UB V3.xR | RTL8225 | USB |

[i386、amd64] Intel PRO/Wireless 3945ABG MiniPCI 网络适配器（[wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动）

以下设备已知受 [zyd(4)](https://man.freebsd.org/cgi/man.cgi?query=zyd&sektion=4&format=html) 驱动支持：

3COM 3CRUSB10075

Acer WLAN-G-US1

Airlink+ AWLL3025

Airlink 101 AWLL3026

AOpen 802.11g WL54

Asus A9T 集成无线

Asus WL-159g

Belkin F5D7050 v.4000

Billion BiPAC 3011G

Buffalo WLI-U2-KG54L

CC&C WL-2203B

DrayTek Vigor 550

Edimax EW-7317UG

Edimax EW-7317LDG

Fiberline Networks WL-43OU

iNexQ UR055g

Linksys WUSBF54G

Longshine LCS-8131G3

MSI US54SE

MyTek MWU-201 USB 适配器

Philips SNU5600

Planet WL-U356

Planex GW-US54GZ

Planex GW-US54GZL

Planex GW-US54Mini

Safecom SWMULZ-5400

Sagem XG 760A

Sagem XG 76NA

Sandberg Wireless G54 USB

Sitecom WL-113

SMC SMCWUSB-G

Sweex wireless USB 54 Mbps

Tekram/Siemens USB 适配器

Telegent TG54USB

Trendnet TEW-424UB rev A

Trendnet TEW-429UB

TwinMOS G240

Unicorn WL-54G

US Robotics 5423

X-Micro XWL-11GUZX

Yakumo QuickWLAN USB

Zonet ZEW2501

ZyXEL ZyAIR G-202

ZyXEL ZyAIR G-220

### 其他网络设备

[ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动支持以下 Tau-PCI/32 WAN 适配器型号：

Cronyx Tau-PCI/32

> 两个分段/非成帧 E1 接口，其间共享 32 个 HDLC 通道，适配器总吞吐量为 2048 kbps。

Cronyx Tau-PCI/32-Lite

> 单个分段/非成帧 E1 接口，带 32 个 HDLC 通道。

[cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动支持以下 Tau-PCI WAN 适配器型号：

Cronyx Tau-PCI

> V.35 和 RS-232 接口

Cronyx Tau-PCI/R

> RS-530(RS-449) 和 X.21 接口

Cronyx Tau-PCI-L

> 一个 V.35 和 RS-232 接口，半高卡

Cronyx Tau-PCI-L/R

> 一个 RS-530(RS-449) 和 X.21 接口，半高卡

Cronyx Tau-PCI-E1

> 分段 E1 接口

Cronyx Tau-PCI-G703

> 非成帧 E1 接口

Cronyx Tau-PCI-2E1

> 分段 E1 和非成帧 E1 接口

Cronyx Tau-PCI-4E1

> 分段 E1 和非成帧 E1 接口

Cronyx Tau-PCI-E3

> E3 接口

Cronyx Tau-PCI-T3

> T3 接口

Cronyx Tau-PCI-STS1

> STS-1 接口

### 串行接口

核心组件和内核接口通过硬件接口与硬件通信。该接口作为硬件的抽象，允许使用不同的 UART 进行串行通信。

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件。
- SCC：由 [scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 设备驱动支持的串行通信控制器。

[scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动支持以下类别的 SCC：

- QUICC：Freescale/NXP QUad Integrated Communications Controller。
- Z8530：基于 Zilog 8530 的串行通信控制器。

[amd64、i386] 基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- [amd64、i386] Actiontech 56K PCI
- [amd64、i386] Avlab Technology, PCI IO 2S 和 PCI IO 4S
- [amd64、i386] Comtrol RocketPort 550
- [amd64、i386] Decision Computers PCCOM 4 端口串行和双端口 RS232/422/485
- [amd64、i386] Dolphin Peripherals 4025/4035/4036
- [amd64、i386] IC Book Labs Dreadnought 16x Lite 和 Pro
- [amd64、i386] Lava Computers 2SP-PCI/DSerial-PCI/Quattro-PCI/Octopus-550
- [amd64、i386] Middle Digital, Weasle 串行端口
- [amd64、i386] Moxa Industio CP-114、Smartio C104H-PCI 和 C168H/PCI
- [amd64、i386] NEC PK-UG-X001 和 PK-UG-X008
- [amd64、i386] Netmos NM9835 PCI-2S-550
- [amd64、i386] Oxford Semiconductor OX16PCI954 PCI UART
- [amd64、i386] Syba Tech SD-LAB PCI-4S2P-550-ECP
- [amd64、i386] SIIG Cyber I/O PCI 16C550/16C650/16C850
- [amd64、i386] SIIG Cyber 2P1S PCI 16C550/16C650/16C850
- [amd64、i386] SIIG Cyber 2S1P PCI 16C550/16C650/16C850
- [amd64、i386] SIIG Cyber 4S PCI 16C550/16C650/16C850
- [amd64、i386] SIIG Cyber Serial（单端口和双端口）PCI 16C550/16C650/16C850
- [amd64、i386] Syba Tech Ltd. PCI-4S2P-550-ECP
- [amd64、i386] Titan PCI-200H 和 PCI-800H
- [amd64、i386] US Robotics (3Com) 3CP5609 modem
- [amd64、i386] VScom PCI-400 和 PCI-800

[uark(4)](https://man.freebsd.org/cgi/man.cgi?query=uark&sektion=4&format=html) 驱动支持以下适配器：

- HL USB-RS232
- HugePine USB-UART
- KQ-U8A Data Cable
- Skymaster USB to RS232

[uchcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uchcom&sektion=4&format=html) 驱动支持以下适配器：

- HL USB-RS232

[ucycom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucycom&sektion=4&format=html) 驱动目前支持以下采用 Cypress USB 转 RS232 桥接芯片的设备：

- DeLorme Earthmate USB GPS 接收器

### 声音设备

[snd_ad1816(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&format=html) 驱动支持以下声卡：

- Analog Devices AD1816

[snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html) 驱动支持以下声卡：

- Avance Logic ALS4000

[snd_atiixp(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_atiixp&sektion=4&format=html) 驱动支持以下音频芯片组：

- ATI IXP 200
- ATI IXP 300
- ATI IXP 400

[snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 驱动支持以下声卡：

- CMedia CMI8338A
- CMedia CMI8338B
- CMedia CMI8738
- CMedia CMI8738B

[snd_cs4281(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&format=html) 驱动支持以下声卡：

- Crystal Semiconductor CS4281

[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持以下声卡：

- Crystal Semiconductor CS4280
- Crystal Semiconductor CS4610
- Crystal Semiconductor CS4611
- Crystal Semiconductor CS4614
- Crystal Semiconductor CS4615
- Crystal Semiconductor CS4622
- Crystal Semiconductor CS4624
- Crystal Semiconductor CS4630
- Genius Soundmaker 128 Value
- Hercules Game Theatre XP
- Turtle Beach Santa Cruz

部分板载 CS4610 芯片搭配的是 CS423x ISA 编解码器，而非 CS4297 AC97 编解码器。此类配置尚不受 [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持。

[snd_ds1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&format=html) 驱动支持以下声卡：

- Yamaha DS-1
- Yamaha DS-1E

[snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动支持以下声卡：

- Creative SoundBlaster Live!（EMU10K1 芯片组）
- Creative SoundBlaster Audigy（EMU10K2 芯片组）
- Creative SoundBlaster Audigy 2（EMU10K2 芯片组）
- Creative SoundBlaster Audigy 2（EMU10K3 芯片组）

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动支持以下声卡：

- Creative Sound Blaster Live!（EMU10K1 芯片组）。提供 PCM 和 MIDI 接口。
- Creative Sound Blaster Audigy（CA0100 和 CA0101 芯片组）。提供 PCM 和两个 MIDI 接口。
- Creative Sound Blaster Audigy 2 和 Creative Sound Blaster Audigy 4（CA0102 芯片组）。PCM 支持仅限于 48kHz/16 位立体声（不支持该芯片组的 192kHz/24 位部分）。
- Creative Sound Blaster Audigy 2 Value（CA0108 芯片组）。PCM 支持仅限于 48kHz/16 位立体声（不支持该芯片组的 192kHz/24 位部分）。此卡不支持 MIDI。

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动**不**支持以下声卡（尽管它们的名称与某些受支持的卡相似）：

- Creative Sound Blaster Live! 24-Bit，FreeBSD 将其识别为“`emu10k1x Soundblaster Live! 5.1`”。
- Creative Sound Blaster Audigy LS / ES，FreeBSD 将其识别为“`CA0106-DAT Audigy LS`”。
- 所有其他带有 -DAT 芯片组的 Creative 声卡。
- 所有 Creative X-Fi 系列声卡。

[snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动支持以下音频设备：

- M-Audio Audiophile 2496
- M-Audio Delta Dio 2496
- Terratec DMX 6fire

仅支持模拟播放。不支持这些卡的录音及其他功能。

[snd_envy24ht(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24ht&sektion=4&format=html) 驱动支持以下音频设备：

- Audiotrak Prodigy 7.1
- Audiotrak Prodigy 7.1 LT
- Audiotrak Prodigy 7.1 XT
- Audiotrak Prodigy HD2
- ESI Juli@
- ESI Juli@ XTe
- M-Audio Audiophile 192
- M-Audio Revolution 5.1
- M-Audio Revolution 7.1
- Terratec Aureon 5.1 Sky
- Terratec Aureon 7.1 Space
- Terratec Aureon 7.1 Universe
- Terratec PHASE 22
- Terratec PHASE 28

仅支持模拟播放。不支持这些卡的录音及其他功能。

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

[snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 驱动支持以下声卡：

- Ensoniq ESS ISA PnP/non-PnP

[snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- Forte Media FM801

[snd_gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&format=html) 驱动支持以下声卡：

- Gravis UltraSound MAX
- Gravis UltraSound PnP

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持符合 Intel HDA 规范、具有 PCI 类别 4（多媒体）和子类 3（HDA）的控制器。

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持两百多种不同的控制器和 CODEC。此处没有必要全部列出，因为在大多数情况下，具体的 CODEC 配置和布线比 CODEC 本身的类型更重要。

[snd_hdspe(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hdspe&sektion=4&format=html) 驱动支持以下音频设备：

- RME HDSPe AIO
- RME HDSPe RayDAT

[snd_ich(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ich&sektion=4&format=html) 驱动支持以下音频设备：

- AMD 768
- AMD 8111
- Intel 443MX
- Intel ICH
- Intel ICH revision 1
- Intel ICH2
- Intel ICH3
- Intel ICH4
- Intel ICH5
- Intel ICH6
- Intel ICH7
- NVIDIA nForce
- NVIDIA nForce2
- NVIDIA nForce2 400
- NVIDIA nForce3
- NVIDIA nForce3 250
- NVIDIA nForce4
- SiS 7012

[snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动支持以下 PCI 声卡：

- ESS Technology Maestro-1
- ESS Technology Maestro-2
- ESS Technology Maestro-2E

[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

[snd_mss(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_mss&sektion=4&format=html) 驱动支持以下音频设备：

- AD1845
- AD1848
- Aztech 2320
- CMedia CMI8330
- Crystal Semiconductor CS4231
- Crystal Semiconductor CS4232
- Crystal Semiconductor CS4234
- Crystal Semiconductor CS4235
- Crystal Semiconductor CS4236
- Crystal Semiconductor CS4237
- ENSONIQ SoundscapeVIVO ENS4081
- NeoMagic 256AV（非 AC97）
- OPTi 924
- OPTi 925
- OPTi 930
- OPTi 931
- OPTi 933
- Yamaha OPL-SA2
- Yamaha OPL-SA3

[snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html) 驱动支持以下音频设备：

- NeoMagic 256AV
- NeoMagic 256ZX

[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动支持以下声卡：

- Avance Asound 110
- Avance Logic ALS100+
- Avance Logic ALS120
- Creative SB16
- Creative SB32
- Creative AWE64
- Creative AWE64 Gold
- Creative ViBRA16C
- Creative ViBRA16X
- ESS ES1681
- ESS ES1688
- ESS ES1868
- ESS ES1869
- ESS ES1878
- ESS ES1879
- ESS ES1888

[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动支持以下声卡：

- ESS Solo-1（ES1938 芯片组）
- ESS Solo-1E（ES1946 芯片组）

请注意，采用 ES18xx 芯片组的较旧 ESS ISA 卡通过 [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 和/或 [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 支持。

[snd_spicds(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_spicds&sektion=4&format=html) 驱动支持以下编解码器：

- AK4358
- AK4381
- AK4396
- AK4524
- AK4528
- WM8770

[snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html) 驱动支持以下音频设备：

- Acer Labs M5451
- SIS 7018
- Trident 4DWave DX
- Trident 4DWave NX

[snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html) 驱动支持以下音频芯片组：

- VIA VT8233
- VIA VT8233A
- VIA VT8233C
- VIA VT8235
- VIA VT8237
- VIA VT8251

[snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- VIA 82C686A

[snd_vibes(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_vibes&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- S3 SonicVibes

### USB 设备

[amd64、i386] 支持多种 USB 外设；已知可用的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受到支持，即使此处未明确列出。

> **注意**：
>
> [amd64、i386] USB 以太网适配器见[以太网接口](https://www.freebsd.org/releases/13.5R/hardware.html#ethernet)一节。

> **注意**：
>
> [amd64、i386] USB 蓝牙适配器见[蓝牙](https://www.freebsd.org/releases/13.5R/hardware.html#bluetooth)一节。

Altera University Program Secure Data Card IP Core（[altera_sdcard(4)](https://man.freebsd.org/cgi/man.cgi?query=altera_sdcard&sektion=4&format=html) 驱动）

[atp(4)](https://man.freebsd.org/cgi/man.cgi?query=atp&sektion=4&format=html) 驱动为以下产品 ID 提供支持：

- PowerBook、iBook（ID：0x020e、0x020f、0x0210、0x0214、0x0215、0x0216）
- Core Duo MacBook 和 MacBook Pro（ID：0x0217、0x0218、0x0219）
- Core2 Duo MacBook 和 MacBook Pro（ID：0x021a、0x021b、0x021c）
- Core2 Duo MacBook3,1（ID：0x0229、0x022a、0x022b）
- 12 英寸 PowerBook 和 iBook（ID：0x030a、0x030b）
- 15 英寸 PowerBook（ID：0x020e、0x020f、0x0215）
- 17 英寸 PowerBook（ID：0x020d）
- 几乎所有较新的 MacBook Pro 和 Air（ID：0x0223、0x0223、0x0224、0x0224、0x0225、0x0225、0x0230、0x0230、0x0231、0x0231、0x0232、0x0232、0x0236、0x0236、0x0237、0x0237、0x0238、0x0238、0x023f、0x023f、0x0240、0x0241、0x0242、0x0243、0x0244、0x0245、0x0246、0x0247、0x0249、0x024a、0x024b、0x024c、0x024d、0x024e、0x0252、0x0252、0x0253、0x0253、0x0254、0x0254、0x0259、0x025a、0x025b、0x0262、0x0262、0x0263、0x0264、0x0290、0x0291、0x0292）

[abtn(4)](https://man.freebsd.org/cgi/man.cgi?query=abtn&sektion=4&format=html) 驱动支持以下设备上的扩展键盘按键（特殊 F 键）：

- Apple iBook 键盘
- Apple PowerBook 键盘

[akbd(4)](https://man.freebsd.org/cgi/man.cgi?query=akbd&sektion=4&format=html) 驱动支持的设备包括：

- Apple Extended Keyboard
- Apple Keyboard II
- Apple iBook 键盘
- Apple PowerBook 键盘

[ams(4)](https://man.freebsd.org/cgi/man.cgi?query=ams&sektion=4&format=html) 驱动支持的设备包括：

- Apple Mouse
- ADB Extended Mouse
- MacAlly 2 键鼠标
- Apple iBook 触控板
- Apple PowerBook 触控板

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3

[ugold(4)](https://man.freebsd.org/cgi/man.cgi?query=ugold&sektion=4&format=html) 驱动支持以下设备：

- RDing TEMPer1V1.2

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

[uipaq(4)](https://man.freebsd.org/cgi/man.cgi?query=uipaq&sektion=4&format=html) 驱动支持以下适配器：

ASUS P535 PDA

Casio BE300 PDA

Compaq IPaq PocketPC

HP Jornada 568

HP iPAQ 22xx/Jornada 548

HTC PPC6700 Modem

HTC Smart Phone

HTC Winmobile

Sharp W-ZERO3 ES Spart Phone

大多数基于 Windows CE 的手机

[amd64、i386] 使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

[amd64、i386] 集线器

[amd64、i386] 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

[amd64、i386] 其他设备

- Assist Computer Systems PC Camera C-M1
- ActiveWire I/O Board
- Creative Technology Video Blaster WebCam Plus
- D-Link DSB-R100 USB Radio（[ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) 驱动）
- Mirunet AlphaCam Plus

[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持以下设备：

- Diamond MultiMedia Rio 500
- Diamond MultiMedia Rio 600
- Diamond MultiMedia Rio 800

[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动支持的设备包括：

- 3Com 5605
- Curitel PC5740 无线调制解调器
- Kyocera AH-K3001V 手机（WILLCOM）
- Kyocera WX320K 手机（WILLCOM）
- Metricom Ricochet GS USB 无线调制解调器
- Sierra MC5720 无线调制解调器
- Yamaha 宽带无线路由器 RTW65b
- ELSA MicroLink 56k USB 调制解调器
- Sony Ericsson W810i 手机
- Sonim XP5300 Force

[amd64、i386] 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

[rtsx(4)](https://man.freebsd.org/cgi/man.cgi?query=rtsx&sektion=4&format=html) 驱动支持符合不同规范的芯片。以下芯片已经过验证：

- RTS5209
- RTS5227
- RTS5229
- RTS522A
- RTS525A
- RTS5260
- RTL8411B

以下芯片也应可工作：

- RTS5249
- RTL8402
- RTL8411

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转换线提供支持，包括：

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB 转并口打印机适配器

[ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html) 驱动支持以下适配器：

- AnyData ADU-500A EV-DO 调制解调器
- AnyData ADU-E100A（不支持 EV-DO 模式）
- Belkin F5U103
- Belkin F5U120
- e-Tek Labs Kwik232
- GoHubs GoCOM232
- Peracom 单端口串行适配器

[ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 驱动为 BWCT 控制台管理串行适配器提供支持。

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动支持以下适配器：

- B&B Electronics USB->RS422/485 适配器
- Elexol USB MOD1 和 USB MOD3
- 部分 HP 笔记本电脑附带的 HP USB 串行适配器
- Inland UAS111
- QVS USC-1000
- Buffalo PC-OP-RS / Kurouto-shikou KURO-RS 通用遥控器
- Prologix GPIB-USB 控制器

[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动支持以下设备和适配器：

- ADLINK ND-6530 USB 串行适配器
- Alcatel One Touch 535/735 手机
- Alcor AU9720 USB-RS232 串行适配器
- AlDiga AL-11U 调制解调器
- Alltronix ACM003U00 调制解调器
- Anchor 串行适配器
- ATEN UC-232A
- ATEN UC-232B
- BAFO BF-800 和 BF-810
- Belkin F5U257
- BenQ S81 手机
- Corega CG-USBRS232R 串行适配器
- Cressi Edy (Seiko) 潜水电脑
- ELECOM UC-SGT 串行适配器
- HAL Corporation Crossam2+USB 红外遥控器
- Hama USB RS-232 串行适配器
- Hamlet exaggerate XURS232
- HP LD220 销售点（POS）显示器
- IOGEAR UC-232A
- I/O DATA USB-RSAQ、USB-RSAQ2、USB-RSAQ3 和 USB-RSAQ5
- iTegno WM1080A GSM/GPRS 调制解调器
- iTegno WM2080A CDMA 调制解调器
- Leadtek 9531 GPS
- Micromax 610U 调制解调器
- Microsoft Palm 700WX
- Mobile Action MA-620 红外适配器
- Motorola 数据线
- Nokia CA-42 数据线
- OTI DKU-5 数据线
- Panasonic TY-TP50P6-S 平板显示器
- PLX CA-42 手机数据线
- PLANEX USB-RS232 URS-03
- Prolific 通用 USB 串行适配器
- Prolific 通用 USB 串行适配器（HXN）
- Prolific Pharos USB 串行适配器
- Prolific USB-Serial Controller D
- RATOC REX-USB60
- Radio Shack USB 串行线缆
- Sagem USB 串行适配器
- Samsung I330 手机底座
- Sandberg USB to Serial Link（型号 133-08）
- Sanwa KB-USB2 万用表线缆
- Siemens/BenQ EF81、SX1、X65 和 X75 手机
- Sitecom USB 串行适配器
- SMART Technologies USB 串行适配器
- Sony QN3 手机数据线
- Sony Ericsson Datapilot
- Sony Ericsson DCU-10 和 DCU-11（Susteen）USB 线缆
- SOURCENEXT KeikaiDenwa 8（带充电器和不带充电器）
- Speed Dragon USB 串行线缆
- Syntech CPT-8001C 条码扫描器
- TDK UHA6400 和 UPA9664 USB-PHS 适配器
- TRENDnet USB 转串口转换器（TU-S9）
- Tripp-Lite U209-000-R USB 串行适配器
- UIC HCR331 磁条卡读卡器
- UIC MSR206 磁条卡读卡器
- Willcom W-SIM DD PHS 终端（WS002IN）
- YC-Cable USB 串行适配器
- Zeagle N2iTion3 潜水电脑

[umcs(4)](https://man.freebsd.org/cgi/man.cgi?query=umcs&sektion=4&format=html) 驱动已在以下适配器上测试：

- ST Lab U-360 双端口串行 USB 适配器
- ST Lab U-400 四端口串行 USB 适配器

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY 集线器
- Magic Control Technology USB-232
- Sitecom USB-232

[amd64、i386] 音频设备（[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动）

以下设备应可与 [uslcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&format=html) 驱动配合工作：

- AC-Services CAN、CIS-IBUS、IBUS 和 OBD 接口
- Aerocomm Radio
- AKTACOM ACE-1001 线缆
- AMBER Wireless AMB2560
- Arkham DS-101 适配器
- Argussoft ISP
- Arygon Technologies Mifare RFID 读卡器
- AVIT Research USB-TTL 接口
- B&G H3000 数据线
- Balluff RFID 读卡器
- Baltech 读卡器
- BEI USB VCP 传感器
- Burnside Telecom Desktop Mobile
- chip45.com Crumb128 模块
- Clipsal 5000CT2、5500PACA、5500PCU、560884、5800PC、C5000CT2 和 L51xx C-Bus 家庭自动化产品
- Commander 2 EDGE(GSM) 调制解调器
- Cygnal Fasttrax GPS 和调试适配器
- DataApex MultiCOM USB 转 RS232 转换器
- Degree Controls USB 适配器
- DekTec DTA Plus VHF/UHF 升压器
- Dell DW700 GPS 接收器
- Digianswer ZigBee/802.15.4 MAC
- Dynastream ANT 开发套件
- Elan USBcount50、USBscope50、USBpulse100 和 USBwave12
- ELV USB-I2C 接口
- EMS C1007 HF RFID 控制器
- Festo CPX-USB 和 CMSP 接口
- Gemalto Prox-PU/CU 非接触式读卡器
- Helicomm IP-Link 1220-DVM
- IMS USB-RS422 适配器
- Infinity GPS-MIC-1 Radio Monophone
- INSYS 调制解调器
- IRZ SG-10 和 MC35pu GSM/GPRS 调制解调器
- Jablotron PC-60B
- Kamstrup M-Bus Master MultiPort 250D 和 Optical Eye/3 wire 公用事业仪表接口
- Kyocera GPS
- Link Instruments MS-019 和 MS-028 示波器/逻辑分析仪/码型发生器
- Lipowsky Baby-JTAG、Baby-LIN 和 HARP-1
- MEI CashFlow SC 和 Series 2000 纸币接收器
- MJS USB-TOSLINK 适配器
- MobiData GPRS USB 调制解调器
- MSD DashHawk
- Multiplex RC 适配器
- Optris MSpro LT 温度计
- Owen AC4 USB-RS485 转换器
- Pirelli DP-L10 SIP 电话
- PLX CA-42 手机线缆
- Pololu USB 转串口
- Procyon AVS Mind Machine
- Renesas RX-Stick for RX610
- Siemens MC60 数据线
- Silicon Laboratories 通用 CP2101/CP2102/CP2103/CP2104/CP2105 芯片
- Software Bisque Paramount ME
- SPORTident BSM7-D USB
- Suunto 运动仪器
- Syntech CipherLab USB 条码扫描器
- T-Com TC 300 SIP 电话
- Tams Master Easy Control
- Telegesis ETRX2USB
- Timewave HamLinkUSB
- Tracient RFID 读卡器
- Track Systems Traqmate
- Vaisala USB 仪器线缆
- VStabi 控制器
- WAGO 750-923 USB 服务线缆
- WaveSense Jazz 血糖仪
- WIENER Plein & Baus CML 数据记录器、RCM Remote 以及 PL512 和 MPOD 电源
- WMR RIGblaster Plug&Play 和 RIGtalk RT1
- Zephyr Bioharness

[uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动支持以下设备：

- Aceeca Mez1000 RDA
- Handspring Treo
- Handspring Treo 600
- Handspring Visor
- Palm I705
- Palm M125
- Palm M130
- Palm M500
- Palm M505
- Palm M515
- Palm Tungsten T
- Palm Tungsten Z
- Palm Zire
- Palm Zire 31
- Sony Clie 4.0
- Sony Clie 4.1
- Sony Clie 5.0
- Sony Clie PEG-S500C
- Sony Clie NX60
- Sony Clie S360
- Sony Clie TJ37

[uvscom(4)](https://man.freebsd.org/cgi/man.cgi?query=uvscom&sektion=4&format=html) 驱动支持以下适配器：

- DDI Pocket Air H" C@rd
- DDI Pocket Air H" C@rd 64
- NTT P-in
- NTT P-in m@ster

[xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) 驱动支持具有 PCI 类别 12（串行总线）、子类 3（USB）和编程接口 48（XHCI）的 `XHCI` 兼容控制器。

### IEEE 1394（Firewire）设备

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

[amd64、i386] 串行总线协议 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### 蓝牙设备

[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动支持所有符合蓝牙规范 v1.1 的蓝牙 USB 设备，包括：

- 3Com 3CREB96
- AIPTEK BR0R02
- EPoX BT-DG02
- Mitsumi 蓝牙 USB 适配器
- MSI MS-6967
- TDK 蓝牙 USB 适配器
- Broadcom 蓝牙 USB 适配器

### 加密加速器

[ccr(4)](https://man.freebsd.org/cgi/man.cgi?query=ccr&sektion=4&format=html) 驱动支持基于 T6 ASIC 的适配器所包含的加密加速引擎：

- Chelsio T6225-CR
- Chelsio T6225-SO-CR
- Chelsio T62100-LP-CR
- Chelsio T62100-SO-CR
- Chelsio T62100-CR

[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动支持包含 Hifn 7751、7951、7811、7955 和 7956 芯片组的各种卡，例如：

**Invertex AEON**

不再生产。曾有 128KB SRAM 型号和 2MB DRAM 型号。

**Hifn 7751**

带 512KB SRAM 的参考板。

**PowerCrypt**

配 512KB SRAM。

**XL-Crypt**

唯一基于 7811 的板卡（比 7751 更快，并带有随机数生成器）。

**NetSec 7751**

支持最多的 IPsec 会话，配有 1MB SRAM。

**Soekris Engineering vpn1201 和 vpn1211**

请参阅 [http://www.soekris.com/](http://www.soekris.com/)。包含 7951，支持对称加密和随机数运算。

**Soekris Engineering vpn1401 和 vpn1411**

请参阅 [http://www.soekris.com/](http://www.soekris.com/)。包含 7955，支持对称加密和随机数运算。

[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

**SafeNet 1141**

原始芯片组。支持 DES、Triple-DES、AES、MD5 和 SHA-1 对称加密运算、RNG、公钥运算以及完整的 IPsec 数据包处理。

**SafeNet 1741**

1141 的更快版本。

### 其他设备

[amd64、i386] 传真调制解调器/PCCARD

- MELCO IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0（gsm900/dcs1800 HSCSD 终端）

[amd64、i386] 软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

[amd64、i386] VGA 兼容显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**：
>
> 关于特定显卡及与 Xorg 兼容性的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

[amd64、i386] 键盘，包括：

- [i386] AT 式键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- [amd64、i386] PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- [amd64、i386] USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

[amd64、i386] 指针设备，包括：

- [amd64、i386] PS/2 鼠标及兼容设备，包括许多笔记本电脑指针设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- [amd64、i386] USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

> **注意**：
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 中有关于在 FreeBSD 中使用指针设备的更多信息。关于在 Xorg 中使用指针设备的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

[amd64、i386] “PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

[i386] PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

[ads111x(4)](https://man.freebsd.org/cgi/man.cgi?query=ads111x&sektion=4&format=html) 驱动为以下设备提供支持：

| ADS1013 | ADS1113 |
| :------ | :------ |
| ADS1014 | ADS1114 |
| ADS1015 | ADS1115 |

[amdsbwd(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsbwd&sektion=4&format=html) 驱动支持以下芯片组：

- AMD SB600/7x0/8x0/9x0 南桥
- AMD Axx/Hudson/Bolton FCH
- 集成于 Family 15h Models 60h-6Fh、70h-7Fh 处理器的 AMD FCH
- 集成于 Family 16h Models 00h-0Fh、30h-3Fh 处理器的 AMD FCH

[at45d(4)](https://man.freebsd.org/cgi/man.cgi?query=at45d&sektion=4&format=html) 驱动为以下设备提供支持：

- AT45DB011B
- AT45DB021B
- AT45DB041x
- AT45DB081B
- AT45DB161x
- AT45DB321x
- AT45DB321x
- AT45DB641E
- AT45DB642x

[gpioths(4)](https://man.freebsd.org/cgi/man.cgi?query=gpioths&sektion=4&format=html) 驱动为以下设备提供支持：

| DHT11 | DHT12 |
| :---- | :---- |
| DHT21 | DHT22 |
| AM3201 | AM3202 |

受支持的设备彼此相似，主要区别在于精度和分辨率。这些设备通过单根数据线通信，使用一种与 Maxim 1-wire(tm) 不兼容的自定义协议。AM320x 设备还支持连接到 i2c 总线，但本驱动仅支持单线连接方式。

[ig4(4)](https://man.freebsd.org/cgi/man.cgi?query=ig4&sektion=4&format=html) 支持基于 Synopsys DesignWare IP 的 I2C 控制器，此类控制器可见于第四代及之后的 Intel Core 处理器、Intel Bay Trail、Apollo Lake SoC 系列以及部分 AMD 系统。

[intpm(4)](https://man.freebsd.org/cgi/man.cgi?query=intpm&sektion=4&format=html) 驱动支持以下芯片组：

- Intel 82371AB/82443MX
- ATI IXP400
- AMD SB600/7x0/8x0/9x0 南桥
- AMD Axx/Hudson/Bolton FCH
- 集成于 Family 15h Models 60h-6Fh、70h-7Fh 处理器的 AMD FCH
- 集成于 Family 16h Models 00h-0Fh、30h-3Fh 处理器的 AMD FCH

[mx25l(4)](https://man.freebsd.org/cgi/man.cgi?query=mx25l&sektion=4&format=html) 驱动为以下设备提供支持：

- AT25DF641
- EN25F32
- EN25P32
- EN25P64
- EN25Q32
- EN25Q64
- GD25Q64
- M25P32
- M25P64
- MX25L1606E
- MX25LL128
- MX25LL256
- MX25LL32
- MX25LL64
- S25FL032
- S25FL064
- S25FL128
- S25FL256S
- SST25VF010A
- SST25VF032B
- W25Q128
- W25Q256
- W25Q32
- W25Q64
- W25Q64BV
- W25X32
- W25X64

当前版本的 [netfpga10g_nf10bmac(4)](https://man.freebsd.org/cgi/man.cgi?query=netfpga10g_nf10bmac&sektion=4&format=html) 驱动可与 NetFPGA-10G Embedded CPU Ethernet Core 1.00a 版的一个 PIO 模式接口配合工作。

[ntb_hw_plx(4)](https://man.freebsd.org/cgi/man.cgi?query=ntb_hw_plx&sektion=4&format=html) 驱动支持以下 PLX/Avago/Broadcom 芯片：

- PEX 8713
- PEX 8717
- PEX 8725
- PEX 8733
- PEX 8749

但也可能与其他兼容芯片配合工作。

[ow_temp(4)](https://man.freebsd.org/cgi/man.cgi?query=ow_temp&sektion=4&format=html) 驱动支持以下温度传感器：

**DS1820**

1-Wire 数字温度计

**DS18S20**

高精度 1-Wire 数字温度计

**DS18B20**

可编程分辨率 1-Wire 数字温度计

**DS1822**

Econo 1-Wire 数字温度计

**DS1825**

带 4 位 ID 的可编程分辨率 1-Wire 数字温度计

**MAX31820**

1-Wire 寄生供电环境温度传感器

该驱动支持 Family code 0x10、0x22、0x28 和 0x3b。

[sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动支持符合不同规范的芯片。以下芯片已经过验证：

- ENE CB712
- ENE CB714
- RICOH R5C822
- RICOH R5CE823
- TI PCIXX21/XX11/XX12

[superio(4)](https://man.freebsd.org/cgi/man.cgi?query=superio&sektion=4&format=html) 驱动支持 Nuvoton（原 Winbond）和 ITE 生产的众多 Super I/O 控制器。
