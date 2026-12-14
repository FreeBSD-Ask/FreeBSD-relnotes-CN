# FreeBSD 8.0-RELEASE 发行公告

日期：2009 年 11 月 25 日

FreeBSD 发布工程团队很高兴地宣布 FreeBSD 8.0-RELEASE 现已可用。此版本开启了新的 8-STABLE 分支，改进了 FreeBSD 7.X 的功能并引入了许多新特性。部分亮点：

- Xen Dom-U、VirtualBox 客户机和主机、层级式 Jail。
- NFSv3 GSSAPI 支持，实验性的 NFSv4 客户端和服务器。
- 802.11s D3.03 无线 mesh 网络和虚拟接入点支持。
- ZFS 不再处于实验状态。
- 从零重写 USB，包括 USB target 支持。
- 在许多领域持续改进 SMP 可扩展性，尤其是 VFS。
- 修订后的网络链路层子系统。
- 实验性的 MIPS 架构支持。

[新闻稿](https://www.freebsd.org/releases/8.0R/pressrelease/)包含关于此版本的更多信息。

新功能和已知问题的完整列表，请参阅在线发行说明和勘误列表：

- <http://www.FreeBSD.org/releases/8.0R/relnotes.html>
- <http://www.FreeBSD.org/releases/8.0R/errata.html>

关于 FreeBSD 发布工程活动的更多信息，请参阅：

- <http://www.FreeBSD.org/releng/>

## 奉献

FreeBSD 项目将本版本献给 Jean-Marc Zucconi（jmz@）和 John Birrell（jb@）的记忆，他们分别于 2009 年 5 月和 11 月去世。Jean-Marc 和 John 自 20 世纪 90 年代中期起都是 FreeBSD 提交者，为操作系统做出了广泛贡献。我们将怀念他们。

## 可用性

FreeBSD 8.0-RELEASE 现已可用于 amd64、i386、ia64、pc98、powerpc 和 sparc64 架构。

FreeBSD 8.0 可以从可引导 ISO 镜像安装，或通过网络安装。某些架构（目前为 amd64 和 i386）还支持从 USB 存储盘安装。所需文件可通过 FTP 或 BitTorrent 下载，如下文各节所述。虽然一些较小的 FTP 镜像可能不包含所有架构，但它们通常都会包含较常见的架构，如 amd64 和 i386。

发行版 ISO 和存储盘镜像的 MD5 与 SHA256 哈希值附于本消息末尾。

发行版所提供各镜像的用途如下：

**dvd1**

包含安装 FreeBSD 基本操作系统所需的全部内容、一组预构建的软件包以及文档。它还支持引导进入基于“livefs”的救援模式。如果你能刻录并使用 DVD 尺寸的介质，这应该就是你所需要的一切。

**disc1**

包含 FreeBSD 基本操作系统和适用于 CDROM 尺寸介质的文档软件包。没有其他软件包。

**livefs**

包含引导进入基于“livefs”的救援模式的支持，但不支持从 CD 本身进行安装。它旨在帮助救援现有系统，但如有必要也可用于进行基于网络的安装。

**bootonly**

支持使用 CDROM 驱动器引导机器，但不包含从 CD 本身安装 FreeBSD 的支持。从 CD 引导后，你需要执行基于网络的安装（例如从 FTP 服务器）。

**memstick**

可写入 USB 存储盘（闪存盘），用于在能够从 USB 驱动器引导的机器上进行安装。它还支持引导进入基于“livefs”的救援模式。提供文档软件包，但不提供其他软件包。

以下示例说明如何使用 memstick 镜像：假设 USB 驱动器在你的机器上显示为 **/dev/da0**，类似这样的命令应该可行：

```sh
# dd if=8.0-RELEASE-amd64-memstick.img of=/dev/da0 bs=10240 conv=sync
```

请小心确保目标（of=）正确。

FreeBSD 8.0-RELEASE 也可从多家供应商处购买 CD-ROM 或 DVD。将提供基于 FreeBSD 8.0 产品的供应商之一是：

- FreeBSD Mall, Inc. <http://www.freebsdmall.com/>

## BitTorrent

8.0-RELEASE ISO 可通过 BitTorrent 获取。用于下载镜像的种子文件集合位于：

- <http://torrents.FreeBSD.org:8080/>

## FTP

截至本公告发布时，以下 FTP 站点提供 FreeBSD 8.0-RELEASE。

- <ftp://ftp.freebsd.org/pub/FreeBSD/>
- <ftp://ftp1.freebsd.org/pub/FreeBSD/>
- <ftp://ftp5.freebsd.org/pub/FreeBSD/>
- <ftp://ftp10.freebsd.org/pub/FreeBSD/>
- <ftp://ftp13.freebsd.org/pub/FreeBSD/>
- <ftp://ftp14.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.br.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.cz.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.dk.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.fr.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.jp.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.ru.freebsd.org/pub/FreeBSD/>
- <ftp://ftp1.ru.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.tw.freebsd.org/pub/FreeBSD/>
- <ftp://ftp4.tw.freebsd.org/pub/FreeBSD/>
- <ftp://ftp.uk.freebsd.org/pub/FreeBSD/>
- <ftp://ftp1.us.freebsd.org/pub/FreeBSD/>
- <ftp://ftp5.us.freebsd.org/pub/FreeBSD/>
- <ftp://ftp10.us.freebsd.org/pub/FreeBSD/>

不过在尝试这些站点之前，请先访问以下地址查看你所在地区的镜像：

- `ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

任何额外的镜像站点将被标记为 **ftp2**、**ftp3** 等。

关于 FreeBSD 镜像站点的更多信息，请见：

- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html>

有关安装 FreeBSD 的说明，请参阅 FreeBSD 手册第 2 章。它为初次接触 FreeBSD 的用户提供了完整的安装演练，可在线访问：

- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html>

## 从源代码更新

基于源代码进行更新的步骤在 FreeBSD 手册中有所描述：

- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/synching.html>
- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html>

用于更新源代码的分支标签是 `RELENG_8_0`。

## FreeBSD Update

**freebsd-update(8)** 实用工具支持对运行早期 FreeBSD 版本的 i386 和 amd64 系统进行二进制升级。运行 7.[012]-RELEASE、8.0-BETA[1234] 或 8.0-RC[123] 的系统可按如下方式升级：

```sh
# freebsd-update upgrade -r 8.0-RELEASE
```

在此过程中，FreeBSD Update 可能会要求用户协助合并某些配置文件，或确认自动执行的合并是否正确完成。

```sh
# freebsd-update install
```

在继续之前，必须使用新安装的内核重启系统。

```sh
# shutdown -r now
```

重启后，需要再次运行 freebsd-update 以安装新的用户空间组件：

```sh
# freebsd-update install
```

此时，从 FreeBSD 8.0-BETA2 或更早版本升级的用户会收到 freebsd-update 的提示，要求由于系统库的更新而重新构建所有第三方应用程序（例如从 Ports 树安装的 Port）。请参阅：

- <http://www.daemonology.net/blog/2009-07-11-freebsd-update-to-8.0-beta1.html>

以了解更多细节。在更新已安装的第三方应用程序之后（再次说明，仅在 freebsd-update 打印消息表明需要这样做时），再次运行 freebsd-update，以便它删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 8.0-RELEASE：

```sh
# shutdown -r now
```

## 支持

FreeBSD 安全团队目前计划支持 FreeBSD 8.0 至 2010 年 11 月 30 日。有关安全团队及其对各 FreeBSD 分支支持情况的更多信息，请参阅：

- <http://www.FreeBSD.org/security/>

## 致谢

许多公司捐赠了设备、网络接入或工时以支持 FreeBSD 8.0 的发布工程活动，包括 FreeBSD 基金会、Hewlett-Packard、Yahoo!、NetApp、Internet Systems Consortium 和 Sentex Communications。

8.0-RELEASE 的发布工程团队包括：

| 成员 | 职责 |
| :--- | :--- |
| Ken Smith <kensmith@FreeBSD.org> | 发布工程、amd64、i386、sparc64 发行版构建、镜像站点协调 |
| Robert Watson <rwatson@FreeBSD.org> | 发布工程、安全 |
| Konstantin Belousov <kib@FreeBSD.org> | 发布工程 |
| Marc Fonvieille <blackend@FreeBSD.org> | 发布工程、文档 |
| George Neville-Neil <gnn@FreeBSD.org> | 发布工程 |
| Hiroki Sato <hrs@FreeBSD.org> | 发布工程、文档 |
| Bjoern Zeeb <bz@FreeBSD.org> | 发布工程 |
| Marcel Moolenaar <marcel@FreeBSD.org> | ia64、powerpc 发行版构建 |
| Takahashi Yoshihiro <nyan@FreeBSD.org> | PC98 发行版构建 |
| Joe Marcus Clarke <marcus@FreeBSD.org> | 软件包构建 |
| Erwin Lansing <erwin@FreeBSD.org> | 软件包构建 |
| Mark Linimon <linimon@FreeBSD.org> | 软件包构建 |
| Pav Lucistnik <pav@FreeBSD.org> | 软件包构建 |
| Ion-Mihai Tetcu <itetcu@FreeBSD.org> | 软件包构建 |
| Martin Wilke <miwi@FreeBSD.org> | 软件包构建 |
| Colin Percival <cperciva@FreeBSD.org> | 安全官 |

## 商标

FreeBSD 是 FreeBSD 基金会的注册商标。

## ISO 镜像校验和

```sh
MD5 (8.0-RELEASE-amd64-bootonly.iso) = 49ccdac2e01b33c943ae89233c465ef1
MD5 (8.0-RELEASE-amd64-disc1.iso) = eba84fbd08133cbc8c9ed67be27ee0c8
MD5 (8.0-RELEASE-amd64-dvd1.iso) = 44c016ae8812a266f710d1845722366d
MD5 (8.0-RELEASE-amd64-livefs.iso) = 8db54cfc97b2afa97fb13dbccace4bfa
MD5 (8.0-RELEASE-amd64-memstick.img) = b4558fa30d13776988d86477e9631887
```

```sh
MD5 (8.0-RELEASE-i386-bootonly.iso) = aede8888c250b648bf799d508bc9bf9d
MD5 (8.0-RELEASE-i386-disc1.iso) = ace0afedfa7c6e0ad12c77b6652b02ab
MD5 (8.0-RELEASE-i386-dvd1.iso) = 5336cd827991e4d4cff6d73c4a5ca105
MD5 (8.0-RELEASE-i386-livefs.iso) = 7f4f0ab014f853c8a99c053c2dc12641
MD5 (8.0-RELEASE-i386-memstick.img) = 0a769af739a92f5f495d1a6842e8150b
```

```sh
MD5 (8.0-RELEASE-ia64-bootonly.iso) = be9dcfc2f638d5f86e21b0b344bec91b
MD5 (8.0-RELEASE-ia64-disc1.iso) = e982547f376432d09be603b117f4da54
MD5 (8.0-RELEASE-ia64-disc2.iso) = 5bc7616212e6977c4f054a84ef538615
MD5 (8.0-RELEASE-ia64-disc3.iso) = cefe2fd4694f5065e55778f879dc5852
MD5 (8.0-RELEASE-ia64-dvd1.iso) = 6b8df7fb34d5960ecf91a291926a1e6f
MD5 (8.0-RELEASE-ia64-livefs.iso) = fe7933f2c1ddc2f4a90d5dfc48c38995
```

```sh
MD5 (8.0-RELEASE-pc98-bootonly.iso) = 16a29c2e31025c02997de21aac5041bb
MD5 (8.0-RELEASE-pc98-disc1.iso) = 58e423d5a0a69a72016ebbecde265abd
MD5 (8.0-RELEASE-pc98-livefs.iso) = 6ad13607eb305338edd9501310e6699c
```

```sh
MD5 (8.0-RELEASE-powerpc-bootonly.iso) = f60f73d55100f664c635c6848f00c6d8
MD5 (8.0-RELEASE-powerpc-disc1.iso) = 1323203ffeb317f47219ed8927449980
MD5 (8.0-RELEASE-powerpc-disc2.iso) = 5967750bf681428d59070a133b272bfd
MD5 (8.0-RELEASE-powerpc-disc3.iso) = 43e4846683ce43fa8d6158c703767635
```

```sh
MD5 (8.0-RELEASE-sparc64-bootonly.iso) = 75b2f04c29e6b81058944e42055fe604
MD5 (8.0-RELEASE-sparc64-disc1.iso) = f4aa61db620c97089641a0c63531225a
MD5 (8.0-RELEASE-sparc64-dvd1.iso) = 85307705213a86a383e21941ee34d8e2
MD5 (8.0-RELEASE-sparc64-livefs.iso) = 1ff6d6a449975dcc829f328b866f8128
```

```sh
SHA256 (8.0-RELEASE-amd64-bootonly.iso) = b0e07e8f92303b61220cba18691e86ab50d67c7df974bb62a6f1d4ffb94a1ee6
SHA256 (8.0-RELEASE-amd64-disc1.iso) = 7d4583c20c651093b208170a7fd4ed5f38ee5af0cbe19fb742f67175a9fee10f
SHA256 (8.0-RELEASE-amd64-dvd1.iso) = 408f7fdf3226d72564f2476fff365e4fd071bd48ddae26cd34755d808ad54b8b
SHA256 (8.0-RELEASE-amd64-livefs.iso) = ae939a96b3b3691df84227a33de5d5f4a76d469379dca27114c3557ed443a8f3
SHA256 (8.0-RELEASE-amd64-memstick.img) = b6cd7b0644f636f2099820ad1250940975fa3bfc19f74a0a94f69e75cc2be4c2
```

```sh
SHA256 (8.0-RELEASE-i386-bootonly.iso) = 12e32cea29b2f7bf873df43321a1a93d45b48a6fbb37c8e1c7f3003d5ce82e5d
SHA256 (8.0-RELEASE-i386-disc1.iso) = d7ef47a76a20a716c006a635b476ed3515830b8442ded2702ed015f0bde32bcf
SHA256 (8.0-RELEASE-i386-dvd1.iso) = 8b7bc67599fffc443ebc08efae8a49dd4a0fed7512cfb02b963b9a218e7c286c
SHA256 (8.0-RELEASE-i386-livefs.iso) = feb8998bf2b9dbd6ae86f24feb9ab3c25983dc62c9f4a27f6a5314c3a4a7b59a
SHA256 (8.0-RELEASE-i386-memstick.img) = 7e9b9cd2fd7af0fa0715b826a034b83b0f732a544a51cac7539ead5522a08806
```

```sh
SHA256 (8.0-RELEASE-ia64-bootonly.iso) = c594debd1cb629bf4c906da79c4a6d47b24cf4836d7690f18bc42ee9e31b6b92
SHA256 (8.0-RELEASE-ia64-disc1.iso) = c7f4bd197ff9996ead66f4c77d077e115d18a2822e006bdfdc86a5824dcef37e
SHA256 (8.0-RELEASE-ia64-disc2.iso) = bfcd99680bc15e1b66329a0e71eaf6b38b44d1909a3fb43ba5485238e6807dfd
SHA256 (8.0-RELEASE-ia64-disc3.iso) = 8e8edea7117239af60c07c7e724567ea276fa32d8634f04dd30312e72b35df9a
SHA256 (8.0-RELEASE-ia64-dvd1.iso) = bd1c9a3e8a6a287ee7bef62b3e15646d76a97dec3108177a7c606706a7ee9952
SHA256 (8.0-RELEASE-ia64-livefs.iso) = 60a9a7738ad94765cad45dbc4f62913dd728b335d22bb4e5b065c0cae40a99db
```

```sh
SHA256 (8.0-RELEASE-pc98-bootonly.iso) = 7df38839c8da226bca8ef18b00f0b680074267b8333a393c3431f9b620f0ab9f
SHA256 (8.0-RELEASE-pc98-disc1.iso) = b41fb185b1e057ee36ae6e080021f309a379c3fdf5d45a0a40461092d31e052a
SHA256 (8.0-RELEASE-pc98-livefs.iso) = 1313ec3d5a28af8a85c181cd702b2adb91c783db7e2ad2021d311686ce5e0c2d
```

```sh
SHA256 (8.0-RELEASE-powerpc-bootonly.iso) = 78e18d76c24c9636b87f1946f2020a0a58fc70b80bcb925c27fa497b3c9e5bb4
SHA256 (8.0-RELEASE-powerpc-disc1.iso) = 80f5c024b61629b77a73fd396917c68b4d0215019a5e5aaf5882cf14144764a2
SHA256 (8.0-RELEASE-powerpc-disc2.iso) = 28c8e62c10b42fe5fb1e7a2235a6decbddbbfece0535ea42174c7ac937735068
SHA256 (8.0-RELEASE-powerpc-disc3.iso) = e36db6e05b434a0256e977cab9e3eedb5984b2c45c400a14d7c69bbf4dda9065
```

```sh
SHA256 (8.0-RELEASE-sparc64-bootonly.iso) = 941b5e76a67960045040c268894b8666f5b7a8cbd2e9f98186f2618abb5bf431
SHA256 (8.0-RELEASE-sparc64-disc1.iso) = 2d0a74cf867fa34c5a073777cf2d8e2469906425c9a54068892bd2d58ac9c3c5
SHA256 (8.0-RELEASE-sparc64-dvd1.iso) = 482447b382fa50ffdc80e02a0cfd774e0eecf7d009e5b06864e8a4f828536876
SHA256 (8.0-RELEASE-sparc64-livefs.iso) = 7499ca1af16de7b3d431741b1551a4b59f277fda997d57cf2615155992beaef7
```
