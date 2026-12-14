# FreeBSD 13.5-RELEASE 安装说明

## 摘要

本文简要说明如何安装 FreeBSD 13.5-RELEASE，以及如何升级运行旧版本的系统。

## 安装 FreeBSD

FreeBSD 手册中的[安装 FreeBSD](https://docs.freebsd.org/en/books/handbook/bsdinstall/)一章提供了关于安装程序本身的更详细信息，包括带截图的引导式演练。

## 升级 FreeBSD

如果你要从之前的 FreeBSD 版本升级，请仔细阅读[发行说明](https://www.freebsd.org/releases/13.5R/relnotes/)中的升级章节，了解值得注意的不兼容性问题。

## 从源码升级

基于源代码的更新步骤请参阅[从源码更新 FreeBSD](https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld)。

使用 Git 时，请使用 `releng/13.5` 分支，后续的安全公告和勘误通知都将应用于该分支。

## 使用“FreeBSD Update”升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行旧版 FreeBSD 的 amd64、arm64 和 i386 系统进行二进制升级。运行 13.4-RELEASE 的系统可按以下步骤升级：

```sh
# freebsd-update fetch
# freebsd-update install
```

现在，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可以获取属于 13.5-RELEASE 的文件了。在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会请求你协助合并配置文件。

```sh
# freebsd-update upgrade -r 13.5-RELEASE
# freebsd-update install
```

在更新非内核组件之前，系统现在必须使用新安装的内核重新启动。

```sh
# shutdown -r now
```

重新启动后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户空间组件：

```sh
# freebsd-update install
```

此时，由于系统库的更新，从旧版 FreeBSD 升级的系统用户会被 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 提示重新构建或重新安装所有第三方应用程序（例如从 Ports 树安装的 Port，或通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 安装的软件包）。

更新已安装的第三方应用程序后（同样，仅在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 输出消息表明需要这样做时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 13.5-RELEASE：

```sh
# shutdown -r now
```
