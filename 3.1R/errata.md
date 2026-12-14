# FreeBSD 3.1-RELEASE 勘误

文件 ERRATA.TXT 包含 3.1 发行后的勘误信息，在报告本发行版的问题之前，应始终将其视为*首先*查阅的权威来源。此文件也会随着新问题的报告而定期更新，因此即使你最近查看过此文件，在提交错误报告之前也请再次查阅。对此文件的任何更改也会自动发送电子邮件至：

`freebsd-stable@FreeBSD.org`

有关所有 FreeBSD 安全公告，请参见：

ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/

以获取最新信息。

## 安全公告

3.1 当前有效的安全公告：无

## 系统更新信息

- 某些软件包（如 netscape）在选择于系统初次安装时安装会失败，有时还声称需要安装“compat22”发行版，尽管它实际上已经装好。

修复：问题在于，虽然兼容的 a.out 库可能已通过 compat22 以及 XFree86 发行版的一部分装好，但 a.out 库（ldconfig）缓存尚未建立，因为这一过程要等系统至少完整启动一次之后才会进行。这使那些需要旧 a.out 库的软件包（如 netscape）若在那之前安装就会犯迷糊。要绕过此问题，只需照常完成安装并完整启动系统，然后重新运行 **/stand/sysinstall**（或直接使用 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令）重新安装出错的软件包。

- 内核改动信息不会保存到新内核中，尽管文档声称这可以工作。

修复：实际上改动信息确实被写出来了，只是写到了错误的位置。把 **/kernel.config** 移到 **/boot/kernel.conf**（如果存在，否则说明没有改动需要保存），并把以下几行加入 **/boot/loader.rc**：

```sh
        load /kernel
        load -t userconfig_script /boot/kernel.conf
        autoboot 5
```

这会让内核改动信息被正确读取并使用（在此过程中你还顺带了解了新的三阶段加载器，所以这番折腾也不算全无收获）。

- 当你真的按照说明把东西装到 C:\FREEBSD\BIN\... 之下时，DOS 安装会失败。

修复：说明是正确的，但 3.1-RELEASE 中的代码有误，sysinstall 反而直接在 C:\ 下查找（例如 C:\BIN\...）或在 C:\RELEASES\ 下查找（C:\RELEASES\BIN\... 等）。已在 3.1-STABLE 中修复。

[发行版首页](https://www.freebsd.org/releases/)
