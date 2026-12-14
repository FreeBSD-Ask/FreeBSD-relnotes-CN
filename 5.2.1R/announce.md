# FreeBSD 5.2.1-RELEASE 发行公告

**日期：** 2004 年 2 月 25 日 20:31:31 -0700 (MST)

**发件人：** Scott Long <scottl@FreeBSD.org>

**收件人：** <freebsd-announce@FreeBSD.org>

**主题：** [FreeBSD-Announce] FreeBSD 5.2.1 Released!

我再次非常荣幸并高兴地宣布 FreeBSD 5.2.1-RELEASE 现已发布。这是一个“点版本”，旨在解决 FreeBSD 5.2 发行版中发现的若干 bug 和漏洞。其中包括：

- 显著改进了 ATA/IDE 和 SATA 的处理。超时、错误恢复以及某些主/从配置的问题已基本解决。
- `kdeadmin3` 软件包已更新，修复了 KUser 工具中发现的密码数据库损坏问题。
- 第三方 NSS 模块现在可以支持用户数量众多的组。
- 修复了 `sk` 以太网驱动中的多播和混杂模式，使其能在 DHCP 环境中运行。
- XFree86 4.3 服务器已更新到最新版本，以防范若干已公开的安全漏洞。

FreeBSD 5.2.1 相对于 FreeBSD 5.2 还包含多项其他重大的稳定性和安全性改进。不过，它仍被视为“新技术”发行版，可能并不适合所有用户。需求更为保守的用户可能更愿意继续使用 FreeBSD 4.X。关于各种权衡的信息，以及 FreeBSD 4.X 和 5.X 未来计划的说明，可在早期采用者指南中找到，地址为：

[http://www.FreeBSD.org/releases/5.2.1R/early-adopter.html](http://www.freebsd.org/releases/5.2.1R/early-adopter.html)

有关新功能和已知问题的完整列表，请参阅发行说明和勘误列表，地址为：

[http://www.FreeBSD.org/releases/5.2.1R/relnotes.html](http://www.freebsd.org/releases/5.2.1R/relnotes.html)

[http://www.FreeBSD.org/releases/5.2.1R/errata.html](http://www.freebsd.org/releases/5.2.1R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参阅：

[http://www.FreeBSD.org/releng/](http://www.freebsd.org/releng/)

## 可用性

FreeBSD 5.2.1-RELEASE 支持 i386、pc98、alpha、sparc64、amd64 和 ia64 架构，可使用引导软盘直接通过网络安装，也可复制到本地 NFS/FTP 服务器。所有架构的发行版现已提供。

请通过从我们的支持厂商处购买介质来继续支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 5.2.1 的产品：

| 公司 | 网址 |
| :--- | :--- |
| FreeBSD Mall, Inc. | [http://www.freebsdmall.com/](http://www.freebsdmall.com/) |
| Daemonnews, Inc. | [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html) |

如果你无力购买介质形式的 FreeBSD、没有耐心等待，或者只是想用它来推广 FreeBSD，那么请尽管下载 ISO 镜像。我们无法保证所有镜像站点都提供较大的 ISO 镜像，但至少可从以下站点获取：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp4.FreeBSD.org/pub/FreeBSD/](ftp://ftp4.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp14.FreeBSD.org/pub/FreeBSD/](ftp://ftp14.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.de.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.de.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.de.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.de.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.de.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.de.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp6.tw.freebsd.org/pub/FreeBSD/](ftp://ftp6.tw.freebsd.org/pub/FreeBSD/)
- [ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.uk.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.uk.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.uk.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp4.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp4.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp11.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp11.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp14.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp14.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp15.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp15.us.FreeBSD.org/pub/FreeBSD/)

FreeBSD 也可通过匿名 FTP 从以下国家的镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、日本、韩国、立陶宛、Amylonia、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你所在地区的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将依次标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息，可在以下地址找到：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参阅《FreeBSD 手册》第 2 章。它为初次接触 FreeBSD 的用户提供了完整的安装演练，可在线访问：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问或工时，以资助 FreeBSD 5.2.1 的发布工程活动，包括 The FreeBSD Mall、Compaq、Yahoo!、Sentex Communications 和 NTT/Verio。

5.2.1-RELEASE 的发布工程团队包括：

| 成员 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发布工程，I386 和 Alpha 发行版构建 |
| Bruce A. Mah <[bmah@FreeBSD.org](mailto:bmah@FreeBSD.org)> | 发布工程，文档 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程，安全 |
| John Baldwin <[jhb@FreeBSD.org](mailto:jhb@FreeBSD.org)> | 发布工程 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发布工程 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | Sparc64 发行版构建，镜像站点协调 |
| Marcel Moolenaar <[marcel@FreeBSD.org](mailto:marcel@FreeBSD.org)> | IA64 发行版构建 |
| David O'Brien <[obrien@FreeBSD.org](mailto:obrien@FreeBSD.org)> | AMD64 发行版构建 |
| Takahashi Yoshihiro <[nyan@FreeBSD.org](mailto:nyan@FreeBSD.org)> | PC98 发行版构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Jacques A. Vidrine <[nectar@FreeBSD.org](mailto:nectar@FreeBSD.org)> | 安全官 |

## CD 镜像校验和

```sh
MD5 (5.2.1-RELEASE-alpha-bootonly.iso) = 44136b68eb96d0b0776fcbca3648b020
MD5 (5.2.1-RELEASE-alpha-disc1.iso) = ff5a9ebff52dba2db2e5afdfc996cfe4
MD5 (5.2.1-RELEASE-alpha-disc2.iso) = bace8bceb3186b5bdeccccdc1c2b26cb
MD5 (5.2.1-RELEASE-alpha-miniinst.iso) = 2a30597f5306a539963e826f1f29fb91

MD5 (5.2.1-RELEASE-amd64-bootonly.iso) = 60a590202b07b264d33e30a40f745ba6
MD5 (5.2.1-RELEASE-amd64-disc1.iso) = 7fdc18683561f58df0a2bc6327a6552b
MD5 (5.2.1-RELEASE-amd64-disc2.iso) = fce7b8a76e85772c9d572b84ba1107af
MD5 (5.2.1-RELEASE-amd64-miniinst.iso) = ff4d14fffaa8c4864e167f7df57189ee

MD5 (5.2.1-RELEASE-i386-bootonly.iso) = 5035853dd92a0807645dc1674a2ee028
MD5 (5.2.1-RELEASE-i386-disc1.iso) = 9a1c764680504f5b7d2fb8c2d07de8e0
MD5 (5.2.1-RELEASE-i386-disc2.iso) = 86b96a834fdda87f7436373c53ff3662
MD5 (5.2.1-RELEASE-i386-miniinst.iso) = 6f035aef6598c0307cf53a896ccfa12f

MD5 (5.2.1-RELEASE-ia64-bootonly.iso) = dcdb3bc8fc5ae29fa7deeb836debc0a7
MD5 (5.2.1-RELEASE-ia64-disc2.iso) = 59349f53622559263f77a6d599ebb74e
MD5 (5.2.1-RELEASE-ia64-miniinst.iso) = 80148ffa7420828e28ce53ccfe3f1b8b

MD5 (5.2.1-RELEASE-pc98-disc2.iso) = 06243edad4243fbdfa45f34965c13e5d
MD5 (5.2.1-RELEASE-pc98-miniinst.iso) = 513c50b09da1cf1d8afda8df3599e754

MD5 (5.2.1-RELEASE-sparc64-bootonly.iso) = e9b3e29c6c78aeb5f9176f8c04b9de93
MD5 (5.2.1-RELEASE-sparc64-disc1.iso) = f9d463ccd832a3157603c68ddb9126ae
MD5 (5.2.1-RELEASE-sparc64-disc2.iso) = 8a2c544ce9d9a6c632c8a5120ee99bc7
MD5 (5.2.1-RELEASE-sparc64-miniinst.iso) = 069784739bd4c2244077f8423d97fda6
```

---

此文件及其他与发布相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
