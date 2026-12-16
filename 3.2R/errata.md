# FreeBSD 3.2-RELEASE 勘误

文件 `ERRATA.TXT` 包含 3.2 发行后的勘误，在报告本发行版的问题之前，应始终将其视为*首先*查阅的权威来源。该文件也会随新问题的报告而定期更新，因此即使你最近查看过，也请在提交错误报告之前再次查阅。对此文件的任何更改也会自动通过电子邮件发送至：

`freebsd-stable@FreeBSD.org`

有关所有 FreeBSD 安全公告，请参见：

<ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/>

以获取最新信息。

## 安全公告

3.2 当前有效的安全公告：无

## 系统更新信息

- compat20 和 compat21 发行版会把自身安装到 **/usr/lib/compat**。compat20/compat21 发行版是 a.out 库，因此它们应放在 **/usr/lib/compat/aout** 中，以与 **/etc/defaults/rc.conf** 中的 `ldconfig_paths_aout` 配置一致。

修复：

```sh
cd /usr/lib/compat
mkdir -p aout
mv lib*.so.*.* aout
```

- 调试静态程序的核心文件时，**/usr/bin/gdb** 会崩溃。

修复：此问题在 solib.c 的 1.3.2.2 修订版中修正。请通过 CVSup 获取修正后的版本（参见手册中的说明），或应用我们 CVSweb 服务上的补丁。

- 启动安装软盘时，用户会看到以下消息，似乎什么也没发生，键盘也输入不了任何东西：

```sh
     Keyboard: no
```

修复：由于空间不足，bootblocks 中不再提供对旧式 XT/AT（84 键）键盘的完整支持。某些笔记本电脑也可能使用这类键盘，如果你还在用这种硬件，从安装 CD-ROM 或软盘启动时就会看到上述找不到键盘的消息。

一看到该消息，就按空格键，你会看到以下提示：

```sh
       >> FreeBSD/i386 BOOT
       Default: x:xx(x,x)/boot/loader
       boot:
```

然后输入 `-Dh`，一切就应按你的键盘类型正常进行。这只会发生在初次安装时，之后就不会有问题了。

[发行版首页](https://www.freebsd.org/releases/)
