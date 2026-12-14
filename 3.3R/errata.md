# FreeBSD 3.3-RELEASE 勘误

文件 ERRATA.TXT 包含 3.3 发行后的勘误信息，在报告本发行版的问题之前，应始终将其视为*首先*查阅的权威来源。此文件也会随着新问题的报告而定期更新，因此即使你最近查看过此文件，在提交错误报告之前也请再次查阅。对此文件的任何更改也会自动发送电子邮件至：

`freebsd-stable@FreeBSD.org`

有关所有 FreeBSD 安全公告，请参见：

ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/

以获取最新信息。

## 安全公告

3.3 当前有效的安全公告：无

## 系统更新信息

X 桌面菜单中的 fvwm 桌面选项不工作。

修复：请从 **/usr/ports/x11-wm/fvwm2** 安装 fvwm，而不要使用桌面菜单项，并把“fvwm”写入你的 **$HOME/.xinitrc** 和 **$HOME/.xsession** 文件，供 startx/xdm 使用。你也可以用 3.3-STABLE 的源码构建并重新安装 **/usr/src/release/sysinstall**，以修复那个 X 桌面菜单项。

启动时没有配置 lo0（回环）设备，导致 mountd 之类的工具失败。

修复：假设你确实遇到了这个问题，请编辑 **/etc/rc.conf**，找到设置 network_interfaces 变量的地方。在其值中，把“auto”一词改为“lo0”，因为出于某些尚待充分查明的原因，auto 关键字无法正确启用回环设备。由于初次安装后你的其他接口已经会设置在 network_interfaces 变量中，所以直接把 rc.conf 中的 auto 改成 lo0 然后继续即可。

3.3 ISO 镜像（以及 Walnut Creek CDROM 的 3.3 CDROM #1）在 ATAPI CDROM 设备上莫名其妙地无法启动，但在 SCSI CDROM 上（在支持可启动 CD 的适配器上）却正常。

修复：要么使用启动软盘安装（参见 **floppies/README.TXT**），而不是从 CDROM 启动；要么从以下地址获取更新后的 ISO 镜像：

```sh
       ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/i386/ISO-IMAGES/
```

另请参见该目录中的 CHECKSUM.MD5 文件，以确认你拿到的是“旧”镜像还是新镜像——一些镜像站点在收录 ISO 9660 安装镜像的未压缩版和 gzip 压缩版时可能较慢。一如既往，Walnut Creek CDROM 也会应 3.3-RELEASE 产品购买者的要求提供替换 CD（一旦有货）。

这个问题是由 mkisofs 中的一个错误引起的，我们仍在追查，但目前只是简单地绕过了它。

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 在直接模式下无法正确检测载波。

修复：从以下地址下载并安装最新版本的 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html)：

```sh
       http://www.FreeBSD.org/~brian/ (US)
       http://www.Awfulhak.org/~brian/ (UK)
```

或者把你的系统升级到 -stable。

在 apm 驱动被禁用或因为主板缺乏 APM 支持而无法工作时，按 Ctl-Alt-Space 可能使内核 panic。

修复：要解决此问题，请把以下补丁应用到 **/sys/i386/apm/apm.c** 并重新构建内核。

```diff
Index: apm.c
===================================================================
RCS file: /src/CVS/src/sys/i386/apm/apm.c,v
retrieving revision 1.77.2.8
retrieving revision 1.77.2.9
diff -u -r1.77.2.8 -r1.77.2.9
--- apm.c   1999/09/12 01:06:28 1.77.2.8
+++ apm.c   1999/09/20 15:34:29 1.77.2.9
@@ -621,6 +621,9 @@
 apm_suspend(int state)
 {
    struct apm_softc *sc = &apm_softc;
+
+   if (!sc->initialized)
+       return;

    switch (state) {
    case PMST_SUSPEND:
```

如果你不想重新构建内核，也可以编辑你的键盘映射文件，使它不会导致 panic。在 **/usr/share/syscons/keymap** 中找到你的键盘映射文件。用编辑器打开它，找到以下行。

```sh
      057   ' '  ' '  nul  ' '  ' '  ' '  susp ' '  O
                                          ~~~~
```

把它改为

```sh
      057   ' '  ' '  nul  ' '  ' '  ' '  ' '  ' '  O
                                          ~~~ (a quoted space)
```

下一行也必须修改。

```sh
      104   slock saver slock saver susp nop  susp nop  O
                                    ~~~~      ~~~~
```

把它改为

```sh
      104   slock saver slock saver nop  nop  nop  nop  O
```

[发行版首页](https://www.freebsd.org/releases/)
