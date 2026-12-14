# FreeBSD 5.2-RELEASE 发行公告

**日期：** 2004 年 1 月 12 日 13:25:30 -0700 (MST)
**发件人：** Scott Long <scottl@FreeBSD.org>
**收件人：** <freebsd-announce@FreeBSD.org>
**主题：** [FreeBSD-Announce] FreeBSD 5.2 Released!

我很荣幸再次宣布 FreeBSD 5.2-RELEASE 现已发布。在 FreeBSD 5.1 成功的基础上，此版本包含：

- 对单处理器和多处理器 AMD Athlon64 与 Opteron 系统的完整 Tier-1 支持。
- 动态链接的根分区，使安装占用更小，并与名称服务切换子系统更好地集成。
- 新增并改进了对 IDE、SATA 和 802.11a/b/g 设备的驱动支持，并与 ACPI 电源管理子系统显著更好地集成。
- 对网络文件系统第 4 版协议的客户端支持。
- 对 IP 流量的多线程过滤与转发的实验性第一阶段支持。这也为下一版 FreeBSD 中完全多线程的网络栈奠定了基础。
- 内置对最新 Gnome 2.4 和 KDE 3.1 桌面的支持。

FreeBSD 5.2 还包含相对于 FreeBSD 5.1 的多项重大稳定性和性能改进。但是，它仍被视为“新技术”发行版，可能不适合所有用户。需求较为保守的用户可能更愿意继续使用 FreeBSD 4.X。有关各种权衡的信息，以及 FreeBSD 4.X 和 5.X 未来计划的说明，可在早期采用者指南中找到：

[http://www.FreeBSD.org/releases/5.2R/early-adopter.html](http://www.FreeBSD.org/releases/5.2R/early-adopter.html)

有关新特性和已知问题的完整列表，请参阅发行说明和勘误列表，可在以下地址获取：

[http://www.FreeBSD.org/releases/5.2R/relnotes.html](http://www.FreeBSD.org/releases/5.2R/relnotes.html)

[http://www.FreeBSD.org/releases/5.2R/errata.html](http://www.FreeBSD.org/releases/5.2R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参阅：

[http://www.FreeBSD.org/releng/](http://www.FreeBSD.org/releng/)

## 可用性

FreeBSD 5.2-RELEASE 支持 i386、pc98、alpha、sparc64、amd64 和 ia64 架构，可以使用引导软盘直接从网络安装，或复制到本地 NFS/FTP 服务器。所有架构的发行版现已可用。

请继续通过从我们的支持厂商处购买介质来支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 5.2 的产品：

- FreeBSD Mall, Inc. [http://www.freebsdmall.com/](http://www.freebsdmall.com/)
- Daemonnews, Inc. [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html)

如果你无力购买介质形式的 FreeBSD、不愿等待，或仅想用于推广目的，那么请务必下载 ISO 镜像。我们无法保证所有镜像站点都提供较大的 ISO 镜像，但至少可以从以下站点获取：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp4.FreeBSD.org/pub/FreeBSD/](ftp://ftp4.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp6.FreeBSD.org/pub/FreeBSD/](ftp://ftp6.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp9.FreeBSD.org/pub/FreeBSD/](ftp://ftp9.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp11.FreeBSD.org/pub/FreeBSD/](ftp://ftp11.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp12.FreeBSD.org/pub/FreeBSD/](ftp://ftp12.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.jp.freebsd.org/pub/FreeBSD/](ftp://ftp2.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp4.jp.freebsd.org/pub/FreeBSD/](ftp://ftp4.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp5.jp.freebsd.org/pub/FreeBSD/](ftp://ftp5.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.de.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.de.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.se.FreeBSD.org/pub/FreeBSD/](ftp://ftp.se.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/)

FreeBSD 还可通过匿名 FTP 从以下国家的镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、日本、韩国、立陶宛、阿米洛尼亚、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你所在地区的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息，可在以下地址找到：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参阅《FreeBSD 手册》第 2 章。它为 FreeBSD 新手提供了完整的安装演练，可在以下地址在线查阅：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问或工时，为 FreeBSD 5.2 的发布工程活动提供资金支持，包括 The FreeBSD Mall、Compaq、Yahoo!、Sentex Communications 和 NTT/Verio。

5.2-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发布工程，IA32 和 Alpha 发行构建 |
| Bruce A. Mah <[bmah@FreeBSD.org](mailto:bmah@FreeBSD.org)> | 发布工程，文档 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程，安全 |
| John Baldwin <[jhb@FreeBSD.org](mailto:jhb@FreeBSD.org)> | 发布工程 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发布工程 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | Sparc64 发行构建，镜像站点协调 |
| Marcel Moolenaar <[marcel@FreeBSD.org](mailto:marcel@FreeBSD.org)> | IA64 发行构建 |
| David O'Brien <[obrien@FreeBSD.org](mailto:obrien@FreeBSD.org)> | AMD64 发行构建 |
| Takahashi Yoshihiro <[nyan@FreeBSD.org](mailto:nyan@FreeBSD.org)> | PC98 发行构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Jacques A. Vidrine <[nectar@FreeBSD.org](mailto:nectar@FreeBSD.org)> | 安全官 |

## CD 镜像校验和

```sh
MD5 (5.2-RELEASE-i386-bootonly.iso) = 3adbf5641c35ce2fb4f60295a9131794
MD5 (5.2-RELEASE-i386-disc1.iso) = cc2c9f647850df2bf96a478f0cbf18b6
MD5 (5.2-RELEASE-i386-disc2.iso) = ae5e15ee38e3f4f2a05c9355fa0a1aed
MD5 (5.2-RELEASE-i386-miniinst.iso) = 40c9a789d7d8e472914f9bc1e34ea04f

MD5 (5.2-RELEASE-alpha-bootonly.iso) = 75f19aa7c24ac91af9bc21376a1d980b
MD5 (5.2-RELEASE-alpha-disc1.iso) = 727785cb6485828db5e7f6b75217ed55
MD5 (5.2-RELEASE-alpha-disc2.iso) = b83e38a9cd698051fc05915932b03b82
MD5 (5.2-RELEASE-alpha-miniinst.iso) = 87042a14d0de3979667bb9d41bd84d45

MD5 (5.2-RELEASE-sparc64-bootonly.iso) = e08fe8cf77549c7404acf7ee03eeeb0e
MD5 (5.2-RELEASE-sparc64-disc1.iso) = 2373f5bd491a15cfc8fa856fe92b75b9
MD5 (5.2-RELEASE-sparc64-disc2.iso) = 2fb598c20873f79fcf1afc112de06641
MD5 (5.2-RELEASE-sparc64-miniinst.iso) = f6f064e3785367f1b2d673502f59565a

MD5 (5.2-RELEASE-ia64-bootonly.iso) = b8ac4103a1703df9dba00f14a7c7557c
MD5 (5.2-RELEASE-ia64-disc1.iso) = d473c7fc79f8e40b3e331300ead5b90e
MD5 (5.2-RELEASE-ia64-disc2.iso) = c2a59d77bac522e7f8dee0460423cc2a
MD5 (5.2-RELEASE-ia64-miniinst.iso) = a545b3974d18f0fd7796bff84b50825f

MD5 (5.2-RELEASE-amd64-bootonly.iso) = 4cefddd4dd3f1b67e9f78380a058de81
MD5 (5.2-RELEASE-amd64-disc1.iso) = 308af2fa0e96a394d445e8e89c1cbece
MD5 (5.2-RELEASE-amd64-disc2.iso) = b00834c97fbab12d3ea4b159134a8f63
MD5 (5.2-RELEASE-amd64-miniinst.iso) = 06f19271f985ca1acbd45fe9a6b13204

MD5 (5.2-RELEASE-pc98-disc2.iso) = b167880c4e644f16f7377b715ccbf7c6
MD5 (5.2-RELEASE-pc98-miniinst.iso) = 3b6ca2637d41e7052c028a41a1cefc6d
```
