# FreeBSD 14.6-RELEASE 安装说明

## 摘要

本文简要介绍 FreeBSD 14.6-RELEASE 的安装，以及从早期版本升级的方法。

## 目录

* [安装 FreeBSD](#安装-freebsd)
* [升级 FreeBSD](#升级-freebsd)

## 安装 FreeBSD

FreeBSD 手册中的 [安装 FreeBSD](https://docs.freebsd.org/en/books/handbook/bsdinstall/) 章节对安装程序本身提供了更深入的信息，包括带截图的引导式操作说明。

## 升级 FreeBSD

如果要从早期 FreeBSD 版本升级，请仔细阅读 [发行说明](https://www.freebsd.org/releases/14.6R/relnotes) 中关于升级的部分，了解重大的不兼容性问题。

## 从源码升级

基于源码的升级流程请参阅 [从源码更新 FreeBSD](https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld)。

Git 用户应使用 `releng/14.6` 分支，后续的安全公告或勘误通知将应用到该分支。

## 使用 FreeBSD Update 升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对 amd64、arm64 和 i386 系统从早期 FreeBSD 版本进行二进制升级。运行 14.5-RELEASE 的系统可按如下方式升级：

```sh
# freebsd-update fetch
# freebsd-update install
```

现在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可以获取 14.6-RELEASE 的相关文件。在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会要求协助合并配置文件。

```sh
# freebsd-update upgrade -r 14.6-RELEASE
# freebsd-update install
```

在更新非内核组件之前，必须先使用新安装的内核重启系统。

```sh
# shutdown -r now
```

重启后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 来安装新的用户空间组件：

```sh
# freebsd-update install
```

此时，由于系统库的更新，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会提示从早期 FreeBSD 版本升级的用户重新编译或重新安装所有第三方应用程序（例如，从 Ports 树安装的 Ports 或由 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 安装的软件包）。

在更新已安装的第三方应用程序之后（同样，仅当 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 打印了表明此操作必要的消息时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入完整的 14.6-RELEASE 系统：

```sh
# shutdown -r now
```
