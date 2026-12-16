# FreeBSD 12.4-RELEASE 发行说明（2022 年 12 月 5 日）

## 摘要

FreeBSD 12.4-RELEASE 的发行说明汇总了 12-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的适用安全公告，以及 FreeBSD 内核和用户空间的重大变更，并简要说明升级时需要注意的事项。

## 引言

本文档包含 FreeBSD 12.4-RELEASE 的发行说明，介绍 FreeBSD 近期新增、修改或删除的功能，并提供从旧版 FreeBSD 升级的说明。

这些发行说明所适用的发行版，代表 12-STABLE 开发分支自创建以来的最新节点。有关该分支上预构建二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

这些发行说明所适用的发行版，代表 12-STABLE 开发分支上自 12.3-RELEASE 以来的一个节点。12.4-RELEASE 预计是 12-STABLE 分支的最后一个发行版。有关该分支上预构建二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

FreeBSD 12.4-RELEASE 是一个正式发行版，可从 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/) 或其任一镜像站获取。有关获取此发行版（或其他发行版）的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)中的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 前查阅发行勘误。勘误文档会收录发行周期后期或发行后发现的“最新”信息，通常包括已知缺陷、安全公告和文档更正。FreeBSD 12.4-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 12.3-RELEASE 以来 FreeBSD 中最值得用户注意的新增或变更功能。一般而言，除非特别标注为已合并（MERGED）的特性，此处所述的变更仅存在于 12-STABLE 分支。

典型的发行说明条目会记录 12.3-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复，或第三方软件升级，也可能列出主要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具，可在各 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为 FreeBSD 官方发行版一部分分发的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机能够连接互联网。

也支持从旧版本进行基于源码的升级（即重新编译 FreeBSD 基本系统），请按照 **/usr/src/UPDATING** 中的说明操作。

> **重要**：
>
> 只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 12.3-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-22:02.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:02.wifi.asc) | 2022 年 3 月 15 日 | 多个 WiFi 问题 |
| [FreeBSD-SA-22:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:03.openssl.asc) | 2022 年 3 月 15 日 | OpenSSL 证书解析无限循环 |
| [FreeBSD-SA-22:04.netmap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:04.netmap.asc) | 2022 年 4 月 6 日 | netmap 中可能的 Jail 逃逸漏洞 |
| [FreeBSD-SA-22:05.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:05.bhyve.asc) | 2022 年 4 月 6 日 | bhyve e82545 设备模拟越界写入 |
| [FreeBSD-SA-22:06.ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:06.ioctl.asc) | 2022 年 4 月 6 日 | mpr/mps/mpt 驱动 ioctl 堆越界写入 |
| [FreeBSD-SA-22:07.wifi_meshid](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:07.wifi_meshid.asc) | 2022 年 4 月 6 日 | 802.11 堆缓冲区溢出 |
| [FreeBSD-SA-22:08.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:08.zlib.asc) | 2022 年 4 月 6 日 | zlib 压缩越界写入 |
| [FreeBSD-SA-22:09.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:09.elf.asc) | 2022 年 8 月 9 日 | `elf_note_prpsinfo()` 中的越界读取 |
| [FreeBSD-SA-22:10.aio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:10.aio.asc) | 2022 年 8 月 9 日 | AIO 凭据引用计数泄漏 |
| [FreeBSD-SA-22:11.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:11.vm.asc) | 2022 年 8 月 9 日 | 过时的虚拟内存映射导致内存信息泄露 |
| [FreeBSD-SA-22:13.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:13.zlib.asc) | 2022 年 8 月 30 日 | zlib 堆缓冲区溢出 |
| [FreeBSD-SA-22:14.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:14.heimdal.asc) | 2022 年 11 月 29 日（修订） | Heimdal 中的多个漏洞 |
| [FreeBSD-SA-22:15.ping](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:15.ping.asc) | 2022 年 11 月 29 日 | **ping(8)** 中的栈溢出 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-22:02.xsave](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:02.xsave.asc) | 2022 年 1 月 11 日 | XSAVE 状态大小不正确 |
| [FreeBSD-EN-22:03.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:03.hyperv.asc) | 2022 年 1 月 11 日 | 与部分 Hyper-V 版本的 vPCI 兼容性改进 |
| [FreeBSD-EN-22:04.pcid](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:04.pcid.asc) | 2022 年 1 月 11 日 | PCID 模式失效处理不正确 |
| [FreeBSD-EN-22:06.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:06.libalias.asc) | 2022 年 1 月 11 日 | libalias 中 IPv4 分片数据包处理不正确 |
| [FreeBSD-EN-22:08.i386](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:08.i386.asc) | 2022 年 2 月 1 日 | i386 TLB 失效逻辑中的回归 |
| [FreeBSD-EN-22:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:09.freebsd-update.asc) | 2022 年 3 月 15 日 | freebsd-update 创建了错误的启动环境 |
| [FreeBSD-EN-22:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:14.tzdata.asc) | 2022 年 3 月 22 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:17.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:17.cam.asc) | 2022 年 8 月 9 日 | SCSI 错误恢复期间的内核内存损坏 |
| [FreeBSD-EN-22:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:20.tzdata.asc) | 2022 年 8 月 30 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:22.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:22.tzdata.asc) | 2022 年 11 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:28.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:28.heimdal.asc) | 2022 年 11 月 29 日 | Heimdal KDC 中的回归 |

## 用户空间

本节介绍用户空间应用程序、第三方软件和系统工具的变更与新增内容。

### 用户空间应用程序变更

[ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 工具不再覆盖标准输出流指针，以兼容 musl 库；同时弃用了 `-T` 选项。[21a6c9bd6f2f](https://cgit.freebsd.org/src/commit/?id=21a6c9bd6f2f962ce22e17b99e2c1d6afa15a5e3)（由 FreeBSD 基金会赞助）

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具现在能检测由 `-R` 选项导致的无限递归并将其终止。[b57954717ddf](https://cgit.freebsd.org/src/commit/?id=b57954717ddfe52be9e18591d302c61e50db0aa6) [a605ca25ef68](https://cgit.freebsd.org/src/commit/?id=a605ca25ef681452e25622a44917cbb5033eaae4)（由 Klara, Inc. 赞助）

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具现在会正确遵循 `-H`、`-L` 和 `-P` 选项。尤其值得注意的是，当指定 `-H` 或 `-P` 时，遍历过程中遇到的符号链接不再被解析。[1d9f60b05128](https://cgit.freebsd.org/src/commit/?id=1d9f60b0512802806d3dea3c5fcc6a0d8780259f)（由 Klara, Inc. 赞助）

按照 POSIX 的规定，[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具现在允许在未指定 `-R` 时使用 `-P`。[19413ce66cc0](https://cgit.freebsd.org/src/commit/?id=19413ce66cc02d676e0778eb9519284e47d7d8e1)

[df(1)](https://man.freebsd.org/cgi/man.cgi?query=df&sektion=1&format=html) 工具现在支持同时使用 `-l` 和 `-t` 选项。若两者都指定，`-t` 选项的参数列表将应用于本地文件系统的选择结果之上。[741b90dc69ee](https://cgit.freebsd.org/src/commit/?id=741b90dc69ee9e9f3bbd2b0548ea214030c4ea34)

若未做任何更改，[elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 工具将不再改动文件。[e048bd5c0954](https://cgit.freebsd.org/src/commit/?id=e048bd5c0954814f72e04df8b7b7ff183da45a19)（由 FreeBSD 基金会赞助）

[elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 工具现在会检测主机字节序是否与目标字节序不同；若不同，则交换 ELF note 字段的字节顺序，而不是直接失败。[c7d961a39893](https://cgit.freebsd.org/src/commit/?id=c7d961a398937a851e3b28fe35f6effda5993405)（由 Stormshield 赞助）

[elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 工具的手册页得到若干改进。[f3cdcf235966](https://cgit.freebsd.org/src/commit/?id=f3cdcf235966b9c39a0ce8147e4148ecc6bf272e)（由 FreeBSD 基金会赞助）

[elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 工具修复了若干缺陷，涉及对多个文件执行多项功能操作、多次指定 `-e`，以及 `-e` 选项的错误处理。[bbb92ab05fa2](https://cgit.freebsd.org/src/commit/?id=bbb92ab05fa2d039905ef988ca31b4356b01d964) [a528bad95e0c](https://cgit.freebsd.org/src/commit/?id=a528bad95e0c80fe612051076d53b8bc8283e239) [d3cbb4745a13](https://cgit.freebsd.org/src/commit/?id=d3cbb4745a13d5155597e66281efa05cb6a7c72a)（由 FreeBSD 基金会赞助）

[fsck_ufs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ufs&sektion=8&format=html) 工具修复了与 [gjournal(8)](https://man.freebsd.org/cgi/man.cgi?query=gjournal&sektion=8&format=html) 一起使用时发生段错误的缺陷。[f8145bd4bcc0](https://cgit.freebsd.org/src/commit/?id=f8145bd4bcc025fbb1750d9daf75e92916db4192)

若文件系统已达到请求的大小，[growfs(8)](https://man.freebsd.org/cgi/man.cgi?query=growfs&sektion=8&format=html) 工具将不再报错。[11f45b8f8009](https://cgit.freebsd.org/src/commit/?id=11f45b8f800975e0484940430b988b2006caf1e4)（由 FreeBSD 基金会赞助）

[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 工具新增了若干健全性检查。[0f2244008573](https://cgit.freebsd.org/src/commit/?id=0f2244008573e4a3d8dd4131972eefbf1bec681e) [b5c577931db1](https://cgit.freebsd.org/src/commit/?id=b5c577931db12c68f5a20fa11c9502049c3cdb40) [5ad7804beb38](https://cgit.freebsd.org/src/commit/?id=5ad7804beb38fdc23f0f161484f5469e38c8fade) [c0ea059da22f](https://cgit.freebsd.org/src/commit/?id=c0ea059da22f0f1f20ee43db536a74032f140429)

[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 工具修复了验证 `FilesAvail` 等属性时的一个缺陷。[b386392ea909](https://cgit.freebsd.org/src/commit/?id=b386392ea909bff2d4b3c46d43ba9c1ee3217e42)

[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 工具修复了 NFSv4.1/4.2 会话槽释放相关的一个缺陷。[81091a7ca11a](https://cgit.freebsd.org/src/commit/?id=81091a7ca11acd5adcc673ffd06f8e08791386ea)

[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 工具修复了 pNFS 服务器处理 Open/Create 时的一个缺陷。[d5c176ad6a7b](https://cgit.freebsd.org/src/commit/?id=d5c176ad6a7b0cd78e3b893284b292e18ecb804f)

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 工具现在会读取更多配置文件：先加载 **/etc/profile.d** 下的每个 `.sh` 文件，再加载 **/usr/local/etc/profile**，然后加载 **/usr/local/etc/profile.d/** 下的每个 `.sh` 文件。[73ab1c87c208](https://cgit.freebsd.org/src/commit/?id=73ab1c87c208dbb0609be572eb31591353d71e07)

[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 工具现在使用 [getopt(3)](https://man.freebsd.org/cgi/man.cgi?query=getopt&sektion=3&format=html) 处理选项。[081853844bd4](https://cgit.freebsd.org/src/commit/?id=081853844bd4c43a59ac22357d41bb3abc39a45a)

[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 工具的文档得到改进。[940db7edacb2](https://cgit.freebsd.org/src/commit/?id=940db7edacb21a513924472f6cf4eec6a5e75090)

[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 工具新增了 `-v` 选项。[bb0b7f405138](https://cgit.freebsd.org/src/commit/?id=bb0b7f405138c1bf208a619847aba4132ae37a19) [1cab5dac1c2d](https://cgit.freebsd.org/src/commit/?id=1cab5dac1c2d542f5f6d6719b6efd635264b2e34)

### 第三方软件

[blacklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blacklistd&sektion=8&format=html) 守护进程现在能处理大小为 0 的消息。[5f7ae464db5b](https://cgit.freebsd.org/src/commit/?id=5f7ae464db5bd1527a844c228afc269cedb6822c)

[dma(8)](https://man.freebsd.org/cgi/man.cgi?query=dma&sektion=8&format=html) 工具已更新至 2022-01-27 快照。[27941a274ebf](https://cgit.freebsd.org/src/commit/?id=27941a274ebff0dbe94964e584101fece7967d96)

若以无效的（零）`argc` 调用，[dma(8)](https://man.freebsd.org/cgi/man.cgi?query=dma&sektion=8&format=html) 邮件代理现在会退出。[647d3bf17cd9](https://cgit.freebsd.org/src/commit/?id=647d3bf17cd907ded624dccf4fe4567924c4f399)（由 FreeBSD 基金会赞助）

按照 RFC2822 的规定，[dma(8)](https://man.freebsd.org/cgi/man.cgi?query=dma&sektion=8&format=html) 邮件代理现在将行长度限制为 998 个字符。[5c1ee92b0eba](https://cgit.freebsd.org/src/commit/?id=5c1ee92b0ebab49577d065baf7f37a8ffcde4259)（由 FreeBSD 基金会赞助）

用于解析 XML 的 expat C 库已更新至 2.4.9 版。[8a7b2fbbaae4](https://cgit.freebsd.org/src/commit/?id=8a7b2fbbaae423161ba8f92b0cff6f710d12b2a7)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至 5.43 版。[91f1a04f9baa](https://cgit.freebsd.org/src/commit/?id=91f1a04f9baab59eb289a6a6f7213a5f83ba856b)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库已更新至 3.6.0 版。[bbc312a1ec99](https://cgit.freebsd.org/src/commit/?id=bbc312a1ec992ad32d02df7dfbea216b7cd095eb)

LLVM 工具链套件已更新至 13.0.0 版。[838e2fa19531](https://cgit.freebsd.org/src/commit/?id=838e2fa19531c45727938a9160cdd78ecedf8c92)

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 工具已更新至 1.14.6 版。[6ec92eb155fb](https://cgit.freebsd.org/src/commit/?id=6ec92eb155fbdd860c824cf6478554d08b74d160)

OpenBSM 修复了 `au_read_rec` 错误处理路径中调用 `free()` 的缺陷。[990aa6476eec](https://cgit.freebsd.org/src/commit/?id=990aa6476eec17339c170ac12f75fc253e8ec4c8)

OpenSSL 已更新至 1.1.1q。[c83325e95a98](https://cgit.freebsd.org/src/commit/?id=c83325e95a98991ec46e0c881559d3dbfaf36081)

OpenSSH 已更新至 9.1p1。[50cb877af1fb](https://cgit.freebsd.org/src/commit/?id=50cb877af1fb6de40baa305dca93afdbd4de6568)（由 FreeBSD 基金会赞助）

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 邮件传输代理修复了使用 cyrus-sasl-2.1.28 进行认证时的缺陷。[1ccfac2381c3](https://cgit.freebsd.org/src/commit/?id=1ccfac2381c3a8a399be260377bb9181d4590a6c)（由 FreeBSD 基金会赞助）

[sqlite3(1)](https://man.freebsd.org/cgi/man.cgi?query=sqlite3&sektion=1&format=html) 工具已更新至 3.39.3 版。[25fd07c106d8](https://cgit.freebsd.org/src/commit/?id=25fd07c106d82b13f6c618d129cb850a6b366228)

[telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 工具现在会静默忽略无效的 `set ' '` 和 `help help` 命令，而不再发生段错误。[eeadef8fd523](https://cgit.freebsd.org/src/commit/?id=eeadef8fd52388bb9345df0ef472e0e7feca4afa)

[telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 工具修复了 CVE-2020-39028。[f2aa49e7fda5](https://cgit.freebsd.org/src/commit/?id=f2aa49e7fda515163da188ec75dba223e2e52216)

[telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 工具修复了 CVE-2020-10188。[229863871f52](https://cgit.freebsd.org/src/commit/?id=229863871f52ee8f1a08f40c330eeb9e8bab9bb3)

[telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 守护进程已弃用。[616b1b813891](https://cgit.freebsd.org/src/commit/?id=616b1b813891d469afc82df175cf50817d03ba25)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具现在允许用户在规则上设置编号，该编号将作为 pflog 头部的一部分呈现。[7f944794868f](https://cgit.freebsd.org/src/commit/?id=7f944794868f49c59449086a3755d72e7f747e41)（由 Rubicon Communications, LLC（“Netgate”）赞助）

tzdata 信息已更新，以修正斐济和巴勒斯坦的夏令时（DST）。[74a0f31dbbd0](https://cgit.freebsd.org/src/commit/?id=74a0f31dbbd0b32689d63d8c965c611bdfc4da2f) [89e293e5dcb4](https://cgit.freebsd.org/src/commit/?id=89e293e5dcb42e1fd312aab79d045c3eaa017bb6)

tzdata 2022f 已导入源码树。[df5c24d59089](https://cgit.freebsd.org/src/commit/?id=df5c24d590895801e3d62494e1a350f4fed6a4f6)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 工具已更新至 1.16.3 版。[51206a8d11ae](https://cgit.freebsd.org/src/commit/?id=51206a8d11ae17ee3a64c51a1afc7e5bf7881da4)

wpa 已更新至 2.10 版，其中包含 hostapd 2.10。[ea5113953168](https://cgit.freebsd.org/src/commit/?id=ea5113953168dcc26fce5f602c563fc0eebd2fe7)

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数变更。

### 内核通用变更

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 框架修复了 arm64 上计数器/中断状态初始化的一个缺陷。[c8a4404da737](https://cgit.freebsd.org/src/commit/?id=c8a4404da737ea7e859287094de38953a84bdd68)（由 FreeBSD 基金会赞助）

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 框架新增了 Intel Comet、Ice、Tiger 和 Rocket Lake CPU 的 ID。[d2138bddf3ec](https://cgit.freebsd.org/src/commit/?id=d2138bddf3ecf171dfe8a92f2cf74f9487b09630)

[iflib(4)](https://man.freebsd.org/cgi/man.cgi?query=iflib&sektion=4&format=html) 网络接口修复了若干数据竞争，这些竞争曾导致使用 vmxnet3 驱动的 VMware 客户机崩溃。[f43d2e1199b9](https://cgit.freebsd.org/src/commit/?id=f43d2e1199b9fd265b72281d2779e2554fa7cb6d)

[iflib(4)](https://man.freebsd.org/cgi/man.cgi?query=iflib&sektion=4&format=html) 网络接口修复了驱动中的 VLAN 处理。[cf101bd5ceeb](https://cgit.freebsd.org/src/commit/?id=cf101bd5ceebe2b2d229faa949dbf3e146d04382)

[iflib(4)](https://man.freebsd.org/cgi/man.cgi?query=iflib&sektion=4&format=html) 网络接口驱动框架修复了一处锁顺序反转（LOR）。[ea25a6af57e0](https://cgit.freebsd.org/src/commit/?id=ea25a6af57e0ce1551341e3b1652233cdb11bee1)

[net80211(4)](https://man.freebsd.org/cgi/man.cgi?query=net80211&sektion=4&format=html) 接口针对 A-MSDU 设计缺陷（CVE-2020-24588）加入了一些缓解措施。[76ee776f4d9f](https://cgit.freebsd.org/src/commit/?id=76ee776f4d9f146f7a97ac9bab388c51a1c787c9)

[net80211(4)](https://man.freebsd.org/cgi/man.cgi?query=net80211&sektion=4&format=html) 接口现在会拒绝明文与加密混合的分片（CVE-2020-26147）。[00cd5a2f614a](https://cgit.freebsd.org/src/commit/?id=00cd5a2f614ae2cf1daa30cde7f91de9cdde2393)

[net80211(4)](https://man.freebsd.org/cgi/man.cgi?query=net80211&sektion=4&format=html) 接口现在会阻止通过 A-MSDU RFC1042/EAPOL 帧注入明文（CVE-2020-26144）。[2d09e4366b67](https://cgit.freebsd.org/src/commit/?id=2d09e4366b67dd719ebae5390436868e5430d833)

[net80211(4)](https://man.freebsd.org/cgi/man.cgi?query=net80211&sektion=4&format=html) 接口改进了多项校验，包括 SSID 长度和 Mesh ID 长度。[f4d0e8787a09](https://cgit.freebsd.org/src/commit/?id=f4d0e8787a09f4cdfb856924aaca97f1c78b65b1) [e7c990ba3f8d](https://cgit.freebsd.org/src/commit/?id=e7c990ba3f8de8c4882390cad9b01a9fa25ad068)

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 框架现在能确保 ICMP 错误中的源/目的 IP 地址正确。[a50876f0ac7a](https://cgit.freebsd.org/src/commit/?id=a50876f0ac7a5839531c0c169cb1c88bc6e13389)（由 Rubicon Communications, LLC（“Netgate”）赞助）

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 框架修复了若干内存泄漏。[329c9b9da592](https://cgit.freebsd.org/src/commit/?id=329c9b9da5928e0a2de0014c4f6a254ceae299ec)

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 框架改进了对经 [pfsync(4)](https://man.freebsd.org/cgi/man.cgi?query=pfsync&sektion=4&format=html) 同步状态的 route-to 处理。[592b4f93632a](https://cgit.freebsd.org/src/commit/?id=592b4f93632aa1e0bfd9f28ccfd4ab46ecc99bf4)（由 Orange Business Services 赞助）

[sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器修复了将 `kern.sched.interact` 设为大于 32 时丢失精度的一个缺陷。[b7eded5ea1f1](https://cgit.freebsd.org/src/commit/?id=b7eded5ea1f1b051489627989c13d9e48521ed9f)

vm 子系统修复了一个问题：当它误以为无法提供足够合适的页面时，会破坏 vm 预留。[46549e319c52](https://cgit.freebsd.org/src/commit/?id=46549e319c5257c1305d78930b81ef022fa2e178)

DVD 安装镜像修复了符号链接，以便更轻松地使用光盘上的软件包。[7b05f19e9708](https://cgit.freebsd.org/src/commit/?id=7b05f19e9708)（由 Rubicon Communications, LLC（“Netgate”）赞助）

## 设备与驱动

### 设备驱动程序

用于 x86 CPU 上 AES 和 SHA 加速器的 [aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html) 驱动修复了可能越界访问的一个缺陷。[83d0a7763a92](https://cgit.freebsd.org/src/commit/?id=83d0a7763a92b893875548812d2a3aea651e971f)（由 FreeBSD 基金会赞助）

用于 Allwinner SoC 中 SPI 控制器的 [aw_spi(4)](https://man.freebsd.org/cgi/man.cgi?query=aw_spi&sektion=4&format=html) 驱动改进了 I/O 稳定性，可应对 TX FIFO 下溢和 RX FIFO 溢出。[1e7b0dc00076](https://cgit.freebsd.org/src/commit/?id=1e7b0dc0007601b14ed656150b322498cd8c0fde)

[carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 协议现在能妥善处理 `net.inet.carp.demotion` 的负值。[1c16de99bd7d](https://cgit.freebsd.org/src/commit/?id=1c16de99bd7ddddad9d5877ba0f91aa2a2f57eb3)（由 Modirum MDPay 赞助）

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 内核驱动已更新至 2.6.1。[1a97579ae67a](https://cgit.freebsd.org/src/commit/?id=1a97579ae67a7df256a45f0647337c30475d376b)（由 Amazon, Inc. 赞助）

[if_epair(4)](https://man.freebsd.org/cgi/man.cgi?query=if_epair&sektion=4&format=html) 驱动现在允许使用多个核心处理流量，以提升性能。[092da35a0d80](https://cgit.freebsd.org/src/commit/?id=092da35a0d80af7a3e5c5c22cbeddb6cffbd9524)（由 Orange Business Services 赞助）

[if_gif(4)](https://man.freebsd.org/cgi/man.cgi?query=if_gif&sektion=4&format=html) 隧道接口修复了关机时发生 panic 的问题。[b4a51fd9c124](https://cgit.freebsd.org/src/commit/?id=b4a51fd9c12493e9e7ca6e2ac572ec41d99a941c)（由 Rubicon Communications, LLC（“Netgate”）赞助）

[if_pflog(4)](https://man.freebsd.org/cgi/man.cgi?query=if_pflog&sektion=4&format=html) 设备修复了数据包长度相关的一个缺陷。[d41caea44ba9](https://cgit.freebsd.org/src/commit/?id=d41caea44ba9f676b72d9a27d53de520ef61e196)（由 Rubicon Communications, LLC（“Netgate”）赞助）

[if_vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=if_vlan&sektion=4&format=html) 网络接口修复了一个缺陷，避免在添加和删除条目时造成哈希表频繁重建。[a5f19abeb719](https://cgit.freebsd.org/src/commit/?id=a5f19abeb7191cb3cd89f06ff0eb150b89d6b8bf)（由 NetApp, Inc. 赞助）

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 以太网控制器修复了一个缺陷，该缺陷会导致更改过滤器时无法正确更新 RCTL。[73e1138208a5](https://cgit.freebsd.org/src/commit/?id=73e1138208a5888aaabfc44d8e48aa04554c9146)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动修复了 VLAN 硬件过滤相关的若干问题。[83ca71099913](https://cgit.freebsd.org/src/commit/?id=83ca71099913c3524d66cbc4ed45d840ade29a5a)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动修复了若干 panic。[749c7da9b9b4](https://cgit.freebsd.org/src/commit/?id=749c7da9b9b45949c2aae76bffafb626e7316b06)

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 修复了固件更新期间发生的一次 panic。[956f15e74d66](https://cgit.freebsd.org/src/commit/?id=956f15e74d66c7f9cfd35a8ac553c48fb5624b56)

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 和 [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动实现了更稳健的设备映射。[9d842d84f49a](https://cgit.freebsd.org/src/commit/?id=9d842d84f49af6d4aacaea694dcaea4173522684)（由 iXsystems, Inc. 赞助）

[ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 设备驱动修复了一处内存泄漏。[12e6cbd15853](https://cgit.freebsd.org/src/commit/?id=12e6cbd158530259d951e3e246a52ddc57fa644b)

[ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 设备驱动修复了两个释放后使用（use-after-free）缺陷。[241d13765504](https://cgit.freebsd.org/src/commit/?id=241d1376550452d2da5eb80e9ee5d84ae567dd7b) [fa3e66e9f7cd](https://cgit.freebsd.org/src/commit/?id=fa3e66e9f7cd903050454fc284e2709a9e28e651)

[ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 设备驱动修复了可能的空指针解引用。[9199f5e0ba5c](https://cgit.freebsd.org/src/commit/?id=9199f5e0ba5c20e2f170b549a743a550d9b38ec8)

[pfsync(4)](https://man.freebsd.org/cgi/man.cgi?query=pfsync&sektion=4&format=html) 伪设备修复了若干锁定缺陷。[7164b77ce2f3](https://cgit.freebsd.org/src/commit/?id=7164b77ce2f3ecc3697a5ea9a225ff15a6a421ab)（由 Rubicon Communications, LLC（“Netgate”）赞助）

[pfsync(4)](https://man.freebsd.org/cgi/man.cgi?query=pfsync&sektion=4&format=html) 伪设备修复了若干 NULL 检查缺陷。[bbbe18b31795](https://cgit.freebsd.org/src/commit/?id=bbbe18b317956f3e0d87a277acc1941222fa8eb9) [f3b722fed330](https://cgit.freebsd.org/src/commit/?id=f3b722fed330ee3a08a21947d6b4cf2fb70cc562)（由 Rubicon Communications, LLC（“Netgate”）赞助）

[pfsync(4)](https://man.freebsd.org/cgi/man.cgi?query=pfsync&sektion=4&format=html) 伪设备修复了延迟模式（defer mode）的一个缺陷。[c36006be5424](https://cgit.freebsd.org/src/commit/?id=c36006be54242b3c4e07ac646bebb642555e5905)（由 Rubicon Communications, LLC（“Netgate”）赞助）

按照 Intel 文档，x86 上的 [random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 驱动现在在可用时优先使用 RDSEED，而非 RDRAND。[a68e606c402e](https://cgit.freebsd.org/src/commit/?id=a68e606c402ea5ce2c8257d0566e6f397594aa54)

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 设备得到若干改进，使熵源注销操作现在是安全的。[7878a69e0415](https://cgit.freebsd.org/src/commit/?id=7878a69e0415251e4c7a0d3447f998207258ad41)

[rk_i2c(4)](https://man.freebsd.org/cgi/man.cgi?query=rk_i2c&sektion=4&format=html) 驱动得到多项改进，其中包括将一次可发送的字节数提高到 32。[342d73431ee5](https://cgit.freebsd.org/src/commit/?id=342d73431ee555ae9a62820c28a39ee53cffc9e5)

[snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html) USB 音频和 MIDI 驱动修复了 iFeature 相关的若干字符串计算。[43a03be0bb50](https://cgit.freebsd.org/src/commit/?id=43a03be0bb5070b445b1c16d17b1791d345ec5d0)（由 NVIDIA Networking 赞助）

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 驱动修复了一个释放后使用缺陷。[bb9bee1ffbb2](https://cgit.freebsd.org/src/commit/?id=bb9bee1ffbb27f903bfd2c11d681d331bea727ea)（由 NVIDIA Networking 赞助）

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 虚拟终端控制台驱动修复了双击选择行首/行末单词时的一个缺陷。[caeade0e00d5](https://cgit.freebsd.org/src/commit/?id=caeade0e00d50ec7a2392a3d28d85f2ec535344b)（由 FreeBSD 基金会赞助）

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 虚拟终端控制台驱动修复了颜色数超过 4 种的像素块显示不正确的问题。[4e4e477d89fd](https://cgit.freebsd.org/src/commit/?id=4e4e477d89fd0333425ed4623858082bdb58ffe7)（由 FreeBSD 基金会赞助）

## 存储

本节介绍本地和网络文件系统及其他存储子系统的变更与新增内容。

### 通用存储

用户空间文件系统 [fusefs(5)](https://man.freebsd.org/cgi/man.cgi?query=fusefs&sektion=5&format=html) 修复了一处竞争条件。[c85846ea3ea5](https://cgit.freebsd.org/src/commit/?id=c85846ea3ea531affb80edb2c982017d35b5a40f)

用户空间文件系统 [fusefs(5)](https://man.freebsd.org/cgi/man.cgi?query=fusefs&sektion=5&format=html) 修复了 VOP_RECLAIM 相关的若干缺陷。[4d5fb17274aa](https://cgit.freebsd.org/src/commit/?id=4d5fb17274aa868561e99d714b75f0ddee446948)

[fusefs(5)](https://man.freebsd.org/cgi/man.cgi?query=fusefs&sektion=5&format=html) 文件系统修复了一处未定义变量访问。[20004b265add](https://cgit.freebsd.org/src/commit/?id=20004b265add4425851a0ee3bbef0139b0baae6d)（由 Axcient 赞助）

NFS 客户端代码修复了强制卸载时陷入循环的问题。[00e9bc2d937f](https://cgit.freebsd.org/src/commit/?id=00e9bc2d937fd8de6638c4a5669e78f04cd94110)

NFS 客户端代码修复了若干缺陷，其中包括两个释放后使用缺陷。[04c2ce41e3fc](https://cgit.freebsd.org/src/commit/?id=04c2ce41e3fcdef045eeea9f338f6b0eb547f64d) [22d6238a0473](https://cgit.freebsd.org/src/commit/?id=22d6238a047311edf01df8b1b04bb2af3c99ae15)

NFS 客户端代码修复了一处竞争条件。[ca826694e3b0](https://cgit.freebsd.org/src/commit/?id=ca826694e3b08133b9e16744e1178863cfc4c16b)

## 引导加载程序变更

本节介绍引导加载程序、引导菜单及其他引导相关变更。

### 引导加载程序变更

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 通用网络

[dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 系统设施修复了一处越界缺陷。[55351c2620c5](https://cgit.freebsd.org/src/commit/?id=55351c2620c5c9387cacc47def0f8c0bcec237f0)（由 FreeBSD 基金会赞助）

[dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 系统设施修复了套接字选项长度验证相关的一个缺陷。[3f22f161b936](https://cgit.freebsd.org/src/commit/?id=3f22f161b936b6279a68d6e9439b30f2abb50cad)（由 FreeBSD 基金会赞助）

[ipfilter(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfilter&sektion=4&format=html) 包过滤器新增了 `DT5` 和 `SDT` [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 探测点。[67b86b71c19c](https://cgit.freebsd.org/src/commit/?id=67b86b71c19ce44dd98cd63f6f684354cd0f351e) [09aa9a1f82bf](https://cgit.freebsd.org/src/commit/?id=09aa9a1f82bfccfd7e87dcf7f2bf055d2c137b52)

为提高安全性，[ipfilter(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfilter&sektion=4&format=html) 现在仅允许拥有独立 VNET 的 Jail 操作 ipfilter 规则、NAT 表和 ippool。[ed86cf0121f9](https://cgit.freebsd.org/src/commit/?id=ed86cf0121f9a28e754f605c5be6c6576cde6c64)

[ipfilter(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfilter&sektion=4&format=html) 包过滤器现在能以 ippool.conf 格式导出 ippool 的副本。[95dfabe85a54](https://cgit.freebsd.org/src/commit/?id=95dfabe85a544f77c926ce799442da5c1ff05756)

[netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html) 框架修复了整数溢出相关的一个缺陷（CVE-2022-23085）。[95602165e33a](https://cgit.freebsd.org/src/commit/?id=95602165e33a3045a27245cc1e61e67bf4feeed1)

[netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html) 框架修复了一处 TOCTOU 漏洞（CVE-2022-23084）。[6fa8af618475](https://cgit.freebsd.org/src/commit/?id=6fa8af618475024262fc99b0f0e6c2aa0e1340fe)
