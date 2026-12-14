# FreeBSD 8.2-RELEASE 发行说明（2011 年 2 月 24 日）

## 发行亮点

8.2-RELEASE 的亮点如下：

- [amd64] FreeBSD/amd64 现在始终将 KVA 空间设置为等于或大于物理内存大小。此更改有助于防止使用 ZFS 时经常出现的“kmem_map too small”内核恐慌（panic）。[r214620](http://svn.freebsd.org/viewvc/base?view=revision&revision=214620)
- FreeBSD `GENERIC` 内核现在使用 `KDB` 和 `KDB_TRACE` 选项编译。从 8.2-RELEASE 起，内核支持在 panic 时通过 [stack(9)](https://man.freebsd.org/cgi/man.cgi?query=stack&sektion=9&format=html) 设施显示栈回溯，而无需 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 之类的调试器后端。请注意，这不会改变 `GENERIC` 内核在 panic 时的默认行为。[r214326](http://svn.freebsd.org/viewvc/base?view=revision&revision=214326)
- FreeBSD [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 框架（opencrypto）现在支持 XTS-AES（XEX-TCB-CTS，即基于 XEX 的带密文窃取的调整密码本模式），该模式定义于 IEEE Std. 1619-2007。[r214254](http://svn.freebsd.org/viewvc/base?view=revision&revision=214254)
- [amd64] FreeBSD/amd64 内核中的 Xen HVM 支持得到改进。更多细节请参阅 [xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) 手册页。[r215788](http://svn.freebsd.org/viewvc/base?view=revision&revision=215788)
- FreeBSD 现在完全支持 GPT（GUID 分区表）。主头部和主分区表的校验和现在会被正确验证。[r213994](http://svn.freebsd.org/viewvc/base?view=revision&revision=213994)
- [amd64, i386] 新增 [aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html) 驱动。该驱动支持 Intel CPU 上的 AES 加速器，并为 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 加速 AES 操作。[r215633](http://svn.freebsd.org/viewvc/base?view=revision&revision=215633)
- [amd64, i386] 新增 [aibs(4)](https://man.freebsd.org/cgi/man.cgi?query=aibs&sektion=4&format=html) 驱动。该驱动支持 ASUS 主板上的硬件传感器，并取代 [acpi_aiboost(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_aiboost&sektion=4&format=html) 驱动。[r210476](http://svn.freebsd.org/viewvc/base?view=revision&revision=210476)
- 新增 [tpm(4)](https://man.freebsd.org/cgi/man.cgi?query=tpm&sektion=4&format=html) 驱动，支持可信平台模块（Trusted Platform Module）。[r215036](http://svn.freebsd.org/viewvc/base?view=revision&revision=215036)
- 新增 **xhci(4)** 驱动，支持可扩展主机控制器接口（xHCI）和 USB 3.0。[r215944](http://svn.freebsd.org/viewvc/base?view=revision&revision=215944)
- FreeBSD Linux 模拟子系统现在支持 **video4linux** API。这需要原生的 **video4linux** 硬件驱动，例如 `multimedia/pwcbsd` 和 `multimedia/webcamd` 提供的驱动。
- [miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 已针对通用的 IEEE 802.3 附录 31B 全双工流控支持重写。[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html)、[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html)、[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 和 [xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动，以及 **atphy(4)**、**bmtphy(4)**、**brgphy(4)**、**e1000phy(4)**、**gentbi(4)**、**inphy(4)**、**ip1000phy(4)**、**jmphy(4)**、**nsgphy(4)**、**nsphyter(4)** 和 [rgephy(4)](https://man.freebsd.org/cgi/man.cgi?query=rgephy&sektion=4&format=html)，均已更新为通过该设施支持流控。[r211379](http://svn.freebsd.org/viewvc/base?view=revision&revision=211379)、[r215881](http://svn.freebsd.org/viewvc/base?view=revision&revision=215881)、[r215890](http://svn.freebsd.org/viewvc/base?view=revision&revision=215890)、[r2105894](http://svn.freebsd.org/viewvc/base?view=revision&revision=2105894)、[r216002](http://svn.freebsd.org/viewvc/base?view=revision&revision=216002)、[r216023](http://svn.freebsd.org/viewvc/base?view=revision&revision=216023)、[r216029](http://svn.freebsd.org/viewvc/base?view=revision&revision=216029)、[r216031](http://svn.freebsd.org/viewvc/base?view=revision&revision=216031)、[r216033](http://svn.freebsd.org/viewvc/base?view=revision&revision=216033)
- 新增 [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点 [ng_patch(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_patch&sektion=4&format=html)。此节点对经过的数据包进行数据修改。修改仅限于对 8、16、32 或 64 位无符号整数进行 C 语言操作的子集。[r209843](http://svn.freebsd.org/viewvc/base?view=revision&revision=209843)
- FreeBSD TCP 重组实现得到改进。修复了影响 SMP 系统的一个长期存在的统计 bug，并废弃了 `net.inet.tcp.reass.maxqlen` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，转而基于接收套接字缓冲区大小使用每连接动态限制。FreeBSD 接收端现在处理丢包（尤其是队列溢出造成的丢包）的能力显著优于以往，从而提高了连接吞吐量。[r214865](http://svn.freebsd.org/viewvc/base?view=revision&revision=214865)、[r214866](http://svn.freebsd.org/viewvc/base?view=revision&revision=214866)
- 新增 [siftr(4)](https://man.freebsd.org/cgi/man.cgi?query=siftr&sektion=4&format=html) 内核模块，即 TCP 研究统计信息（Statistical Information For TCP Research，SIFTR）。该设施将活动 TCP 连接的一系列统计信息记录到日志文件中。它能够对 TCP 连接状态进行高度精细的测量，面向系统管理员、开发者和研究人员。[r214859](http://svn.freebsd.org/viewvc/base?view=revision&revision=214859)
- [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类现在默认使用 XTS-AES 模式。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)
- ZFS 磁盘格式已更新至版本 15，并从 OpenSolaris 导入多项 ZFS 性能改进。
- 新增对 [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 子系统的用户空间支持。这允许检查用户空间软件本身及其与内核的关联，从而更好地了解幕后究竟发生了什么。新增了 [dtruss(1)](https://man.freebsd.org/cgi/man.cgi?query=dtruss&sektion=1&format=html) 工具，并更新了 `libproc` 以支持该设施。[r214983](http://svn.freebsd.org/viewvc/base?view=revision&revision=214983)
- [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在支持针对 GPT 分区表的 `recover` 子命令。
- [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在支持 GPT 中的 `GPT_ENT_ATTR_BOOTME`、`GPT_ENT_ATTR_BOOTONCE` 和 `GPT_ENT_ATTR_BOOTFAILED` 属性。命令行中的属性关键字分别为 `bootme`、`bootonce` 和 `bootfailed`。[r213994](http://svn.freebsd.org/viewvc/base?view=revision&revision=213994)
- `libarchive` 库和 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在支持 LZMA（Lempel-Ziv-Markov chain-Algorithm）压缩格式。[r213667](http://svn.freebsd.org/viewvc/base?view=revision&revision=213667)
- [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持 `-S pidfile` 选项，用于覆盖默认的 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) PID 文件。[r211699](http://svn.freebsd.org/viewvc/base?view=revision&revision=211699)
- [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持特殊日志文件名 `<include>`，用于处理文件包含。支持文件名中的通配符展开和循环依赖检测。更多细节请参阅 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 手册页。[r215622](http://svn.freebsd.org/viewvc/base?view=revision&revision=215622)
- [pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具现在支持将文件和网络套接字作为 top 来源。例如，这允许在没有本地符号的系统上通过 TCP 进行 top 监控。[r211098](http://svn.freebsd.org/viewvc/base?view=revision&revision=211098)
- [tftp(1)](https://man.freebsd.org/cgi/man.cgi?query=tftp&sektion=1&format=html) 和 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 工具已改进互操作性，现在支持 RFC 1350、2347、2348、2349 和 3617。[r213036](http://svn.freebsd.org/viewvc/base?view=revision&revision=213036)、[r213038](http://svn.freebsd.org/viewvc/base?view=revision&revision=213038)
- 新增用于 `zfs scrub` 的 periodic 脚本。更多细节请参阅 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 手册页。
- 新增一个 periodic 脚本，可用于查找已安装 Port 中校验和不匹配的文件。更多细节请参阅 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 手册页。
- [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具现在使用以下默认和最小分区大小：`/` 为 1GB，`/var` 为 4GB，`/tmp` 为 1GB。[r211007](http://svn.freebsd.org/viewvc/base?view=revision&revision=211007)
- **ACPI-CA** 已更新至 20101013。
- [ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 程序已更新至 1.5.2 版。[r214287](http://svn.freebsd.org/viewvc/base?view=revision&revision=214287)
- **ISC BIND** 已更新至 9.6-ESV-R3 版。
- **netcat** 已更新至 4.8 版。
- **OpenSSL** 已更新至 0.9.8q 版。
- **timezone** 数据库已更新至 **tzdata2010o** 发行版。
- **xz** 已从 2010 年 4 月 12 日的快照更新至 5.0.0 发行版。
- 受支持的 **GNOME** 桌面环境（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已更新至 2.32.1。
- 受支持的 **KDE** 桌面环境（[x11/kde4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）版本已更新至 4.5.5。

更多细节请参阅[详细发行说明](https://www.freebsd.org/releases/8.2R/relnotes-detailed/)。

当前正在开发的所有平台列表可以在[支持的平台](https://www.freebsd.org/platforms/)页面找到。
