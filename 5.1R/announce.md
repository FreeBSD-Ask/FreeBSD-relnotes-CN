# FreeBSD 5.1-RELEASE 发行公告

**日期：** 2003 年 6 月 9 日 星期一 09:36:57 -0700 (PDT)
**发件人：** Scott Long [scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)
**收件人：** [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)
**主题：** [FreeBSD-Announce] ]FreeBSD 5.1 发布!

我深感荣幸和喜悦地宣布 FreeBSD 5.1-RELEASE 现已发布。此版本延续了 FreeBSD 在先进多处理器和应用程序线程支持方面的发展方向，并包含许多经过改进且广受欢迎的功能：

- 实验性的 1:1 和 M:N 线程库为高效的应用多线程提供内核支持。
- 对物理地址扩展（Physical Address Extensions）的支持使 Pentium Pro 及更高型号的 CPU 能够访问多达 64GB 的内存。
- 实验性的名称服务切换（Name Service Switch）基础设施使企业能够与 LDAP 和 Active Directory 服务无缝集成。
- 增强的 Jail 管理使一台服务器能够提供许多不同的“虚拟机”，同时减轻管理员的工作负担。
- 新增设备驱动包括对 IBM/Adaptec ServeRAID 控制器的支持，扩展了对 USB 2.0 和 USB 以太网适配器的支持，以及对 Promise Serial ATA 控制器的支持。
- 对 amd64 平台的实验性支持使 FreeBSD 能够在单处理器 AMD Opteron 系统上运行。

尽管稳定性大幅提高，许多缺陷也得到修复，但 FreeBSD 5.1 未必适合所有用户。较为保守的用户可能更愿意继续使用 FreeBSD 4.X。有关各种取舍的信息，以及 FreeBSD 4.X 和 5.X 未来计划的说明，可在《早期采用者指南》中找到：

[http://www.FreeBSD.org/releases/5.1R/early-adopter.html](http://www.FreeBSD.org/releases/5.1R/early-adopter.html)

有关新功能和已知问题的完整列表，请参见发行说明和勘误列表：

[http://www.FreeBSD.org/releases/5.1R/relnotes.html](http://www.FreeBSD.org/releases/5.1R/relnotes.html)

[http://www.FreeBSD.org/releases/5.1R/errata.html](http://www.FreeBSD.org/releases/5.1R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参见：

[http://www.FreeBSD.org/releng/](http://www.FreeBSD.org/releng/)

此版本献给 Alan Eldridge，以志纪念。Alan 是 KDE On FreeBSD 团队和 FreeBSD 社区中一位才华横溢、兢兢业业的成员，我们所有人都为他的离去而哀痛。如需了解更多信息，请参见 [http://freebsd.kde.org/memoriam/alane.php](http://freebsd.kde.org/memoriam/alane.php)。

## 可用性

FreeBSD 5.1-RELEASE 支持 i386、pc98、alpha、sparc64 和 ia64 架构，可使用引导软盘直接从网络安装，也可复制到本地 NFS/FTP 服务器后安装。所有架构的发行版现已提供。

请继续通过从我们的支持厂商处购买介质来支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 5.1 的产品：

| 厂商 | 网址 |
| :--: | :--: |
| FreeBSD Mall, Inc. | [http://www.freebsdmall.com/](http://www.freebsdmall.com/) |
| :----------------: | :--------------------------------------------------------: |

如果你无力购买介质形式的 FreeBSD、不愿等待，或只是想将其用于推广，那么请务必下载 ISO 镜像。我们无法保证所有镜像站点都提供较大的 ISO 镜像，但至少可从以下站点获取：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp12.FreeBSD.org/pub/FreeBSD/](ftp://ftp12.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp.tw.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.jp.freebsd.org/pub/FreeBSD/](ftp://ftp2.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp3.jp.freebsd.org/pub/FreeBSD/](ftp://ftp3.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp4.jp.freebsd.org/pub/FreeBSD/](ftp://ftp4.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp5.jp.freebsd.org/pub/FreeBSD/](ftp://ftp5.jp.freebsd.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.de.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.de.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.lt.FreeBSD.org/pub/FreeBSD/](ftp://ftp.lt.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.za.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.za.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.se.FreeBSD.org/pub/FreeBSD/](ftp://ftp.se.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp4.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp4.ru.FreeBSD.org/pub/FreeBSD/)

FreeBSD 还可通过以下国家的匿名 FTP 镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、日本、韩国、立陶宛、Saraville、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你的区域镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息可在以下地址查阅：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参见《FreeBSD 手册》第 2 章。该章为 FreeBSD 新用户提供完整的安装步骤，可在以下网址在线阅读：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问权限或工时，为 FreeBSD 5.1 的发布工程活动提供支持，包括 The FreeBSD Mall、Compaq、Yahoo!、Sentex Communications 和 NTT/Verio。

5.1-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--: | :--: |
| Scott Long [scottl@FreeBSD.org](mailto:scottl@FreeBSD.org) | 发布工程，IA32 和 Alpha 发布构建 |
| :--------------------------------------------------------: | :------------------------------: |
| Robert Watson [rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org) | 发布工程，安全 |
| :-------------------------------------------------------------: | :------------: |
| Murray Stokely [murray@FreeBSD.org](mailto:murray@FreeBSD.org) | 发布工程 |
| :------------------------------------------------------------: | :------: |
| Marcel Moolenaar [marcel@FreeBSD.org](mailto:marcel@FreeBSD.org) | IA64 发布构建 |
| :--------------------------------------------------------------: | :-----------: |
| Takahashi Yoshihiro [nyan@FreeBSD.org](mailto:nyan@FreeBSD.org) | PC98 发布构建 |
| :-------------------------------------------------------------: | :-----------: |
| Jacques A. Vidrine [nectar@FreeBSD.org](mailto:nectar@FreeBSD.org) | 安全官 |
