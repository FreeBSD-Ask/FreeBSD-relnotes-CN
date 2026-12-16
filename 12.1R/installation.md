# FreeBSD 12.1-RELEASE 安装说明

## 摘要

本文简要说明如何安装 FreeBSD 12.1-RELEASE，以及如何升级运行旧版本的系统。

## 安装 FreeBSD

FreeBSD 手册的“安装 FreeBSD”章节提供了关于安装程序本身的更详细信息，包括带截图的引导式演练。

## 升级 FreeBSD

如果你要从旧版 FreeBSD 升级，请仔细阅读发行说明中的升级部分，了解值得注意的不兼容性。

## 从源码升级

基于源代码的更新步骤，请参阅“从源码更新 FreeBSD”。

使用 SVN 时，请使用 `releng/12.1` 分支，后续的安全公告或勘误通知都将应用在该分支上。

## 使用 FreeBSD Update 升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行旧版 FreeBSD 的 i386 和 amd64 系统进行二进制升级。运行 11.3-RELEASE 或 12.0-RELEASE 的系统可按以下步骤升级：

```sh
# freebsd-update fetch
# freebsd-update install
```

现在，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可以获取属于 12.1-RELEASE 的文件。在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会询问你如何合并配置文件。

```sh
# freebsd-update upgrade -r 12.1-RELEASE
# freebsd-update install
```

此时必须先使用新安装的内核重启系统，然后才能更新非内核组件。

```sh
# shutdown -r now
```

重启后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户态组件：

```sh
# freebsd-update install
```

此时，对于从旧版 FreeBSD 升级的系统，由于系统库已更新，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会提示用户重新构建所有第三方应用程序（例如从 Ports 树安装的 Ports）。

在更新已安装的第三方应用程序后（同样，仅在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 输出消息表明需要这样做时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 12.1-RELEASE：

```sh
# shutdown -r now
```

重启后，建议重新生成 pkg 二进制工具，以免日后使用 pkg 工具安装某些应用程序时出现问题。

```sh
# pkg-static install -f pkg
```
