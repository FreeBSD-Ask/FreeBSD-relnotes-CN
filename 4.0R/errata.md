# FreeBSD 4.0-RELEASE 勘误

在安装此版本 FreeBSD 之前，如果你不打算阅读其他任何文档，至少无论如何都应该**阅读勘误**，以免遇到已经发现并修复的问题。顾名思义，这个 `ERRATA.TXT` 文件显然已经过时，但其他副本会在网络上持续更新，应作为你所用发行版的“当前勘误”查阅。这些勘误副本位于：

1. <http://www.FreeBSD.org/releases/>
2. **ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/<your-release>/ERRATA.TXT**（以及任何保持该位置最新镜像的站点）。

对此文件的任何更改也会自动通过电子邮件发送到：

<freebsd-current@FreeBSD.org>

有关所有 FreeBSD 安全公告，请参阅：

<http://www.FreeBSD.org/security/>

以获取最新的安全事件信息。

## 安全公告

当前有效的安全公告：无

## 系统更新信息

bin 分发集中的 tcpdump 二进制文件错误地链接到了 libcrypto.so 库，而该库只存在于单独的 crypto 分发集中。

因此，如果你只安装 bin 分发集而不安装 crypto 分发集，tcpdump 安装后将无法正常工作。

**修复方法：** 从以下位置下载新的 tcpdump 二进制文件：

- <http://people.FreeBSD.org/~kris/4.0R/i386/tcpdump>（i386）
- <http://people.FreeBSD.org/~kris/4.0R/alpha/tcpdump>（alpha）

此文件的 MD5 校验和为：

```sh
i386 version: MD5 (tcpdump) = 0b3d32b367e7312d546ccae8f1824391
alpha version: MD5 (tcpdump) = 2d113fa4c38c8a0299d558acb5c6ad57
```

要验证所下载副本的校验和，请执行以下命令：

```sh
/sbin/md5 /path/to/downloaded/tcpdump
```

并与上面的值比较。

### 工具源代码未由 install.sh 安装（sysinstall 之外）

如果你试图从 CDROM 中提取完整源代码（在 sysinstall 程序之外），最终会缺少工具源代码。

**修复方法：** 如果你从 **/cdrom/src** 运行 install.sh，还需要运行：

```sh
cat stool.?? | tar --unlink -xpzf - -C /usr/src
```

以安装工具源代码（**/usr/src/tools** 层级）。成功构建 world 需要这些源代码。

[发行版首页](https://www.freebsd.org/releases/)
