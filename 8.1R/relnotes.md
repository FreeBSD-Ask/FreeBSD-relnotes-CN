# FreeBSD 8.1-RELEASE 发行说明（2010 年 7 月 23 日）

## 发行亮点

8.1-RELEASE 的亮点如下：

- [powerpc] FreeBSD 现在在 PowerPC G5 系统上支持 SMP。请注意，在 FreeBSD/powerpc 上，SMP 支持在 **GENERIC** 内核中默认被禁用。
- [sparc64] FreeBSD 现在支持 UltraSPARC IV、IV+ 和 SPARC64 V CPU。
- ZFS 的 zpool 版本已更新至 14。新增了 `zfsloader`。这是一个单独的、启用了 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 loader。请注意，要使用这个新的 loader，需要安装 ZFS 引导代码（`zfsboot` 或 `gptzfsboot`）。
- 新增了用于 Broadcom BCM43xx 芯片组的 [bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动。
- 新增了用于 Ralink RT2700U/RT2800U/RT3000U USB 802.11agn 设备的 [run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动。
- 新增了用于 Silicon Integrated Systems SiS190/191 快速/千兆以太网的 **sge(4)** 驱动。它支持 TSO 以及 VLAN 上的 TSO。
- 新增了用于 Option HSDPA USB 设备的 [uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动。新的 [uhsoctl(1)](https://man.freebsd.org/cgi/man.cgi?query=uhsoctl&sektion=1&format=html) 用户态工具可用于发起和关闭 WAN 连接。
- [urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动得到改进，现在支持基于 RTL8187B 的设备。
- 包括 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 在内的 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 子系统得到改进。
- FreeBSD 内核中用于数据包过滤的 [pfil(9)](https://man.freebsd.org/cgi/man.cgi?query=pfil&sektion=9&format=html) 框架现在支持独立的数据包过滤实例，例如为每个 VIMAGE Jail 提供独立的 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html)。
- [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪接口现在支持 TSO（TCP Segmentation Offloading）。该能力标志名为 `IFCAP_VLAN_HWTSO`，并与 `IFCAP_VLAN_HWTAGGING` 分开。支持此特性的驱动有 [age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html)、[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html)、[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 和 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动。
- 用于 IEEE 802.1Q VLAN 的 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪接口现在忽略父接口的重命名。已配置的 VLAN 接口在新名称下继续工作，而以前重命名发生时这些配置会被移除。
- 新增了 HAST（Highly Available STorage，高可用存储）框架。该框架允许通过 TCP/IP 网络连接的两台物理分离的机器透明地存储数据。HAST 以 Primary-Secondary（Master-Backup、Master-Slave）配置工作，这意味着任一时刻集群节点中只有一个可以处于活动状态。只有 Primary 节点能够处理对 HAST 管理设备的 I/O 请求。目前 HAST 总共限于两个集群节点。
- FreeBSD [cam(3)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=3&format=html) SCSI 框架得到改进，并新增了内核选项 `option ATA_CAM`。它把 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 控制器驱动转变为 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 接口模块。启用后，此选项将弃用所有 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 外设驱动和接口（如 `ad` 和 `acd`），并允许改为原生使用 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动 `ada` 和 `cd` 及其接口。请注意，此选项在 **GENERIC** 内核中默认不启用。
- 新增了用于 Marvell 88SX50XX/88SX60XX/88SX70XX/SoC SATA 控制器的 [mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) CAM ATA 驱动。该驱动支持的硬件与 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动相同，但提供了许多额外特性，例如 NCQ 和 PMP。
- 导入了用于 LZMA2 无损数据压缩算法的 `liblzma` 库以及用户态工具 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html)、[xzdec(1)](https://man.freebsd.org/cgi/man.cgi?query=xzdec&sektion=1&format=html)、[lzma(1)](https://man.freebsd.org/cgi/man.cgi?query=lzma&sektion=1&format=html) 和 [lzmainfo(1)](https://man.freebsd.org/cgi/man.cgi?query=lzmainfo&sektion=1&format=html)。
- **ACPI-CA** 已更新至 20100304。
- **ISC BIND** 已更新至 9.6.2-P2 版本。
- **OpenSSH** 已从 5.1p1 版本更新至 5.4p1 版本。
- **OpenSSL** 已更新至 0.9.8n 版本。
- **sendmail** 已更新至 8.14.4 版本。
- 支持的 **GNOME** 桌面环境（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已更新至 2.28.2。
- 支持的 **KDE** 桌面环境（[x11/kde4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）版本已更新至 4.4.3。

更多细节，请参阅[详细发行说明](https://www.freebsd.org/releases/8.1R/relnotes-detailed/)。

当前正在开发的所有平台列表可以在[支持的平台](https://www.freebsd.org/platforms/index.html)页面找到。
