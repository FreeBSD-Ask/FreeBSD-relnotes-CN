# FreeBSD 4.1-RELEASE 勘误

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

FreeBSD 引导管理器（boot0）有一个错误，会导致机器在引导时挂起且屏幕没有任何输出。

**修复方法：** 通过引导软盘或 CD-ROM 将机器引导进入 FreeBSD，然后从以下位置下载新的 boot0 二进制文件：

<http://people.FreeBSD.org/~jhb/4.1R/i386/boot0>

下载新的二进制文件后，使用 boot0cfg 命令将其安装到硬盘上。例如，如果你的 boot0 位于磁盘 ad0 上，可运行以下命令：

```sh
/usr/sbin/boot0cfg -B -b /path/to/downloaded/boot0 ad0
```

你也可以使用 cvsup 更新源代码树，然后从源代码构建新的 boot0 二进制文件。你需要 **src/sys/boot/i386/boot0/boot0.s** 的 1.14.2.3 版或更新版本。

此文件的 MD5 校验和为：

```sh
MD5 (boot0) = 8770a386dba44f0aa06b15db72c1f624
```

要验证所下载副本的校验和，请执行以下命令：

```sh
/sbin/md5 /path/to/downloaded/boot0
```

并与上面的值比较。

[发行版首页](https://www.freebsd.org/releases/)
