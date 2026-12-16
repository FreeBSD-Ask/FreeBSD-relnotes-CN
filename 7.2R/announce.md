# FreeBSD 7.2-RELEASE 发行公告

日期：2009 年 5 月 4 日

FreeBSD 发行工程团队很高兴地宣布 FreeBSD 7.2-RELEASE 现已可用。这是 7-STABLE 分支的第三个发行版，它改进了 FreeBSD 7.1 的功能并引入了一些新特性。部分亮点：

- 完全透明地为应用程序内存使用 **superpages** 提供支持
- 支持 Jail 使用多个 IPv4 和 IPv6 地址
- [csup(1)](https://man.freebsd.org/cgi/man.cgi?query=csup&sektion=1&format=html) 现在支持 CVSMode，可获取完整的 CVS 仓库
- GNOME 更新至 2.26，KDE 更新至 4.2.2
- sparc64 现在支持 UltraSparc-III 处理器

关于新功能和已知问题的完整列表，请参阅以下地址提供的在线发行说明和勘误列表：

- <http://www.FreeBSD.org/releases/7.2R/relnotes.html>
- <http://www.FreeBSD.org/releases/7.2R/errata.html>

关于 FreeBSD 发行工程活动的更多信息，请参阅：

- <http://www.FreeBSD.org/releng/>

## 可用性

FreeBSD 7.2-RELEASE 现已可用于 amd64、i386、ia64、pc98、powerpc 和 sparc64 架构。

FreeBSD 7.2 可以从可引导 ISO 镜像安装，也可以通过网络安装；所需文件可通过 FTP 或 BitTorrent 下载，如下文各节所述。虽然一些较小的 FTP 镜像可能不包含所有架构，但它们通常都会包含 i386 和 amd64 等较常见的架构。

发行 ISO 镜像的 MD5 和 SHA256 哈希值附于本消息底部。

发行版提供的各镜像用途如下：

**dvd1**

包含安装 FreeBSD 基本操作系统所需的全部内容、一组预构建的软件包以及文档。它还支持引导进入基于“livefs”的救援模式。如果你能刻录并使用 DVD 容量的介质，这应该就是你需要的一切。

**disc1、disc2、disc3、livefs、docs**

**disc1** 包含 FreeBSD 基本操作系统和少量预构建的软件包。**disc2** 和 **disc3** 包含更多预构建的软件包。这三个镜像可以刻录到 CDROM 容量的介质上，应该足以完成常规安装。**livefs** 包含对引导进入基于“livefs”的救援模式的支持，但不支持直接从 CD 进行安装。你需要进行基于网络的安装。**docs** 包含文档。

**bootonly**

支持使用 CDROM 驱动器引导机器，但不包含从 CD 本身安装 FreeBSD 的支持。从 CD 引导后，你需要进行基于网络的安装（例如从 FTP 服务器）。

> **注意：** 在测试周期的后期发现，部分机器无法将 i386 disc1 识别为可引导介质（它们会直接落到下一个引导设备）。所有受影响的机器都能将其他光盘识别为可引导。如果你的机器存在此问题，可从 bootonly 或 livefs 引导，然后在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 启动后换入 disc1，这样应该可行。

FreeBSD 7.2-RELEASE 也可以从多家供应商处购买 CD-ROM 或 DVD。其中一家将提供基于 FreeBSD 7.2 的产品的供应商是：

- FreeBSD Mall, Inc. <http://www.freebsdmall.com/>

## BitTorrent

7.2-RELEASE ISO 可通过 BitTorrent 获取。用于下载这些镜像的 torrent 文件集合位于：

- <http://torrents.FreeBSD.org:8080/>

## FTP

截至本公告发布时，以下 FTP 站点提供 FreeBSD 7.2-RELEASE：

- <ftp://ftp.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp1.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp5.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp10.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp12.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp13.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp14.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp.dk.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp.gr.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp.ru.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp.tw.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp4.tw.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp.uk.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp3.us.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp7.us.FreeBSD.org/pub/FreeBSD/>
- <ftp://ftp10.us.FreeBSD.org/pub/FreeBSD/>

不过在尝试这些站点之前，请先访问以下地址查看你所在地区的镜像：

- `ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

任何额外的镜像站点将标记为 **ftp2**、**ftp3** 等。

关于 FreeBSD 镜像站点的更多信息，请参阅：

- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html>

关于安装 FreeBSD 的说明，请参阅 FreeBSD 手册第 2 章。它为 FreeBSD 新用户提供完整的安装指南，可在以下地址在线获取：

- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html>

## 从源代码更新

FreeBSD 手册中描述了基于源代码进行更新的流程：

- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/synching.html>
- <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html>

用于更新源代码的分支标签是 `RELENG_7_2`。

## FreeBSD Update

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行早期 FreeBSD 发行版的 i386 和 amd64 系统进行二进制升级。运行 7.0-RELEASE、7.1-RELEASE、7.2-BETA、7.2-RC1 或 7.2-RC2 的系统可按以下方式升级：

```sh
# freebsd-update upgrade -r 7.2-RELEASE
```

在此过程中，FreeBSD Update 可能会要求用户协助合并一些配置文件，或确认自动执行的合并是否正确完成。

```sh
# freebsd-update install
```

在继续之前，必须使用新安装的内核重新启动系统。

```sh
# shutdown -r now
```

重新启动后，需要再次运行 `freebsd-update` 以安装新的用户空间组件，然后再次重新启动系统：

```sh
# freebsd-update install
# shutdown -r now
```

早期 FreeBSD 发行版（FreeBSD 6.x）的用户也可以使用 `freebsd-update` 升级到 FreeBSD 7.2，但在第二次执行“freebsd-update install”之后，系统会提示你重新构建所有第三方应用程序（例如从 Ports 树安装的任何内容），以处理 FreeBSD 6.x 与 FreeBSD 7.x 之间系统库的差异。

关于使用 FreeBSD Update 从 FreeBSD 6.x 升级的更多信息，请参阅：

- <http://www.daemonology.net/blog/2007-11-11-freebsd-major-version-upgrade.html>

## 支持

FreeBSD 安全团队目前计划支持 FreeBSD 7.2 至 2010 年 5 月 31 日。关于安全团队及其对各种 FreeBSD 分支的支持的更多信息，请参阅：

- <http://www.FreeBSD.org/security/>

## 致谢

许多公司捐赠了设备、网络访问权限或工时来支持 FreeBSD 7.2 的发行工程活动，包括 FreeBSD 基金会、Hewlett-Packard、Yahoo!、NetApp、Internet Systems Consortium 和 Sentex Communications。

7.2-RELEASE 的发行工程团队包括：

| 姓名 | 职责 |
| :--- | :--- |
| Ken Smith <kensmith@FreeBSD.org> | 发行工程，amd64、i386、sparc64 发行构建，镜像站点协调 |
| Robert Watson <rwatson@FreeBSD.org> | 发行工程，安全 |
| Konstantin Belousov <kib@FreeBSD.org> | 发行工程 |
| Marc Fonvieille <blackend@FreeBSD.org> | 发行工程，文档 |
| George Neville-Neil <gnn@FreeBSD.org> | 发行工程 |
| Hiroki Sato <hrs@FreeBSD.org> | 发行工程，文档 |
| Marcel Moolenaar <marcel@FreeBSD.org> | ia64、powerpc 发行构建 |
| Takahashi Yoshihiro <nyan@FreeBSD.org> | PC98 发行构建 |
| Kris Kennaway <kris@FreeBSD.org> | 软件包构建 |
| Joe Marcus Clarke <marcus@FreeBSD.org> | 软件包构建 |
| Erwin Lansing <erwin@FreeBSD.org> | 软件包构建 |
| Mark Linimon <linimon@FreeBSD.org> | 软件包构建 |
| Pav Lucistnik <pav@FreeBSD.org> | 软件包构建 |
| Colin Percival <cperciva@FreeBSD.org> | 安全官 |

## 商标

FreeBSD 是 FreeBSD 基金会的注册商标。

## ISO 镜像校验和

```sh
MD5 (7.2-RELEASE-amd64-bootonly.iso) = d77d758684d03815be05f90c12085b2f
MD5 (7.2-RELEASE-amd64-disc1.iso) = 3b281f75acef6f6a16d5e405ed003f36
MD5 (7.2-RELEASE-amd64-disc2.iso) = e7d2497054a15906d0e4945d8c91e47f
MD5 (7.2-RELEASE-amd64-disc3.iso) = ba4369f5d39fae3bd11ad537f4c52783
MD5 (7.2-RELEASE-amd64-docs.iso) = 97db6efd21c531b2a325224d9897f287
MD5 (7.2-RELEASE-amd64-dvd1.iso) = b3ac4c645aec087480ddefa827c8553c
MD5 (7.2-RELEASE-amd64-livefs.iso) = 93c4ad283b66f6cb9d1eb1dcace92ce6
```

```sh
MD5 (7.2-RELEASE-i386-bootonly.iso) = aceb5cdbb14780c97924cb4a645d3258
MD5 (7.2-RELEASE-i386-disc1.iso) = b2415294a55ab3e5c1931f4e0fe67e4e
MD5 (7.2-RELEASE-i386-disc2.iso) = b4fd35adea684e6da3a0515b535ece39
MD5 (7.2-RELEASE-i386-disc3.iso) = da2958a3eb6a3ce6237ed7194bdfdd13
MD5 (7.2-RELEASE-i386-docs.iso) = fee5de7fbd8c21e5a7523a1c197c32ae
MD5 (7.2-RELEASE-i386-dvd1.iso) = 1d129a999a1db6aefebc57c2f82cacc0
MD5 (7.2-RELEASE-i386-livefs.iso) = decdd91479b8059e70eed6d8e4eb5c06
```

```sh
MD5 (7.2-RELEASE-ia64-bootonly.iso) = d0a84e0014b042f5369e1644a38c380c
MD5 (7.2-RELEASE-ia64-disc1.iso) = 58eb2db0a7656a05cb6193aad68e150b
MD5 (7.2-RELEASE-ia64-disc2.iso) = bf27c66277e9bea85d9656af154e94ca
MD5 (7.2-RELEASE-ia64-disc3.iso) = 1ab4e7e08fa41b7b4e2370a8bde6dcfb
MD5 (7.2-RELEASE-ia64-docs.iso) = 01de8413d2829c5b1cb6d495b51cf3a0
MD5 (7.2-RELEASE-ia64-livefs.iso) = 02eadf879e203148610d823e7db515ba
```

```sh
MD5 (7.2-RELEASE-pc98-bootonly.iso) = a0eaf2126458fc88ee1ac6d82d1f1c3a
MD5 (7.2-RELEASE-pc98-disc1.iso) = 6555c5c4a8606ee043b5a7fbb7759b32
MD5 (7.2-RELEASE-pc98-livefs.iso) = 0a23c3c4fc94d2961be5d148003e9511
```

```sh
MD5 (7.2-RELEASE-powerpc-bootonly.iso) = 17ddd18ad20aa00dd5b4830e536eabad
MD5 (7.2-RELEASE-powerpc-disc1.iso) = 015869f4f70124c0204ebd111d876142
MD5 (7.2-RELEASE-powerpc-disc2.iso) = 2f6d5139b57e982039fb90f02cf3f508
MD5 (7.2-RELEASE-powerpc-disc3.iso) = 0a6d3b4a5808374bb44f3f8583df38f7
MD5 (7.2-RELEASE-powerpc-docs.iso) = bb30b266f3c0164b512b3b3317f8ab68
```

```sh
MD5 (7.2-RELEASE-sparc64-bootonly.iso) = e3246598de481f7c1b117c81b46acfaa
MD5 (7.2-RELEASE-sparc64-disc1.iso) = 2e767c93f195b69ea83274a1dff4dd5c
MD5 (7.2-RELEASE-sparc64-docs.iso) = 1b3d32f0c82c89e18b6f2a3eeca47ae5
```

```sh
SHA256 (7.2-RELEASE-amd64-bootonly.iso) = fb87f4c7ddf8870e8758191181ebf3730dd44534ecc3654069a66d85c56695d3
SHA256 (7.2-RELEASE-amd64-disc1.iso) = 1ea1f6f652d7c5f5eab7ef9f8edbed50cb664b08ed761850f95f48e86cc71ef5
SHA256 (7.2-RELEASE-amd64-disc2.iso) = 0a951c4eea8891b0d2bf3702eb933037dc6db3530b9a37e5b33d765ba9f67154
SHA256 (7.2-RELEASE-amd64-disc3.iso) = 870eeb94b3f21d0ab603986bc6fecb6b3a4a7529f6220ba34aef6458fc43a8b4
SHA256 (7.2-RELEASE-amd64-docs.iso) = 109b9d048b8ff58e392f002ef85f60e75b33ea72ef658edb610f9f50235508d4
SHA256 (7.2-RELEASE-amd64-dvd1.iso) = 1e13d3b6dfa7034e86f17b9ba379fff56761ffad7e029a23a27e92e9dbde2788
SHA256 (7.2-RELEASE-amd64-livefs.iso) = df3cc7f8795b9b260ada2facbd0d77114f0535c35b933a503ac3e56e05947e33
```

```sh
SHA256 (7.2-RELEASE-i386-bootonly.iso) = 6993e73ad5e012d1605c5cf085942b694ec4fa6fb4be114c7e752a012b8c3a5e
SHA256 (7.2-RELEASE-i386-disc1.iso) = bf4d00102215b07f5a4c8acac80b9d9bd9bf8bd93ac554fe09b21302f0b41380
SHA256 (7.2-RELEASE-i386-disc2.iso) = 573673db5acebd68dfdbca63f620b923a7e68421f1e946fb26a1381e3d7fd9f8
SHA256 (7.2-RELEASE-i386-disc3.iso) = ec5c98c02849c181f405e63875f193e33e121cb087cec0bd2a3e10f533ffc8e7
SHA256 (7.2-RELEASE-i386-docs.iso) = 77beb6e7a7905a2e9aba4adeb2722be5fbdb699bd44bd0a01e3780b4623d2ce9
SHA256 (7.2-RELEASE-i386-dvd1.iso) = de395cc63cb7fa22a0bf116487c13d56aac71762787fc5581746bfb48e66f750
SHA256 (7.2-RELEASE-i386-livefs.iso) = 4faa7b9d78d125f9b28521247e32e1f0bef3b0b0f21b654ba22c6e79ca3301ce
```

```sh
SHA256 (7.2-RELEASE-ia64-bootonly.iso) = 0a2f5fb514f14760b1237059d9ef381e0836fd45579c5264efc2eb49cc57fbb9
SHA256 (7.2-RELEASE-ia64-disc1.iso) = 048850ab672ae6865225b4d3ca324753dd823d526ce93480adf15f602acd96bf
SHA256 (7.2-RELEASE-ia64-disc2.iso) = 5fe326d21f2e7646c63a1b6fb5ae913971da99f1c660f0ffd148de19fc47fb11
SHA256 (7.2-RELEASE-ia64-disc3.iso) = 58c0c94d12ca197593ec48cab2fc5ec619a87caa16ae5421958216773665086d
SHA256 (7.2-RELEASE-ia64-docs.iso) = 106844d5135e56ed2232ecabe0e4dc8c78e54f7e9d43e92be0ee3f741009a2eb
SHA256 (7.2-RELEASE-ia64-livefs.iso) = 70294d2d65e2f483af23d9a4c0d14e1af43da68c086b3e247af31e85050b1247
```

```sh
SHA256 (7.2-RELEASE-pc98-bootonly.iso) = 37f65bb079304353858da6f06936cf12d19cfcdd6f4127aecac91d2a23976db1
SHA256 (7.2-RELEASE-pc98-disc1.iso) = 877845e4dcd3b617f1c23a47b62d27dbe3a5ff6d35075cb20cd038e2b749220f
SHA256 (7.2-RELEASE-pc98-livefs.iso) = 3741eb5a178fa0b97a6f50b57dcc750ee7d9d2e1871a244740a4603b22289491
```

```sh
SHA256 (7.2-RELEASE-powerpc-bootonly.iso) = d933276ab67b6de04144ffb3a15e632f6ac6f0a82237654f9349214e0c0acb9b
SHA256 (7.2-RELEASE-powerpc-disc1.iso) = b366319ce4cfdbff2ef394cca6f460159dd1e4949927da82904ff5c9baa3f4b8
SHA256 (7.2-RELEASE-powerpc-disc2.iso) = 40e4d5e94c543018fd692efe7150bcca482f1a0a3ddc50330bbbd5a320d90d36
SHA256 (7.2-RELEASE-powerpc-disc3.iso) = fc5ed9a503447c68a9e8392b60c4c35650208c42da982c9c6206e349ad327888
SHA256 (7.2-RELEASE-powerpc-docs.iso) = 58e4f348b057608515bca359a713877964fddf638bca921d09000aada899477b
```

```sh
SHA256 (7.2-RELEASE-sparc64-bootonly.iso) = 98aa7492c195df441b4e4699984fd8f38af1db03e7e92cc8d1530089a4d50e11
SHA256 (7.2-RELEASE-sparc64-disc1.iso) = ba7fa45c21d7ca43bacb78fe46c18ef15f73e480e7fe3e6c8ba8c575efe25888
SHA256 (7.2-RELEASE-sparc64-docs.iso) = b67483a4e198e2aeb99bacf9cc826f36a3d9304482fb49c34d05590661d6da76
```
