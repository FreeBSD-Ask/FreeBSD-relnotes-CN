# FreeBSD 10.0-RELEASE 发行说明（2014 年 1 月 20 日）

原文链接：[FreeBSD 10.0-RELEASE Release Notes](https://www.freebsd.org/releases/10.0R/relnotes/)

## 摘要

FreeBSD 10.0-RELEASE 的发行说明汇总了 10.0-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重要变更。文中还简要说明了升级相关事项。

## 目录

- [引言](#引言)
- [新特性](#新特性)
- [从旧版 FreeBSD 升级](#从旧版-freebsd-升级)

## 引言

本文档包含 FreeBSD 10.0-RELEASE 的发行说明。它介绍 FreeBSD 最近新增、修改或删除的功能，也提供了一些关于从先前版本升级的说明。

最新版本的发行说明可在线查阅：[《FreeBSD 10.0-RELEASE 发行说明》](https://www.freebsd.org/releases/10.0R/relnotes)。

本发行版即 FreeBSD 10.0-RELEASE，可在 <http://www.FreeBSD.org/releases/> 或其任何镜像站点找到。关于获取此版本（或其他版本）FreeBSD 发行版的更多信息，请参阅 [《FreeBSD 手册》](https://docs.freebsd.org/en/books/handbook/)中的[《获取 FreeBSD》附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录发行周期后期或发行之后才发现的“最新消息”，通常包括已知缺陷、安全公告和文档更正。FreeBSD 10.0-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

## 新特性

本节介绍自 9.2-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。

典型的发行说明条目会记录 9.2-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新增命令或选项、重要缺陷修复，或贡献软件升级；也可能列出重要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项变更；本文档主要关注安全公告、用户可见的变更和重要的架构改进。

## 安全公告

以下安全公告中描述的问题已修复。更多信息请参阅 [FreeBSD 安全信息](http://security.FreeBSD.org/)中提供的各份公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-13:14.openssh](http://www.freebsd.org/security/advisories/FreeBSD-SA-13:14.openssh.asc) | 2013 年 11 月 19 日 | OpenSSH AES-GCM 内存破坏漏洞 |
| [SA-14:01.bsnmpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:01.bsnmpd.asc) | 2014 年 1 月 14 日 | bsnmpd 远程拒绝服务漏洞 |
| [SA-14:02.ntpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:02.ntpd.asc) | 2014 年 1 月 14 日 | ntpd 分布式反射拒绝服务漏洞 |
| [SA-14:03.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:03.openssl.asc) | 2014 年 1 月 14 日 | OpenSSL 多个漏洞 |
| [SA-14:04.bind](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:04.bind.asc) | 2014 年 1 月 14 日 | BIND 远程拒绝服务漏洞 |

## 内核变更

Capsicum 已默认在内核中启用，可对若干在“capabilities 模式”下运行的程序进行沙箱化。

[amd64,i386] 新增了 **drm2(4)** Radeon GPU 驱动，该驱动适用于最高至 Radeon HD 6000 的 GPU，并部分支持 Radeon HD 7000 系列。此驱动移植自 Linux 3.8。[(r254885)](http://svn.freebsd.org/viewvc/base?view=revision&revision=254885)

非映射 VMIO 缓冲区的使用，消除了在创建和复用缓冲区时为映射执行 TLB shootdown 的需要，大大减少了大型 SMP 机器上 shootdown 的 IPI 数量，并在 I/O 密集型工作负载中最多减少 25%–30% 的系统时间。[(r248508)](http://svn.freebsd.org/viewvc/base?view=revision&revision=248508)

[amd64] FreeBSD 内核可寻址的最大内存量已从 1 TB 提升至 4 TB。[(r254466)](http://svn.freebsd.org/viewvc/base?view=revision&revision=254466)

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 内核调试器现在具备输出捕获功能。[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的输入和输出现在可捕获到内存缓冲区，以便日后用 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 或文本转储进行检查。新增的 `capture` 命令控制此功能。

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试器现在支持简单的脚本功能，可支持一组由若干 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 命令组成的命名脚本。这些命令可在 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 内管理，也可使用新增的 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 工具管理。更多细节见 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 手册页。

[amd64,i386] 新增对 Intel 片上 Bull Mountain 随机数生成器的支持，该生成器见于 IvyBridge 及据称更晚的 CPU，可通过 RDRAND 指令访问。[(r240135)](http://svn.freebsd.org/viewvc/base?view=revision&revision=240135)

## 虚拟化支持

[amd64] FreeBSD 附带了 BSD 虚拟机监控程序 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html)。[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 需要支持 VT-x 和扩展页表（EPT）的 Intel CPU。这些特性存在于所有 Nehalem 及之后的型号（例如 Nehalem 及更新），但低端 Atom CPU 没有。[(r245652)](http://svn.freebsd.org/viewvc/base?view=revision&revision=245652)

新增了 [virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) 支持。[virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) 是为 Linux KVM 开发的半虚拟化接口的名称，后来被其他虚拟机监控程序采用（Xen 是显著的例外）。这项工作引入了 BSD 许可的干净室实现，包括磁盘 I/O（[virtio_blk(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_blk&sektion=4&format=html) 和 [virtio_scsi(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_scsi&sektion=4&format=html)）、网络 I/O（[vtnet(4)](https://man.freebsd.org/cgi/man.cgi?query=vtnet&sektion=4&format=html)）、内存气球（[virtio_balloon(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_balloon&sektion=4&format=html)）和 PCI 的 virtio 内核驱动。已在 Qemu/KVM、VirtualBox 和 [bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 上测试。[(r227652)](http://svn.freebsd.org/viewvc/base?view=revision&revision=227652)

[amd64,i386] 支持 Microsoft Hyper-V 的半虚拟化驱动已导入，并成为 amd64 GENERIC 内核的一部分。对于 i386，这些驱动不属于 GENERIC，因此必须将以下各行添加到 **/boot/loader.conf** 以加载它们：[(r255524)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255524)

```ini
hv_ata_pci_disengage_load="YES"
hv_netsvc_load="YES"
hv_utils_load="YES"
hv_vmbus_load="YES"
```

或者，可将 `device hyperv` 添加到内核配置，然后重新编译内核，从而将 Hyper-V 驱动加入 i386 内核。有关在 FreeBSD 下设置 Hyper-V 支持的完整说明，请参阅 [FreeBSD 与 Microsoft Windows Server Hyper-V 支持](http://wiki.freebsd.org/HyperV)。

新增 [vmx(4)](https://man.freebsd.org/cgi/man.cgi?query=vmx&sektion=4&format=html) 驱动。[vmx(4)](https://man.freebsd.org/cgi/man.cgi?query=vmx&sektion=4&format=html) 是从 OpenBSD 移植的 VMware VMXNET3 以太网驱动。[(r254738)](http://svn.freebsd.org/viewvc/base?view=revision&revision=254738)

[amd64,i386] Xen PVHVM 虚拟化现已成为 GENERIC 内核的一部分。[(r255744)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255744)

## ARM 支持

新增 Raspberry PI 支持。请参阅这些[设置说明](http://kernelnomicon.org/?p=164)和这份[快速入门指南](http://www.raspberrypi.org/quick-start-guide)。[(r239922)](http://svn.freebsd.org/viewvc/base?view=revision&revision=239922)

ARM 上的默认 ABI 现在是 ARM EABI。这带来了若干改进，并为今后支持 VFP 和 Thumb-2 奠定了基础。[(r253396)](http://svn.freebsd.org/viewvc/base?view=revision&revision=253396)

ARM 支持已大大改进，包括支持 ARMv6 和 ARMv7、SMP 以及线程局部存储（TLS）。此外还新增对一些较新 SoC（如 MV78x60 和 OMAP4）的支持。更多细节见[公告](http://lists.freebsd.org/pipermail/freebsd-arm/2012-August/003757.html)。[(r239268)](http://svn.freebsd.org/viewvc/base?view=revision&revision=239268)

ARM 上新增了超级页支持。超级页支持通过让 TLB 转换动态覆盖大块物理内存区域，提供更好的性能和可伸缩性。所有基于 ARMv6 和 ARMv7 的平台都能利用此特性。更多细节见 [ARM 超级页状态](https://wiki.freebsd.org/ARMSuperpages)页面。[(r254918)](http://svn.freebsd.org/viewvc/base?view=revision&revision=254918)

## 硬件支持

## 多媒体支持

新增对 USB 音频参考设计 2.0 版的支持。新设备应支持更高的带宽、更高的采样频率和更宽的动态范围。[(r240609)](http://svn.freebsd.org/viewvc/base?view=revision&revision=240609)

## 网络接口支持

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动的固件已更新至 1.4.55。[(r236212)](http://svn.freebsd.org/viewvc/base?view=revision&revision=236212)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已大修，修复了若干问题。此驱动现在支持 Wake On LAN（WOL）。

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动已大修，修复了若干长期存在的问题。它现在也能在所有架构上工作。

[amd64,i386] [wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动已更新，加入若干稳定性修复。

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，支持基于 Chelsio Terminator 5（T5）ASIC 的 40G/10G 以太网网卡。[(r248925)](http://svn.freebsd.org/viewvc/base?view=revision&revision=248925)

新增 iw_cxgbe 驱动。这是面向 Chelsio T4 和 T5 网卡的实验性 iWARP/RDMA 驱动（仅内核 verbs）。[(r256694)](http://svn.freebsd.org/viewvc/base?view=revision&revision=256694)

Open Fabrics Enterprise Distribution（OFED）及 OFED Infiniband 核心已更新至与 Linux 3.7 版相同的版本。[(r255932)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255932)

Mellanox Infiniband 驱动已更新至适用于 ConnectX3 网卡的 2.30.3200 版固件。新增对 ConnectX3 VPI 网卡的支持，其每个端口可用作 56 GB/s 的 Infiniband 或 40 GB/s 的以太网。新增对动态加载 Infiniband 核心（ibcore）和基于 Infiniband 的 IP（ipoib）内核模块的支持。[(r255932)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255932)

新增 [netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html)。[netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html) 是一个高性能、直达硬件的数据包 I/O 框架，为用户空间应用提供低延迟和高 PPS 速率，同时绕过任何内核侧的数据包处理。借助 [netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html)，以最小的数据包尺寸完全占满一个 10 Gbps 网络接口轻而易举。更多信息请参阅：[Netmap 项目](http://info.iet.unipi.it/~luigi/netmap/)。[(r227614)](http://svn.freebsd.org/viewvc/base?view=revision&revision=227614)

## 网络协议

[carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 已重写，从 quagga/zebra 等路由守护进程的角度看，地址处理更为合理。它还带来对子网上单一冗余地址（carpdev）的支持、用 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 切换状态、更好的锁定，以及使用现代内核接口来分配组播成员关系。通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 配置 CARP 协议的方式有所改变，提交给 [devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 的 CARP 事件格式亦然。更多信息请参阅 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html)。[carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 的 arpbalance 特性目前已不再受支持。[(r228571)](http://svn.freebsd.org/viewvc/base?view=revision&revision=228571)

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 防火墙现在支持细粒度锁定，并在多 CPU 机器上有更好的利用率，性能因此显著提升。[(r240233)](http://svn.freebsd.org/viewvc/base?view=revision&revision=240233)

引入了对最多 65536 个路由表的支持。[(r250700)](http://svn.freebsd.org/viewvc/base?view=revision&revision=250700)

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 新增了在 IP 头中设置/匹配区分服务代码点（DSCP）的支持。[(r248552)](http://svn.freebsd.org/viewvc/base?view=revision&revision=248552)

## 磁盘与存储

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动现在支持大于 2 TB 的卷。

[hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动已更新至 Highpoint 的 1.2 版。

新增 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html)，提供 NVM Express 支持。NVM Express 是基于 PCI Express（PCIe）的固态硬盘（SSD）的优化寄存器接口、命令集和特性集。更多信息请参阅 [nvmexpress.org](http://www.nvmexpress.org/)。[(r240616)](http://svn.freebsd.org/viewvc/base?view=revision&revision=240616)

## 文件系统

新增基于内核的 iSCSI 目标和发起端。[(r255570)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255570)

UFS 文件系统现在可以在以读写方式挂载时用 [growfs(8)](https://man.freebsd.org/cgi/man.cgi?query=growfs&sektion=8&format=html) 扩容。这对虚拟机尤其有用，可在不中断服务的情况下增加硬盘空间。[(r243246)](http://svn.freebsd.org/viewvc/base?view=revision&revision=243246)

最先进的 FUSE 实现现已成为基本系统的一部分，可使用几乎所有 fusefs 文件系统。[(r241519)](http://svn.freebsd.org/viewvc/base?view=revision&revision=241519)

## ZFS

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 现在支持在根文件系统上安装 ZFS。它包含一个单一配置菜单，让你选择所有必需细节，包括使用哪些驱动器、使用何种 ZFS RAID 级别（会考虑所选驱动器数量）、GPT 或 MBR、GELI 加密、强制 4K 扇区、池名称等。[(r256361)](http://svn.freebsd.org/viewvc/base?view=revision&revision=256361)

ZFS 新增对 L2ARC 压缩的支持。[(r252140)](http://svn.freebsd.org/viewvc/base?view=revision&revision=252140)

Illumos 的 zio nop-write 改进已导入 FreeBSD。为减少 I/O，nop-write 在新数据的（加密安全）校验和与现有数据的校验和匹配时跳过覆盖写入。若正在使用快照，它还能节省空间。此改进仅在启用了压缩、禁用了去重且使用 sha256 校验和的数据集上有效。ZFS 现在会将传入写入的校验和与磁盘上现有数据的校验和进行比较，对于未发生变化的数据避免发出任何写 I/O。这将减少 I/O 和空间占用，因为如果旧块被快照引用，即使两个副本包含相同数据，两份块也会都被保留。[(r243524)](http://svn.freebsd.org/viewvc/base?view=revision&revision=243524)

## 用户空间变更

在 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 是默认系统编译器的平台（如 i386、amd64、arm），不再默认构建 GCC 和 GNU libstdc++。这些平台改用 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 和来自 LLVM 的 libc++。在 pc98 以及所有 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 不是默认系统编译器的其他平台上，仍默认构建并使用 GCC 4.2.1 和 libstdc++。[(r255321)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255321)

[clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 和 llvm 已更新至 3.3 发行版。请参阅 [Clang 3.3 发行说明](http://llvm.org/releases/3.3/tools/clang/docs/ReleaseNotes.html)。[(r251662)](http://svn.freebsd.org/viewvc/base?view=revision&revision=251662)

BIND 已从基本系统中移除。由 NLnet Labs 维护的 [unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 已被导入，以支持带有 DNSSEC 的本地 DNS 解析功能。请注意，它并不是 BIND 的替代品，BIND 的最新版本仍可从 Ports 合集获取。随着此变更，nslookup 和 dig 不再是基本系统的一部分。用户应改用 [host(1)](https://man.freebsd.org/cgi/man.cgi?query=host&sektion=1&format=html) 和 [drill(1)](https://man.freebsd.org/cgi/man.cgi?query=drill&sektion=1&format=html)。另外，可以通过安装 `dns/bind-tools` Port 获取 nslookup 和 dig。[(r255949)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255949)

sysinstall 已从基本系统中移除。sysinstall 使用的辅助库和工具如 libdisk、libftpio 和 sade 也已被移除。sysinstall 已由 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 和 [bsdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdconfig&sektion=8&format=html) 取代。[(r225937)](http://svn.freebsd.org/viewvc/base?view=revision&revision=225937)

新增 [freebsd-version(1)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-version&sektion=1&format=html)。此工具尽力确定已安装内核和用户空间的版本与补丁级别。[(r256106)](http://svn.freebsd.org/viewvc/base?view=revision&revision=256106)

GNU patch 已从基本系统中移除，并由 BSD 许可的 [patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 程序取代。[(r255191)](http://svn.freebsd.org/viewvc/base?view=revision&revision=255191)

GNU sort 已从基本系统中移除，并由 BSD 许可的 [sort(1)](https://man.freebsd.org/cgi/man.cgi?query=sort&sektion=1&format=html) 程序取代。[(r241511)](http://svn.freebsd.org/viewvc/base?view=revision&revision=241511)

Berkeley yacc（byacc）已从 [invisible island](http://invisible-island.net/byacc/) 导入。这为 [yacc(1)](https://man.freebsd.org/cgi/man.cgi?query=yacc&sektion=1&format=html) 带来了 bison 兼容性，同时保留与旧版 [yacc(1)](https://man.freebsd.org/cgi/man.cgi?query=yacc&sektion=1&format=html) 的完全向后兼容。[(r235723)](http://svn.freebsd.org/viewvc/base?view=revision&revision=235723)

[lex(1)](https://man.freebsd.org/cgi/man.cgi?query=lex&sektion=1&format=html) 已由 flex 2.5.37 取代。[(r250881)](http://svn.freebsd.org/viewvc/base?view=revision&revision=250881)

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 已由来自 NetBSD 的“可移植”BSD make 工具（bmake）取代。[(r250699)](http://svn.freebsd.org/viewvc/base?view=revision&revision=250699)

支持最长 32 个字符的用户名。[(r243023)](http://svn.freebsd.org/viewvc/base?view=revision&revision=243023)

[adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 工具现在支持 `-M` 选项，用于设置新用户主目录的权限模式。

基于 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 的 BSD 许可版 [ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 和 [ranlib(1)](https://man.freebsd.org/cgi/man.cgi?query=ranlib&sektion=1&format=html) 已取代这些工具的 GNU Binutils 版本。

BSD 许可版的 [bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 和 [dc(1)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=1&format=html) 已取代其 GNU 对应版本。

[chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html) 现在支持用于详细输出的 `-v` 标志和用于忽略错误的 `-f` 标志，其语义与（例如）[chmod(1)](https://man.freebsd.org/cgi/man.cgi?query=chmod&sektion=1&format=html) 相同。

为与其他实现兼容，[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在支持 `-a` 标志，等同于指定 `-RrP` 标志。

基于 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 的 BSD 许可版 [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 已取代 GNU cpio。请注意，GNU cpio 仍以 `gcpio` 的形式安装。

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 程序现在支持 `-u name`，它会通过从环境中移除给定变量 *name* 来完全取消设置，而不是仅仅将其设为空值。

新增 [fdopendir(3)](https://man.freebsd.org/cgi/man.cgi?query=fdopendir&sektion=3&format=html) 库函数。

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 库现在支持 HTTP 1.1 If-Modified-Since 行为。[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 程序现在支持 `-i filename`，仅当内容比 *filename* 更新时才下载指定的 HTTP URL。

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 通过新增若干 GNU find 中有而 FreeBSD [find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 中没有的 primary 而得到增强。

[kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在支持新的 `add-kld` 命令，使调试带内核模块的崩溃转储更容易。

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 程序现在支持 `-D` 选项，可为长格式（`-l`）输出指定日期格式字符串。

[nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 现在支持 `-O` 开关，用于禁用 TCP 选项的使用。

[nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 的 `-o` 开关已弃用，将在未来的发行版中移除。

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 工具现在在数据包发送成功但未收到响应时返回 `2`（这与 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 的行为相同）。在此变更之前，它返回非零值。

[realpath(1)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=1&format=html) 工具现在支持 `-q` 标志以抑制警告；它现在还接受命令行上的多个路径。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 有许多缺陷修复和一些新特性，现在会拒绝解析某些无效脚本。此外，它现在具有文件名补全功能，并默认使用“emacs”编辑模式。

[split(1)](https://man.freebsd.org/cgi/man.cgi?query=split&sektion=1&format=html) 工具现在支持 `-n` 标志，可将文件拆分为一定数量的块。

[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在支持 `-Z` 标志，以启用 [compress(1)](https://man.freebsd.org/cgi/man.cgi?query=compress&sektion=1&format=html) 风格的压缩/解压。

[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在支持 `--numeric-owner` 标志，在创建和解包时忽略用户名/组名。

[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在支持 `-S` 标志，在解包时将文件稀疏化。

[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在支持 `-s` 标志，根据指定的正则表达式替换文件名。

新增 [tcgetsid(3)](https://man.freebsd.org/cgi/man.cgi?query=tcgetsid&sektion=3&format=html) 库函数，用于返回控制终端会话首进程的进程组 ID。它定义于 IEEE Std 1003.1-2001（POSIX）。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 现在支持 `-P` 标志，以提供每 CPU 使用率统计信息。

[zdump(8)](https://man.freebsd.org/cgi/man.cgi?query=zdump&sektion=8&format=html) 现在在 64 位架构上工作正常。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 现在能够用新 `-a` 开关打印每一跳的 AS 号；新的 `-A` 选项允许选择特定的 WHOIS 服务器。

[traceroute6(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute6&sektion=8&format=html) 现在支持 `-U` 标志，以发送不带上层协议的探测数据包，而非通常的 UDP 探测数据包。

## **/etc/rc.d** 脚本

`rc.d/sendmail` 现在在 `sendmail_enable="YES"` 时默认生成并使用 SSL 证书。这将允许远程 MTA 使用 STARTTLS 加密接收的邮件。该证书由一把用后即弃的密钥签名，如果你需要使用 STARTTLS 认证，不能替代你自己正确生成的证书。控制证书生成的选项记录在 `rc.d/sendmail` 中。[(r256773)](http://svn.freebsd.org/viewvc/base?view=revision&revision=256773)

新增以下 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本：

| [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本 | 功能 |
| :------------------------------------------------------------------------------- | :--- |
| `ctld` | iSCSI 目标守护进程启动脚本 |
| `iscsictl` | iSCSI 发起端管理工具启动脚本 |
| `iscsid` | iSCSI 发起端守护进程启动脚本 |
| `kfd` | Kerberos 票据转发守护进程启动脚本 |
| `local_unbound` | 本地缓存解析器的 Unbound 启动脚本 |
| `postrandom` | 在系统启动时生成新的熵文件 |
| `swap` | 取代 `swap1`；在系统启动时启用交换 |
| `swaplate` | 在系统启动时以“延迟”方式启用交换 |
| `utx` | 用户记账数据库启动与关闭脚本 |

已移除以下 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本：

| [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本 | 原因 |
| :------------------------------------------------------------------------------- | :--- |
| `encswap` | 由 `swap` 和 `swaplate` 取代 |
| `named` | 随 BIND 一同移除 |
| `swap1` | 由 `swap` 和 `swaplate` 取代 |

## 贡献软件

[jemalloc(3)](https://man.freebsd.org/cgi/man.cgi?query=jemalloc&sektion=3&format=html) 已更新至 3.4.0。详情请参阅[此链接](http://www.facebook.com/jemalloc/)。[(r251300)](http://svn.freebsd.org/viewvc/base?view=revision&revision=251300)

AMD 已从 6.0.10 更新至 6.1.5。

awk 已更新至 20121220 发行版。

CVS 已从基本系统中移除，但仍可从 Ports 合集获取。[(r251794)](http://svn.freebsd.org/viewvc/base?view=revision&revision=251794)

Subversion 已导入基本系统，并作为 `svnlite` 安装。`svnlite` 只应用于检出 FreeBSD 源代码树并提交，并不替代完整的 Subversion Port。[(r251886)](http://svn.freebsd.org/viewvc/base?view=revision&revision=251886)

file 已更新至 5.11。[(r234449)](http://svn.freebsd.org/viewvc/base?view=revision&revision=234449)

hostapd 已从 0.5.8 更新至 0.5.10。[(r252726)](http://svn.freebsd.org/viewvc/base?view=revision&revision=252726)

IPFilter 已更新至 5.1.2。

less 已更新至 v458。[(r250592)](http://svn.freebsd.org/viewvc/base?view=revision&revision=250592)

ncurses 已更新至 5.7-20081102。

OpenSSH 已更新至 6.4。

OpenPAM 已更新至 Micrampelis 发行版。[(r236109)](http://svn.freebsd.org/viewvc/base?view=revision&revision=236109)

sendmail 已从 8.14.1 更新至 8.14.7。

时区数据库已从 tzdata2008h 发行版更新至 tzdata2009m 发行版。

libc 的 stdtime 部分、[zdump(8)](https://man.freebsd.org/cgi/man.cgi?query=zdump&sektion=8&format=html) 和 [zic(8)](https://man.freebsd.org/cgi/man.cgi?query=zic&sektion=8&format=html) 已从 tzcode2004a 发行版更新至 tzcode2009h 发行版。如果你是从源码升级或通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 升级，请运行 [tzsetup(8)](https://man.freebsd.org/cgi/man.cgi?query=tzsetup&sektion=8&format=html) 以安装新的 **/etc/localtime**。

WPA Supplicant 已更新至 2.0。[(r252726)](http://svn.freebsd.org/viewvc/base?view=revision&revision=252726)

xz 已从 2010 年 4 月 12 日的快照更新至 5.0.0。

[nvi(1)](https://man.freebsd.org/cgi/man.cgi?query=nvi&sektion=1&format=html) 已更新至 2.1.2。[(r258231)](http://svn.freebsd.org/viewvc/base?view=revision&revision=258231)

[nvi(1)](https://man.freebsd.org/cgi/man.cgi?query=nvi&sektion=1&format=html) 支持宽字符区域设置。[(r254225)](http://svn.freebsd.org/viewvc/base?view=revision&revision=254225)

## Ports/软件包合集基础设施

pkg_add、pkg_create、pkg_delete、pkg_info、pkg_updating 和 pkg_version 工具已被移除。现在必须使用 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 安装二进制软件包。[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 是下一代 FreeBSD 软件包管理器，也称为“pkgng”。如果从先前 FreeBSD 发行版升级，请务必运行 `pkg2ng` 将旧软件包数据库转换为新格式。[(r257444)](http://svn.freebsd.org/viewvc/base?view=revision&revision=257444)

## 发布工程与集成

受支持的 GNOME 桌面环境版本（x11/gnome2）已从 2.20.1 更新至 2.22。

## 从旧版 FreeBSD 升级

[amd64,i386] 自 FreeBSD 6.2-RELEASE 起，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 或 SMP 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，支持从先前版本进行基于源码的升级（即重新编译 FreeBSD 基本系统源码）。

> **重要**
>
> 当然，只有在备份**全部**数据和配置文件之后，才应尝试升级 FreeBSD。
