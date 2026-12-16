# FreeBSD 2.2.7-RELEASE 勘误

文件 `ERRATA.TXT` 包含 2.2.7 的发布后勘误，在报告此版本的问题之前，应始终**首先**查阅此文件。此文件也会随着新问题的报告而定期更新，因此即使你最近查阅过，在提交错误报告之前也请再次检查。对此文件的任何更改也会自动发送邮件至：

<freebsd-stable@FreeBSD.org>

2.2.7 的安全公告请参见：

[ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)

以获取最新信息。

## 安全公告

2.2.7 当前有效的安全公告：无

## 系统更新信息

- XFree86：如果你在系统安装期间运行 `XF86Setup` 工具，它有时会以 XIO 错误（在第二个 VTY 上可见）失败，而不是正常启动。这不是新问题，以前的 FreeBSD 版本中也出现过，但在 2.2.7 中似乎更容易复现（原因尚不清楚）。

  修复：如果遇到此情况，请在系统首次从硬盘启动后手动运行 **/usr/X11R6/bin/XF86Setup**。不知为何，当不从引导软盘或 CD 运行时，它能完美工作（这使得该问题更难调试）。

- 发行说明中称 Texas Instruments ThunderLAN PCI 网卡在 2.2.7 中受支持。

  修复：这是一次令人尴尬的误合并，内容来自 3.0 发行说明，实际上这些网卡仅在 3.0-current 中受支持。请忽略发行说明中的这一部分，以及任何其他声称 ThunderLAN 网卡在 2.2.7 中受支持的文档。

- `rshd` 在 `-Wall` 清理过程中被破坏，如 PR#7500 所述。

  修复：此问题在 2.2-stable 分支的 **/usr/src/libexec/rshd/rshd.c** 修订版 1.9.2.9 中修复完成（1998/07/24 04:32:21）。可通过 CVSup 获取修复版本（参见手册中的说明，或直接执行 `pkg_add ftp://ftp.FreeBSD.org/pub/FreeBSD/development/CVSup/cvsupit.tgz` 并按照提示操作），也可从 FTP 获取：

  [ftp://ftp.FreeBSD.org/pub/FreeBSD/FreeBSD-stable/src/libexec/rshd/rshd.c](ftp://ftp.FreeBSD.org/pub/FreeBSD/FreeBSD-stable/src/libexec/rshd/rshd.c)

[发行版首页](https://www.freebsd.org/releases/)
