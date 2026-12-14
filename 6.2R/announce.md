# FreeBSD 6.2-RELEASE 发行公告

**日期：** 2007 年 1 月 15 日星期一 00:29:19 -0500

**发件人：** Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)>

**收件人：** [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)

**主题：** [FreeBSD-Announce] FreeBSD 6.2 已发布

FreeBSD 发布工程团队很高兴地宣布 FreeBSD 6.2-RELEASE 已可获取。此发行版延续了 6-STABLE 分支的开发，提供了性能和稳定性改进、许多错误修复和新功能。部分亮点如下：

- [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 为安全修复和勘误补丁提供官方支持的二进制更新
- 实验性的 CAPP 安全事件审计支持
- OpenBSM 审计命令行工具套件和库
- KDE 更新至 3.5.4，GNOME 更新至 2.16.1
- 现已包含集成的 CVSup 客户端 [csup(1)](https://man.freebsd.org/cgi/man.cgi?query=csup&sektion=1&format=html)
- [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 新增磁盘完整性保护和认证
- 新增 [amdsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsmb&sektion=4&format=html)、[enc(4)](https://man.freebsd.org/cgi/man.cgi?query=enc&sektion=4&format=html)、[ipmi(4)](https://man.freebsd.org/cgi/man.cgi?query=ipmi&sektion=4&format=html)、[nfsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=nfsmb&sektion=4&format=html)、[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动
- [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包标记
- Linux 仿真支持 sysfs
- BIND 更新至 9.3.3
- 许多驱动更新，包括 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html)、[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 和 [iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html)

有关新功能和已知问题的完整列表，请参阅在线发行说明和勘误列表，地址如下：

[http://www.FreeBSD.org/releases/6.2R/relnotes.html](http://www.FreeBSD.org/releases/6.2R/relnotes.html)

[http://www.FreeBSD.org/releases/6.2R/errata.html](http://www.FreeBSD.org/releases/6.2R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参阅：

[http://www.FreeBSD.org/releng/](http://www.FreeBSD.org/releng/)

## 可获取性

FreeBSD 6.2-RELEASE 现可用于 alpha、amd64、i386、ia64、pc98、powerpc 和 sparc64 架构。你可以从可引导的 ISO 镜像安装，也可以通过互联网安装；所需文件可按下文各节所述通过 FTP 或 BitTorrent 下载。虽然一些较小的 FTP 镜像站点可能不提供全部架构，但它们通常都会包含较常见的架构，如 i386 和 amd64。

发行版 ISO 镜像的 MD5 和 SHA256 哈希值附在本消息末尾。

大多数架构随发行版提供的 ISO 镜像的内容已发生变化。以 i386 架构为例，有名为 “bootonly”、“disc1”、“disc2” 和 “docs” 的 ISO 镜像。“bootonly” 镜像适用于将机器引导起来，通过 FTP 或 NFS 进行基于网络的安装。“disc1” 和 “disc2” 镜像用于进行完整安装，其中包含一组基本的软件包，安装期间无需访问 FTP 或 NFS 服务器。此外，“disc1” 支持引导进入“基于 live CD 的文件系统”和系统救援模式。“docs” 镜像包含所有受支持语言的全部文档。大多数人会发现只需要 “disc1” 和 “disc2”。

FreeBSD 6.2-RELEASE 也可从几家供应商处购买 CD-ROM。将提供基于 FreeBSD 6.2 的产品的两家供应商是：

- FreeBSD Mall, Inc. [http://www.freebsdmall.com/](http://www.freebsdmall.com/)
- Daemonnews, Inc. [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html)

## BitTorrent

6.2-RELEASE 的 ISO 镜像可通过 BitTorrent 获取。用于下载这些镜像的 torrent 文件集合位于：

[http://torrents.freebsd.org:8080/](http://torrents.freebsd.org:8080/)

## FTP

在本公告发布时，以下 FTP 站点提供 FreeBSD 6.2-RELEASE。

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.at.FreeBSD.org/pub/FreeBSD/](ftp://ftp.at.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.cn.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cn.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/](ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.fr.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.fr.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.se.FreeBSD.org/pub/FreeBSD/](ftp://ftp.se.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp1.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.tw.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.uk.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp13.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp13.us.FreeBSD.org/pub/FreeBSD/)

FreeBSD 还可通过匿名 FTP 从以下国家和地区镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、以色列、日本、韩国、拉脱维亚、立陶宛、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址查看你所在地区的镜像站点：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息，请参见：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参阅《FreeBSD 手册》第 2 章。它为新用户提供了完整的安装流程，可在线访问：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## FreeBSD Update

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具是 FreeBSD Update 二进制更新系统的客户端部分，现已包含在 FreeBSD 基本系统中，并由 FreeBSD 安全团队提供支持，该团队将为 i386 和 amd64 平台构建二进制安全和勘误更新。

此外，还提供了一个实验性的 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具版本，支持在 FreeBSD 发行版之间升级系统。鼓励 FreeBSD 6.1 系统的管理员测试它，并将遇到的任何问题报告到 freebsd-stable 邮件列表。更多信息请参阅：

[http://www.daemonology.net/blog/2006-11-26-freebsd-6.1-to-6.2-binary-upgrade.html](http://www.daemonology.net/blog/2006-11-26-freebsd-6.1-to-6.2-binary-upgrade.html)

## 致谢

许多公司为 FreeBSD 6.2 的发布工程活动捐赠了设备、网络访问或工时，包括 FreeBSD 基金会、FreeBSD Systems、Hewlett-Packard、Yahoo!、Network Appliances、Sentex Communications 和 Copan Systems。

6.2-RELEASE 的发布工程团队包括：

| 成员 | 职责 |
| :--- | :--- |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | 发布工程，amd64、i386、sparc64 发行构建，镜像站点协调 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程，安全 |
| Doug White <[dwhite@FreeBSD.org](mailto:dwhite@FreeBSD.org)> | 发布工程 |
| Maxime Henrion <[mux@FreeBSD.org](mailto:mux@FreeBSD.org)> | 发布工程 |
| Hiroki Sato <[hrs@FreeBSD.org](mailto:hrs@FreeBSD.org)> | 发布工程，文档 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发布工程 |
| Bruce A. Mah <[bmah@FreeBSD.org](mailto:bmah@FreeBSD.org)> | 发布工程，文档 |
| Marcel Moolenaar <[marcel@FreeBSD.org](mailto:marcel@FreeBSD.org)> | ia64、powerpc 发行构建 |
| Takahashi Yoshihiro <[nyan@FreeBSD.org](mailto:nyan@FreeBSD.org)> | PC98 发行构建 |
| Wilko Bulte <[wilko@FreeBSD.org](mailto:wilko@FreeBSD.org)> | alpha 发行构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Colin Percival <[cperciva@FreeBSD.org](mailto:cperciva@FreeBSD.org)> | 安全官 |

## ISO 镜像校验和

```sh
MD5 (6.2-RELEASE-alpha-bootonly.iso) = e8e29790cb6e621c7dfbe3ab4b5a30f5
MD5 (6.2-RELEASE-alpha-disc1.iso) = 8c80f84e59aff027eab3dcebac87c823
MD5 (6.2-RELEASE-alpha-docs.iso) = 9de4213a490341738cd06f0e943cabfd

MD5 (6.2-RELEASE-amd64-bootonly.iso) = da90d52b86f956c8eb0980ca77d06fd7
MD5 (6.2-RELEASE-amd64-disc1.iso) = bf42599b11b7d8fb468160bd8168e053
MD5 (6.2-RELEASE-amd64-disc2.iso) = 703435e3e34c1c7729cab8a98378d6df
MD5 (6.2-RELEASE-amd64-docs.iso) = 0c826df4dd7280738392cb04188cb183

MD5 (6.2-RELEASE-i386-bootonly.iso) = 4e8701ac951bc4537f8420fdac7efbb5
MD5 (6.2-RELEASE-i386-disc1.iso) = 3d27214700687c0b5390e8b6dd3706e3
MD5 (6.2-RELEASE-i386-disc2.iso) = fd30bfc65ef8adaa67aeffd07c72bf21
MD5 (6.2-RELEASE-i386-docs.iso) = e3512834982a9beebc3670499c7f3817

MD5 (6.2-RELEASE-ia64-bootonly.iso) = a678f17e66b306c9ceabf17d2e820cfc
MD5 (6.2-RELEASE-ia64-disc1.iso) = 30ea0bbef1d6400f8d9c30e2d7cea764
MD5 (6.2-RELEASE-ia64-disc2.iso) = fd0d68530582208fab0377c419500153
MD5 (6.2-RELEASE-ia64-docs.iso) = 4abb963dec5d4f957a3185cebd8534e8
MD5 (6.2-RELEASE-ia64-livefs.iso) = d5325d0084f59b6dbbca4706da7c78e6

MD5 (6.2-RELEASE-pc98-bootonly.iso) = da1bdf4c43dd6e8adcf5bd610a0aa3ad
MD5 (6.2-RELEASE-pc98-disc1.iso) = 31b56ea419c7d1071cbd68f8a1fa2628

MD5 (6.2-RELEASE-powerpc-bootonly.iso) = 3d5ecb6c20a692be9554ba9959e34519
MD5 (6.2-RELEASE-powerpc-disc1.iso) = 53f47b625ef4a6e2ab9ef51e415333d0

MD5 (6.2-RELEASE-sparc64-bootonly.iso) = 40d2e78c023284722478e82f16f77963
MD5 (6.2-RELEASE-sparc64-disc1.iso) = d9830e979013d9e4ac67eab4565aecde
MD5 (6.2-RELEASE-sparc64-disc2.iso) = 9f93f1cf2cb07e40b78b1217b52242c2
MD5 (6.2-RELEASE-sparc64-docs.iso) = 7226efa1edb55a6ee0b8286ee2fe3be6

SHA256 (6.2-RELEASE-alpha-bootonly.iso) = ce8d9183b8c15a9b1fe6ebbf2a72f9797baa5fe3a80e726041eea23efe027b59
SHA256 (6.2-RELEASE-alpha-disc1.iso) = 6ecb22ddd1b400699707c7584bef4fc90ea53852b23859a95aa2b4d659c6baf4
SHA256 (6.2-RELEASE-alpha-docs.iso) = 086b58bda8f89ca942f9f46af77de0ee95cf5a5aa15045b7bbe043ea0d220ae7

SHA256 (6.2-RELEASE-amd64-bootonly.iso) = 29b3c796fffbe758913e45787f2467f2d21f9e2074ff642b3f1b092f59888960
SHA256 (6.2-RELEASE-amd64-disc1.iso) = 60d2d13a23c0e6ecac5547c5e83c53c378c37ae40a04ef4f5f0964c79955cc6f
SHA256 (6.2-RELEASE-amd64-disc2.iso) = b4e9d7e396d60c0b1311853a3f67e8edbbe882ce1ed65b885eaf91e1f553c171
SHA256 (6.2-RELEASE-amd64-docs.iso) = 5c9a5c1ff8d8b588485cfbedf0d7482e3c70841d53f4750ab33e4efdccd67911

SHA256 (6.2-RELEASE-i386-bootonly.iso) = f338404690ebca656c6c15b20a8f82d10fb3f37c237808a3ce7d786509123378
SHA256 (6.2-RELEASE-i386-disc1.iso) = 2099715d561df721833322bc56a4fa8b02c2b77713a1e0bc17fc4b2dded20212
SHA256 (6.2-RELEASE-i386-disc2.iso) = 7399fa52298a76eebedd70436361f0de980412a2d88679054ed5338b7c30a4bf
SHA256 (6.2-RELEASE-i386-docs.iso) = 3962be41cbdf8341e5ed38c8a7ceb762d3b1feb275f961fe21d74e5312e43377

SHA256 (6.2-RELEASE-ia64-bootonly.iso) = 950bdbd9c46aef3e55e98b429813bd7812e2300bbea4c31304282930e04ae25e
SHA256 (6.2-RELEASE-ia64-disc1.iso) = eaf3fe8ffb1458fc0629453ffe58b44f161d4a915dba1fca7f055b4b8209db24
SHA256 (6.2-RELEASE-ia64-disc2.iso) = e43e1360984dae64b9f917118fab8e9e6f0428b9533e11996190f894b035b3ad
SHA256 (6.2-RELEASE-ia64-docs.iso) = f69c57f47fb289da1bee1a812c17f209b48fb7dd1b28cbc7d9ae9719d12f5755
SHA256 (6.2-RELEASE-ia64-livefs.iso) = 0af88079c7451169b09d3765a85042bdc33e1334df5dd5c8a1fbff33e8d16170

SHA256 (6.2-RELEASE-pc98-bootonly.iso) = ee73ce2ab7a7f37adb5d71eb054e6e0ca3d986d2f7b6d80273139bba029cb091
SHA256 (6.2-RELEASE-pc98-disc1.iso) = 22ffa26aecbfad9efafd115ec6b4a74ce75bc920b0b63d159ee5c4bb35d79d1d

SHA256 (6.2-RELEASE-powerpc-bootonly.iso) = 7abc11e7bc9c80e11bcd87e8c85016ca3a6affbc986bbd9b4e02aec4dea17958
SHA256 (6.2-RELEASE-powerpc-disc1.iso) = 0c4533f474f6b79b37bfd3bf3297ef6fc044d82e2b8a64829900924685d2d1db

SHA256 (6.2-RELEASE-sparc64-bootonly.iso) = 902509d63d4beef190c0260ea570901769cb87e30904f7144e45583a5d81913b
SHA256 (6.2-RELEASE-sparc64-disc1.iso) = 9a864e017d652e584a959335088aa36be85d3c78568546afddf2c743e74111c1
SHA256 (6.2-RELEASE-sparc64-disc2.iso) = b5c34512fbc2edc1920ab1f7d811b06be0f79cd27f58ca9c8b93c5d5ebd041d7
SHA256 (6.2-RELEASE-sparc64-docs.iso) = 9d974edf7f100512b2c67fd1b8c0124e370e7b687120f5284e5cc8979e0e18d2
```
