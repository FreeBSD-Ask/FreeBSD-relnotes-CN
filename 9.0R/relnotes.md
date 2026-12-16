# FreeBSD 9.0-RELEASE 发行说明（2012 年 1 月 12 日）

> **重要**：如果你要从之前的 FreeBSD 版本升级，请仔细阅读[发行说明中的升级部分](http://www.FreeBSD.org/releases/9.0R/relnotes-detailed.html#UPGRADE)，了解值得注意的不兼容性。

## 发行亮点

9.0-RELEASE 的亮点如下。更多细节，请参阅[详细发行说明](relnotes-detailed.md)。

- FreeBSD 内核现在支持 Capsicum Capability Mode。Capsicum 是一组用于沙箱支持的功能，采用能力模型，其中的能力即文件描述符。**GENERIC** 内核中新增了两个内核选项 `CAPABILITIES` 和 `CAPABILITY_MODE`。关于 Capsicum 的更多信息，请参阅 <http://www.cl.cam.ac.uk/research/security/capsicum/>。[r219129](http://svn.freebsd.org/viewvc/base?view=revision&revision=219129)

- 已实现 [hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html)（Helper Hook）和 [khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html)（Kernel Helpers）KPI。它们可视为 [pfil(9)](https://man.freebsd.org/cgi/man.cgi?query=pfil&sektion=9&format=html) 框架的超集，供内核中更通用的场景使用。[hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html) KPI 为内核子系统提供了一种导出钩子点的方式，[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块可以挂接到这些钩子点，为内核提供增强的或新的功能。[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) KPI 提供了一个管理 [khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块的框架，这些模块间接使用 [hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html) KPI 将其钩子函数注册到内核中感兴趣的钩子点。这些机制提供了一种结构化方式，可在运行时以保持 ABI 兼容的方式动态扩展内核。[r216758](http://svn.freebsd.org/viewvc/base?view=revision&revision=216758), [r216615](http://svn.freebsd.org/viewvc/base?view=revision&revision=216615)

- 已实现新的资源计费 API。它可以保存按进程、按 Jail 和按登录类的资源计费信息。请注意，该功能默认既不会构建也不会安装。要构建并安装它们，请在内核配置文件中指定 `options RACCT`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[r220137](http://svn.freebsd.org/viewvc/base?view=revision&revision=220137)

- 已实现新的资源限制 API。它与 `RACCT` 资源计费实现协同工作，并根据其维护的规则集和当前资源使用情况采取用户可配置的操作。用户态新增了 [rctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=8&format=html) 工具来管理这些规则。请注意，该功能默认既不会构建也不会安装。要构建并安装它们，请在内核配置文件中指定 `options RCTL`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[r220163](http://svn.freebsd.org/viewvc/base?view=revision&revision=220163)

- [powerpc] FreeBSD/powerpc 现在可利用固件 3.15 及更早版本提供的 OtherOS 功能支持 Sony Playstation 3。[r217044](http://svn.freebsd.org/viewvc/base?view=revision&revision=217044)

- [amd64, i386] FreeBSD [usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 子系统现在默认支持 USB 3.0。[r223098](http://svn.freebsd.org/viewvc/base?view=revision&revision=223098)

- FreeBSD [usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 子系统现在支持 USB 数据包过滤器。这样可以捕获经过每个 USB 主机控制器的数据包。该实现几乎完全基于 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 代码。用户态程序 [usbdump(8)](https://man.freebsd.org/cgi/man.cgi?query=usbdump&sektion=8&format=html) 也已新增。[r215649](http://svn.freebsd.org/viewvc/base?view=revision&revision=215649)

- 新增了用于 Broadcom NetXtreme II 10GbE 控制器（BCM57710、BCM57711、BCM57711E）的 **bxe(4)** 驱动。[r219647](http://svn.freebsd.org/viewvc/base?view=revision&revision=219647)

- 新增了用于基于 Chelsio T4（Terminator 4）的 10Gb/1Gb 适配器的 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动。[r218794](http://svn.freebsd.org/viewvc/base?view=revision&revision=218794)

- [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至版本 7.3.2。[r219753](http://svn.freebsd.org/viewvc/base?view=revision&revision=219753)

- [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至版本 2.2.5。[r223350](http://svn.freebsd.org/viewvc/base?view=revision&revision=223350)

- [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现在支持 Intel I350 PCIe 千兆以太网控制器。[r218530](http://svn.freebsd.org/viewvc/base?view=revision&revision=218530)

- [ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至版本 2.3.8。[r217593](http://svn.freebsd.org/viewvc/base?view=revision&revision=217593)

- [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8168E/8111E-VL PCIe 千兆以太网控制器和 RTL8401E PCIe 快速以太网控制器。[r217498](http://svn.freebsd.org/viewvc/base?view=revision&revision=217498), [r218760](http://svn.freebsd.org/viewvc/base?view=revision&revision=218760)

- 新增了用于 RDC R6040 快速以太网控制器的 [vte(4)](https://man.freebsd.org/cgi/man.cgi?query=vte&sektion=4&format=html) 驱动，该控制器常见于 Vortex86 片上系统。[r216829](http://svn.freebsd.org/viewvc/base?view=revision&revision=216829)

- 新增了用于 Neterion X3100 10GbE 服务器/存储适配器的 [vxge(4)](https://man.freebsd.org/cgi/man.cgi?query=vxge&sektion=4&format=html) 驱动。[r221167](http://svn.freebsd.org/viewvc/base?view=revision&revision=221167)

- [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在在 `fwd` 动作中支持 IPv6。[r225044](http://svn.freebsd.org/viewvc/base?view=revision&revision=225044)

- [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `call` 和 `return` 动作。执行 `call number` 动作时，当前规则编号会保存到内部栈中，规则集处理从编号为 `number` 或更大的第一条规则继续。`return` 动作取回最近一次 `call` 动作保存到内部栈的规则编号，并将规则集处理返回到编号大于该保存编号的第一条规则。[r223666](http://svn.freebsd.org/viewvc/base?view=revision&revision=223666)

- 为支持 Infiniband，已将 OFED（OpenFabrics Enterprise Distribution）1.5.3 版导入基本系统。请注意，该功能默认既不会构建也不会安装。要构建并安装它们，请在 **/etc/src.conf** 中指定 `WITH_OFED=yes`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[r219820](http://svn.freebsd.org/viewvc/base?view=revision&revision=219820)

- FreeBSD TCP/IP 网络协议栈现在支持 RFC 3021“Using 31-Bit Prefixes on IPv4 Point-to-Point Links”中所述的 /31 IPv4 前缀。[r226572](http://svn.freebsd.org/viewvc/base?view=revision&revision=226572)

- FreeBSD TCP/IP 网络协议栈现在支持 [mod_cc(9)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=9&format=html) 可插拔拥塞控制框架。这样，TCP 拥塞控制算法可以作为可动态加载的内核模块来实现。截至 9.0-RELEASE，可用的内核模块有：[cc_chd(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_chd&sektion=4&format=html)（CAIA-Hamilton-Delay 算法）、[cc_cubic(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_cubic&sektion=4&format=html)（CUBIC 算法）、[cc_hd(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_hd&sektion=4&format=html)（Hamilton-Delay 算法）、[cc_htcp(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_htcp&sektion=4&format=html)（H-TCP 算法）、[cc_newreno(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_newreno&sektion=4&format=html)（NewReno 算法）和 [cc_vegas(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_vegas&sektion=4&format=html)（Vegas 算法）。默认算法可通过新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.cc.algorithm` 设置。该值必须设置为 `net.inet.tcp.cc.available` 列出的名称之一，启动时的默认值为 `newreno`。更多细节，请参阅 [mod_cc(4)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=4&format=html) 和 [mod_cc(9)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=9&format=html) 手册页。[r216109](http://svn.freebsd.org/viewvc/base?view=revision&revision=216109), [r216114](http://svn.freebsd.org/viewvc/base?view=revision&revision=216114), [r216115](http://svn.freebsd.org/viewvc/base?view=revision&revision=216115), [r218152](http://svn.freebsd.org/viewvc/base?view=revision&revision=218152), [r218153](http://svn.freebsd.org/viewvc/base?view=revision&revision=218153), [r218155](http://svn.freebsd.org/viewvc/base?view=revision&revision=218155)

- 新增了 [h_ertt(4)](https://man.freebsd.org/cgi/man.cgi?query=h_ertt&sektion=4&format=html)（Enhanced Round Trip Time）[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块。该模块可在 TCP/IP 网络协议栈中对每个连接进行低噪声的瞬时 RTT 估算，即使连接使用了延迟确认和/或 TSO（TCP 分段卸载），其实现依然稳健。[r217806](http://svn.freebsd.org/viewvc/base?view=revision&revision=217806)

- 新增了 [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 套接字选项 `TCP_CONGESTION`。这样便可选择或查询 TCP/IP 网络协议栈将用于套接字上连接的拥塞控制算法。[r218912](http://svn.freebsd.org/viewvc/base?view=revision&revision=218912)

- [ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持 NetFlow 版本 9。新增了用于 NetFlow v9 数据的 `export9` 钩子。请注意，数据可同时以版本 5 和版本 9 导出。[r219183](http://svn.freebsd.org/viewvc/base?view=revision&revision=219183)

- 新增了 [geom_map(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_map&sektion=4&format=html) GEOM 类。它可基于设备的硬编码布局（如嵌入式闪存）生成多个 geom provider，而无需显式分区表。更多信息，请参阅 [geom_map(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_map&sektion=4&format=html) 手册页。[r220559](http://svn.freebsd.org/viewvc/base?view=revision&revision=220559)

- 新增了 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) GEOM 类。它是 [ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 驱动的替代品，支持各种基于 BIOS 的软件 RAID。[r219974](http://svn.freebsd.org/viewvc/base?view=revision&revision=219974)

- 新增了用于 3ware 9750 SATA+SAS 6Gb/s RAID 控制器的 [tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动。[r226115](http://svn.freebsd.org/viewvc/base?view=revision&revision=226115)

- FreeBSD 快速文件系统现在支持 softupdates 日志。它向启用了 softupdates 的文件系统引入意图日志，从而即使在非正常关机后也无需在后台运行 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html)。可通过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具的 `-j` 标志或 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具的 `-j enable` 选项，按文件系统启用该功能。请注意，9.0-RELEASE 安装程序会自动为新创建的 UFS 文件系统启用 softupdates 日志。[r207141](http://svn.freebsd.org/viewvc/base?view=revision&revision=207141), [r218726](http://svn.freebsd.org/viewvc/base?view=revision&revision=218726)

- FreeBSD 快速文件系统现在在释放数据块时支持 `TRIM` 命令。[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具中新增的 `-t` 标志用于为文件系统设置 TRIM 启用标志。TRIM 启用标志使文件系统在释放每个块时向底层设备发送删除请求。`TRIM` 命令在 ATA8-ACS2 标准中被规定为数据集管理命令，用于将已删除数据块的相关信息传递给设备，特别是用于 SSD（固态硬盘）的优化。[r216796](http://svn.freebsd.org/viewvc/base?view=revision&revision=216796)

- FreeBSD NFS 子系统已更新。新实现除支持 NFS 版本 2 和 3 外，还支持 NFS 版本 4。NFS 服务器和客户端的内核选项已从 `NFSSERVER` 和 `NFSCLIENT` 更改为 `NFSD` 和 `NFSCL`。以 `vfs.nfssrv.` 开头的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量已重命名为 `vfs.nfsd.`。NFS 服务器现在支持 `vfs.nfsd.server_max_nfsvers` 和 `vfs.nfsd.server_min_nfsvers` 这两个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，用于指定服务器接受的最大和最小 NFS 版本号。两者的默认值分别为 `3` 和 `2`。[r221124](http://svn.freebsd.org/viewvc/base?view=revision&revision=221124)

- FreeBSD ZFS 子系统已更新至 SPA（Storage Pool Allocator，亦称 zpool）版本 28。它现在支持数据去重、三重奇偶校验 RAIDZ（raidz3）、快照保持、日志设备移除、zfs diff、zpool split、`zpool import -F` 以及只读 zpool import。[r219089](http://svn.freebsd.org/viewvc/base?view=revision&revision=219089)

- 已导入 Single UNIX Specification 中标准化的 `iconv()` API 库和工具的实现。它们基于 NetBSD 的 Citrus 实现。请注意，这些默认既不会构建也不会安装。要构建并安装它们，请在 **/etc/src.conf** 中指定 `WITH_ICONV=yes`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[r219019](http://svn.freebsd.org/viewvc/base?view=revision&revision=219019)

- 已将 [readline(3)](https://man.freebsd.org/cgi/man.cgi?query=readline&sektion=3&format=html) API 集导入 **libedit**。它基于 NetBSD 的实现，采用 BSD 许可的工具现在使用它而非 GNU **libreadline**。[r220370](http://svn.freebsd.org/viewvc/base?view=revision&revision=220370)

- [rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 和 [rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程现在支持 RFC 6106“IPv6 Router Advertisement Options for DNS Configuration”中所述的 RDNSS 和 DNSSL 选项。新增了用于控制 [rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程的 [rtadvctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvctl&sektion=8&format=html) 工具。[r222732](http://svn.freebsd.org/viewvc/base?view=revision&revision=222732), [r224006](http://svn.freebsd.org/viewvc/base?view=revision&revision=224006)

- [rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 运行时链接器现在支持将共享对象作为 ELF 共享库中的过滤器。标准过滤和辅助过滤均已支持。除非定义了 `LD_LOADFLTR` 环境变量，或在创建过滤器时指定了 `-z loadfltr` 选项，否则 [rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 链接器对过滤器的处理会延迟加载 filtee，直到引用了某个过滤器符号。[r216695](http://svn.freebsd.org/viewvc/base?view=revision&revision=216695)

- 修复了 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 守护进程中的一个错误。它在传输大文件时存在互操作性问题。[r224536](http://svn.freebsd.org/viewvc/base?view=revision&revision=224536)

- [utmp(5)](https://man.freebsd.org/cgi/man.cgi?query=utmp&sektion=5&format=html) 用户计费数据库已由 [utmpx(3)](https://man.freebsd.org/cgi/man.cgi?query=utmpx&sektion=3&format=html) 取代。用户计费工具现在将只使用 `utmpx` 数据库文件。[wtmpcvt(1)](https://man.freebsd.org/cgi/man.cgi?query=wtmpcvt&sektion=1&format=html) 工具可用于将 `wtmp` 文件转换为新格式，从而可以使用更新后的工具读取它们。[r202188](http://svn.freebsd.org/viewvc/base?view=revision&revision=202188)

- [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 工具现在支持 `zpool labelclear` 命令。这样便可擦除池中非活动驱动器上的标签数据。[r224171](http://svn.freebsd.org/viewvc/base?view=revision&revision=224171)

当前正在开发的所有平台列表可在[支持的平台](https://www.freebsd.org/platforms/)页面找到。
