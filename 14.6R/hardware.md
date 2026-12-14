# FreeBSD 14.6-RELEASE 硬件兼容列表

## 引言

本硬件兼容性说明列出所有已知可在 FreeBSD 14.6 上工作的硬件。其他配置也可能可用，但尚未经过测试。欢迎对本列表提出反馈、更新和修正！

## 支持的平台

本节介绍 FreeBSD 平台项目当前支持的 CPU 架构、支持等级以及各平台所支持的系统。

### x86-64

[FreeBSD/amd64](https://www.freebsd.org/platforms/amd64) 将 x86-64 作为完全支持的 [Tier-1](https://docs.freebsd.org/en/articles/committers-guide/#archs) 架构。发行介质预期可在所有至少配备 256 MiB 内存的 x86-64 机器上运行。本发行版整合了多项优化和增强功能，以充分发挥基于 FreeBSD/amd64 系统的全部能力，在各种工作负载下提供更佳性能。

### AArch64

[FreeBSD/aarch64](https://www.freebsd.org/platforms/arm) 将 64 位 ARM（ARMv9 和 ARMv8）作为 [Tier-1](https://docs.freebsd.org/en/articles/committers-guide/#archs) 架构。

目前支持以下设备：

Ampere Computing:

- Altra Max
- Altra
- eMAG

[Allwinner](https://wiki.freebsd.org/arm/Allwinner)：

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

AWS / Annapurna Labs:

- Graviton
- Graviton 2
- Graviton 3

Cavium：

- ThunderX

Microsoft：

- Windows Dev Kit 2023

NXP Semiconductors:

- LS1028A SoC
- LS1046A SoC
- LS1088A SoC
- LX2160A SoC
- Conclusive Engineering WHLE-LS1
- SolidRun HoneyComb LX2
- Traverse Technologies Ten64

[树莓派](https://wiki.freebsd.org/arm/Raspberry%20Pi)：

- 树莓派 Zero 2 W
- 树莓派 3
- 树莓派 4

[RockChip](https://wiki.freebsd.org/arm/RockChip)：

- RK3328 SoC
- RK3399 SoC
- RK3566 SoC
- RK3568 SoC
- NanoPC-T4
- NanoPi R2S
- NanoPi R2S-Plus
- NanoPi R4S
- Radxa
- Pinebook Pro
- Rock64
- RockPro64

Zedboard：

- Zynq 7000 SoC

### AArch32

[FreeBSD/armv7](https://www.freebsd.org/platforms/arm) 将 32 位 ARM（ARM-v7 及以上）作为 [Tier-2](https://docs.freebsd.org/en/articles/committers-guide/#archs) 架构。

目前支持以下设备：

[Allwinner](https://wiki.freebsd.org/arm/Allwinner)：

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

[NXP i.MX6](https://wiki.freebsd.org/arm/imx6)：

- Wandboard
- CuBox i
- HummingBoard

[树莓派](https://wiki.freebsd.org/arm/Raspberry%20Pi)：

- 树莓派 2 (pre v1.2)

### POWER

FreeBSD 将 64 位 POWER 作为 [Tier-2](https://docs.freebsd.org/en/articles/committers-guide/#archs) 架构。

[FreeBSD/powerpc64le](https://www.freebsd.org/platforms/ppc) 支持 64 位、双端序的 POWER9 和 POWER8，包括：

IBM：

- Power System LC922 (POWER9)
- Power System IC922 (POWER9)
- PAPR (native, LPAR, PowerVM)

QEMU

- PowerNV
- pSeries (LoPAR)

Raptor CS:

- Talos II (POWER9)
- Blackbird (POWER9)

[FreeBSD/powerpc64](https://www.freebsd.org/platforms/ppc) 支持 64 位、大端序的 POWER9 至 POWER4，包括上述型号以及：

A-EON：

- AmigaONE X5000 (NXP QorIQ P5)

Apple：

- Power Mac G5 (PowerPC 970)
- Xserve G5 (PowerPC 970)

### RISC-V

[FreeBSD/riscv64](https://wiki.freebsd.org/riscv) 将 64 位 RISC-V 作为 [Tier-2](https://docs.freebsd.org/en/articles/committers-guide/#archs) 架构。

RISC-V 支持标志着这一开源操作系统发展中的重要里程碑。FreeBSD 是首个内置支持 RISC-V 引导的操作系统，体现了其对新兴硬件架构的承诺。

FreeBSD 目前支持以下平台：

- HiFive Unleashed (SiFive FU540)
- HiFive Unmatched (SiFive FU740)
- StarFive VisionFive 2 (StarFive JH7110)
- Spike
- QEMU

## 支持的设备

本节介绍 FreeBSD 中各设备驱动当前已知支持的设备。如果相关驱动在 FreeBSD 基本系统中拥有手册页（多数驱动都有），则在此处给出引用。关于用法、配置以及所支持的设备、控制器等的具体型号等信息，可在手册页中查阅。

> **注意**：
>
> 本文档中的设备列表由 FreeBSD 手册页自动生成。这意味着部分由多个驱动支持的设备可能会出现多次。

### 磁盘控制器

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持 Adaptec AAC 系列的以下并行 SCSI、SATA 和 3G SAS RAID 控制器：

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

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 驱动支持以下 Adaptec 6G 和 12G SAS/SATA RAID 控制器：

- Adaptec ASR-6405(T|E)
- Adaptec ASR-6445
- Adaptec ASR-6805(T|E|Q|TQ)
- Adaptec ASR-7085
- Adaptec ASR-7805(Q)
- Adaptec ASR-70165
- Adaptec ASR-71605(E|Q)
- Adaptec ASR-71685
- Adaptec ASR-72405
- Adaptec Series 8 cards

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 VL/ISA/PCI 并行 SCSI 控制器和卡：

- Adaptec `AIC7770` 主机适配器芯片
- Adaptec `AIC7850` 主机适配器芯片
- Adaptec `AIC7860` 主机适配器芯片
- Adaptec `AIC7870` 主机适配器芯片
- Adaptec `AIC7880` 主机适配器芯片
- Adaptec `AIC7890` 主机适配器芯片
- Adaptec `AIC7891` 主机适配器芯片
- Adaptec `AIC7892` 主机适配器芯片
- Adaptec `AIC7895` 主机适配器芯片
- Adaptec `AIC7896` 主机适配器芯片
- Adaptec `AIC7897` 主机适配器芯片
- Adaptec `AIC7899` 主机适配器芯片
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
- 许多带板载 `SCSI` 支持

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动支持具有 PCI 类 1（海量存储）、子类 6（SATA）和编程接口 1（AHCI）的 AHCI 兼容控制器。

此外，与 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 的 atamarvell 和 atajmicron 驱动配合，它支持传统 PATA + AHCI-SATA 组合控制器的 AHCI 部分，例如 JMicron JMB36x 和 Marvell 88SE61xx。

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动还支持作为 PCI 桥接 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 的 AHCI 设备，使用 Intel Rapid Storage Technology（RST）。要使用 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 设备，需在 BIOS 中将 SATA 模式从 RST 设置为 AHCI，否则需接受因 RST 启用中断共享而带来的性能影响。FreeBSD 会自动检测处于 RST 模式且具有此扩展的 AHCI 设备。当检测到时，[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动会将 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 子设备附加到 [ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 设备。

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下 PCI/PCI-X 并行 SCSI 控制器：

- Adaptec `AIC7901` 主机适配器芯片
- Adaptec `AIC7901A` 主机适配器芯片
- Adaptec `AIC7902` 主机适配器芯片
- Adaptec `29320` 主机适配器
- Adaptec `39320` 主机适配器
- 许多带板载 `SCSI` 支持

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动支持以下 Areca PCI-X/PCIe SATA/SAS/NVMe RAID 主适配器：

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

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动支持以下 ATA/SATA 控制器上的 IDE 接口：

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

Marvell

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

Silicon Image:

> SiI0680, SiI3112, SiI3114, SiI3512.

SiS：

> SIS180, SIS181, SIS182, SIS5513, SIS530, SIS540, SIS550, SIS620, SIS630, SIS630S, SIS633, SIS635, SIS730, SIS733, SIS735, SIS745, SIS961, SIS962, SIS963, SIS964, SIS965.

VIA：

> VT6410, VT6420, VT6421, VT82C586, VT82C586B, VT82C596, VT82C596B, VT82C686, VT82C686A, VT82C686B, VT8231, VT8233, VT8233A, VT8233C, VT8235, VT8237, VT8237A, VT8237S, VT8251, CX700, VX800, VX855, VX900.

上述部分芯片可配置为 AHCI 模式。在此情况下，它们由 [ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动替代。

未知 ATA 芯片组以 PIO 模式支持，如果标准 busmaster DMA 寄存器存在且包含有效设置，则也启用 DMA，但最大模式限制为 UDMA33，因为不知道芯片组能做什么以及如何编程。

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持实现 Common Interface for SCSI-3 Support Open Specification v1.04 的控制器，包括：

- Compaq Smart Array 5300 (simple mode only)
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
- HP Smart Array E500
- HP Smart Array H240
- HP Smart Array H240ar
- HP Smart Array H240nr
- HP Smart Array H241
- HP Smart Array H244br
- HP Smart Array P212
- HP Smart Array P220i
- HP Smart Array P222
- HP Smart Array P230i
- HP Smart Array P240nr
- HP Smart Array P244br
- HP Smart Array P246br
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
- HP Smart Array P440
- HP Smart Array P440ar
- HP Smart Array P441
- HP Smart Array P530
- HP Smart Array P531
- HP Smart Array P542d
- HP Smart Array P600
- HP Smart Array P700m
- HP Smart Array P712m
- HP Smart Array P721m
- HP Smart Array P731m
- HP Smart Array P741m
- HP Smart Array P800
- HP Smart Array P812
- HP Smart Array P822
- HP Smart Array P830
- HP Smart Array P830i
- HP Smart Array P840
- HP Smart Array P840ar
- HP Smart Array P841
- HP Modular Smart Array 20 (MSA20)
- HP Modular Smart Array 500 (MSA500)

此外，由于没有可用的型号名称，部分 HP Smart Array 控制器仅通过 PCI 子设备 ID 提供支持：0x3220、0x3222、0x3230、0x3231、0x3232、0x3233、0x3236、0x3238、0x3239、0x323A、0x323B、0x323C 和 0x324B（其 PCI 子厂商均为 0x103C）。

> **注意**：
>
> [amd64, i386] 支持从这些控制器引导。不支持 EISA 适配器。

[hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动支持以下 SAS 控制器：

- HighPoint’s RocketRAID 271x series
- HighPoint’s RocketRAID 272x series
- HighPoint’s RocketRAID 274x series
- HighPoint’s RocketRAID 276x series
- HighPoint’s RocketRAID 278x series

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

[hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动还支持以下 SAS 和 SATA RAID 控制器，这些控制器已停产：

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

- HighPoint’s RocketRAID 182x series

[hptnr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptnr&sektion=4&format=html) 驱动支持以下 SATA 控制器：

- HighPoint’s DC7280 series
- HighPoint’s Rocket R750 series

[hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动支持以下 RAID 控制器：

- RocketRAID 172x series
- RocketRAID 174x series
- RocketRAID 2210
- RocketRAID 222x series
- RocketRAID 2240
- RocketRAID 230x series
- RocketRAID 231x series
- RocketRAID 232x series
- RocketRAID 2340
- RocketRAID 2522

[ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动支持以下控制器：

- Compaq SMART Array 221
- Compaq Integrated SMART Array Controller
- Compaq SMART Array 4200
- Compaq SMART Array 4250ES
- Compaq SMART 3200 Controller
- Compaq SMART 3100ES Controller
- Compaq SMART-2/DH Controller
- Compaq SMART-2/SL Controller
- Compaq SMART-2/P Controller

[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动支持以下控制器：

- IBM ServeRAID 3H
- ServeRAID 4L/4M/4H
- ServeRAID Series 5
- ServeRAID 6i/6M
- ServeRAID 7t/7k/7M

更新的 ServeRAID 控制器由 [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 或 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持。

[isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动支持 Intel C600 `SAS` 控制器。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持以下光纤通道光适配器：

	Model:                               Speed:   Bus:
	Qlogic QLE2874 (2814)                64Gb     PCIe
	Qlogic QLE2870/QLE2872 (2812)        64Gb     PCIe
	Qlogic QLE2774 (2814)                32Gb     PCIe
	Qlogic QLE2770/QLE2772 (2812)        32Gb     PCIe
	Qlogic 2740/2742/2764 (2722/2714)    32Gb     PCIe
	Qlogic 2690/2692/2694 (2684/2692)    16Gb     PCIe
	Qlogic 267x/836x (2031/8031) FCoE    16Gb     PCIe
	Qlogic 256x (2532)                   8Gb      PCIe
	Qlogic 246x (2432)                   4Gb      PCIe
	Qlogic 2422                          4Gb      PCI-X

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 1078
- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- LSI MegaRAID SAS 9240
- LSI MegaRAID SAS 9260
- Dell PERC5
- Dell PERC6
- Fujitsu RAID Controller SAS 6Gbit/s 1GB (D3116)
- IBM ServeRAID M1015 SAS/SATA
- IBM ServeRAID M1115 SAS/SATA
- IBM ServeRAID M5015 SAS/SATA
- IBM ServeRAID M5110 SAS/SATA
- IBM ServeRAID-MR10i
- Intel RAID Controller SRCSAS18E
- Intel RAID Controller SROMBSAS18E

[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持以下并行 SCSI RAID 控制器：

- Mylex DAC960P (Wide Fast SCSI-2)
- Mylex DAC960PD / DEC KZPSC (Wide Fast SCSI-2)
- Mylex DAC960PDU (Ultra SCSI-3)
- Mylex DAC960PL (Wide Fast SCSI-2)
- Mylex DAC960PJ (Wide Ultra SCSI-3)
- Mylex DAC960PG (Wide Ultra SCSI-3)
- Mylex DAC960PU / DEC PZPAC (Wide Ultra SCSI-3)
- Mylex AcceleRAID 150 (DAC960PRL) (Wide Ultra2 SCSI)
- Mylex AcceleRAID 250 (DAC960PTL1) (Wide Ultra2 SCSI)
- Mylex eXtremeRAID 1100 (DAC1164P) (Wide Ultra2 SCSI)
- RAIDarray 230 controllers, aka the Ultra-SCSI DEC KZPAC-AA (1-ch, 4MB cache), KZPAC-CA (3-ch, 4MB), KZPAC-CB (3-ch, 8MB cache)

> **注意**：
>
> [amd64, i386] 支持从这些控制器引导。不支持 EISA 适配器。

[mmcsd(4)](https://man.freebsd.org/cgi/man.cgi?query=mmcsd&sektion=4&format=html) 驱动为 MMC 和 SD 存储卡实现直接访问块设备。

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 驱动支持以下控制器：

- Broadcom Ltd. SAS 4116 Tri-Mode RAID Adapter
- Broadcom Ltd. 9670W-16i 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9670-24i 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9660-16i 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9620-16i 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9600-24i 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9600-16i 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9600W-16e 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9600-16e 24G PCIe 4.0 Tri-Mode RAID Adapters
- Broadcom Ltd. 9600-8i8e 24G PCIe 4.0 Tri-Mode RAID Adapters

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 驱动支持以下 SATA/SAS/NVMe RAID 控制器：

- Broadcom Ltd./Avago Tech (LSI) SAS 3004 (4 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3008 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3108 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3216 (16 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3224 (24 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3316 (16 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3324 (24 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3408 (8 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3416 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3508 (8 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3516 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3616 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3708 (8 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3716 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3816 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3916 (16 Port SAS/PCIe)

[mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动支持以下控制器：

- Broadcom Ltd./Avago Tech (LSI) SAS 2004 (4 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2008 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2108 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2116 (16 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2208 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2308 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SSS6200 Solid State Storage
- Intel Integrated RAID Module RMS25JB040
- Intel Integrated RAID Module RMS25JB080
- Intel Integrated RAID Module RMS25KB040
- Intel Integrated RAID Module RMS25KB080

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持以下控制器：

- LSI Logic 53c1030, LSI Logic LSI2x320-X (Single and Dual Ultra320 `SCSI`)
- LSI Logic AS1064, LSI Logic AS1068 (`SAS/SATA`)
- LSI Logic FC909 (1Gb/s `Fibre Channel`)
- LSI Logic FC909A (Dual 1Gb/s `Fibre Channel`)
- LSI Logic FC919, LSI Logic 7102XP-LC (Single 2Gb/s `Fibre Channel`)
- LSI Logic FC929, LSI Logic FC929X, LSI Logic 7202XP-LC (Dual 2Gb/s `Fibre Channel`)
- LSI Logic FC949X (Dual 4Gb/s `Fibre Channel`)
- LSI Logic FC949E, LSI Logic FC949ES (Dual 4Gb/s `Fibre Channel PCI-Express)`

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 可在许多系统的板载中找到，包括：

- Dell PowerEdge 1750 through 2850
- IBM eServer xSeries 335

这些系统还包含集成 RAID 镜像和集成 RAID 镜像增强功能，此驱动也支持。

`SAS` 控制器芯片也出现在许多新的 AMD/Opteron 系统上，例如 Sun 4100。注意，此控制器可同时驱动 SAS 和 SATA 驱动器或其混合。集成 RAID 镜像可用于这些控制器的支持充其量是有限的。

`Fibre Channel` 控制器芯片组支持多种速度和系统。`Apple` 光纤通道 HBA 实际上是 `FC949ES` 卡。

此驱动还支持光纤通道卡的目标模式。可通过 LSI Logic 固件实用程序设置核心的所需角色来启用此支持，该实用程序确定卡可以承担的角色——无需单独编译。

[mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 驱动支持以下 Broadcom/LSI SATA/SAS RAID 控制器：

	Controller               Chip            Speed
	Broadcom SAS3916         Aero            12Gb/s
	Broadcom SAS3908         Aero            12Gb/s
	LSI MegaRAID SAS 9380    Invader/Fury    12Gb/s
	LSI MegaRAID SAS 9361    Invader/Fury    12Gb/s
	LSI MegaRAID SAS 9341    Invader/Fury    12Gb/s
	LSI MegaRAID SAS 9286    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9285    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9272    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9271    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9270    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9267    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9266    Thunderbolt     6Gb/s
	LSI MegaRAID SAS 9265    Thunderbolt     6Gb/s
	LSI SAS 3108                             12Gb/s
	LSI SAS 3008                             12Gb/s
	LSI SAS 2308                             6Gb/s
	LSI SAS 2208                             6Gb/s
	DELL PERC H830           Invader/Fury    12Gb/s
	DELL PERC H810           Thunderbolt     6Gb/s
	DELL PERC H730/P         Invader/Fury    12Gb/s
	DELL PERC H710/P         Thunderbolt     6Gb/s
	DELL PERC H330           Invader/Fury    12Gb/s
	Fujitsu D3116            Thunderbolt     6Gb/s

[mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) 驱动支持以下控制器：

Gen-I (SATA 1.5Gbps):

- 88SX5040
- 88SX5041
- 88SX5080
- 88SX5081

Gen-II (SATA 3Gbps, NCQ, PMP):

- 88SX6040
- 88SX6041 (including Adaptec 1420SA)
- 88SX6080
- 88SX6081

Gen-IIe (SATA 3Gbps, NCQ, PMP with FBS):

- 88SX6042
- 88SX7042 (including Adaptec 1430SA)
- 88F5182 SoC
- 88F6281 SoC
- MV78100 SoC

注意，此硬件仅对 ATA DMA 命令支持命令排队和基于 FIS 的切换。ATAPI 和非 DMA ATA 命令在每个端口上逐一执行。

[nda(4)](https://man.freebsd.org/cgi/man.cgi?query=nda&sektion=4&format=html) 驱动通过 CAM 子系统支持经由 PCIe 连接或通过 NVMF（NVMe over Fabric）连接的 NVMe（Non-Volatile Memory Express）存储设备。

[ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 驱动支持以下 PCIe 光纤通道适配器：

- LPe3500X FC Host Bus Adapter (Emulex 64/32G FC Gen 7 HBA)
- LPe3200X FC Host Bus Adapter (Emulex 32/16G FC Gen 6 HBA)
- LPe3100X FC Host Bus Adapter (Emulex 32/16G FC Gen 6 HBA)
- LPe160XX FC Host Bus Adapter (Emulex 16/8G FC Gen 5 HBA)
- LPe15004 FC Host Bus Adapter (Emulex 16/8G FC Gen 5 HBA)

[pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 驱动支持以下硬件：

- Tachyon TS Fibre Channel Card
- Tachyon TL Fibre Channel Card
- Tachyon XL2 Fibre Channel Card
- Tachyon DX2 Fibre Channel Card
- Tachyon DX2+ Fibre Channel Card
- Tachyon DX4+ Fibre Channel Card
- Tachyon QX2 Fibre Channel Card
- Tachyon QX4 Fibre Channel Card
- Tachyon DE4 Fibre Channel Card
- Tachyon QE4 Fibre Channel Card
- Tachyon XL10 Fibre Channel Card
- PMC Sierra SPC SAS-SATA Card
- PMC Sierra SPC-V SAS-SATA Card
- PMC Sierra SPC-VE SAS-SATA Card
- PMC Sierra SPC-V 16 Port SAS-SATA Card
- PMC Sierra SPC-VE 16 Port SAS-SATA Card
- PMC Sierra SPC-V SAS-SATA Card 12Gig
- PMC Sierra SPC-VE SAS-SATA Card 12Gig
- PMC Sierra SPC-V 16 Port SAS-SATA Card 12Gig
- PMC Sierra SPC-VE 16 Port SAS-SATA Card 12Gig
- Adaptec Hialeah 4/8 Port SAS-SATA HBA Card 6Gig
- Adaptec Hialeah 4/8 Port SAS-SATA RAID Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA HBA Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA RAID Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA HBA Encryption Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA RAID Encryption Card 6Gig
- Adaptec Delray 8 Port SAS-SATA HBA Card 12Gig
- Adaptec Delray 8 Port SAS-SATA HBA Encryption Card 12Gig
- Adaptec Delray 16 Port SAS-SATA HBA Card 12Gig
- Adaptec Delray 16 Port SAS-SATA HBA Encryption Card 12Gig

[pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动支持 Promise Supertrak SX6000 ATA 硬件 RAID 控制器。

[sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动支持 SD Host Controller 规范。通过 PCI 总线挂接时，控制器会自动配置。许多 SoC 芯片直接提供映射到 I/O 内存的 SDHCI 控制器。对于此类控制器，可使用由主板厂商提供的 [fdt(4)](https://man.freebsd.org/cgi/man.cgi?query=fdt&sektion=4&format=html) 或 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 方法来配置。

与大多数支持通用标准的驱动不同，**sdhci** 需要大量 quirk 来处理硬件缺陷、专有寄存器以及描述不清的电源管理。虽然来自 Intel、Xilinx、Rockchip、Frescale、Ricoh 和 TI 的许多芯片集都有相应条目，但使用某些控制器时性能可能欠佳。当设备通过 [fdt(4)](https://man.freebsd.org/cgi/man.cgi?query=fdt&sektion=4&format=html) 或 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 配置时，最常需要 quirk 和自定义配置。

[siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动支持以下控制器芯片：

- SiI3124 (PCI-X 133MHz/64bit, 4 ports)
- SiI3131 (PCIe 1.0 x1, 1 port)
- SiI3132 (PCIe 1.0 x1, 2 ports)
- SiI3531 (PCIe 1.0 x1, 1 port)

[smartpqi(4)](https://man.freebsd.org/cgi/man.cgi?query=smartpqi&sektion=4&format=html) 驱动支持以下控制器（包括但不限于）：

- HPE Gen10 Smart Array Controller Family
- Adaptec SmartRaid and SmartHBA Controllers
- OEM Controllers based on the Microchip Technology Inc. SmartROC and SmartIOC Chipsets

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动支持的 SCSI 控制器可内置于主板，或位于以下扩展板之一：

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

[tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动支持以下 SATA/SAS RAID 控制器：

- LSI’s 3ware SAS 9750 series

对于所有受支持的 SCSI 控制器，均完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，该程序是 Ports 中 `sysutils/cdrtools` Port 的组成部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 以太网接口

[ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动支持 Attansic/Atheros L2 PCIe 快速以太网控制器，并且已知支持以下硬件：

- ASUS EeePC 701
- ASUS EeePC 900

其他硬件能否在此驱动下工作尚未可知。

[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 驱动为基于 Attansic/Atheros L1 千兆以太网控制器芯片的设备提供支持，包括：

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

- Atheros AR8131 PCI Express Gigabit Ethernet controller
- Atheros AR8132 PCI Express Fast Ethernet controller
- Atheros AR8151 v1.0 PCI Express Gigabit Ethernet controller
- Atheros AR8151 v2.0 PCI Express Gigabit Ethernet controller
- Atheros AR8152 v1.1 PCI Express Fast Ethernet controller
- Atheros AR8152 v2.0 PCI Express Fast Ethernet controller
- Atheros AR8161 PCI Express Gigabit Ethernet controller
- Atheros AR8162 PCI Express Fast Ethernet controller
- Atheros AR8171 PCI Express Gigabit Ethernet controller
- Atheros AR8172 PCI Express Fast Ethernet controller
- Killer E2200 Gigabit Ethernet controller
- Killer E2400 Gigabit Ethernet controller
- Killer E2500 Gigabit Ethernet controller

[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- Atheros AR8113 PCI Express Fast Ethernet controller
- Atheros AR8114 PCI Express Fast Ethernet controller
- Atheros AR8121 PCI Express Gigabit Ethernet controller

[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持以下基于 ADMtek AN986 Pegasus 芯片组的 USB 快速以太网适配器：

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
- LinkSys USB10T adapters that contain the AN986 Pegasus chipset, USB10TA, USB10TX, USB100TX, USB100H1
- MELCO LUA-TX, LUA2-TX
- Netgear FA101
- Planex UE-200TX
- Sandberg USB to Network Link (model number 133-06)
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172/AX88178/AX88772/AX88772A/AX88772B/AX88760 的 USB 以太网适配器，包括：

AX88172:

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

AX88178:

- ASIX AX88178
- Belkin F5D5055
- Logitec LAN-GTJ/U2A
- Buffalo (Melco Inc.) LUA3-U2-AGT
- Planex Communications GU1000T
- Sitecom Europe LN-028

AX88772:

- ASIX AX88772
- Buffalo (Melco Inc.) LUA3-U2-ATX
- D-Link DUBE100B1
- Planex UE-200TX-G
- Planex UE-200TX-G2

AX88772A:

- ASIX AX88772A
- Cisco-Linksys USB200Mv2

AX88772B:

- ASIX AX88772B
- Lenovo USB 2.0 Ethernet

AX88760:

- ASIX AX88760

[axge(4)](https://man.freebsd.org/cgi/man.cgi?query=axge&sektion=4&format=html) 驱动支持以下 USB 千兆以太网控制器：

- ASIX Electronics AX88179A
- ASIX Electronics AX88179
- ASIX Electronics AX88178A

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动为基于 QLogic NetXtreme II 千兆以太网控制器系列的设备提供支持，包括以下：

- QLogic NetXtreme II BCM5706 1000Base-SX
- QLogic NetXtreme II BCM5706 1000Base-T
- QLogic NetXtreme II BCM5708 1000Base-SX
- QLogic NetXtreme II BCM5708 1000Base-T
- QLogic NetXtreme II BCM5709 1000Base-SX
- QLogic NetXtreme II BCM5709 1000Base-T
- QLogic NetXtreme II BCM5716 1000Base-T
- Dell PowerEdge 1950 integrated BCM5708 NIC
- Dell PowerEdge 2950 integrated BCM5708 NIC
- Dell PowerEdge R710 integrated BCM5709 NIC
- HP NC370F Multifunction Gigabit Server Adapter
- HP NC370T Multifunction Gigabit Server Adapter
- HP NC370i Multifunction Gigabit Server Adapter
- HP NC371i Multifunction Gigabit Server Adapter
- HP NC373F PCIe Multifunc Giga Server Adapter
- HP NC373T PCIe Multifunction Gig Server Adapter
- HP NC373i Multifunction Gigabit Server Adapter
- HP NC373m Multifunction Gigabit Server Adapter
- HP NC374m PCIe Multifunction Adapter
- HP NC380T PCIe DP Multifunc Gig Server Adapter
- HP NC382T PCIe DP Multifunction Gigabit Server Adapter
- HP NC382i DP Multifunction Gigabit Server Adapter
- HP NC382m DP 1GbE Multifunction BL-c Adapter

[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动支持基于 Broadcom BCM4401 的快速以太网设备。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动为基于 Broadcom BCM570x 千兆以太网控制器芯片系列的设备提供支持，包括以下：

- 3Com 3c996-SX (1000baseSX)
- 3Com 3c996-T (10/100/1000baseTX)
- Apple Thunderbolt Display (10/100/1000baseTX)
- Apple Thunderbolt to Gigabit Ethernet Adapter (10/100/1000baseTX)
- Dell PowerEdge 1750 integrated BCM5704C NIC (10/100/1000baseTX)
- Dell PowerEdge 2550 integrated BCM5700 NIC (10/100/1000baseTX)
- Dell PowerEdge 2650 integrated BCM5703 NIC (10/100/1000baseTX)
- Dell PowerEdge R200 integrated BCM5750 NIC (10/100/1000baseTX)
- Dell PowerEdge R300 integrated BCM5722 NIC (10/100/1000baseTX)
- IBM x235 server integrated BCM5703x NIC (10/100/1000baseTX)
- HP Compaq dc7600 integrated BCM5752 NIC (10/100/1000baseTX)
- HP ProLiant NC7760 embedded Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7770 PCI-X Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7771 PCI-X Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7781 embedded PCI-X Gigabit NIC (10/100/1000baseTX)
- Netgear GA302T (10/100/1000baseTX)
- SysKonnect SK-9D21 (10/100/1000baseTX)
- SysKonnect SK-9D41 (1000baseSX)

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html) 驱动为基于 Broadcom NetXtreme-C 和 NetXtreme-E 系列千兆以太网控制器芯片的各种网卡提供支持，包括以下：

- Broadcom BCM57301 NetXtreme-C 10Gb Ethernet Controller
- Broadcom BCM57302 NetXtreme-C 10Gb/25Gb Ethernet Controller
- Broadcom BCM57304 NetXtreme-C 10Gb/25Gb/40Gb/50Gb Ethernet Controller
- Broadcom BCM57304 NetXtreme-C Ethernet Virtual Function
- Broadcom BCM57314 NetXtreme-C Ethernet Virtual Function
- Broadcom BCM57402 NetXtreme-E 10Gb Ethernet Controller
- Broadcom BCM57402 NetXtreme-E Ethernet Partition
- Broadcom BCM57404 NetXtreme-E 10Gb/25Gb Ethernet Controller
- Broadcom BCM57404 NetXtreme-E Ethernet Virtual Function
- Broadcom BCM57404 NetXtreme-E Partition
- Broadcom BCM57406 NetXtreme-E 10GBASE-T Ethernet Controller
- Broadcom BCM57406 NetXtreme-E Partition
- Broadcom BCM57407 NetXtreme-E 10GBase-T Ethernet Controller
- Broadcom BCM57407 NetXtreme-E 25Gb Ethernet Controller
- Broadcom BCM57407 NetXtreme-E Partition
- Broadcom BCM57412 NetXtreme-E Partition
- Broadcom BCM57414 NetXtreme-E Ethernet Virtual Function
- Broadcom BCM57414 NetXtreme-E Partition
- Broadcom BCM57416 NetXtreme-E Partition
- Broadcom BCM57417 NetXtreme-E Ethernet Partition
- Broadcom BCM57454 NetXtreme-E 10Gb/25Gb/40Gb/50Gb/100Gb Ethernet

[bxe(4)](https://man.freebsd.org/cgi/man.cgi?query=bxe&sektion=4&format=html) 驱动为基于 QLogic NetXtreme II 10Gb 以太网控制器芯片系列的设备提供支持，包括以下：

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

[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动支持的芯片：

- National Semiconductor DP83065 Saturn Gigabit Ethernet
- Sun Cassini Gigabit Ethernet
- Sun Cassini+ Gigabit Ethernet

[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动目前支持以下附加卡：

- Sun GigaSwift Ethernet 1.0 MMF (Cassini Kuheen) (part no. 501-5524)
- Sun GigaSwift Ethernet 1.0 UTP (Cassini) (part no. 501-5902)
- Sun GigaSwift Ethernet UTP (GCS) (part no. 501-6719)
- Sun Quad GigaSwift Ethernet UTP (QGE) (part no. 501-6522)
- Sun Quad GigaSwift Ethernet PCI-X (QGE-X) (part no. 501-6738)

[cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动支持实现 USB 通信设备类以太网控制模型（CDC ECM）或网络控制模型（CDC NCM）协议的 USB 以太网接口，例如：

- Android USB tethering
- iPhone USB tethering
- Prolific PL-2501 Host-to-Host Bridge Controller
- Sharp Zaurus PDA
- Terayon TJ-715 DOCSIS Cable Modem
- Huawei 3G/4G LTE (e.g., E3372, E5573) and other mobile network devices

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

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动支持基于 T6 ASIC 的 100Gb 和 25Gb 以太网适配器上的 Virtual Functions：

- Chelsio T6225-CR
- Chelsio T6225-SO-CR
- Chelsio T62100-LP-CR
- Chelsio T62100-SO-CR
- Chelsio T62100-CR

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动支持基于 T5 ASIC 的 40Gb、10Gb 和 1Gb 以太网适配器上的 Virtual Functions：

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

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动支持基于 T4 ASIC 的 10Gb 和 1Gb 以太网适配器上的 Virtual Functions：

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
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II
- ALi/ULi M5261 and M5263
- ASIX Electronics AX88140A and AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 and DM9102A
- Lite-On 82c168 and 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732
- Xircom X3201 (cardbus only)

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动目前支持以下网卡：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Built in 10Mbps only Ethernet on Compaq Presario 7900 series desktops (21143, non-MII)
- Built in Ethernet on LinkSys EtherFast 10/100 Instant GigaDrive (DM9102, MII)
- CNet Pro110B (ASIX AX88140A)
- CNet Pro120A (98715A or 98713A) and CNet Pro120B (98715)
- Compex RL100-TX (98713 or 98713A)
- D-Link DFE-570TX (21143, MII, quad port)
- Digital DE500-BA 10/100 (21143, non-MII)
- ELECOM Laneed LD-CBL/TXA (ADMtek AN985)
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus (versions that use the X3201 chipset)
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
- NetGear FA310-TX Rev. D1, D2 or D3 (PNIC 82c169)
- Netgear FA511
- PlaneX FNW-3602-T (ADMtek AN985)
- SMC EZ Card 10/100 1233A-TX (ADMtek AN985)
- SVEC PN102-TX (98713)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

[dtsec(4)](https://man.freebsd.org/cgi/man.cgi?query=dtsec&sektion=4&format=html) 驱动已知支持内置在以下 Freescale 片上系统设备中的千兆以太网控制器：：

- P2041, P3041
- P5010, P5020

此外，以下设备预计可以工作，但未经测试：

- P4080, P4040
- P5040

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 的千兆以太网适配器 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572、82573、82574、82575、82576 和 82580 控制器芯片：

- Intel Gigabit ET Dual Port Server Adapter (82576)
- Intel Gigabit VT Quad Port Server Adapter (82575)
- Intel Single, Dual and Quad Gigabit Ethernet Controller (82580)
- Intel i210 and i211 Gigabit Ethernet Controller
- Intel i350 and i354 Gigabit Ethernet Controller
- Intel PRO/1000 CT Network Connection (82547)
- Intel PRO/1000 F Server Adapter (82543)
- Intel PRO/1000 Gigabit Server Adapter (82542)
- Intel PRO/1000 GT Desktop Adapter (82541PI)
- Intel PRO/1000 MF Dual Port Server Adapter (82546)
- Intel PRO/1000 MF Server Adapter (82545)
- Intel PRO/1000 MF Server Adapter (LX) (82545)
- Intel PRO/1000 MT Desktop Adapter (82540)
- Intel PRO/1000 MT Desktop Adapter (82541)
- Intel PRO/1000 MT Dual Port Server Adapter (82546)
- Intel PRO/1000 MT Quad Port Server Adapter (82546EB)
- Intel PRO/1000 MT Server Adapter (82545)
- Intel PRO/1000 PF Dual Port Server Adapter (82571)
- Intel PRO/1000 PF Quad Port Server Adapter (82571)
- Intel PRO/1000 PF Server Adapter (82572)
- Intel PRO/1000 PT Desktop Adapter (82572)
- Intel PRO/1000 PT Dual Port Server Adapter (82571)
- Intel PRO/1000 PT Quad Port Server Adapter (82571)
- Intel PRO/1000 PT Server Adapter (82572)
- Intel PRO/1000 T Desktop Adapter (82544)
- Intel PRO/1000 T Server Adapter (82543)
- Intel PRO/1000 XF Server Adapter (82544)
- Intel PRO/1000 XT Server Adapter (82544)

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动支持 AWS EC2 Elastic Network Adapter。

[enic(4)](https://man.freebsd.org/cgi/man.cgi?query=enic&sektion=4&format=html) 驱动支持所有已知的 Cisco VIC 卡。

[et(4)](https://man.freebsd.org/cgi/man.cgi?query=et&sektion=4&format=html) 驱动支持 Agere ET1310 10/100/千兆以太网适配器。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter
- Intel PRO/100+ Management Adapter
- Intel PRO/100 VE Desktop Adapter
- Intel PRO/100 VM Network Connection
- Intel PRO/100 M Desktop Adapter
- Intel PRO/100 S Desktop, Server and Dual-Port Server Adapters
- Many on-board network interfaces on Intel motherboards

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动支持的芯片包括：

- Apple GMAC
- Sun GEM Gigabit Ethernet

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动目前支持以下附加卡：

- Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P) (part no. 501-4373)

[genet(4)](https://man.freebsd.org/cgi/man.cgi?query=genet&sektion=4&format=html) 驱动支持 Broadcom BCM2711 的以太网控制器部分（位于树莓派 4 Model B 及相关系统）。该驱动使用 BCM54213PE PHY。

[gve(4)](https://man.freebsd.org/cgi/man.cgi?query=gve&sektion=4&format=html) 驱动支持 Google Cloud Compute Engine（GCE）Virtual NIC（gVNIC）。

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动支持 Intel Ethernet 800 系列。此系列中大多数配备 SFP28/QSFP28 笼的适配器都具有要求使用 Intel 认证模块的固件；这些认证模块列表如下。该认证检查无法由驱动禁用。

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动支持带以下 QSFP28 模块的 100Gb 以太网适配器：

- Intel 100G QSFP28 100GBASE-SR4 E100GQSFPSR28SRX
- Intel 100G QSFP28 100GBASE-SR4 SPTMBP1PMCDF
- Intel 100G QSFP28 100GBASE-CWDM4 SPTSBP3CLCCO
- Intel 100G QSFP28 100GBASE-DR SPTSLP2SLCDF

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动支持带以下 SFP28 模块的 25Gb 和 10Gb 以太网适配器：

- Intel 10G/25G SFP28 25GBASE-SR E25GSFP28SR
- Intel 25G SFP28 25GBASE-SR E25GSFP28SRX (Extended Temp)
- Intel 25G SFP28 25GBASE-LR E25GSFP28LRX (Extended Temp)

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动支持带以下 SFP+ 模块的 10Gb 和 1Gb 以太网适配器：

- Intel 1G/10G SFP+ 10GBASE-SR E10GSFPSR
- Intel 1G/10G SFP+ 10GBASE-SR E10GSFPSRG1P5
- Intel 1G/10G SFP+ 10GBASE-SR E10GSFPSRG2P5
- Intel 10G SFP+ 10GBASE-SR E10GSFPSRX (Extended Temp)
- Intel 1G/10G SFP+ 10GBASE-LR E10GSFPLR

注意，这些适配器还支持所有符合 SFF-8431 v4.1 和 SFF-8472 v10.4 规范的被动和主动 limiting direct attach 线缆。

以上列表并不详尽；如需了解受支持介质的最新列表，请查阅产品文档。

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动支持以下 2.5Gb 以太网控制器：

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

- Apple iPhone tethering (all models)
- Apple iPad tethering (all models)

[ix(4)](https://man.freebsd.org/cgi/man.cgi?query=ix&sektion=4&format=html) 驱动支持 Intel 10Gb 以太网 PCIe 适配器，包括：

- Intel Ethernet E610
- Intel Ethernet X553
- Intel Ethernet X552
- Intel Ethernet X550
- Intel Ethernet X540 Bypass
- Intel Ethernet X540
- Intel Ethernet X520 Bypass (82599)
- Intel Ethernet X520 (82599)
- Intel 10 Gigabit Server Adapter (82598EB)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持 Intel Ethernet 700 系列。此系列中具有 SFP+/SFP28/QSFP+ cages 的大多数适配器具有要求使用 Intel 认证模块的固件；这些认证模块列出如下。 驱动无法禁用此认证检查。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持使用以下 QSFP+ 模块的 40Gb 以太网适配器：

- Intel 4x10G/40G QSFP+ 40GBASE-SR4 E40GQSFPSR
- Intel 4x10G/40G QSFP+ 40GBASE-LR4 E40GQSFPLR

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持使用以下 SFP28 模块的 25Gb 以太网适配器：

- Intel 10G/25G SFP28 25GBASE-SR E25GSFP28SR
- Intel 10G/25G SFP28 25GBASE-SR E25GSFP28SRX (Extended Temp)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持使用以下 SFP+ 模块的 25Gb 和 10Gb 以太网适配器：

- Intel 1G/10G SFP+ SR FTLX8571D3BCV-IT
- Intel 1G/10G SFP+ SR AFBR-703SDZ-IN2
- Intel 1G/10G SFP+ LR FTLX1471D3BCV-IT
- Intel 1G/10G SFP+ LR AFCT-701SDZ-IN2
- Intel 1G/10G SFP+ 10GBASE-SR E10GSFPSR
- Intel 10G SFP+ 10GBASE-SR E10GSFPSRX (Extended Temp)
- Intel 1G/10G SFP+ 10GBASE-LR E10GSFPLR

注意，适配器还支持所有符合 SFF-8431 v4.1 和 SFF-8472 v10.4 规范的被动和主动限幅直连电缆。

此列表并非详尽无遗；请查阅产品文档以获取最新支持的介质列表。

[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- JMicron JMC250 PCI Express Gigabit Ethernet controller
- JMicron JMC251 PCI Express Gigabit Ethernet with Card Read Host controller
- JMicron JMC260 PCI Express Fast Ethernet controller
- JMicron JMC261 PCI Express Gigabit Ethernet with Card Read Host controller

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

[mgb(4)](https://man.freebsd.org/cgi/man.cgi?query=mgb&sektion=4&format=html) 驱动支持 Microchip PCIe 千兆以太网接口，包括：

- Microchip LAN7430 PCIe Gigabit Ethernet controller with PHY
- Microchip LAN7431 PCIe Gigabit Ethernet controller with RGMII interface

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
- ConnectX-4 LX 支持 10/25/40/50Gb/s 速率，且功耗更低。

[mlx5ib(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5ib&sektion=4&format=html) 驱动支持 100Gb、50Gb、40Gb、25Gb 和 10Gb 网络适配器。ConnectX-4 支持：10/20/25/40/50/56/100Gb/s 速率。ConnectX-4 LX 支持：10/25/40/50Gb/s 速率（且功耗更低）：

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

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动为基于 Marvell/SysKonnect Yukon II 千兆以太网控制器芯片的各类 NIC 提供支持，包括：

- D-Link 550SX Gigabit Ethernet
- D-Link 560SX Gigabit Ethernet
- D-Link 560T Gigabit Ethernet
- Marvell Yukon 88E8021CU Gigabit Ethernet
- Marvell Yukon 88E8021 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8022CU Gigabit Ethernet
- Marvell Yukon 88E8022 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8061CU Gigabit Ethernet
- Marvell Yukon 88E8061 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8062CU Gigabit Ethernet
- Marvell Yukon 88E8062 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8035 Fast Ethernet
- Marvell Yukon 88E8036 Fast Ethernet
- Marvell Yukon 88E8038 Fast Ethernet
- Marvell Yukon 88E8039 Fast Ethernet
- Marvell Yukon 88E8040 Fast Ethernet
- Marvell Yukon 88E8040T Fast Ethernet
- Marvell Yukon 88E8042 Fast Ethernet
- Marvell Yukon 88E8048 Fast Ethernet
- Marvell Yukon 88E8050 Gigabit Ethernet
- Marvell Yukon 88E8052 Gigabit Ethernet
- Marvell Yukon 88E8053 Gigabit Ethernet
- Marvell Yukon 88E8055 Gigabit Ethernet
- Marvell Yukon 88E8056 Gigabit Ethernet
- Marvell Yukon 88E8057 Gigabit Ethernet
- Marvell Yukon 88E8058 Gigabit Ethernet
- Marvell Yukon 88E8059 Gigabit Ethernet
- Marvell Yukon 88E8070 Gigabit Ethernet
- Marvell Yukon 88E8071 Gigabit Ethernet
- Marvell Yukon 88E8072 Gigabit Ethernet
- Marvell Yukon 88E8075 Gigabit Ethernet
- SysKonnect SK-9Sxx Gigabit Ethernet
- SysKonnect SK-9Exx Gigabit Ethernet

[muge(4)](https://man.freebsd.org/cgi/man.cgi?query=muge&sektion=4&format=html) 驱动支持 Microchip USB 千兆以太网接口，包括：

- Microchip LAN7800 USB 3.1 Gigabit Ethernet controller with PHY
- Microchip LAN7850 USB 2.0 Gigabit Ethernet controller with PHY
- Microchip LAN7515 USB 2 hub and Gigabit Ethernet controller with PHY

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持基于 Myricom LANai Z8E 芯片的 10 千兆以太网适配器：

- Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)
- Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)
- Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动为基于 Myson 芯片的各类 NIC 提供支持。支持的型号包括：

- Myson MTD800 PCI Fast Ethernet chip
- Myson MTD803 PCI Fast Ethernet chip
- Myson MTD89X PCI Gigabit Ethernet chip

[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动支持以下 NVIDIA MCP 板载适配器：

- NVIDIA nForce MCP Networking Adapter
- NVIDIA nForce MCP04 Networking Adapter
- NVIDIA nForce 430 MCP12 Networking Adapter
- NVIDIA nForce 430 MCP13 Networking Adapter
- NVIDIA nForce MCP51 Networking Adapter
- NVIDIA nForce MCP55 Networking Adapter
- NVIDIA nForce MCP61 Networking Adapter
- NVIDIA nForce MCP65 Networking Adapter
- NVIDIA nForce MCP67 Networking Adapter
- NVIDIA nForce MCP73 Networking Adapter
- NVIDIA nForce MCP77 Networking Adapter
- NVIDIA nForce MCP79 Networking Adapter
- NVIDIA nForce2 MCP2 Networking Adapter
- NVIDIA nForce2 400 MCP4 Networking Adapter
- NVIDIA nForce2 400 MCP5 Networking Adapter
- NVIDIA nForce3 MCP3 Networking Adapter
- NVIDIA nForce3 250 MCP6 Networking Adapter
- NVIDIA nForce3 MCP7 Networking Adapter
- NVIDIA nForce4 CK804 MCP8 Networking Adapter
- NVIDIA nForce4 CK804 MCP9 Networking Adapter

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- Addtron AEG320T
- Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)
- Asante FriendlyNet GigaNIX 1000TA and 1000TPC
- D-Link DGE-500T
- Linksys EG1032, revision 1
- Netgear GA621
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动支持以下网络适配器：

- Emulex BladeEngine 2
- Emulex BladeEngine 3
- Emulex Lancer

[qlnxe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlnxe&sektion=4&format=html) 驱动支持基于以下芯片组的 25/40/100 千兆以太网及 CNA 适配器：

- QLogic 45000 series
- QLogic 41000 series

[qlxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgb&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网及 CNA 适配器：

- QLogic 3200 series
- QLogic 8200 series

[qlxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgbe&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网及 CNA 适配器：

- QLogic 8300 series

[qlxge(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxge&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网及 CNA 适配器：

- QLogic 8100 series

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS、RTL8168、RTL810xE 和 RTL8111 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- D-Link DGE-528(T) Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- LinkSys EG1032 (32-bit PCI)
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- TP-Link TG-3468 v2 Gigabit Ethernet (8168)
- USRobotics USR997902 Gigabit Ethernet (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)
- Compaq HNE-300
- CompUSA no-name 10/100 PCI Ethernet NIC
- Corega FEther CB-TXD
- Corega FEtherII CB-TXD
- D-Link DFE-520TX (rev. C1)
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
- SOHO (PRAGMATIC) UE-1211C

[rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动支持基于 RealTek RTL8150 的 USB 以太网适配器，包括：

- Buffalo (Melco Inc.) LUA-KTX
- Green House GH-USB100B
- LinkSys USB100M
- Billionton 10/100 FastEthernet USBKR2

[sfxge(4)](https://man.freebsd.org/cgi/man.cgi?query=sfxge&sektion=4&format=html) 驱动支持所有基于 Solarflare SFC9000 系列控制器的 10Gb 以太网适配器。

[sge(4)](https://man.freebsd.org/cgi/man.cgi?query=sge&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- SiS190 Fast Ethernet controller
- SiS191 Fast/Gigabit Ethernet controller

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815 (MacPhyter) 和 DP83816 芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630, 635, and 735 motherboard chipsets
- Soekris Engineering net45xx, net48xx, lan1621, and lan1641

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

- 3Com 3C940 single port, 1000baseT adapter
- 3Com 3C2000-T single port, 1000baseT adapter
- Belkin F5D5005 single port, 1000baseT adapter
- D-Link DGE-530T single port, 1000baseT adapter
- Linksys (revision 2) single port, 1000baseT adapter
- SK-9521 SK-NET GE-T single port, 1000baseT adapter
- SK-9821 SK-NET GE-T single port, 1000baseT adapter
- SK-9822 SK-NET GE-T dual port, 1000baseT adapter
- SK-9841 SK-NET GE-LX single port, single mode fiber adapter
- SK-9842 SK-NET GE-LX dual port, single mode fiber adapter
- SK-9843 SK-NET GE-SX single port, multimode fiber adapter
- SK-9844 SK-NET GE-SX dual port, multimode fiber adapter
- SMC 9452TX single port, 1000baseT adapter

[smsc(4)](https://man.freebsd.org/cgi/man.cgi?query=smsc&sektion=4&format=html) 驱动支持以下设备：

- LAN9500, LAN9500A, LAN9505 and LAN9505A based Ethernet adapters
- LAN89530, LAN9530 and LAN9730 based Ethernet adapters
- LAN951x Ethernet adapters with integrated USB hub

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动为基于 Sundance/Tamarack TC9021 千兆以太网控制器芯片的各类 NIC 提供支持，包括：

- Antares Microsystems Gigabit Ethernet
- ASUS NX1101 Gigabit Ethernet
- D-Link DL-4000 Gigabit Ethernet
- IC Plus IP1000A Gigabit Ethernet
- Sundance ST-2021 Gigabit Ethernet
- Sundance ST-2023 Gigabit Ethernet
- Sundance TC9021 Gigabit Ethernet
- Tamarack TC9021 Gigabit Ethernet

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动支持基于 Alteon Tigon I 和 II 芯片的千兆以太网适配器。

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动已通过以下适配器测试：

- 3Com 3c985-SX Gigabit Ethernet adapter (Tigon 1)
- 3Com 3c985B-SX Gigabit Ethernet adapter (Tigon 2)
- Alteon AceNIC V Gigabit Ethernet adapter (1000baseSX)
- Alteon AceNIC V Gigabit Ethernet adapter (1000baseT)
- Digital EtherWORKS 1000SX PCI Gigabit adapter
- Netgear GA620 Gigabit Ethernet adapter (1000baseSX)
- Netgear GA620T Gigabit Ethernet adapter (1000baseT)

以下适配器也应该被支持，但尚未经过测试：

- Asante GigaNIX1000T Gigabit Ethernet adapter
- Asante PCI 1000BASE-SX Gigabit Ethernet adapter
- Farallon PN9000SX Gigabit Ethernet adapter
- NEC Gigabit Ethernet
- Silicon Graphics PCI Gigabit Ethernet adapter

[tsec(4)](https://man.freebsd.org/cgi/man.cgi?query=tsec&sektion=4&format=html) 驱动已知支持内置在以下 Freescale 片上系统设备中的千兆以太网控制器：

- MPC8349
- MPC8533, MPC8541, MPC8555

该驱动还支持集成在以下设备中的增强版控制器（eTSEC）：

- MPC8548, MPC8572

[udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动支持以下适配器：

- Corega FEther USB-TXC
- ShanTou ST268 USB NIC

[ufoma(4)](https://man.freebsd.org/cgi/man.cgi?query=ufoma&sektion=4&format=html) 驱动支持的设备包括：

- SHARP FOMA SH902i
- KYOCERA PHS AH-K3001V (a.k.a Kyopon)
- SANYO Vodafone3G V801SA

[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动应能与 Option 的大多数设备配合工作。以下设备已验证可工作：

- Option GlobeSurfer iCON 7.2 (new firmware)
- Option GlobeTrotter Max 7.2 (new firmware)
- Option iCON 225
- Option iCON 452
- Option iCON 505

该设备内置“Zero-CD”大容量存储设备，其中包含 Microsoft Windows 的驱动程序；这是设备的默认模式。

[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动会自动将设备从“Zero-CD”模式切换为调制解调器模式。此行为可通过将 `hw.usb.uhso.auto_switch` 设置为 0 来禁用，使用 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)。

[ure(4)](https://man.freebsd.org/cgi/man.cgi?query=ure&sektion=4&format=html) 驱动支持以下 USB 以太网控制器：

	Model:                                          Speed (Mbps):
	Realtek RTL8156/RTL8156B/RTL8156BG              10, 100, 1000, and 2500
	Realtek RTL8153/RTL8153B                        10, 100, and 1000
	Realtek RTL8152                                 10 and 100
	Realtek RTL8168/8169/8110/8211 via rgephy(4)    10, 100, and 1000

[urndis(4)](https://man.freebsd.org/cgi/man.cgi?query=urndis&sektion=4&format=html) 驱动支持许多 Android 设备的“tethering”功能。

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动支持基于 VIA Networking VT6120、VT6122、VT6130 和 VT6132 的千兆以太网适配器，包括：

- VIA Networking LAN-on-motherboard Gigabit Ethernet
- ZyXEL GN650-T 64-bit PCI Gigabit Ethernet NIC (ZX1701)
- ZyXEL GN670-T 32-bit PCI Gigabit Ethernet NIC (ZX1702)

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- AOpen/Acer ALN-320
- D-Link DFE520-TX
- D-Link DFE530-TX
- Hawking Technologies PN102TX
- Soekris Engineering net5501

[vte(4)](https://man.freebsd.org/cgi/man.cgi?query=vte&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- DM&P Vortex86 RDC R6040 Fast Ethernet controller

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
- 3Com 3c980, 3c980B, and 3c980C server adapters
- 3Com 3cSOHO100-TX OfficeConnect adapters
- 3Com 3c450 HomeConnect adapters
- 3Com 3c555, 3c556 and 3c556B mini-PCI adapters
- 3Com 3C3SH573BT, 3C575TX, 3CCFE575BT, 3CXFE575BT, 3CCFE575CT, 3CXFE575CT, 3CCFEM656, 3CCFEM656B, and 3CCFEM656C, 3CXFEM656, 3CXFEM656B, and 3CXFEM656C CardBus adapters
- 3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB, and 3c920B-EMB-WNM embedded adapters

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡均内置专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他 FreeBSD 驱动均不支持该调制解调器。

### 以太网交换机

[adm6996fc(4)](https://man.freebsd.org/cgi/man.cgi?query=adm6996fc&sektion=4&format=html) 驱动支持 Infineon ADM6996FC 快速以太网交换机控制器。

[ar40xx_switch](https://man.freebsd.org/cgi/man.cgi?query=ar40xx&apropos=&&sektion=4&format=html) 驱动支持以下千兆以太网交换机控制器：

- Qualcomm IPQ 4019 Five-port Gigabit Ethernet Switch
- Qualcomm IPQ 4018 Five-port Gigabit Ethernet Switch

[arswitch(4)](https://man.freebsd.org/cgi/man.cgi?query=arswitch&sektion=4&format=html) 驱动支持以下以太网交换机控制器：

- Atheros AR8327 Seven-port Gigabit Ethernet Switch
- Atheros AR8316 Six-port Gigabit Ethernet Switch
- Atheros AR8236 Six-port Fast Ethernet Switch
- Atheros AR8226 Six-port Fast Ethernet Switch
- Atheros AR8216 Six-port Fast Ethernet Switch

[e6000sw(4)](https://man.freebsd.org/cgi/man.cgi?query=e6000sw&sektion=4&format=html) 驱动支持以下千兆以太网交换机控制器：

- Marvell 88E6190
- Marvell 88E6176
- Marvell 88E6172
- Marvell 88E6341
- Marvell 88E6141

[e6060sw(4)](https://man.freebsd.org/cgi/man.cgi?query=e6060sw&sektion=4&format=html) 驱动支持以下快速以太网交换机控制器：

- Marvell 88E6060
- Marvell 88E6063
- Marvell 88E6065

[felix(4)](https://man.freebsd.org/cgi/man.cgi?query=felix&sektion=4&format=html) 驱动支持 NXP Layerscape LS1028A SoC 中的 Microsemi VSC9959 Felix 千兆以太网交换机控制器。

[ip17x(4)](https://man.freebsd.org/cgi/man.cgi?query=ip17x&sektion=4&format=html) 驱动支持以下快速以太网交换机控制器：

- IC Plus IP178C
- IC Plus IP175D
- IC Plus IP175C
- IC Plus IP175A

[ksz8995ma(4)](https://man.freebsd.org/cgi/man.cgi?query=ksz8995ma&sektion=4&format=html) 驱动支持 Micrel KSZ8995MA/KSZ8995FQ 快速以太网交换机控制器。

[mtkswitch(4)](https://man.freebsd.org/cgi/man.cgi?query=mtkswitch&sektion=4&format=html) 驱动支持以下以太网交换机控制器：

- MediaTek MT7628 (5 port Fast Ethernet)
- MediaTek MT7621 (5 port Gigabit Ethernet)
- MediaTek MT7620 (5 port Fast Ethernet)
- Ralink RT5350 (5 port Fast Ethernet)
- Ralink RT3352 (5 port Fast Ethernet)
- Ralink RT3050 (5 port Fast Ethernet)

**rtl8366** 驱动支持 Realtek 8366 千兆以太网交换机控制器。

**ukswitch** 驱动旨在支持可能未知的以太网交换机。

### 无线网络接口

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus、ExpressCard、PCI 和 PCIe 卡，但基于 AR5005VL 芯片组的卡除外。

[ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html) 模块支持以下卡（包括但不限于）：

	*Card*               Chip      Bus        Standard
	Aztech WL830PC       AR5212    CardBus    b/g
	D-Link DWL-A650      AR5210    CardBus    a
	D-Link DWL-AB650     AR5211    CardBus    a/b
	D-Link DWL-A520      AR5210    PCI        a
	D-Link DWL-AG520     AR5212    PCI        a/b/g
	D-Link DWL-AG650     AR5212    CardBus    a/b/g
	D-Link DWL-G520B     AR5212    PCI        b/g
	D-Link DWL-G650B     AR5212    CardBus    b/g
	Elecom LD-WL54AG     AR5212    Cardbus    a/b/g
	Elecom LD-WL54       AR5211    Cardbus    a
	Fujitsu E5454        AR5212    Cardbus    a/b/g
	Fujitsu FMV-JW481    AR5212    Cardbus    a/b/g
	Fujitsu E5454        AR5212    Cardbus    a/b/g
	HP NC4000            AR5212    PCI        a/b/g
	I/O Data WN-AB       AR5212    CardBus    a/b
	I/O Data WN-AG       AR5212    CardBus    a/b/g
	I/O Data WN-A54      AR5212    CardBus    a
	Linksys WMP55AG      AR5212    PCI        a/b/g
	Linksys WPC51AB      AR5211    CardBus    a/b
	Linksys WPC55AG      AR5212    CardBus    a/b/g
	NEC PA-WL/54AG       AR5212    CardBus    a/b/g
	Netgear WAG311       AR5212    PCI        a/b/g
	Netgear WAB501       AR5211    CardBus    a/b
	Netgear WAG511       AR5212    CardBus    a/b/g
	Netgear WG311 (aka WG311v1) AR5212    PCI        b/g
	Netgear WG311v2      AR5212    PCI        b/g
	Netgear WG311T       AR5212    PCI        b/g
	Netgear WG511T       AR5212    CardBus    b/g
	Orinoco 8480         AR5212    CardBus    a/b/g
	Orinoco 8470WD       AR5212    CardBus    a/b/g
	Proxim Skyline 4030  AR5210    CardBus    a
	Proxim Skyline 4032  AR5210    PCI        a
	Samsung SWL-5200N    AR5212    CardBus    a/b/g
	SMC SMC2735W         AR5210    CardBus    a
	Sony PCWA-C700       AR5212    Cardbus    a/b
	Sony PCWA-C300S      AR5212    Cardbus    b/g
	Sony PCWA-C500       AR5210    Cardbus    a
	3Com 3CRPAG175       AR5212    CardBus    a/b/g
	TP-LINK TL-WDN4800   AR9380    PCIe       a/b/g/n

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

	*Card*                   *Chip*     *Bus*       *Standard*
	Apple Airport Extreme    BCM4306    PCI         b/g
	Apple Airport Extreme    BCM4318    PCI         b/g
	ASUS WL-100g             BCM4306    CardBus     b/g
	ASUS WL-138g             BCM4318    PCI         b/g
	Buffalo WLI-CB-G54S      BCM4318    CardBus     b/g
	Buffalo WLI-PCI-G54S     BCM4306    PCI         b/g
	Compaq R4035 onboard     BCM4306    PCI         b/g
	Dell Wireless 1390       BCM4311    Mini PCI    b/g
	Dell Wireless 1470       BCM4318    Mini PCI    b/g
	Dell Truemobile 1300 r2  BCM4306    Mini PCI    b/g
	Dell Truemobile 1400     BCM4309    Mini PCI    b/g
	HP nx6125                BCM4319    PCI         b/g
	Linksys WPC54G Ver 3     BCM4318    CardBus     b/g
	Linksys WPC54GS Ver 2    BCM4318    CardBus     b/g
	TRENDnet TEW-401PCplus   BCM4306    CardBus     b/g
	US Robotics 5411         BCM4318    CardBus     b/g

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动使用 Broadcom 固件的旧版 v3。虽然旧版固件支持大多数 BCM43xx 部件，但 [bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动对其支持的较新芯片工作得更好。如果你使用较旧的 Broadcom 芯片组（BCM4301、BCM4303 和 BCM4306 rev 2），必须使用 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动。[bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 使用的 v4 版本固件不支持这些芯片。

[bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

	*Card*                   *Chip*     *Bus*       *Standard*
	Apple Airport Extreme    BCM4318    PCI         b/g
	ASUS WL-138g             BCM4318    PCI         b/g
	Buffalo WLI-CB-G54S      BCM4318    CardBus     b/g
	Dell Wireless 1390       BCM4311    Mini PCI    b/g
	Dell Wireless 1470       BCM4318    Mini PCI    b/g
	Dell Truemobile 1400     BCM4309    Mini PCI    b/g
	HP Compaq 6715b          BCM4312    PCI         b/g
	HP nx6125                BCM4319    PCI         b/g
	Linksys WPC54G Ver 3     BCM4318    CardBus     b/g
	Linksys WPC54GS Ver 2    BCM4318    CardBus     b/g
	US Robotics 5411         BCM4318    CardBus     b/g

使用较旧 Broadcom 芯片（BCM4301、BCM4303 和 BCM4306 rev 2）的用户必须使用 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动，因为 v4 版本的固件不支持这些芯片。较新的固件过大，无法容纳在这些旧芯片中。

[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动为 Intel PRO/Wireless 2100a/b MiniPCI 网络适配器提供支持。

[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动支持以下无线网络设备：

- Intel PRO/Wireless 2200BG MiniPCI Network Connection
- Intel PRO/Wireless 2225BG PCI Network Connection
- Intel PRO/Wireless 2915ABG MiniPCI Network Connection

[iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动支持来自 [mvm(4)](https://man.freebsd.org/cgi/man.cgi?query=mvm&sektion=4&format=html) 子驱动程序的 PCIe 设备，涵盖以下芯片组世代：

- 7000
- 8000
- 9000
- 22000
- AX210

[iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动支持来自 [mld(4)](https://man.freebsd.org/cgi/man.cgi?query=mld&sektion=4&format=html) 子驱动程序的 PCIe 设备，涵盖以下芯片组世代：

- BZ
- SC

这些芯片组世代对应以下常见设备名称：

- Intel Dual Band Wireless AC 7260
- Intel Dual Band Wireless N 7260
- Intel Wireless N 7260
- Intel Dual Band Wireless AC 3160
- Intel Dual Band Wireless N 3160
- Intel Wireless N 3160
- Intel Dual Band Wireless AC 3165
- Intel Dual Band Wireless AC 3168
- Intel Dual Band Wireless AC 7265
- Intel Wireless N 7265
- Intel Dual Band Wireless N 7265
- Intel Dual Band Wireless AC 8260
- Intel Dual Band Wireless N 8260
- Intel Dual Band Wireless AC 4165
- Intel Dual Band Wireless AC 8265
- Intel Dual Band Wireless AC 8275
- Killer Wireless-AC 1550 Wireless Network Adapter (9260NGW) 160MHz
- Killer Wireless-AC 1550s Wireless Network Adapter (9560NGW)
- Killer Wireless-AC 1550i Wireless Network Adapter (9560NGW)
- Killer Wireless-AC 1550s Wireless Network Adapter (9560D2W) 160MHz
- Killer Wireless-AC 1550i Wireless Network Adapter (9560NGW) 160MHz
- Killer Wi-Fi 6E AX1690s 160MHz Wireless Network Adapter (411D2W)
- Killer Wi-Fi 6E AX1690i 160MHz Wireless Network Adapter (411NGW)
- Intel Wireless-AC 9260-1
- Intel Wi-Fi 6 AX200 160MHz
- Killer Wi-Fi 6 AX1650w 160MHz Wireless Network Adapter (200D2W)
- Killer Wi-Fi 6 AX1650x 160MHz Wireless Network Adapter (200NGW)
- Intel Wi-Fi 6 AX201 160MHz
- Killer Wi-Fi 6 AX1650s 160MHz Wireless Network Adapter (201D2W)
- Killer Wi-Fi 6 AX1650i 160MHz Wireless Network Adapter (201NGW)
- Killer Wi-Fi 6 AX1650s 160MHz Wireless Network Adapter (201NGW)
- Killer Wi-Fi 6 AX1650i 160MHz Wireless Network Adapter (201D2W)
- Intel Wi-Fi 6E AX211 160MHz
- Intel Wi-Fi 6 AX210 160MHz
- Killer Wi-Fi 6E AX1675w 160MHz Wireless Network Adapter (210D2W)
- Killer Wi-Fi 6E AX1675x 160MHz Wireless Network Adapter (210NGW)
- Intel Wi-Fi 6E AX411 160MHz
- Killer Wi-Fi 6E AX1675s 160MHz Wireless Network Adapter (211NGW)
- Killer Wi-Fi 6E AX1675i 160MHz Wireless Network Adapter (211NGW)
- Intel Wireless-AC 9461 160MHz
- Intel Wireless-AC 9461
- Intel Wireless-AC 9462 160MHz
- Intel Wireless-AC 9462
- Intel Wireless-AC 9560 160MHz
- Intel Wireless-AC 9560
- Intel Wireless-AC 9270 160MHz
- Intel Wireless-AC 9270
- Intel Wireless-AC 9162 160MHz
- Intel Wireless-AC 9162
- Intel Wireless-AC 9260 160MHz
- Intel Wireless-AC 9260
- Intel Wi-Fi 6 AX101
- Intel Wi-Fi 6 AX203
- Intel Wi-Fi 6E AX231 160MHz
- Intel Wi-Fi 7 BE201 320MHz
- Intel Wi-Fi 7 BE200 320MHz
- Intel Wi-Fi 7 BE202 160MHz
- Intel TBD Sc device
- Intel TBD Sc2 device
- Intel TBD Sc2f device

[iwm(4)](https://man.freebsd.org/cgi/man.cgi?query=iwm&sektion=4&format=html) 驱动支持以下 PCIe Wi-Fi 设备：

- Intel Dual Band Wireless AC 3160
- Intel Dual Band Wireless AC 3165
- Intel Dual Band Wireless AC 3168
- Intel Dual Band Wireless AC 7260
- Intel Dual Band Wireless AC 7265
- Intel Dual Band Wireless AC 8260
- Intel Dual Band Wireless AC 8265
- Intel Dual Band Wireless AC 9260
- Intel Dual Band Wireless AC 9270
- Intel Dual Band Wireless AC 946X
- Intel Dual Band Wireless AC 9560

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动为以下设备提供支持：

- Intel Centrino Advanced-N 6200
- Intel Centrino Advanced-N 6205
- Intel Centrino Advanced-N 6230
- Intel Centrino Advanced-N 6235
- Intel Centrino Advanced-N + WiMAX 6250
- Intel Centrino Ultimate-N 6300
- Intel Centrino Wireless-N 100
- Intel Centrino Wireless-N 105
- Intel Centrino Wireless-N 130
- Intel Centrino Wireless-N 135
- Intel Centrino Wireless-N 1000
- Intel Centrino Wireless-N 1030
- Intel Centrino Wireless-N 2200
- Intel Centrino Wireless-N 2230
- Intel Centrino Wireless-N 4965
- Intel Centrino Wireless-N 5100
- Intel Centrino Wireless-N 6150
- Intel Centrino Wireless-N 6200
- Intel Centrino Wireless-N 6250
- Intel Centrino Wireless-N + WiMAX 6150
- Intel Ultimate N WiFi Link 5300
- Intel Wireless WiFi Link 4965
- Intel WiFi Link 5100
- Intel WiMAX/WiFi Link 5150
- Intel WiMAX/WiFi Link 5350

[malo(4)](https://man.freebsd.org/cgi/man.cgi?query=malo&sektion=4&format=html) 驱动支持以下卡（包括但不限于）：：

	*Card*             *Chip*     *Bus*  *Standard*
	Netgear WG311v3    88W8335    PCI    b/g
	Tenda TWL542P      88W8335    PCI    b/g
	U-Khan UW-2054i    88W8335    PCI    b/g

Marvell 88W8363 IEEE 802.11n wireless network adapters ([mwl(4)](https://man.freebsd.org/cgi/man.cgi?query=mwl&sektion=4&format=html) driver)

[otus(4)](https://man.freebsd.org/cgi/man.cgi?query=otus&sektion=4&format=html) 驱动为 Atheros AR9170 USB IEEE 802.11b/g/n 无线网络适配器提供支持，包括：

- 3Com 3CRUSBN275
- Arcadyan WN7512
- CACE AirPcap Nx
- D-Link DWA-130 rev D1
- D-Link DWA-160 rev A1
- D-Link DWA-160 rev A2
- IO-Data WN-GDN/US2
- NEC Aterm WL300NU-G
- Netgear WNDA3100
- Netgear WN111 v2
- Planex GW-US300
- SMC Networks SMCWUSB-N2
- TP-Link TL-WN821N v1, v2
- Ubiquiti SR71 USB
- Unex DNUA-81
- Z-Com UB81
- Z-Com UB82
- ZyXEL NWD-271N

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动支持基于 Ralink Technology 芯片组的 PCI/PCIe/CardBus 无线适配器，包括：

	*Card*                       *MAC/BBP*  *Bus*
	A-Link WL54H                 RT2560     PCI
	A-Link WL54PC                RT2560     CardBus
	AirLink101 AWLC5025          RT2661     CardBus
	AirLink101 AWLH5025          RT2661     PCI
	Amigo AWI-914W               RT2560     CardBus
	Amigo AWI-922W               RT2560     mini-PCI
	Amigo AWI-926W               RT2560     PCI
	AMIT WL531C                  RT2560     CardBus
	AMIT WL531P                  RT2560     PCI
	AOpen AOI-831                RT2560     PCI
	ASUS WL-107G                 RT2560     CardBus
	ASUS WL-130g                 RT2560     PCI
	Atlantis Land A02-PCI-W54    RT2560     PCI
	Atlantis Land A02-PCM-W54    RT2560     CardBus
	Belkin F5D7000 v3            RT2560     PCI
	Belkin F5D7010 v2            RT2560     CardBus
	Billionton MIWLGRL           RT2560     mini-PCI
	Canyon CN-WF511              RT2560     PCI
	Canyon CN-WF513              RT2560     CardBus
	CC&C WL-2102                 RT2560     CardBus
	CNet CWC-854                 RT2560     CardBus
	CNet CWP-854                 RT2560     PCI
	Compex WL54G                 RT2560     CardBus
	Compex WLP54G                RT2560     PCI
	Conceptronic C54RC           RT2560     CardBus
	Conceptronic C54Ri           RT2560     PCI
	D-Link DWA-525 rev A2        RT5392     PCI
	Digitus DN-7001G-RA          RT2560     CardBus
	Digitus DN-7006G-RA          RT2560     PCI
	E-Tech WGPC02                RT2560     CardBus
	E-Tech WGPI02                RT2560     PCI
	Edimax EW-7108PCg            RT2560     CardBus
	Edimax EW-7128g              RT2560     PCI
	Eminent EM3036               RT2560     CardBus
	Eminent EM3037               RT2560     PCI
	Encore ENLWI-G-RLAM          RT2560     PCI
	Encore ENPWI-G-RLAM          RT2560     CardBus
	Fiberline WL-400P            RT2560     PCI
	Fibreline WL-400X            RT2560     CardBus
	Gigabyte GN-WI01GS           RT2561S    mini-PCI
	Gigabyte GN-WIKG             RT2560     mini-PCI
	Gigabyte GN-WMKG             RT2560     CardBus
	Gigabyte GN-WP01GS           RT2561S    PCI
	Gigabyte GN-WPKG             RT2560     PCI
	Hawking HWC54GR              RT2560     CardBus
	Hawking HWP54GR              RT2560     PCI
	iNexQ CR054g-009 (R03)       RT2560     PCI
	JAHT WN-4054P                RT2560     CardBus
	JAHT WN-4054PCI              RT2560     PCI
	LevelOne WNC-0301 v2         RT2560     PCI
	LevelOne WPC-0301 v2         RT2560     CardBus
	Linksys WMP54G v4            RT2560     PCI
	Micronet SP906GK             RT2560     PCI
	Micronet SP908GK V3          RT2560     CardBus
	Minitar MN54GCB-R            RT2560     CardBus
	Minitar MN54GPC-R            RT2560     PCI
	MSI CB54G2                   RT2560     CardBus
	MSI MP54G2                   RT2560     mini-PCI
	MSI PC54G2                   RT2560     PCI
	OvisLink EVO-W54PCI          RT2560     PCI
	PheeNet HWL-PCIG/RA          RT2560     PCI
	Planex GW-NS300N             RT2860     CardBus
	Pro-Nets CB80211G            RT2560     CardBus
	Pro-Nets PC80211G            RT2560     PCI
	Repotec RP-WB7108            RT2560     CardBus
	Repotec RP-WP0854            RT2560     PCI
	SATech SN-54C                RT2560     CardBus
	SATech SN-54P                RT2560     PCI
	Sitecom WL-112               RT2560     CardBus
	Sitecom WL-115               RT2560     PCI
	SMC SMCWCB-GM                RT2661     CardBus
	SMC SMCWPCI-GM               RT2661     PCI
	SparkLAN WL-685R             RT2560     CardBus
	Surecom EP-9321-g            RT2560     PCI
	Surecom EP-9321-g1           RT2560     PCI
	Surecom EP-9428-g            RT2560     CardBus
	Sweex LC500050               RT2560     CardBus
	Sweex LC700030               RT2560     PCI
	TekComm NE-9321-g            RT2560     PCI
	TekComm NE-9428-g            RT2560     CardBus
	Unex CR054g-R02              RT2560     PCI
	Unex MR054g-R02              RT2560     CardBus
	Zinwell ZWX-G160             RT2560     CardBus
	Zinwell ZWX-G360             RT2560     mini-PCI
	Zinwell ZWX-G361             RT2560     PCI
	Zonet ZEW1500                RT2560     CardBus
	Zonet ZEW1600                RT2560     PCI

[rsu(4)](https://man.freebsd.org/cgi/man.cgi?query=rsu&sektion=4&format=html) 驱动为 Realtek RTL8188SU/RTL8192SU USB IEEE 802.11b/g/n 无线网络适配器提供支持，包括：

- ASUS USB-N10
- ASUS WL-167G V3
- Belkin F7D1101 v1
- D-Link DWA-131 A1
- EDUP EP-MS150N(W)
- Edimax EW-7622UMN
- Hercules HWGUn-54
- Hercules HWNUm-300
- Planex GW-USNano
- Sitecom WL-349 v1
- Sitecom WL-353
- Sweex LW154
- TRENDnet TEW-646UBH
- TRENDnet TEW-648UB
- TRENDnet TEW-649UB

[rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html) 驱动支持以下芯片组的 PCIe 设备：

- Realtek 802.11n  wireless 8723de (RTL8723DE)
- Realtek 802.11ac wireless 8821ce (RTL8821CE)
- Realtek 802.11ac wireless 8822be (RTL8822BE)
- Realtek 802.11ac wireless 8822ce (RTL8822CE)

[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html) 驱动支持以下芯片组的 PCIe 设备：

- Realtek 8851BE Wi-Fi 6  (RTL8851BE)
- Realtek 8852AE Wi-Fi 6  (RTL8852AE)
- Realtek 8852BE Wi-Fi 6  (RTL8852BE)
- Realtek 8852CE Wi-Fi 6E (RTL8852CE)
- Realtek 8922AE Wi-Fi 7  (RTL8922AE)

[rtwn_pci(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn_pci&sektion=4&format=html) 驱动支持以下 PCIe Wi-Fi 设备：

- Realtek 802.11n wireless 8188  (RTL8188EE)
- Realtek 802.11n wireless 8192  (RTL8192CE)

[rtwn_usb(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn_usb&sektion=4&format=html) 驱动支持基于特定 Realtek RTL 8188/8192/8812 和 8821 芯片组的 USB 无线网络适配器，包括：

	*Card*                                *Chip*        *Bus*
	Alfa AWUS036NHR v2                    RTL8188RU     USB 2.0
	ASUS USB-AC56                         RTL8812AU     USB 3.0
	ASUS USB-N10 NANO                     RTL8188CUS    USB 2.0
	ASUS USB-N10 NANO rev B1              RTL8188EUS    USB 2.0
	Asus USB-N13, rev. B1                 RTL8192CU     USB 2.0
	Belkin F7D1102 Surf Wireless Micro    RTL8188CUS    USB 2.0
	Buffalo WI-U2-433DHP                  RTL8821AU     USB 2.0
	Buffalo WI-U2-433DM                   RTL8821AU     USB 2.0
	Buffalo WI-U3-866D                    RTL8812AU     USB 3.0
	D-Link DWA-121 rev C1A (N150 Nano)    RTL8188EU     USB 2.0
	D-Link DWA-123 rev D1                 RTL8188EU     USB 2.0
	D-Link DWA-125 rev D1                 RTL8188EU     USB 2.0
	D-Link DWA-131                        RTL8192CU     USB 2.0
	D-Link DWA-131 rev E1                 RTL8192EU     USB 2.0
	D-Link DWA-171 rev A1                 RTL8821AU     USB 2.0
	D-Link DWA-172 rev A1                 RTL8821AU     USB 2.0
	D-Link DWA-180 rev A1                 RTL8812AU     USB 2.0
	D-Link DWA-182 rev C1                 RTL8812AU     USB 3.0
	Edimax EW-7811Un                      RTL8188CUS    USB 2.0
	Edimax EW-7811UTC                     RTL8821AU     USB 2.0
	Edimax EW-7822UAC                     RTL8812AU     USB 3.0
	EDUP EP-AC1620                        RTL8821AU     USB 2.0
	Elecom WDC-150SU2M                    RTL8188EU     USB 2.0
	EnGenius EUB1200AC                    RTL8812AU     USB 3.0
	Foxconn WFUR6                         RTL8812AU     USB 2.0
	Hawking HD65U                         RTL8821AU     USB 2.0
	Hercules Wireless N USB Pico          RTL8188CUS    USB 2.0
	I-O Data WN-AC867U                    RTL8812AU     USB 3.0
	Linksys WUSB6300                      RTL8812AU     USB 3.0
	NEC AtermWL900U PA-WL900U             RTL8812AU     USB 3.0
	Netgear A6100                         RTL8821AU     USB 2.0
	Netgear WNA1000M                      RTL8188CUS    USB 2.0
	Mercusys MW150US                      RTL8188EU     USB 2.0
	Planex GW-900D                        RTL8812AU     USB 3.0
	Realtek RTL8192CU                     RTL8192CU     USB 2.0
	Realtek RTL8188CUS                    RTL8188CUS    USB 2.0
	Sitecom WLA-7100                      RTL8812AU     USB 3.0
	TP-Link Archer T2U Nano               RTL8821AU     USB 2.0
	TP-Link Archer T2U Plus               RTL8821AU     USB 2.0
	TP-Link Archer T2U v3                 RTL8821AU     USB 2.0
	TP-Link Archer T4U                    RTL8812AU     USB 3.0
	TP-Link Archer T4U v2                 RTL8812AU     USB 3.0
	TP-Link Archer T4UH v1                RTL8812AU     USB 3.0
	TP-Link Archer T4UH v2                RTL8812AU     USB 3.0
	TP-Link TL-WN722N v2                  RTL8188EU     USB 2.0
	TP-LINK TL-WN723N v3                  RTL8188EU     USB 2.0
	TP-LINK TL-WN725N v2                  RTL8188EU     USB 2.0
	TP-LINK TL-WN727N v5                  RTL8188EU     USB 2.0
	TP-LINK TL-WN821N v4                  RTL8192CU     USB 2.0
	TP-LINK TL-WN821N v5                  RTL8192EU     USB 2.0
	TP-LINK TL-WN822N v4                  RTL8192EU     USB 2.0
	TP-LINK TL-WN823N v1                  RTL8192CU     USB 2.0
	TP-LINK TL-WN823N v2                  RTL8192EU     USB 2.0
	TRENDnet TEW-805UB                    RTL8812AU     USB 3.0
	ZyXEL NWD6605                         RTL8812AU     USB 3.0

[rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动支持基于 Ralink RT2501USB 和 RT2601USB 芯片组的 USB 2.0 无线适配器，包括：

	*Card*                       *Bus*
	3Com Aolynk WUB320g          USB
	Abocom WUG2700 Ta            USB
	Airlink101 AWLL5025          USB
	ASUS WL-167g ver 2           USB
	Belkin F5D7050 ver 3         USB
	Belkin F5D9050 ver 3         USB
	Buffalo WLI-U2-SG54HP        USB
	Buffalo WLI-U2-SG54HG        USB
	Buffalo WLI-U2-G54HP         USB
	Buffalo WLI-UC-G             USB
	CNet CWD-854 ver F           USB
	Conceptronic C54RU ver 2     USB
	Corega CG-WLUSB2GO           USB
	D-Link DWA-110               USB
	D-Link DWA-111               USB
	D-Link DWL-G122 rev C1       USB
	D-Link WUA-1340              USB
	Digitus DN-7003GR            USB
	Edimax EW-7318USG            USB
	Gigabyte GN-WB01GS           USB
	Gigabyte GN-WI05GS           USB
	Hawking HWUG1                USB
	Hawking HWU54DM              USB
	Hercules HWGUSB2-54-LB       USB
	Hercules HWGUSB2-54V2-AP     USB
	LevelOne WNC-0301USB v3      USB
	Linksys WUSB54G rev C        USB
	Linksys WUSB54GR             USB
	Planex GW-US54HP             USB
	Planex GW-US54Mini2          USB
	Planex GW-USMM               USB
	Senao NUB-3701               USB
	Sitecom WL-113 ver 2         USB
	Sitecom WL-172               USB
	Sweex LW053                  USB
	TP-LINK TL-WN321G v1/v2/v3   USB

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动支持以下无线适配器：

- Airlink101 AWLL6090
- ASUS USB-N11
- ASUS USB-N13 ver. A1
- ASUS USB-N14
- ASUS USB-N66
- ASUS WL-160N
- Belkin F5D8051 ver 3000
- Belkin F5D8053
- Belkin F5D8055
- Belkin F6D4050 ver 1
- Belkin F9L1103
- Buffalo WLI-UC-AG300N
- Buffalo WLI-UC-G300HP
- Buffalo WLI-UC-G300N
- Buffalo WLI-UC-G301N
- Buffalo WLI-UC-GN
- Buffalo WLI-UC-GNM
- Buffalo WLI-UC-GNM2
- Corega CG-WLUSB2GNL
- Corega CG-WLUSB2GNR
- Corega CG-WLUSB300AGN
- Corega CG-WLUSB300GNM
- D-Link DWA-130 rev B1
- D-Link DWA-130 rev F1
- D-Link DWA-140 rev B1, B2, B3, D1
- D-Link DWA-160 rev B2
- D-Link DWA-162
- DrayTek Vigor N61
- Edimax EW-7711UAn
- Edimax EW-7711UTn
- Edimax EW-7717Un
- Edimax EW-7718Un
- Edimax EW-7733UnD
- Gigabyte GN-WB30N
- Gigabyte GN-WB31N
- Gigabyte GN-WB32L
- Hawking HWDN1
- Hawking HWUN1
- Hawking HWUN2
- Hercules HWNU-300
- Linksys WUSB54GC v3
- Linksys WUSB600N
- Logitec LAN-W150N/U2
- Mvix Nubbin MS-811N
- Panda Wireless PAU06
- Planex GW-USMicroN
- Planex GW-US300MiniS
- Sitecom WL-182
- Sitecom WL-188
- Sitecom WL-301
- Sitecom WL-302
- Sitecom WL-315
- SMC SMCWUSBS-N2
- Sweex LW303
- Sweex LW313
- TP-LINK TL-WDN3200
- TP-LINK TL-WN321G v4
- TP-LINK TL-WN727N v3
- Unex DNUR-81
- Unex DNUR-82
- ZyXEL NWD2705
- ZyXEL NWD210N
- ZyXEL NWD270N

[uath(4)](https://man.freebsd.org/cgi/man.cgi?query=uath&sektion=4&format=html) 驱动应与以下适配器配合工作：

	*Adapter*                            *Chipset*
	`Compex WLU108AG`                    AR5005UX
	`Compex WLU108G`                     AR5005UG
	`D-Link DWL-G132`                    AR5005UG
	`IODATA WN-G54/US`                   AR5005UG
	`MELCO WLI-U2-KAMG54`                AR5005UX
	`Netgear WG111T`                     AR5005UG
	`Netgear WG111U`                     AR5005UX
	`Netgear WPN111`                     AR5005UG
	`Olitec 000544`                      AR5005UG
	`PLANET WDL-U357`                    AR5005UX
	`Siemens Gigaset 108`                AR5005UG
	`SMC SMCWUSBT-G`                     AR5005UG
	`SMC SMCWUSBT-G2`                    AR5005UG
	`SparkLAN WL-785A`                   AR5005UX
	`TP-Link TL-WN620G`                  AR5005UG
	`TRENDware International TEW-444UB`  AR5005UG
	`TRENDware International TEW-504UB`  AR5005UX
	`Unex Technology UR054ag`            AR5005UX
	`ZyXEL XtremeMIMO M-202`             AR5005UX

[upgt(4)](https://man.freebsd.org/cgi/man.cgi?query=upgt&sektion=4&format=html) 驱动支持基于 GW3887 芯片组的 USB 2.0 Conexant/Intersil PrismGT 系列无线适配器，其中包括：

- Belkin F5D7050 (version 1000)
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

	*Card*                       *Bus*
	AMIT WL532U                  USB
	ASUS WL-167g                 USB
	Belkin F5D7050 v2000         USB
	Buffalo WLI-U2-KG54-AI       USB
	CNet CWD-854                 USB
	Compex WLU54G 2A1100         USB
	Conceptronic C54RU           USB
	D-Link DWL-G122 b1           USB
	Dynalink WLG25USB            USB
	E-Tech WGUS02                USB
	Gigabyte GN-WBKG             USB
	Hercules HWGUSB2-54          USB
	KCORP LifeStyle KLS-685      USB
	Linksys WUSB54G v4           USB
	Linksys WUSB54GP v4          USB
	MSI MS-6861                  USB
	MSI MS-6865                  USB
	MSI MS-6869                  USB
	NovaTech NV-902              USB
	OvisLink Evo-W54USB          USB
	SerComm UB801R               USB
	SparkLAN WL-685R             USB
	Surecom EP-9001-g            USB
	Sweex LC100060               USB
	Tonze UW-6200C               USB
	Zinwell ZWX-G261             USB
	Zonet ZEW2500P               USB

最新列表可在 `http://ralink.rapla.net/` 查阅。

[urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动支持基于 Realtek RTL8187B/L 的无线网络设备，包括：

	*Card*                        *Radio*    *Bus*
	Belkin F5D7050E               RTL8225    USB
	Linksys WUSB54GCv2            RTL8225    USB
	Netgear WG111v2               RTL8225    USB
	Netgear WG111v3               RTL8225    USB
	Safehome WLG-1500SMA5         RTL8225    USB
	Shuttle XPC Accessory PN20    RTL8225    USB
	Sitecom WL168v1               RTL8225    USB
	Sitecom WL168v4               RTL8225    USB
	SureCom EP-9001-g(2A)         RTL8225    USB
	TRENDnet TEW-424UB V3.xR      RTL8225    USB

[wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动为 Intel PRO/Wireless 3945ABG Mini PCIe 网络适配器提供支持。

[zyd(4)](https://man.freebsd.org/cgi/man.cgi?query=zyd&sektion=4&format=html) 驱动已知支持以下设备：

- 3COM 3CRUSB10075
- Acer WLAN-G-US1
- Airlink+ AWLL3025
- Airlink 101 AWLL3026
- AOpen 802.11g WL54
- Asus A9T integrated wireless
- Asus WL-159g
- Belkin F5D7050 v.4000
- Billion BiPAC 3011G
- Buffalo WLI-U2-KG54L
- CC&C WL-2203B
- DrayTek Vigor 550
- Edimax EW-7317UG
- Edimax EW-7317LDG
- Fiberline Networks WL-43OU
- iNexQ UR055g
- Linksys WUSBF54G
- Longshine LCS-8131G3
- MSI US54SE
- MyTek MWU-201 USB adapter
- Philips SNU5600
- Planet WL-U356
- Planex GW-US54GZ
- Planex GW-US54GZL
- Planex GW-US54Mini
- Safecom SWMULZ-5400
- Sagem XG 760A
- Sagem XG 76NA
- Sandberg Wireless G54 USB
- Sitecom WL-113
- SMC SMCWUSB-G
- Sweex wireless USB 54 Mbps
- Tekram/Siemens USB adapter
- Telegent TG54USB
- Trendnet TEW-424UB rev A
- Trendnet TEW-429UB
- TwinMOS G240
- Unicorn WL-54G
- US Robotics 5423
- X-Micro XWL-11GUZX
- Yakumo QuickWLAN USB
- Zonet ZEW2501
- ZyXEL ZyAIR G-202
- ZyXEL ZyAIR G-220

### 其他网络

[u3g(4)](https://man.freebsd.org/cgi/man.cgi?query=u3g&sektion=4&format=html) 驱动支持以下蜂窝调制解调器：

- Option GT 3G Fusion, GT Fusion Quad, etc. (3G only, not WLAN)
- Option GT 3G, GT 3G Quad, etc.
- Vodafone Mobile Connect Card 3G
- Vodafone Mobile Broadband K3772-Z
- Qualcomm Inc. CDMA MSM
- Qualcomm Inc. GOBI 1000, 2000 and 3000 devices with MDM1000 or MDM2000 chipsets
- QUECTEL BGX, ECX, EGX, EMX, EPX, RGX series
- Quectel EM160R (see *CAVEATS*)
- Huawei B190, E180v, E220, E3372, E3372v153, E5573Cs322, (‘`<Huawei Mobile>`’)
- Novatel U740, MC950D, X950D, etc.
- Sierra MC875U, MC8775U, etc.
- Panasonic CF-F9 GOBI

支持的设备更多，完整列表参见 `/sys/dev/usb/serial/u3g.c`。

[ufoma(4)](https://man.freebsd.org/cgi/man.cgi?query=ufoma&sektion=4&format=html) 驱动支持的设备包括：

- SHARP FOMA SH902i
- KYOCERA PHS AH-K3001V (a.k.a Kyopon)
- SANYO Vodafone3G V801SA

[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动应能与 Option 的大多数设备配合工作。以下设备已验证可工作：

- Option GlobeSurfer iCON 7.2 (new firmware)
- Option GlobeTrotter Max 7.2 (new firmware)
- Option iCON 225
- Option iCON 452
- Option iCON 505

该设备内置“Zero-CD”大容量存储设备，其中包含 Microsoft Windows 的驱动程序；这是设备的默认模式。[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动会自动将设备从“Zero-CD”模式切换为调制解调器模式。此行为可通过使用 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 将 `hw.usb.uhso.auto_switch` 设为 0 来禁用。

### 串行接口

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件。
- SCC：由 [scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 设备驱动支持的串行通信控制器。

[scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动支持以下类别的串行通信控制器：

- QUICC：Freescale/NXP 四重集成通信控制器。
- Z8530：基于 Zilog 8530 的串行通信控制器。

[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动支持以下 PCI/PCIe 多端口串行和并行适配器：

- Sunix SUN1889
- HP Diva Serial [GSP] Multiport UART:

  - Tosca Console
  - Tosca Secondary
  - Maestro SP2
  - Superdome Console
  - Keystone SP2
  - Everest SP2

- VScom:

  - PCI-800
  - PCI-400
  - PCI-200

- Boca Research Turbo Serial:

  - 658
  - 654

- Dolphin Peripherals:

  - 4035
  - 4014

- Applied Micro Circuits 8 Port UART
- Digi Neo:

  - PCI 4 Port
  - PCI 8 Port
  - PCIe 8 Port
  - PCIe 4 Port
  - PCIe 4 Port RJ45
  - PCIe 8 Port RJ45

- Comtrol RocketPort:

  - 550/8 RJ11 part A
  - 550/8 RJ11 part B
  - 550/8 Octa part A
  - 550/8 Octa part B
  - 550/4 RJ45
  - 550/Quad
  - 550/16 part A
  - 550/16 part B
  - 550/8 part A
  - 550/8 part B

- IBM SurePOS 300 Series (481033H) serial ports
- SIIG Cyber I/O PCI (10x family and 20x family):

  - 16C550
  - 16C650
  - 16C850

- SIIG Cyber Parallel Dual PCI (10x family and 20x family):
- SIIG Cyber Serial Dual PCI (10x family and 20x family):

  - 16C550
  - 16C650
  - 16C850

- SIIG Cyber 2S1P PCI (10x family and 20x family):

  - 16C550
  - 16C650
  - 16C850

- SIIG Cyber 4S PCI (10x family and 20x family):

  - 16C550
  - 16C650
  - 16C850

- SIIG PS8000 8S PCI 16C650 (20x family)
- Brainboxes:

  - PX-101
  - PX-246
  - PX-257
  - PX-260
  - PX-279
  - PX-310
  - PX-313
  - PX-320
  - PX-346
  - PX-368
  - PX-420
  - PX-431
  - PX-475
  - PX-803
  - PX-820
  - PX-831
  - PX-846
  - PX-857
  - UC-101
  - UC-203
  - UC-253
  - UC-257
  - UC-260
  - UC-268
  - UC-279
  - UC-302
  - UC-310
  - UC-313
  - UC-346
  - UC-357
  - UC-368
  - UC-414
  - UC-420
  - UC-431
  - UC-475
  - UC-607
  - UC-836
  - UP-189
  - UP-200
  - UP-869
  - UP-880

- Intashield:

  - IS-200
  - IS-400
  - IX-100
  - IX-200
  - IX-400

- Quatech:

  - QSC-100
  - DSC-100
  - DSC-200/300
  - QSC-200/300
  - ESC-100D
  - ESC-100M
  - QSCLP-100
  - DSCLP-100
  - DSCLP-200/300
  - ESCLP-100

- Moxa Technologies:

  - Smartio CP-102E/PCIe
  - Smartio CP-102EL/PCIe
  - Smartio C104H/PCI
  - Smartio CP-104UL/PCI
  - Smartio CP-104JU/PCI
  - Smartio CP-104EL/PCIe
  - Smartio CP-104EL-A/PCIe
  - CP-112UL
  - Industio CP-114
  - Smartio CP-114EL/PCIe
  - Smartio CP-118EL-A/PCIe
  - C168H/PCI
  - C168U/PCI
  - CP-168EL/PCIe
  - Smartio CP-168EL-A/PCIe

- Exar:

  - XR17C/D152
  - XR17C154
  - XR17C158
  - XR17V258IV
  - XR17V352
  - XR17V354
  - XR17V358

- Advantech

  - PCI-1602 Rev A
  - 2-port PCI (PCI-1602 Rev B1/PCI-1603)

- Lava Computers:

  - Dual Serial
  - Quatro A
  - Quatro B
  - Quattro-PCI A
  - Quattro-PCI B
  - Octo A
  - Octo B

- Sunix SUN1888
- I-O DATA RSA-PCI2/R
- SIIG Cyber 4 PCI 16550
- SIIG Cyber 4S PCI 16C650 (20x family)
- SIIG Quartet Serial 850
- Kuroutoshikou SERIAL4P-LPPCI2
- Oxford Semiconductor OX16PCI954 UARTs
- SIIG Cyber:

  - 2S PCIe
  - Serial Dual PCI 16C850
  - 2SP1 PCIe

- Oxford Semiconductor:

  - OX16PCI954 UARTs
  - OX9160/OX16PCI954 UARTs (function 1)
  - OX16PCI952 UARTs
  - OX16PCI958 UARTs

- Perle:

  - Ultraport4 Express
  - Speed2 LE
  - Speed4 LE
  - Speed8 LE

- Oxford Semiconductor OXPCIe952:

  - 1S1P
  - UARTs
  - UARTs (function 1)

- Oxford Semiconductor OXPCIe954:

  - UARTs
  - UARTs (function 1)

- Oxford Semiconductor OXPCIe958:

  - UARTs
  - UARTs (function 1)

- VScom:

  - PCI-100L
  - PCI-200L
  - 200Li

- Titan:

  - PCI-800H
  - PCI-800H
  - PCI-200H

- Titan VScom:

  - PCI-800L
  - PCI-200HV2
  - PCIex-800H
  - PCIex-800H

- Avlab Technology PCI IO 2S
- Avlab Low Profile PCI 4 Serial
- Syba Tech Ltd PCI-4S2P-550-ECP
- Sunix SER5xxxx

  - 2-port serial
  - 4-port serial
  - 8-port serial

- Sunix MIO5xxxx (1284 Printer port):

  - 1-port serial
  - 2-port serial
  - 4-port serial

- Feasso PCI FPP-02 2S1P
- Sun 1040 PCI Quad Serial
- Decision Computer Inc PCCOM:

  - 4-port serial
  - 8-port serial

- PCCOM dual port RS232/422/485
- NetMos NM9815 Dual 1284 Printer port
- NetMos NM9835:

  - based 1-port serial
  - based 2-port serial
  - Dual UART and 1284 Printer port

- NetMos NM9845:

  - 6 Port UART
  - Quad UART and 1284 Printer port

- NetMos NM9865:

  - Dual UART
  - Triple UART
  - Quad UART
  - Single UART and 1284 Printer port
  - Dual UART and 1284 Printer port
  - Dual 1284 Printer port

- IC Book Labs:

  - Gunboat x4 Lite
  - Gunboat x4 Pro
  - Ironclad x8 Lite
  - Ironclad x8 Pro
  - Dreadnought x16 Pro
  - Dreadnought x16 Lite
  - Gunboat x2 Low Profile
  - Gunboat x4 Low Profile

[uark(4)](https://man.freebsd.org/cgi/man.cgi?query=uark&sektion=4&format=html) 驱动支持以下适配器：

- HL USB-RS232
- HugePine USB-UART
- KQ-U8A Data Cable
- Skymaster USB to RS232

[ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html) 驱动支持以下适配器：

- AnyData ADU-500A EV-DO modem
- AnyData ADU-E100A (no EV-DO mode support)
- Belkin F5U103
- Belkin F5U120
- e-Tek Labs Kwik232
- GoHubs GoCOM232
- Peracom single port serial adapter

[ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 驱动为 BWCT 控制台管理串行适配器提供支持。

[uchcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uchcom&sektion=4&format=html) 驱动支持以下 USB 转串行 UART 控制器：

- WinChipHead CH9102 (max 6Mbps)
- WinChipHead CH343 (max 6Mbps)
- WinChipHead CH341 (max 2Mbps)
- WinChipHead CH340 (max 2Mbps)

[ucycom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucycom&sektion=4&format=html) 驱动目前支持以下内置 Cypress USB 转 RS232 桥接芯片的设备：

- DeLorme Earthmate USB GPS receiver

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动支持以下 USB 转串行 UART 控制器：

- FTDI FT4232H
- FTDI FT232R
- FTDI FT230X
- FTDI FT2232H
- FTDI FT2232D
- FTDI FT2232C
- FTDI FT8U232BM
- FTDI FT8U232AM
- FTDI FT8U100AX

[umcs(4)](https://man.freebsd.org/cgi/man.cgi?query=umcs&sektion=4&format=html) 驱动已在以下适配器上进行过测试：

- ST Lab U-360 two-port serial USB adapter
- ST Lab U-400 four-port serial USB adapter

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动支持以下设备和适配器：

- ADLINK ND-6530 USB-Serial Adapter
- Alcatel One Touch 535/735 Phone
- Alcor AU9720 USB-RS232 Serial Adapter
- AlDiga AL-11U Modem
- Alltronix ACM003U00 Modem
- Anchor Serial adapter
- ATEN UC-232A
- ATEN UC-232B
- BAFO BF-800 and BF-810
- Belkin F5U257
- BenQ S81 Phone
- Corega CG-USBRS232R Serial Adapter
- Cressi Edy (Seiko) Diving Computer
- ELECOM UC-SGT Serial Adapter
- HAL Corporation Crossam2+USB IR commander
- Hama USB RS-232 Serial Adapter
- Hamlet exaggerate XURS232
- HP LD220 Point-Of-Sale (POS) Display
- IOGEAR UC-232A
- I/O DATA USB-RSAQ, USB-RSAQ2, USB-RSAQ3 and USB-RSAQ5
- iTegno WM1080A GSM/GFPRS Modem
- iTegno WM2080A CDMA Modem
- Leadtek 9531 GPS
- Micromax 610U Modem
- Microsoft Palm 700WX
- Mobile Action MA-620 Infrared Adapter
- Motorola Cables
- Nokia CA-42 Cable
- OTI DKU-5 cable
- Panasonic TY-TP50P6-S flat screen
- PLX CA-42 Phone Cable
- PLANEX USB-RS232 URS-03
- Prolific Generic USB-Serial Adapters
- Prolific Generic USB-Serial Adapters (HXN)
- Prolific Pharos USB-Serial Adapter
- Prolific USB-Serial Controller D
- RATOC REX-USB60
- Radio Shack USB Serial Cable
- Sagem USB-Serial Adapter
- Samsung I330 Phone Cradle
- Sandberg USB to Serial Link (model number 133-08)
- Sanwa KB-USB2 Multimeter cable
- Siemens/BenQ EF81, SX1, X65 and X75 Mobile Phones
- Sitecom USB-Serial Adapter
- SMART Technologies USB-Serial Adapter
- Sony QN3 Phone Cable
- Sony Ericsson Datapilot
- Sony Ericsson DCU-10 and DCU-11 (Susteen) USB Cables
- SOURCENEXT KeikaiDenwa 8 (with and without charger)
- Speed Dragon USB-Serial Cable
- Syntech CPT-8001C Barcode Scanner
- TDK UHA6400 and UPA9664 USB-PHS Adapters
- TRENDnet USB to Serial Converter (TU-S9)
- Tripp-Lite U209-000-R USB-Serial Adapter
- UIC HCR331 Magnetic Stripe Card Reader
- UIC MSR206 Magnetic Stripe Card Reader
- Willcom W-SIM DD PHS terminal.(WS002IN)
- YC-Cable USB-Serial Adapter
- Zeagle N2iTion3 Diving Computer

[uslcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&format=html) 驱动应支持以下设备：

- AC-Services CAN, CIS-IBUS, IBUS and OBD interfaces
- Aerocomm Radio
- AKTACOM ACE-1001 cable
- AMBER Wireless AMB2560
- Arkham DS-101 Adapter
- Argussoft ISP
- Arygon Technologies Mifare RFID Reader
- AVIT Research USB-TTL interface
- B&G H3000 Data Cable
- Balluff RFID reader
- Baltech card reader
- BEI USB VCP Sensor
- Burnside Telecom Desktop Mobile
- chip45.com Crumb128 module
- Clipsal 5000CT2, 5500PACA, 5500PCU, 560884, 5800PC, C5000CT2 and L51xx C-Bus Home Automation products
- Commander 2 EDGE(GSM) Modem
- Cygnal Fasttrax GPS and Debug adapter
- DataApex MultiCOM USB to RS232 converter
- Degree Controls USB adapter
- DekTec DTA Plus VHF/UHF Booster
- Dell DW700 GPS Receiver
- Digianswer ZigBee/802.15.4 MAC
- Dynastream ANT Development kits
- Elan USBcount50, USBscope50, USBpulse100 and USBwave12
- ELV USB-I2C interface
- EMS C1007 HF RFID controller
- Festo CPX-USB and CMSP interfaces
- Gemalto Prox-PU/CU contactless card reader
- Helicomm IP-Link 1220-DVM
- IMS USB-RS422 adapter
- Infinity GPS-MIC-1 Radio Monophone
- INSYS Modem
- IRZ SG-10 and MC35pu GSM/GPRS Modems
- Jablotron PC-60B
- Kamstrup M-Bus Master MultiPort 250D and Optical Eye/3 wire utility meter interfaces
- Kyocera GPS
- Link Instruments MS-019 and MS-028 Oscilloscope/Logic Analyzer/Pattern Generators
- Lipowsky Baby-JTAG, Baby-LIN and HARP-1
- MEI CashFlow SC and Series 2000 cash acceptors
- MJS USB-TOSLINK Adapter
- MobiData GPRS USB Modems
- MSD DashHawk
- Multiplex RC adapter
- Optris MSpro LT Thermometer
- Owen AC4 USB-RS485 converter
- Pirelli DP-L10 SIP phone
- PLX CA-42 Phone cable
- Pololu USB to Serial
- Procyon AVS Mind Machine
- Renesas RX-Stick for RX610
- Siemens MC60 Cable
- Silicon Laboratories generic CP2101/CP2102/CP2103/CP2104/CP2105 chips
- Software Bisque Paramount ME
- SPORTident BSM7-D USB
- Suunto Sports Instrument
- Syntech CipherLab USB Barcode Scanner
- T-Com TC 300 SIP phone
- Tams Master Easy Control
- Telegesis ETRX2USB
- Timewave HamLinkUSB
- Tracient RFID Reader
- Track Systems Traqmate
- Vaisala USB Instrument cable
- VStabi Controller
- WAGO 750-923 USB Service Cable
- WaveSense Jazz Blood Glucose Meter
- WIENER Plein & Baus CML Data Logger, RCM Remote, and PL512 and MPOD PSUs
- WMR RIGblaster Plug&Play and RIGtalk RT1
- Zephyr Bioharness

[uvscom(4)](https://man.freebsd.org/cgi/man.cgi?query=uvscom&sektion=4&format=html) 驱动支持以下适配器：

- DDI Pocket Air H" C@rd
- DDI Pocket Air H" C@rd 64
- NTT P-in
- NTT P-in m@ster

### 声音设备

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

部分板载 CS4610 芯片搭配 CS423x ISA 编解码器，而非 CS4297 AC97 编解码器。此类配置尚未由 [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持。

[snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动支持以下声卡：

- Creative SoundBlaster Live! (EMU10K1 Chipset)
- Creative SoundBlaster Audigy (EMU10K2 Chipset)
- Creative SoundBlaster Audigy 2 (EMU10K2 Chipset)
- Creative SoundBlaster Audigy 2 (EMU10K3 Chipset)

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动支持以下声卡：

- Creative Sound Blaster Live!（EMU10K1 芯片组）。PCM 和 MIDI 接口均可用。
- Creative Sound Blaster Audigy（CA0100 和 CA0101 芯片组）。PCM 和两个 MIDI 接口可用。
- Creative Sound Blaster Audigy 2 和 Creative Sound Blaster Audigy 4（CA0102 芯片组）。PCM 支持限于 48kHz/16 位立体声（不支持该芯片组的 192kHz/24 位部分）。
- Creative Sound Blaster Audigy 2 Value（CA0108 芯片组）。PCM 支持限于 48kHz/16 位立体声（不支持该芯片组的 192kHz/24 位部分）。此卡不支持 MIDI。

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动 **不** 支持以下声卡（尽管它们的名称与某些受支持的声卡相似）：

- Creative Sound Blaster Live! 24-Bit，FreeBSD 将其识别为 “`emu10k1x Soundblaster Live! 5.1`”。
- Creative Sound Blaster Audigy LS / ES，FreeBSD 将其识别为 “`CA0106-DAT Audigy LS`”。
- 所有其他带 -DAT 芯片组的 Creative 声卡。
- 所有 Creative X-Fi 系列声卡。

[snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动支持以下音频设备：

- M-Audio Audiophile 2496
- M-Audio Delta Dio 2496
- Terratec DMX 6fire

仅支持模拟回放。不支持这些声卡的录音及其他功能。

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

仅支持模拟回放。不支持这些声卡的录音及其他功能。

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

[snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- Forte Media FM801

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持 PCI 类 04h（多媒体）、子类 03h（HDA）音频控制器和与 Intel High Definition Audio 1.0 规范兼容的编解码器。

[snd_hdspe(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hdspe&sektion=4&format=html) 驱动支持以下音频设备：

- RME HDSPe AIO
- RME HDSPe RayDAT

默认情况下，每个 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 设备对应声卡上的一个物理端口。对于 ADAT 端口，支持 8 声道、4 声道和 2 声道格式。根据所选采样率和声道格式，并非所有 pcm 声道都能映射到 ADAT 声道，反之亦然。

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

[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

[snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html) 驱动支持以下音频设备：

- NeoMagic 256AV
- NeoMagic 256ZX

[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动支持以下声卡：

- ESS Solo-1 (ES1938 Chipset)
- ESS Solo-1E (ES1946 Chipset)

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

[snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html) 驱动为 USB 音频类设备和 USB MIDI 类设备提供支持。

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

支持多种 USB 外设；已知可工作的设备在本节中列出。由于大多数 USB 设备具有通用性，除部分例外，任何属于给定类别的设备都将获得支持，即使在此处未明确列出。

> **注意**：
>
> USB 蓝牙适配器参见 [蓝牙设备](https://www.freebsd.org/releases/14.4R/hardware.html#bluetooth)。USB 人机接口设备参见 [杂项](https://www.freebsd.org/releases/14.4R/hardware.html#misc)。USB 网络接口参见 [以太网接口](https://www.freebsd.org/releases/14.4R/hardware.html#ethernet) 或 [无线网络接口](https://www.freebsd.org/releases/14.4R/hardware.html#wlan)。USB 串行接口参见 [串行接口](https://www.freebsd.org/releases/14.4R/hardware.html#serial)。

[atp(4)](https://man.freebsd.org/cgi/man.cgi?query=atp&sektion=4&format=html) 驱动为以下产品 ID 提供支持：

- PowerBooks, iBooks (IDs: 0x020e, 0x020f, 0x0210, 0x0214, 0x0215, 0x0216)
- Core Duo MacBook & MacBook Pro (IDs: 0x0217, 0x0218, 0x0219)
- Core2 Duo MacBook & MacBook Pro (IDs: 0x021a, 0x021b, 0x021c)
- Core2 Duo MacBook3,1 (IDs: 0x0229, 0x022a, 0x022b)
- 12 inch PowerBook and iBook (IDs: 0x030a, 0x030b)
- 15 inch PowerBook (IDs: 0x020e, 0x020f, 0x0215)
- 17 inch PowerBook (ID: 0x020d)
- Almost all recent Macbook-Pros and Airs (IDs: 0x0223, 0x0223, 0x0224, 0x0224, 0x0225, 0x0225, 0x0230, 0x0230, 0x0231, 0x0231, 0x0232, 0x0232, 0x0236, 0x0236, 0x0237, 0x0237, 0x0238, 0x0238, 0x023f, 0x023f, 0x0240, 0x0241, 0x0242, 0x0243, 0x0244, 0x0245, 0x0246, 0x0247, 0x0249, 0x024a, 0x024b, 0x024c, 0x024d, 0x024e, 0x0252, 0x0252, 0x0253, 0x0253, 0x0254, 0x0254, 0x0259, 0x025a, 0x025b, 0x0262, 0x0262, 0x0263, 0x0264, 0x0290, 0x0291, 0x0292)

要查明触摸板的产品 ID，可在 **lshal(1)** 的输出中搜索 'Trackpad'，并查找属性 **usb_device.product_id**。

[atopcase(4)](https://man.freebsd.org/cgi/man.cgi?query=atopcase&sektion=4&format=html) 驱动支持 2015-2018 年生产的以下 MacBook：

- Macbook8,1
- Macbook9,1
- Macbook10,1
- MacbookPro11,4
- MacbookPro12,1
- MacbookPro13,1
- MacbookPro13,2
- MacbookPro13,3
- MacbookPro14,1
- MacbookPro14,2
- MacbookPro14,3

[abtn(4)](https://man.freebsd.org/cgi/man.cgi?query=abtn&sektion=4&format=html) 驱动支持以下设备的扩展键盘按键（特殊 F 键）：

- Apple iBook Keyboard
- Apple PowerBook Keyboard

[akbd(4)](https://man.freebsd.org/cgi/man.cgi?query=akbd&sektion=4&format=html) 驱动支持的设备包括：

- Apple Extended Keyboard
- Apple Keyboard II
- Apple iBook Keyboard
- Apple PowerBook Keyboard

[ams(4)](https://man.freebsd.org/cgi/man.cgi?query=ams&sektion=4&format=html) 驱动支持的设备包括：

- Apple Mouse
- ADB Extended Mouse
- MacAlly 2-Button Mouse
- Apple iBook Trackpad
- Apple PowerBook Trackpad

[dwcotg(4)](https://man.freebsd.org/cgi/man.cgi?query=dwcotg&sektion=4&format=html) 驱动支持许多嵌入式设备中常见的 Synopsys DesignWare USB 控制器。

[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动支持实现 Enhanced Host Controller Interface 标准的 USB 2.0 控制器。

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有兼容 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3

[ugold(4)](https://man.freebsd.org/cgi/man.cgi?query=ugold&sektion=4&format=html) 驱动支持以下设备：

- RDing TEMPer1V1.2

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有兼容 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

[uipaq(4)](https://man.freebsd.org/cgi/man.cgi?query=uipaq&sektion=4&format=html) 驱动支持以下 iPAQ 设备：

- ASUS P535 PDA
- Casio BE300 PDA
- Compaq IPaq PocketPC
- HP Jornada 568
- HP iPAQ 22xx/Jornada 548
- HTC PPC6700 Modem
- HTC Smart Phone
- HTC Winmobile
- Sharp W-ZERO3 ES Spart Phone
- Most Windows CE based phones

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持以下 USB 大容量存储设备：

- USB thumb drives
- USB hard disk drives
- USB floppy drives

**umass** 驱动会尽力避免驱动器出现问题，但并非所有问题都能自动处理，因此可能需要 quirk。有关这些驱动器的 quirk，请参阅 [usb_quirk(4)](https://man.freebsd.org/cgi/man.cgi?query=usb_quirk&sektion=4&format=html) 的 *USB Mass Sotrage quirks* 一节。[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 的 **add_dev_quirk_vplh** 和 **add_quirk** 命令可动态管理这些 quirk。可按 [usb_quirk(4)](https://man.freebsd.org/cgi/man.cgi?query=usb_quirk&sektion=4&format=html) 中的说明，通过可调参数指定 quirk。

[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持以下设备：

- Diamond MultiMedia Rio 500
- Diamond MultiMedia Rio 600
- Diamond MultiMedia Rio 800

[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动支持的设备包括：

- 3Com 5605
- Curitel PC5740 Wireless Modem
- Kyocera AH-K3001V Mobile Phone(WILLCOM)
- Kyocera WX320K Mobile Phone(WILLCOM)
- Metricom Ricochet GS USB wireless modem
- Sierra MC5720 Wireless Modem
- Yamaha Broadband Wireless Router RTW65b
- ELSA MicroLink 56k USB modem
- Sony Ericsson W810i phone
- Sonim XP5300 Force

[rtsx(4)](https://man.freebsd.org/cgi/man.cgi?query=rtsx&sektion=4&format=html) 驱动支持以下 Realtek SD 卡读卡器：

- RTS5209
- RTS5227
- RTS5229
- RTS522A
- RTS525A
- RTS5260
- RTL8411B
- RTS5249 (unverified)
- RTL8402 (unverified)
- RTL8411 (unverified)

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转换线缆提供支持，包括以下：

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB-to-parallel printer adapter
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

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

[xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) 驱动支持 `XHCI` 兼容控制器，具有 PCI 类 12（串行总线）、子类 3（USB）和编程接口 48（XHCI）。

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

[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动支持 FireWire Serial Bus Protocol 2（SBP-2）存储设备。

### 蓝牙设备

[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动支持所有符合蓝牙规范 v1.1 的蓝牙 USB 设备，包括：

- 3Com 3CREB96
- AIPTEK BR0R02
- EPoX BT-DG02
- Mitsumi Bluetooth USB adapter
- MSI MS-6967
- TDK Bluetooth USB adapter
- Broadcom Bluetooth USB adapter

### 加密加速器

[aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html) 驱动支持 x86 处理器的 AES 和 SHA 功能。

[armv8crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=armv8crypto&sektion=4&format=html) 驱动支持实现 ARMv8 加密扩展的处理器中的 AES、SHA-1、SHA-2 和有限域算术引擎。

**ccp** 驱动支持 AMD Ryzen 设备中的 AMD 平台安全处理器（PSP）加密协处理器。

[ccr(4)](https://man.freebsd.org/cgi/man.cgi?query=ccr&sektion=4&format=html) 驱动支持基于 T6 ASIC 的适配器上集成的加密加速引擎：

- Chelsio T6225-CR
- Chelsio T6225-SO-CR
- Chelsio T62100-LP-CR
- Chelsio T62100-SO-CR
- Chelsio T62100-CR

[glxsb(4)](https://man.freebsd.org/cgi/man.cgi?query=glxsb&sektion=4&format=html) 驱动支持 AMD Geode LX 设备中的安全模块。

[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动支持包含 Hifn 7751、7951、7811、7955 和 7956 芯片组的各类卡，例如：

Invertex AEON

> 已停产。分为 128KB SRAM 型号和 2MB DRAM 型号。

Hifn 7751

> 配备 512KB SRAM 的参考板。

PowerCrypt

> 配备 512KB SRAM。

XL-Crypt

> 唯一基于 7811 的板卡（速度比 7751 快，并带有随机数发生器）。

NetSec 7751

> 支持最多 IPsec 会话，配备 1MB SRAM。

Soekris Engineering vpn1201 和 vpn1211

> 参见 `http://www.soekris.com/`。内含 7951，支持对称和随机数运算。

Soekris Engineering vpn1401 和 vpn1411

> 参见 `http://www.soekris.com/`。内含 7955，支持对称和随机数运算。

[padlock(4)](https://man.freebsd.org/cgi/man.cgi?query=padlock&sektion=4&format=html) 驱动支持 Via Technologies C7、C3 和 Eden 设备中的 AES/RNG/RSA/SHA-1 和 SHA-2 引擎。

[qat(4)](https://man.freebsd.org/cgi/man.cgi?query=qat&sektion=4&format=html) 驱动支持以下 Intel QuickAssist 技术引擎：

- Intel C62x Chipset
- Intel Atom C3000 processor product family
- Intel QuickAssist Adapter 8960/Intel QuickAssist Adapter 8970 (formerly known as “Lewis Hill”)
- Intel Communications Chipset 8925 to 8955 Series
- Intel Atom P5300 processor product family
- Intel QAT 4xxx Series

[qat_c2xxx(4)](https://man.freebsd.org/cgi/man.cgi?query=qat_c2xxx&sektion=4&format=html) 驱动支持 Atom C2000 设备中的 Intel QuickAssist 技术引擎。

[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动支持以下 SafeXcel 芯片：

	SafeNet 1141    原始芯片组。
	支持 DES、Triple-DES、AES、MD5 和 SHA-1
	对称加密运算、RNG、公钥运算以及完整的 IPsec
	包处理。
	SafeNet 1741    1141 的更快版本。

[safexcel(4)](https://man.freebsd.org/cgi/man.cgi?query=safexcel&sektion=4&format=html) 驱动支持某些 Marvell 片上系统中的 Inside Secure EIP-97 设备的加密加速功能。

### 杂项

键盘包括：

- HID 键盘（[hkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=hkbd&sektion=4&format=html) 驱动），通过 USB、I2C 或 Apple SPI 连接
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）
- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- ADB 键盘（[akbd(4)](https://man.freebsd.org/cgi/man.cgi?query=akbd&sektion=4&format=html) 驱动）
- AT 风格键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- Hyper-V 键盘（**hv_kbd** 驱动）

定点设备包括：

- HID 鼠标（[hms(4)](https://man.freebsd.org/cgi/man.cgi?query=hms&sektion=4&format=html) 驱动）和触摸设备（[hmt(4)](https://man.freebsd.org/cgi/man.cgi?query=hmt&sektion=4&format=html) 驱动），通过 USB、I2C、Hyper-V 或 Apple SPI 连接
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）和触摸设备（[wmt(4)](https://man.freebsd.org/cgi/man.cgi?query=wmt&sektion=4&format=html) 驱动）
- Apple 笔记本触摸板（[wsp(4)](https://man.freebsd.org/cgi/man.cgi?query=wsp&sektion=4&format=html) 或 [apt(4)](https://man.freebsd.org/cgi/man.cgi?query=apt&sektion=4&format=html) 驱动）
- Elantech I2C 触摸板（[ietp(4)](https://man.freebsd.org/cgi/man.cgi?query=ietp&sektion=4&format=html) 驱动）
- Chromebook Cypress APA I2C 触摸板（[cyapa(4)](https://man.freebsd.org/cgi/man.cgi?query=cyapa&sektion=4&format=html) 驱动）
- PS/2 鼠标及兼容设备，包括许多笔记本定点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- ADB 鼠标和触摸设备（[ams(4)](https://man.freebsd.org/cgi/man.cgi?query=ams&sektion=4&format=html) 驱动）
- 串口鼠标及兼容设备

> **注意**：
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 中有更多关于在 FreeBSD 控制台使用传统定点设备的信息。

[hgame(4)](https://man.freebsd.org/cgi/man.cgi?query=hgame&sektion=4&format=html) 驱动支持 HID 游戏手柄、操纵杆和控制器，例如：

- 8bitdo USB Wireless Adapter 2

[amd64, i386] 软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

[amd64, i386] VGA 兼容显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**：
>
> 关于特定显卡以及与 Xorg 兼容性的信息，可在 [http://www.x.org/](http://www.x.org/) 查阅。

[amd64, i386] “PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

[ads111x(4)](https://man.freebsd.org/cgi/man.cgi?query=ads111x&sektion=4&format=html) 驱动为以下设备提供支持：

	ADS1013     ADS1113
	ADS1014     ADS1114
	ADS1015     ADS1115

[amdsbwd(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsbwd&sektion=4&format=html) 驱动支持以下芯片组：

- AMD SB600/7x0/8x0/9x0 southbridges
- AMD Axx/Hudson/Bolton FCHs
- AMD FCHs integrated into Family 15h Models 60h-6Fh, 70h-7Fh Processors
- AMD FCHs integrated into Family 16h Models 00h-0Fh, 30h-3Fh Processors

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

	DHT11       DHT12
	DHT21       DHT22
	AM3201      AM3202

受支持的设备彼此相似，主要在精度和分辨率上有所差异。这些设备需要单线进行数据通信，使用与 Maxim 的 1-wire(tm) 不兼容的自定义协议。AM320x 设备也支持连接到 i2c 总线，但该驱动仅支持单线连接方式。

[ig4(4)](https://man.freebsd.org/cgi/man.cgi?query=ig4&sektion=4&format=html) 驱动支持基于 Synopsys DesignWare IP 的 I2C 控制器，这些控制器可见于从第四代起的 Intel Core(TM) 处理器、Intel Bay Trail、Apollo Lake SoC 系列以及部分 AMD 系统。

[intpm(4)](https://man.freebsd.org/cgi/man.cgi?query=intpm&sektion=4&format=html) 驱动支持以下芯片组：

- Intel 82371AB/82443MX
- ATI IXP400
- AMD SB600/7x0/8x0/9x0 southbridges
- AMD Axx/Hudson/Bolton FCHs
- AMD FCH integrated into Family 15h Models 60h-6Fh, 70h-7Fh Processors
- AMD FCH integrated into Family 16h Models 00h-0Fh, 30h-3Fh Processors

[mx25l(4)](https://man.freebsd.org/cgi/man.cgi?query=mx25l&sektion=4&format=html) 驱动支持以下 SPI 闪存设备：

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
- N25Q64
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

当前版本的 [netfpga10g_nf10bmac(4)](https://man.freebsd.org/cgi/man.cgi?query=netfpga10g_nf10bmac&sektion=4&format=html) 驱动与 NetFPGA-10G Embedded CPU Ethernet Core version 1.00a 的一个 PIO 模式接口配合工作。

[ntb_hw_plx(4)](https://man.freebsd.org/cgi/man.cgi?query=ntb_hw_plx&sektion=4&format=html) 驱动支持以下 PLX/Avago/Broadcom 芯片：

- PEX 8713
- PEX 8717
- PEX 8725
- PEX 8733
- PEX 8749

，但也可能与其他兼容芯片配合工作。

以下温度传感器由 [ow_temp(4)](https://man.freebsd.org/cgi/man.cgi?query=ow_temp&sektion=4&format=html) 驱动支持：

DS1820

> 1-Wire 数字温度计

DS18S20

> 高精度 1-Wire 数字温度计

DS18B20

> 可编程分辨率 1-Wire 数字温度计

DS1822

> 经济型 1-Wire 数字温度计

DS1825

> 带 4-bit ID 的可编程分辨率 1-Wire 数字温度计

MAX31820

> 1-Wire、寄生电源、环境温度传感器

该驱动支持 Family 代码 0x10、0x22、0x28 和 0x3b。

[superio(4)](https://man.freebsd.org/cgi/man.cgi?query=superio&sektion=4&format=html) 驱动支持由 Nuvoton（前称 Winbond）和 ITE 生产的众多 Super I/O 控制器，即：

- Fintek F81803
- Fintek F81865
- Nuvoton NCT5104D/NCT6102D/NCT6106D rev. A and B+
- Nuvoton NCT5585D
- Nuvoton NCT6116D
- Nuvoton NCT6775
- Nuvoton NCT6776
- Nuvoton NCT6779
- Nuvoton NCT6791
- Nuvoton NCT6792
- Nuvoton NCT6793
- Nuvoton NCT6795
- Nuvoton NCT6796D-E
- Winbond 83627HF/F/HG/G/S/THF/EHF/DHG/UHG/DHG-P
- Winbond 83637HF
- Winbond 83667HG/HG-B
- Winbond 83687THF
- Winbond 83697HF/UG

[udl(4)](https://man.freebsd.org/cgi/man.cgi?query=udl&sektion=4&format=html) 驱动支持基于 DisplayLink DL-120 / DL-160 图形芯片的 USB 显示设备，包括：

Century Corp. Japan Plus One LCD-8000U

Century Corp. Japan Plus One LCD-4300U

DisplayLink USB to DVI

ForwardVideo EasyCAP008 USB to DVI

HP USB 2.0 Docking Station (FQ834)

HP USB Graphics Adapter (NL571)

IOGEAR USB 2.0 External DVI (GUC2020)

Koenig CMP-USBVGA10 and CMP-USBVGA11

Lenovo 45K5296 USB to DVI

Lenovo ThinkVision LT1421

Lilliput UM-70

Nanovision MiMo UM-710 and UM-740

Rextron VCUD60 USB to DVI

Samsung LD220

StarTech CONV-USB2DVI

Sunweit USB to DVI

Unitek Y-2240 USB to DVI

VideoHome NBdock1920

i-tec USB 2.0 Docking Station (USBDVIDOCK)
