# FreeBSD 4.10-RELEASE 发行公告

**日期：** 2004 年 5 月 27 日星期四 01:35:03 -0400

**发件人：** Ken Smith <kensmith@FreeBSD.org>

**收件人：** [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)

**主题：** FreeBSD 4.10-RELEASE 现已发布

我很高兴地宣布 FreeBSD 4.10-RELEASE 现已发布，这是 FreeBSD -STABLE 开发分支的最新发行版本。自 2003 年 10 月的 FreeBSD 4.9-RELEASE 以来，我们对基本系统中的许多软件程序进行了保守更新，处理了已知的安全问题，并进行了许多 bug 修复。

有关新特性、已知问题和最新消息的完整列表，请参见发行说明和勘误列表，可从以下地址获取：

[http://www.FreeBSD.org/releases/4.10R/relnotes.html](http://www.freebsd.org/releases/4.10R/relnotes.html)

[http://www.FreeBSD.org/releases/4.10R/errata.html](http://www.freebsd.org/releases/4.10R/errata.html)

FreeBSD 4.10 将成为首个“勘误分支”。以前版本 FreeBSD 的发布分支仅会应用关键安全修复。在 FreeBSD 4.10 中，修复范围将扩大，包括本地拒绝服务修复以及其他可能不涉及安全问题的重大且经过充分测试的修复。

当前计划是再发布一个 FreeBSD 4.X 发行版，即 FreeBSD 4.11-RELEASE。预计即将发布的 FreeBSD 5.3 将达到大多数用户能够迁移到 5.X 的成熟度。大多数开发者资源继续投入到 5.X 分支。

有关 FreeBSD 发布工程活动的更多信息，请参见：

[http://www.FreeBSD.org/releng/](http://www.freebsd.org/releng/)

## 可用性

FreeBSD 4.10-RELEASE 支持 i386 和 alpha 架构，可通过网络直接安装、使用可引导介质安装，或复制到本地 NFS/FTP 服务器。两种架构的发行版现已提供。

请继续通过从我们的支持厂商处购买介质来支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 4.10 的产品：

| 公司 | 网址 |
| :--- | :--- |
| FreeBSD Mall, Inc. | [http://www.freebsdmall.com/](http://www.freebsdmall.com/) |
| Daemon News | [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html) |

如果你无力购买介质形式的 FreeBSD、等不及，或只是想将其用于推广目的，那就尽管下载 ISO 镜像。我们无法保证所有镜像站点都会提供较大的 ISO 镜像，但至少可以从以下站点获取。发行镜像的 MD5 校验和附在本消息末尾。

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.freebsd.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.freebsd.org/pub/FreeBSD/)
- [ftp://ftp10.FreeBSD.org/pub/FreeBSD/](ftp://ftp10.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.au.FreeBSD.org/pub/FreeBSD/](ftp://ftp.au.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.au.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.au.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.dk.FreeBSD.org/pub/FreeBSD/](ftp://ftp.dk.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fr.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.kr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.kr.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.jp.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.ru.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ru.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.tw.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp.uk.freebsd.org/pub/FreeBSD/)
- [ftp://ftp3.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.us.freebsd.org/pub/FreeBSD/)
- [ftp://ftp10.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp10.us.freebsd.org/pub/FreeBSD/)
- [ftp://ftp11.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp11.us.freebsd.org/pub/FreeBSD/)
- [ftp://ftp15.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp15.us.freebsd.org/pub/FreeBSD/)

FreeBSD 还可通过以下国家和地区的匿名 FTP 镜像站点获取：阿根廷、澳大利亚、奥地利、巴西、加拿大、中国、克罗地亚、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、希腊、香港、匈牙利、冰岛、爱尔兰、意大利、日本、韩国、立陶宛、荷兰、挪威、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、新加坡、斯洛伐克共和国、斯洛文尼亚、南非、西班牙、瑞典、瑞士、台湾、土耳其、乌克兰、英国和美国。

在尝试中央 FTP 站点之前，请先通过以下地址检查你的区域镜像：

**ftp://ftp.\<yourdomain\>.FreeBSD.org/pub/FreeBSD**

任何其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息可在以下地址查阅：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参见 FreeBSD 手册第 2 章。它为新用户提供了完整的安装指南，可在以下网址在线获取：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问或工时，为 FreeBSD 4.10 的发布工程活动提供资金支持，包括 The FreeBSD Mall、Compaq、Yahoo!、Sentex Communications 和 NTT/Verio。

4.10-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发布工程，Alpha 发布构建 |
| Bruce A. Mah <[bmah@FreeBSD.org](mailto:bmah@FreeBSD.org)> | 发布工程，文档 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程，安全 |
| John Baldwin <[jhb@FreeBSD.org](mailto:jhb@FreeBSD.org)> | 发布工程 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发布工程 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | 发布工程，i386 发布构建，镜像站点协调 |
| Hiroki Sato <[hrs@FreeBSD.org](mailto:hrs@FreeBSD.org)> | 发布工程，文档 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Jacques A. Vidrine <[nectar@FreeBSD.org](mailto:nectar@FreeBSD.org)> | 安全官 |

## CD 镜像校验和

### i386：

```sh
MD5 (4.10-RELEASE-i386-disc1.iso) = acdfe766794b0b5fbb2e5997af6e78dd
MD5 (4.10-RELEASE-i386-disc2.iso) = 502c14e2e2d62c15d302da51ea36c199
MD5 (4.10-RELEASE-i386-miniinst.iso) = 3214c17137439ad422f53606d5626cad
```

### Alpha：

```sh
MD5 (4.10-RELEASE-alpha-disc1.iso) = 529fe8669a3fb5e127b5affc48b4c669
MD5 (4.10-RELEASE-alpha-disc2.iso) = b0d0293bfa7e6764800cb29dd22ebf45
MD5 (4.10-RELEASE-alpha-miniinst.iso) = c7c5d3149e32f88cfaef0759dfee2c55
```

-ken
