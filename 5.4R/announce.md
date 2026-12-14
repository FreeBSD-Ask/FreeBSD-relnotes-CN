# FreeBSD 5.4-RELEASE 发行公告

**日期：** 2005 年 5 月 9 日 17:01:58 -0400

**发件人：** Ken Smith <kensmith@FreeBSD.org>

**收件人：** [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)

**主题：** [FreeBSD-Announce] FreeBSD 5.4-RELEASE 发行公告

发行工程团队很高兴地宣布 FreeBSD 5.4-RELEASE 现已发布，这是 FreeBSD Stable 开发分支的最新发行版本。自 2004 年 11 月的 FreeBSD 5.3-RELEASE 以来，我们在功能、稳定性、性能以及部分硬件的设备驱动支持方面做了许多改进，同时处理了已知的安全问题并修复了许多 bug。

有关新功能、已知问题和最新消息的完整列表，请参见发行说明和勘误列表，地址如下：

[http://www.FreeBSD.org/releases/5.4R/relnotes.html](http://www.FreeBSD.org/releases/5.4R/relnotes.html)

[http://www.FreeBSD.org/releases/5.4R/errata.html](http://www.FreeBSD.org/releases/5.4R/errata.html)

FreeBSD 5.4 将成为“勘误分支”。除安全修复外，其他经过充分测试的基本功能修复也将在发行后提交到 `RELENG_5_4` 分支。安全公告和勘误公告都会在 [freebsd-announce@freebsd.org](mailto:freebsd-announce@freebsd.org) 邮件列表上发布。

预计 `RELENG_5` 分支还会至少再发布一个版本，很可能是两个。目前的计划是在未来几个月内创建 `RELENG_6` 分支，并在几个月后发布最初的 6.0-RELEASE。6.0-RELEASE 之后几个月将发布 5.5-RELEASE。

有关 FreeBSD 发行工程活动的更多信息，请参见：

[http://www.FreeBSD.org/releng/](http://www.FreeBSD.org/releng/)

## 献词

FreeBSD 5.4 发行版献给 Cameron Grant 的纪念。尽管身体有残疾，Cameron 仍是一位活跃的 FreeBSD 开发者，也是声音驱动子系统的主要架构师。他是人类精神战胜逆境的光辉典范。Cameron 激励了所有见过他的人；人们将深情地怀念他，并深切地想念他。

## 获取

FreeBSD 5.4-RELEASE 支持 i386、amd64、ia64、pc98、sparc64 和 alpha 架构，可以通过网络直接安装、使用可启动介质安装，或复制到本地 NFS/FTP 服务器。除 alpha 外，所有架构的发行版现已提供。alpha 的发行版应在一两天内提供。

请继续通过从我们的支持厂商购买介质来支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 5.4 的产品：

- FreeBSD Mall, Inc. [http://www.freebsdmall.com/](http://www.freebsdmall.com/)
- Daemonnews, Inc. [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html)

如果你无法负担介质形式的 FreeBSD、不耐烦等待，或仅想用于推广目的，那么请务必下载 ISO 镜像。我们无法保证所有镜像站点都提供较大的 ISO 镜像。截至本公告发布时，以下站点提供这些镜像。发行版镜像的 MD5 校验和附在本消息末尾。

## Bittorrent

与 5.3 发行版一样，我们正在试验 Bittorrent。发行版 ISO 镜像的一组 tracker 可在以下位置获取：

[http://people.freebsd.org/~kensmith/5.4-torrent/](http://people.freebsd.org/~kensmith/5.4-torrent/)

## FTP

截至本公告发布时，以下 FTP 站点提供 FreeBSD 5.4-RELEASE。

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.at.FreeBSD.org/pub/FreeBSD/](ftp://ftp.at.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ch.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/](ftp://ftp.ee.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.es.FreeBSD.org/pub/FreeBSD/](ftp://ftp.es.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.fi.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fi.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ie.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.is.FreeBSD.org/pub/FreeBSD/](ftp://ftp.is.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.pl.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.pl.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.se.FreeBSD.org/pub/FreeBSD/](ftp://ftp.se.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.si.FreeBSD.org/pub/FreeBSD/](ftp://ftp.si.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp.uk.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.us.FreeBSD.org/pub/FreeBSD/)

FreeBSD 也可从以下国家和地区镜像站点的匿名 FTP 获取：阿根廷、澳大利亚、奥地利、巴西、加拿大、中国、克罗地亚、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、希腊、香港、匈牙利、冰岛、印度尼西亚、爱尔兰、意大利、日本、韩国、立陶宛、荷兰、新西兰、挪威、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、新加坡、斯洛伐克共和国、斯洛文尼亚、南非、西班牙、瑞典、瑞士、台湾、土耳其、乌克兰、英国和美国。

在尝试中央 FTP 站点之前，请先访问以下地址查看你所在地区的镜像：

ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息，可在以下位置找到：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参见《FreeBSD 手册》第 2 章。它为 FreeBSD 新手提供了完整的安装演示，可在线访问：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

FreeBSD 开发者最应受到感谢。没有他们的努力，FreeBSD 就不会存在。

许多公司捐赠了设备、网络访问或工时来资助 FreeBSD 5.4 的发行工程活动，包括 The FreeBSD Mall、Hewlett Packard、Yahoo!、Sentex Communications、Sandvine, Inc.、FreeBSD Systems, Inc 和 NTT/Verio。

5.4-RELEASE 的发行工程团队包括：

| 成员 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发行工程 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发行工程、安全 |
| John Baldwin <[jhb@FreeBSD.org](mailto:jhb@FreeBSD.org)> | 发行工程 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | 发行工程，amd64、i386、sparc64 发行构建，镜像站点协调 |
| Hiroki Sato <[hrs@FreeBSD.org](mailto:hrs@FreeBSD.org)> | 发行工程、文档 |
| Doug White <[dwhite@FreeBSD.org](mailto:dwhite@FreeBSD.org)> | 发行工程 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发行工程、文档 |
| Wilko Bulte <[wilko@FreeBSD.org](mailto:wilko@FreeBSD.org)> | Alpha 发行构建 |
| Marcel Moolenaar <[marcel@FreeBSD.org](mailto:marcel@FreeBSD.org)> | ia64 发行构建 |
| Takahashi Yoshihiro <[nyan@FreeBSD.org](mailto:nyan@FreeBSD.org)> | pc98 发行构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Jacques A. Vidrine <[nectar@FreeBSD.org](mailto:nectar@FreeBSD.org)> | 安全官 |
| Paul Saab <[ps@FreeBSD.org](mailto:ps@FreeBSD.org)> | Bittorrent 协调 |

## CD 镜像校验和

```sh
MD5 (5.4-RELEASE-amd64-bootonly.iso) = 6882dd5ce59cda1ba4a66ef45f017597
MD5 (5.4-RELEASE-amd64-disc1.iso) = 26bca75d799c0a1690c6ae0bf0886234
MD5 (5.4-RELEASE-amd64-disc2.iso) = 3da9debeae15a49158b01b1d92843fbc

MD5 (5.4-RELEASE-i386-bootonly.iso) = 2afe65af7e7b994c3ce87cefda27352e
MD5 (5.4-RELEASE-i386-disc1.iso) = 3dbb37485535e129354bc099e24aed99
MD5 (5.4-RELEASE-i386-disc2.iso) = e4b748415ca783fce64cfafd6bd56f57

MD5 (5.4-RELEASE-ia64-bootonly.iso) = 45b032bf952e7ea8b2c42f94c3fa4997
MD5 (5.4-RELEASE-ia64-disc1.iso) = 2b1ad22da2ea0fe86345c99590049ebd
MD5 (5.4-RELEASE-ia64-disc2.iso) = 62e589928628453f1813db7402b4f3ad
MD5 (5.4-RELEASE-ia64-livefs.iso) = 6c05d71c36d84179923668faddf58e43

MD5 (5.4-RELEASE-pc98-disc1.iso) = 003dee8647e9b2cbca7df0d92011800f

MD5 (5.4-RELEASE-sparc64-bootonly.iso) = 91cb2304c2ecbcce0b312738649ba88d
MD5 (5.4-RELEASE-sparc64-disc1.iso) = 5f77c9a20e09d5ef66fad9c60e17c2ac
MD5 (5.4-RELEASE-sparc64-disc2.iso) = 7da34a32ca8196a34732548fe92d71e6
```
