# FreeBSD 1.0-RELEASE 发行公告

- **发件人**：[jkh@whisker.lotus.ie](mailto:jkh@whisker.lotus.ie)（Jordan K. Hubbard）
- **新闻组**：comp.os.386bsd.announce
- **主题**：FreeBSD 1.0 RELEASE 现已发布
- **日期**：1993 年 11 月 1 日 16:12:20 -0800

FreeBSD 1.0 的首个“官方”版本现已发布，不再使用希腊字母标记——这就是“正式生产”版本。

从 EPSILON 到 RELEASE 之间固然修复了不少漏洞，但以下新增特性尤其值得一提：

- 动态缓冲区缓存机制：它会随你将内存挪作他用而自动伸缩。这应能显著提升磁盘操作速度。
- 适用于 Gravis UltraSound、SoundBlaster 等声卡的 Linux 声卡驱动。
- Mitsumi CD-ROM 接口及驱动器。
- 更新后的安装软盘。
- 对 ISA 总线设备的探测更加容错，这大大降低了设备之间发生冲突的可能性。
- 针对 XFree86 2.0 的高级 syscons 支持。

更多信息请阅读发行说明。

可通过 FTP 从 **freebsd.cdrom.com** 获取 FreeBSD 1.0 RELEASE，约一天内也会出现在各镜像站点上。

**发行版结构**：

**FreeBSD.cdrom.com:~ftp/pub/FreeBSD/**

- **FreeBSD-1.0-RELEASE/**：bin+src 发行套件。
- **FreeBSD-1.0-EPSILON-to-RELEASE**：供现有 EPSILON 站点使用的升级补丁。

一如既往地感谢网络上所有热心人士，他们通过查找漏洞、贡献修复以及总体上给予我们精神支持，为我们提供了巨大帮助。谢谢你们！

同时，继续感谢 Walnut Creek CDROM，他们持续（且迄今为止毫无盈利）的支持让这一切成为可能。

如有疑问，请照常发送至 [freebsd-questions@freefall.cdrom.com](mailto:freebsd-questions@freefall.cdrom.com)。漏洞报告请发送至 [freebsd-bugs@freefall.cdrom.com](mailto:freebsd-bugs@freefall.cdrom.com)，一般技术评论请发送至 [freebsd-hackers@freefall.cdrom.com](mailto:freebsd-hackers@freefall.cdrom.com)。

此致，FreeBSD 团队。

[发行版首页](https://www.freebsd.org/releases/)
