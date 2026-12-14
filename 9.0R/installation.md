# FreeBSD 9.0-RELEASE 安装说明

**FreeBSD 项目**

版权 © 2012 FreeBSD 文档项目

```ini
$FreeBSD: stable/9/release/doc/en_US.ISO8859-1/installation/article.sgml 230001 2012-01-12 03:52:53Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 及其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

本文简要说明如何安装 FreeBSD 9.0-RELEASE，以及如何升级运行早期版本的系统。

## 安装 FreeBSD

FreeBSD 手册的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bsdinstall.html)章节提供了关于安装程序本身的更详细信息，包括带截图的引导式演练。

## 升级 FreeBSD

如果你要从之前的 FreeBSD 版本升级，请仔细阅读[发行说明中的升级部分](http://www.FreeBSD.org/releases/9.0R/relnotes-detailed.html#UPGRADE)，了解值得注意的不兼容性。

### 从源码升级

基于源代码的更新步骤请参阅 <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/synching.html> 和 <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook//makeworld.html>。

对于 SVN，请使用 `releng/9.0` 分支，后续的安全公告或勘误通知都将应用在该分支上。对于 CVS，用于更新源代码的分支标签为 `RELENG_9_0`。

### 使用“FreeBSD Update”升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行早期 FreeBSD 版本的 i386 和 amd64 系统进行二进制升级。运行 `7.[34]-RELEASE`、`8.[12]-RELEASE`、`9.0-BETA[123]` 或 `9.0-RC[123]` 的系统可按如下方式升级：

首先，确保当前系统是最新的；最近对 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 做了一项更改（勘误通知 [FreeBSD-EN-12:01.freebsd-update](http://security.FreeBSD.org/advisories/FreeBSD-EN-12:01.freebsd-update.asc)），升级到 FreeBSD 9.0-RELEASE 需要这项更改。

```sh
# freebsd-update fetch
# freebsd-update install
```

现在，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可以获取属于 9.0-RELEASE 的内容。在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会请求协助合并配置文件。

```sh
# freebsd-update upgrade -r 9.0-RELEASE
```

由于 FreeBSD 在发行介质上的打包方式发生变化，如果从 FreeBSD 7.x 或 8.x 升级，此过程中可能出现两个问题：

1. FreeBSD 内核此前可能出现在 **/boot/kernel** 或 **/boot/GENERIC** 中，现在只出现在 **/boot/kernel**。因此，**/boot/GENERIC** 中的任何内核都将被删除。请仔细阅读 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 打印的输出，并在继续之前确认更新后的内核将被放入 **/boot/kernel**。

2. **/usr/src** 中的 FreeBSD 源代码树（如果存在）将被删除。（通常 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具会更新源代码树，但在这种情况下，发行打包的变化导致 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具无法识别旧版本的源代码树与新版本的源代码树对应 FreeBSD 的同一部分。）

```sh
# freebsd-update install
```

在更新非内核组件之前，必须使用新安装的内核重启系统。

```sh
# shutdown -r now
```

重启后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户态组件：

```sh
# freebsd-update install
```

此时，从 FreeBSD 8.2-RELEASE 或更早版本升级的系统用户会被 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 提示重新构建所有第三方应用程序（例如从 Ports 树安装的 Port），因为系统库已更新。

在更新已安装的第三方应用程序后（同样，仅在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 输出消息表明需要这样做时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 9.0-RELEASE：

```sh
# shutdown -r now
```

---

本文档及其他与发行相关的文档可从 <http://www.FreeBSD.org/releases/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 9.0-STABLE 用户应订阅 <stable@FreeBSD.org> 邮件列表。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
