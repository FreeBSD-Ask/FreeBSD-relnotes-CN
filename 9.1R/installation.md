# FreeBSD 9.1-RELEASE 安装说明

本文简要说明如何安装 FreeBSD 9.1-RELEASE，以及如何升级运行旧版本的系统。

## 安装 FreeBSD

FreeBSD 手册的 [“安装 FreeBSD”](https://docs.freebsd.org/en/books/handbook/#bsdinstall) 章节提供了关于安装程序本身的更详细信息，包括带截图的引导式演练。

## 升级 FreeBSD

如果要从旧版 FreeBSD 升级，请仔细阅读 [发行说明中的升级部分](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#upgrade)，了解值得注意的不兼容性。

### 从源码升级

基于源代码的更新步骤请参阅 [同步源码](https://docs.freebsd.org/en/books/handbook/#synching) 和 [重新构建 world](https://docs.freebsd.org/en/books/handbook/#makeworld)。

使用 SVN 时请使用 `releng/9.1` 分支，后续的安全公告或勘误通知都将应用在该分支上。使用 CVS 更新源码时，分支标签为 `RELENG_9_1`。

### 使用 FreeBSD Update 升级

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持对运行旧版 FreeBSD 的 i386 和 amd64 系统进行二进制升级。运行 `7.[34]-RELEASE`、`8.[12]-RELEASE`、`9.0-RELEASE`、`9.1-BETA1` 或 `9.1-RC[123]` 的系统可按以下步骤升级：

首先，确保当前系统是最新的；最近对 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 做了一项更改（勘误通知 [FreeBSD-EN-12:01.freebsd-update](https://security.freebsd.org/advisories/FreeBSD-EN-12:01.freebsd-update.asc)），升级到 FreeBSD 9.1-RELEASE 需要这项更改。

```sh
# freebsd-update fetch
# freebsd-update install
```

现在，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可以获取属于 9.1-RELEASE 的文件。在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 会请求协助合并配置文件。

```sh
# freebsd-update upgrade -r 9.1-RELEASE
```

由于 FreeBSD 在发行介质上的打包方式发生变化，如果从 FreeBSD 7.x 或 8.x 升级，此过程中可能出现两个问题：

1. FreeBSD 内核此前可能出现在 **/boot/kernel** 或 **/boot/GENERIC** 中，现在只出现在 **/boot/kernel**。因此，**/boot/GENERIC** 中的任何内核都将被删除。请仔细阅读 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 打印的输出，并在继续之前确认更新后的内核将被放入 **/boot/kernel**。
2. **/usr/src** 中的 FreeBSD 源代码树（如果存在）将被删除。（通常 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具会更新源代码树，但在这种情况下，发行打包的变化导致 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具无法识别旧版本的源代码树与新版本的源代码树对应 FreeBSD 的同一部分。）

```sh
# freebsd-update install
```

在更新非内核组件之前，必须重启系统以使用新安装的内核。

```sh
# shutdown -r now
```

重启后，需要再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户态组件：

```sh
# freebsd-update install
```

此时，从 FreeBSD 8.2-RELEASE 或更早版本升级的系统用户会被 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 提示重新编译所有第三方应用程序（例如从 Ports 树安装的 Port），因为系统库已更新。

在更新已安装的第三方应用程序后（同样，仅在 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 输出消息表明需要这样做时），再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)，以便删除旧的（不再使用的）系统库：

```sh
# freebsd-update install
```

最后，重启进入 9.1-RELEASE。

```sh
# shutdown -r now
```
