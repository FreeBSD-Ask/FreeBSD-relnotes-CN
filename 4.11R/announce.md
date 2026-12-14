# FreeBSD 4.11-RELEASE 发行公告

**日期：** 2005 年 1 月 25 日 12:02:10 -0500
**发件人：** Ken Smith <kensmith@FreeBSD.org>
**收件人：** <freebsd-announce@FreeBSD.org>
**主题：** FreeBSD 4.11-RELEASE 现已发布

发布工程团队很高兴地宣布 FreeBSD 4.11-RELEASE 现已发布，这是 FreeBSD 旧版（Legacy）开发分支的最新发行版本。自 2004 年 5 月的 FreeBSD 4.10-RELEASE 以来，我们对基本系统中的许多软件程序进行了保守更新，处理了已知的安全问题，并进行了许多 bug 修复。

有关新功能、已知问题和最新消息的完整列表，请参见发行说明和勘误列表，地址如下：

[http://www.FreeBSD.org/releases/4.11R/relnotes.html](http://www.freebsd.org/releases/4.11R/relnotes.html)

[http://www.FreeBSD.org/releases/4.11R/errata.html](http://www.freebsd.org/releases/4.11R/errata.html)

FreeBSD 4.11 将成为“勘误分支”。除安全修复外，发行后其他经过充分测试的基本功能修复也将提交至 RELENG_4_11 分支。安全公告和勘误通知均在 <freebsd-announce@freebsd.org> 邮件列表上公布。

预计这将是 RELENG_4 分支的最后一个发行版本。大多数开发者现在专注于 RELENG_5 分支或 HEAD 中的前沿开发。

有关 FreeBSD 发布工程活动的更多信息，请参见：

[http://www.FreeBSD.org/releng/](http://www.freebsd.org/releng/)

## 可用性

FreeBSD 4.11-RELEASE 支持 i386 和 alpha 架构，可通过网络直接安装、使用可引导介质安装，或复制到本地 NFS/FTP 服务器。两种架构的发行版现已提供。

请继续从我们的支持厂商处购买介质以支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 4.11 的产品：

| 公司 | 网址 |
| :--- | :--- |
| FreeBSD Mall, Inc. | [http://www.freebsdmall.com/](http://www.freebsdmall.com/) |
| Daemon News | [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html) |

如果你无法负担介质形式的 FreeBSD、不耐烦等待，或仅想用于推广目的，那么请务必下载 ISO 镜像。我们无法保证所有镜像站点都提供较大的 ISO 镜像。截至本公告发布时，可从以下站点获取。发行版镜像的 MD5 校验和附在本消息末尾。

### Bittorrent

与 5.3 发行版一样，我们正在试验 Bittorrent。发行版 ISO 镜像的追踪器集合可在以下地址获取：

[http://people.freebsd.org/~kensmith/4.11-torrent/](http://people.freebsd.org/~kensmith/4.11-torrent/)

### FTP

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.freebsd.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.freebsd.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.freebsd.org/pub/FreeBSD/)
- [ftp://ftp11.FreeBSD.org/pub/FreeBSD/](ftp://ftp11.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.at.FreeBSD.org/pub/FreeBSD/](ftp://ftp.at.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.au.FreeBSD.org/pub/FreeBSD/](ftp://ftp.au.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.ca.FreeBSD.org/](ftp://ftp2.ca.freebsd.org/)
- [ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ch.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.de.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.de.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/](ftp://ftp.ee.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.es.FreeBSD.org/pub/FreeBSD/](ftp://ftp.es.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.fi.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fi.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fr.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ie.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.is.FreeBSD.org/pub/FreeBSD/](ftp://ftp.is.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.jp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp8.jp.FreeBSD.org/pub/FreeBSD/](ftp://ftp8.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.kr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.kr.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.lt.FreeBSD.org/pub/FreeBSD/](ftp://ftp.lt.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.nl.FreeBSD.org/pub/FreeBSD/](ftp://ftp.nl.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.no.FreeBSD.org/pub/FreeBSD/](ftp://ftp.no.freebsd.org/pub/FreeBSD/)
- [ftp://ftp5.pl.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.pl.freebsd.org/pub/FreeBSD/)
- [ftp://ftp3.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.ru.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.se.FreeBSD.org/pub/FreeBSD/](ftp://ftp.se.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.sg.FreeBSD.org/pub/FreeBSD/](ftp://ftp.sg.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.si.FreeBSD.org/pub/FreeBSD/](ftp://ftp.si.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.sk.FreeBSD.org/pub/FreeBSD/](ftp://ftp.sk.freebsd.org/pub/FreeBSD/)
- [ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.tw.freebsd.org/pub/FreeBSD/)
- [ftp://ftp6.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp6.tw.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp.uk.freebsd.org/pub/FreeBSD/)
- [ftp://ftp6.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp6.us.freebsd.org/pub/FreeBSD/)
- [ftp://ftp10.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp10.us.freebsd.org/pub/FreeBSD/)

FreeBSD 还可通过以下国家和地区的匿名 FTP 镜像站点获取：阿根廷、澳大利亚、奥地利、巴西、加拿大、中国、克罗地亚、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、希腊、香港、匈牙利、冰岛、印度尼西亚、爱尔兰、意大利、日本、韩国、立陶宛、荷兰、新西兰、挪威、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、新加坡、斯洛伐克共和国、斯洛文尼亚、南非、西班牙、瑞典、瑞士、台湾、土耳其、乌克兰、英国和美国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你的区域镜像：

**ftp://ftp.\<yourdomain\>.FreeBSD.org/pub/FreeBSD**

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息以及所有活动镜像站点的当前列表，可在以下地址查阅：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参见 FreeBSD 手册第 2 章。它为新用户提供了完整的安装指南，可在以下网址在线获取：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问或工时，为 4.11 的发布工程活动提供资金支持，包括 The FreeBSD Mall、Hewlett Packard、Yahoo!、Sentex Communications 和 NTT/Verio。

4.11-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发布工程 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程、安全 |
| John Baldwin <[jhb@FreeBSD.org](mailto:jhb@FreeBSD.org)> | 发布工程 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | 发布工程、i386 发行版构建、镜像站点协调 |
| Hiroki Sato <[hrs@FreeBSD.org](mailto:hrs@FreeBSD.org)> | 发布工程、文档 |
| Wilko Bulte <[wilko@FreeBSD.org](mailto:wilko@FreeBSD.org)> | alpha 发行版构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Jacques A. Vidrine <[nectar@FreeBSD.org](mailto:nectar@FreeBSD.org)> | 安全官 |
| Paul Saab <[ps@FreeBSD.org](mailto:ps@FreeBSD.org)> | Bittorrent 协调 |

有些人在最后一刻付出了超出其应尽份额的努力。其中包括在 `linux_base-8` 软件包集成方面做了大量工作的 Alexander Leidinger <[netchild@FreeBSD.org](mailto:netchild@FreeBSD.org)>，以及因近期某些关键软件包出现安全问题而做了大量软件包重建工作的 Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)>。

### CD 镜像校验和

#### Alpha 版本：

```sh
MD5 (4.11-RELEASE-alpha-disc1-gnome.iso) = 3f0f49a9c7067f398ca0b47fd21234eb
MD5 (4.11-RELEASE-alpha-disc1-kde.iso) = b4c83df8e979741c7972f379154360aa
MD5 (4.11-RELEASE-alpha-disc2.iso) = 8fd241bab99fed226ef71184ed0b0b38
MD5 (4.11-RELEASE-alpha-miniinst.iso) = 3280b9e34fd26db7ce0dd24f1a05e7b4
```

#### i386 版本：

```sh
MD5 (4.11-RELEASE-i386-disc1-gnome.iso) = 80c6b06b83432efc6cbe1cff3ebd893f
MD5 (4.11-RELEASE-i386-disc1-kde.iso) = 84921fe6b6b4bfd3f7011788985d34e2
MD5 (4.11-RELEASE-i386-disc2.iso) = 73553999f9f8e2e49222ba14e8ecbde5
MD5 (4.11-RELEASE-i386-miniinst.iso) = 28b006bcdf5df8b8b7e8f1831085cdae
```

-ken
