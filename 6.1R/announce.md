# FreeBSD 6.1-RELEASE 发行公告

**日期：** 2006 年 5 月 8 日 18:40:04 -0700

**发件人：** Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)>

**收件人：** [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)

**主题：** [FreeBSD-Announce] FreeBSD 6.1 Released

我非常荣幸地宣布 FreeBSD 6.1-RELEASE 现已发布。此版本是 6.X 分支开发的下一步，带来了多项性能改进、大量错误修复以及一些新功能。包括：

- 新增键盘多路复用器。它使 USB 和 PS/2 键盘可以共存，启动时无需任何特殊选项。
- 针对文件系统稳定性的多项修复。高负载压力测试现在作为 FreeBSD 常规 QA 流程的一部分定期成功运行。
- 许多蓝牙设备的自动配置，以及对运行 WiFi 接入点的自动支持。
- 新增面向新型以太网、SAS 和 SATA RAID 控制器的驱动。
- BIND 更新至 9.3.2
- sendmail 更新至 8.13.6

> **注意：** 在最后一刻发现，随发行版打包的勘误说明已经过时。有关已知问题的完整列表，请参见在线勘误列表：
>
> [http://www.FreeBSD.org/releases/6.1R/relnotes.html](http://www.FreeBSD.org/releases/6.1R/relnotes.html)
>
> [http://www.FreeBSD.org/releases/6.1R/errata.html](http://www.FreeBSD.org/releases/6.1R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参见：

[http://www.FreeBSD.org/releng](http://www.FreeBSD.org/releng)

## 可用性

FreeBSD 6.1-RELEASE 支持 i386、pc98、alpha、sparc64、amd64、powerpc 和 ia64 架构，可使用可引导介质直接从网络安装，或复制到本地 NFS/FTP 服务器。所有架构的发行版现已提供。

请通过从我们的支持厂商处购买介质来继续支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 6.1 的产品：

- FreeBSD Mall, Inc. [http://www.freebsdmall.com/](http://www.freebsdmall.com/)
- Daemonnews, Inc. [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html)

如果你无力购买介质版的 FreeBSD、等不及，或只是想将其用于推广目的，那么请尽管下载 ISO 镜像。我们无法保证所有镜像站点都会提供较大的 ISO 镜像，但至少以下站点会提供。发行版镜像的 MD5 和 SHA256 校验和附在本消息末尾。

## BitTorrent

FreeBSD 项目鼓励使用 BitTorrent 分发发行版 ISO 镜像。用于下载这些镜像的 torrent 文件集合位于：

[http://torrents.freebsd.org:8080/](http://torrents.freebsd.org:8080/)

## FTP

截至本公告发布时，以下 FTP 站点提供 FreeBSD 6.1-RELEASE。

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.at.FreeBSD.org/pub/FreeBSD/](ftp://ftp.at.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/](ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.fi.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fi.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.is.FreeBSD.org/pub/FreeBSD/](ftp://ftp.is.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.se.FreeBSD.org/pub/FreeBSD/](ftp://ftp.se.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.si.FreeBSD.org/pub/FreeBSD/](ftp://ftp.si.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.uk.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.us.FreeBSD.org/pub/FreeBSD/)

FreeBSD 还可通过以下国家的镜像站点以匿名 FTP 获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、以色列、日本、韩国、立陶宛、阿米洛尼亚、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你所在区域的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息可在以下地址找到：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参见《FreeBSD 手册》第 2 章。它为 FreeBSD 新用户提供完整的安装演练，可在以下地址在线获取：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问或工时，以资助 FreeBSD 6.1 的发布工程活动，包括 FreeBSD 基金会、FreeBSD Systems、Hewlett-Packard、Yahoo!、Sentex Communications 和 Copan Systems。

6.1-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发布工程 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | I386、AMD64、Sparc64 发布构建，镜像站点协调 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程，安全 |
| Doug White <[dwhite@FreeBSD.org](mailto:dwhite@FreeBSD.org)> | 发布工程 |
| Maxime Henrion <[mux@FreeBSD.org](mailto:mux@FreeBSD.org)> | 发布工程 |
| Hiroki Sato <[hrs@FreeBSD.org](mailto:hrs@FreeBSD.org)> | 发布工程，文档 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发布工程 |
| Marcel Moolenaar <[marcel@FreeBSD.org](mailto:marcel@FreeBSD.org)> | IA64 发布构建 |
| Takahashi Yoshihiro <[nyan@FreeBSD.org](mailto:nyan@FreeBSD.org)> | PC98 发布构建 |
| Wilko Bulte <[wilko@FreeBSD.org](mailto:wilko@FreeBSD.org)> | Alpha 发布构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Kiril Ponomarew <[krion@FreeBSD.org](mailto:krion@FreeBSD.org)> | 软件包构建 |
| Colin Percival <[cperciva@FreeBSD.org](mailto:cperciva@FreeBSD.org)> | 安全官 |

## CD 镜像校验和

```sh
MD5 (6.1-RELEASE-amd64-bootonly.iso) = b73e8dc202f64aa56606f6e3399bc83f
MD5 (6.1-RELEASE-amd64-disc1.iso) = 2d6fc98a4cd11468f62ea0c7332affff
MD5 (6.1-RELEASE-amd64-disc2.iso) = 6b48c41b5dc774ae727f3f0a8a91c96f

MD5 (6.1-RELEASE-i386-bootonly.iso) = 11bb7fb4d2a781238008945f6bf65a4e
MD5 (6.1-RELEASE-i386-disc1.iso) = cf1ce4ba48d664ce3977108a18ced6b8
MD5 (6.1-RELEASE-i386-disc2.iso) = bc0f4a32a64e00c7cbfb839e6d5772f3

MD5 (6.1-RELEASE-ia64-bootonly.iso) = 94e83e6ba0281b58bd5af4a1004f8079
MD5 (6.1-RELEASE-ia64-disc1.iso) = b3f957ef581f4267fdd2b0400ff492dd
MD5 (6.1-RELEASE-ia64-disc2.iso) = e46c08dd1e46c825048ce5105497f900
MD5 (6.1-RELEASE-ia64-livefs.iso) = 75f70e7c1f5bc295bc00841b19c00b63

MD5 (6.1-RELEASE-pc98-disc1.iso) = 923e86a2307d1dce7dfb3379a67885f4

MD5 (6.1-RELEASE-sparc64-bootonly.iso) = f8e11c6a952f4be8435dc8d56c5bfc8e
MD5 (6.1-RELEASE-sparc64-disc1.iso) = c206054f9cecf629211f6fc2b068e9ff
MD5 (6.1-RELEASE-sparc64-disc2.iso) = b7b4db45c998f682ba57fef62f2b8fdc

SHA256 (6.1-RELEASE-amd64-bootonly.iso) = da885951bfa1b322bad9780766338e9b22f8b1e71c59316c0f182e27522409a9
SHA256 (6.1-RELEASE-amd64-disc1.iso) = 99f596f65f7860f2f7d1be7b926faab7c3a3561d8659527127ca39760afb0e00
SHA256 (6.1-RELEASE-amd64-disc2.iso) = 4359419420b459a256b2d45ee8d5ba4e13373f9a986ceeadfe6778448d72b01d

SHA256 (6.1-RELEASE-i386-bootonly.iso) = cb7ad11198358e2123dc139d7fbab26727524e973c6c02906cc6aca944b064c9
SHA256 (6.1-RELEASE-i386-disc1.iso) = cbc6f9389c85f3130baff5270316ece18d5e324e82f8aa167c61ab49174dd4d1
SHA256 (6.1-RELEASE-i386-disc2.iso) = 7c3a056d18be9e2dccf1f4e7dba22a4760d6288165eb87fe9894abc8c7741ffb

SHA256 (6.1-RELEASE-ia64-bootonly.iso) =  2d1f921f9195f5f1525b437f3bee67e0c02bbfa195a8f9950fba4d471434e837
SHA256 (6.1-RELEASE-ia64-disc1.iso) =  584870eed63617f27a0fc5dc908195504e69f35125d7cf6ef9e6752d14f85c59
SHA256 (6.1-RELEASE-ia64-disc2.iso) =  6076b7c988625cc044c75e3e580542b23ec0acdac3472d61944736731bc263fe
SHA256 (6.1-RELEASE-ia64-livefs.iso) =  6fbdd5f0dc63743e05ff11a688aa6a5de2dcb34a469874c85dd3797de99e97ce

SHA256 (6.1-RELEASE-pc98-disc1.iso) = 859d6978f06d9354713fe76b8ea05268650da943fb9a03e05de3c69426ebbee7

SHA256 (6.1-RELEASE-sparc64-bootonly.iso) = a700069cdcc2d0df71e7023afdbba2b4e2e2b66c23348ac6386c46f5b2ce798e
SHA256 (6.1-RELEASE-sparc64-disc1.iso) = a8e8cf6d82cb8bebe3fa85fe8b2f0c5b6eff866e9314611d36194c01c489474d
SHA256 (6.1-RELEASE-sparc64-disc2.iso) = 062f5e1d0ec254dbd924ed43f44de6f068646edf459ed0e36b98e2ca3f257774
```
