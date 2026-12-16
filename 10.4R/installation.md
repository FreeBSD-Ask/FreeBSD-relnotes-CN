# FreeBSD 10.4-RELEASE 安装说明

## 摘要

本文简要说明如何安装 FreeBSD 10.4-RELEASE，以及如何升级运行旧版本的系统。

## 目录

- [安装 FreeBSD](https://www.freebsd.org/releases/10.4R/installation.html#install)
- [升级 FreeBSD](https://www.freebsd.org/releases/10.4R/installation.html#upgrade)
  - [从源码升级](https://www.freebsd.org/releases/10.4R/installation.html#upgrade-source)
  - [使用 FreeBSD Update 升级](https://www.freebsd.org/releases/10.4R/installation.html#upgrade-binary)

## 安装 FreeBSD

FreeBSD 手册的“安装 FreeBSD”章节提供了关于安装程序本身的更详细信息，包括带截图的引导式演练。

## 升级 FreeBSD

如果要从旧版 FreeBSD 升级，请仔细阅读发行说明中的升级部分，了解值得注意的不兼容性。

## 从源码升级

基于源代码的更新步骤请参阅“同步源码”和“重新构建 world”。

使用 SVN 时请使用 `releng/10.4` 分支，后续的安全公告或勘误通知都将应用在该分支上。

## 使用 FreeBSD Update 升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行旧版 FreeBSD 的 i386 和 amd64 系统进行二进制升级。运行 `10.3-RELEASE`、`10.4-RC[12]` 的系统可按以下步骤升级：

```sh
# freebsd-update fetch
# freebsd-update install
```

现在，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可以获取属于 10.4-RELEASE 的文件。在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会请求协助合并配置文件。

```sh
# freebsd-update upgrade -r 10.4-RELEASE
```

由于 FreeBSD 在发行介质上的打包方式发生变化，如果从 FreeBSD 9.3 升级，此过程中可能出现两个问题：

1. FreeBSD 内核此前可能出现在 **/boot/kernel** 或 **/boot/GENERIC** 中，现在只出现在 **/boot/kernel**。因此，**/boot/GENERIC** 中的任何内核都将被删除。请仔细阅读 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 打印的输出，并在继续之前确认更新后的内核将被放入 **/boot/kernel**。
2. **/usr/src** 中的 FreeBSD 源代码树（如果存在）将被删除。（通常 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具会更新源代码树，但在这种情况下，发行打包的变化导致 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具无法识别旧版本的源代码树与新版本的源代码树对应 FreeBSD 的同一部分。）

```sh
# freebsd-update install
```

在更新非内核组件之前，必须重启系统以使用新安装的内核。

```sh
# shutdown -r now
```

重启后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户空间组件：

```sh
# freebsd-update install
```

此时，从 FreeBSD 9.3-RELEASE 或更早版本升级的系统用户会被 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 提示重新编译所有第三方应用程序（例如从 Ports 树安装的 Port），因为系统库已更新。

在更新已安装的第三方应用程序后（同样，仅在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 输出消息表明需要这样做时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 10.4-RELEASE：

```sh
# shutdown -r now
```
