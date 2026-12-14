# FreeBSD 7.2-RELEASE 发行说明（2009 年 5 月 4 日）

## 发行亮点

7.2-RELEASE 的亮点如下：

- [amd64, i386] FreeBSD 虚拟内存子系统现在支持对应用程序内存完全透明地使用 **superpages**；应用程序内存页会在超级页之间动态提升或降级，无需对应用程序代码做任何修改。这项变更带来大页尺寸的优势，例如提高虚拟内存效率、减少 TLB（转换后备缓冲器）未命中，同时没有应用程序需要修改、虚拟内存缺乏灵活性等缺点。此功能默认禁用，可通过将 loader 可调参数 `vm.pmap.pg_ps_enabled` 设置为 `1` 启用。
- [amd64] FreeBSD 内核虚拟地址空间已增加到 6GB。这使各子系统能够使用比以往更大的虚拟内存空间。例如，[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 自适应替换缓存（ARC）需要大量内核内存空间来缓存文件系统数据，因此可从增加的地址空间中受益。注意，内核映射大小的上限现在是总大小的 60%，而不是一个绝对数值。
- [sparc64] FreeBSD 现在支持 Ultra SPARC III（Cheetah）处理器系列。
- [i386] [boot(8)](https://man.freebsd.org/cgi/man.cgi?query=boot&sektion=8&format=html) BTX 引导加载程序已得到改进。这修复了针对 7.1-RELEASE 及更早版本报告的、新机器上的若干引导问题。
- 修复了 [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动中的一个错误，该错误导致“max device openings”计数偏低，进而造成性能不佳。
- 新增 [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动。它支持符合 SD 主机控制器规范的、类别为 8、子类为 5 的 PCI 设备。
- 多种网络接口驱动已得到改进，包括 [ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html)、[ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html)、[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html)、[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html)、[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html)、[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html)、[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 和 [txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html)。
- 新增来自 NetBSD 的 [btpand(8)](https://man.freebsd.org/cgi/man.cgi?query=btpand&sektion=8&format=html) 守护进程。此守护进程提供对蓝牙网络接入点（NAP）、组自组网（GN）和个人区域网用户（PANU）配置文件的支持。
- [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 子系统已更新。变更包括：
  - 支持每个 Jail 使用多个 IPv4 和 IPv6 地址。甚至可以让 Jail 完全没有 IP 地址，这基本上等于提供一个受限进程视图、无网络的 chroot 环境。
  - 实现了 Jail 中带 IPv6 的 SCTP（[sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html)）。
  - 实现了使用 [cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 进行特定 CPU 绑定。注意，当前实现允许 Jail 内的超级用户更改所指定的 CPU 绑定。此行为将在下一个发行版中修复。
  - [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在可以使用特定的路由 FIB 启动。
  - 新增 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 中的 `show jails` 子命令。
  - 新增兼容性支持，允许在 64 位系统上使用 32 位 Jail 二进制文件来管理 Jail。
  - 注意，[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中的 `jail` 和 `prison` 的版本号均已针对新功能更新。
- 支持的 **GNOME** 桌面环境（[`x11/gnome2`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已从 2.22 更新至 2.26。
- 支持的 **KDE** 桌面环境版本已从 3.5.10（[`x11/kde3`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）更新至 4.2.2（[`x11/kde4`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）。

更多详细信息，请参阅[详细发行说明](https://www.freebsd.org/releases/7.2R/relnotes-detailed/)。

当前正在开发的所有平台列表可在[支持的平台](https://www.freebsd.org/platforms/)页面找到。
