# FreeBSD 8.4-RELEASE 安装说明

**FreeBSD 项目**

版权 © 2013 FreeBSD 文档项目

```ini
$FreeBSD: releng/8.4/release/doc/en_US.ISO8859-1/installation/article.xml 249128 2013-04-05 04:08:03Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

本文简要说明如何安装 FreeBSD 8.4-RELEASE，以及如何升级运行早期版本的系统。

## 1 安装 FreeBSD

关于安装 FreeBSD 的说明，请参阅《FreeBSD 手册》第 2 章。该章为 FreeBSD 新用户提供完整的安装演练，可在以下网址在线查阅：<http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html>

## 2 升级 FreeBSD

### 2.1 从源代码升级

基于源代码的更新步骤请参阅 <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/synching.html> 和 <http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook//makeworld.html>。

更新源代码时，CVS 使用的分支标签是 `RELENG_8_4`，SVN 则使用 `releng/8.4`。

### 2.2 使用“FreeBSD Update”升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行早期 FreeBSD 版本的 i386 和 amd64 系统进行二进制升级。运行 `7.[01234]-RELEASE`、`8.[0123]-RELEASE`、`8.4-BETA1` 或 `8.4-RC[12]` 的系统可按如下方式升级：

```sh
# freebsd-update upgrade -r 8.4-RELEASE
```

在此过程中，FreeBSD Update 可能会请求用户协助合并某些配置文件，或确认自动完成的合并是否正确。

```sh
# freebsd-update install
```

继续之前，必须使用新安装的内核重启系统。

```sh
# shutdown -r now
```

重启后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户态组件：

```sh
# freebsd-update install
```

此时，从 FreeBSD 7.4-RELEASE 或更早版本升级的系统用户，会被 freebsd-update 提示重新构建所有第三方应用程序（例如从 Ports 树安装的 Port），因为系统库已更新。

更新已安装的第三方应用程序后（同样，仅在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 输出消息表明需要这样做时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 8.4-RELEASE。

```sh
# shutdown -r now
```

---

本文档及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
