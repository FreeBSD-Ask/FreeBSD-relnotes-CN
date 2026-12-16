# FreeBSD 5.0-RELEASE 发行公告

**日期：** 2003 年 1 月 19 日（星期日）10:03:42 -0700  
**发件人：** [scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)（Scott Long）  
**收件人：** [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)  
**主题：** FreeBSD 5.0 现已发布

我很荣幸地宣布 FreeBSD 5.0-RELEASE 现已发布。本发行版是近三年工作的结晶，使 FreeBSD 踏上先进的多处理器和应用程序线程支持之路，并引入了对 sparc64 和 ia64 平台的支持。新增和改进的功能包括：

- UFS2，第二代 UFS 文件系统，突破了当前 1TB 的文件系统限制。
- 后台文件系统检查（bgfsck）和文件系统快照，使进行文件系统修复和备份任务时无需停机。
- 对强制访问控制（MAC）的实验性支持，为管理员定义系统安全策略提供了可扩展且灵活的手段。
- 内核中的细粒度锁定，为大幅提高多处理器系统的效率铺平了道路。
- 对蓝牙、ACPI、CardBus、IEEE 1394 以及实验性硬件加密加速的支持，使 FreeBSD 保持在新技术的前沿。
- GCC 3.2.1 编译器提供了不断改进的 GNU 编译器集合的最新版本。
- GEOM（可扩展且灵活的存储框架）和 DEVFS（设备虚拟文件系统）简化了存储与设备管理，同时为新的企业存储技术打开了大门。
- 对 sparc64 和 ia64 平台的支持，扩展了 FreeBSD 对先进 64 位计算平台的支持。

尽管 FreeBSD 5.0 包含许多令人兴奋的新功能，但可能并不适合所有用户。较为保守的用户可能更愿意继续使用 FreeBSD 4.X。有关各种取舍的信息，以及 FreeBSD 4.X 和 5.X 未来计划的说明，可在《早期采用者指南》中找到，地址如下：

[http://www.FreeBSD.org/releases/5.0R/early-adopter.html](http://www.FreeBSD.org/releases/5.0R/early-adopter.html)

有关新功能和已知问题的完整列表，请参阅发行说明和勘误列表，地址如下：

[http://www.FreeBSD.org/releases/5.0R/relnotes.html](http://www.FreeBSD.org/releases/5.0R/relnotes.html)

[http://www.FreeBSD.org/releases/5.0R/errata.html](http://www.FreeBSD.org/releases/5.0R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参阅：

[http://www.FreeBSD.org/releng/](http://www.FreeBSD.org/releng/)

**可用性**

FreeBSD 5.0-RELEASE 支持 i386、pc98、alpha、sparc64 和 ia64 架构，可使用引导软盘直接通过网络安装，也可复制到本地 NFS/FTP 服务器后安装。所有架构的发行版现已提供。

请继续通过从我们的支持厂商处购买介质来支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 5.0 的产品：

| 发行商 | 网址 |
| :----: | :--: |
| FreeBSD Mall, Inc. | [http://www.freebsdmall.com/](http://www.freebsdmall.com/) |
| Daemonnews, Inc. | [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html) |

如果你无力购买介质版 FreeBSD、等不及，或者只是想用它来做推广，那就尽管下载 ISO 镜像。我们无法保证所有镜像站点都提供较大的 ISO 镜像，但至少可从以下站点获取：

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

FreeBSD 还可通过以下国家的匿名 FTP 镜像站点获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、日本、韩国、立陶宛、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你的区域镜像：

**ftp://ftp.\<yourdomain\>.FreeBSD.org/pub/FreeBSD**

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息，请参阅：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参阅《FreeBSD 手册》第 2 章。该章为新接触 FreeBSD 的用户提供完整的安装演练，可在以下网址在线获取：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

**致谢**

许多公司捐赠了设备、网络访问或工时，为 FreeBSD 5.0 的发行工程活动提供资助，包括 The FreeBSD Mall、Compaq、Yahoo!、Sentex Communications 和 NTT/Verio。

5.0-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--: | :--: |
| Scott Long [scottl@FreeBSD.org](mailto:scottl@FreeBSD.org) | 发布工程与构建 |
| Bruce A. Mah [bmah@FreeBSD.org](mailto:bmah@FreeBSD.org) | 发布工程、文档 |
| Robert Watson [rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org) | 发布工程、安全 |
| John Baldwin [jhb@FreeBSD.org](mailto:jhb@FreeBSD.org) | 发布工程 |
| Murray Stokely [murray@FreeBSD.org](mailto:murray@FreeBSD.org) | 发布工程 |
| Marcel Moolenaar [marcel@FreeBSD.org](mailto:marcel@FreeBSD.org) | IA64 发布构建 |
| Takahashi Yoshihiro [nyan@FreeBSD.org](mailto:nyan@FreeBSD.org) | PC98 发布构建 |
| Kris Kennaway [kris@FreeBSD.org](mailto:kris@FreeBSD.org) | 软件包构建 |
| Jacques A. Vidrine [nectar@FreeBSD.org](mailto:nectar@FreeBSD.org) | 安全官 |
