# FreeBSD 4.3-RELEASE 勘误

在安装此版本 FreeBSD 之前，如果你不打算阅读其他任何文档，至少无论如何都应该**阅读勘误**，以免遇到已经发现并修复的问题。这个 `ERRATA.TXT` 文件按定义显然已经过时，但其他副本会在网络上持续更新，应作为你所用发行版的“当前勘误”查阅。这些勘误副本位于：

1. <http://www.FreeBSD.org/releases/>
2. **ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/<your-release>/ERRATA.TXT**（以及任何保持该位置最新镜像的站点）。

对此文件的任何更改也会自动通过电子邮件发送到：

<freebsd-current@FreeBSD.org>

有关所有 FreeBSD 安全公告，请参阅：

<http://www.FreeBSD.org/security/>

以获取最新的安全事件信息。

## 安全公告

安全公告 FreeBSD-SA-01:39 中记录的漏洞已在 FreeBSD 4.3-RELEASE 中修复。发行说明提到了该修复，但未提及该安全公告。

[fts(3)](https://man.freebsd.org/cgi/man.cgi?query=fts&sektion=3&format=html) 例程（供应用程序递归遍历文件系统时使用）中的一个漏洞，可能允许程序对预期目录层级之外的文件进行操作。此错误及其修复方法在安全公告 FreeBSD-SA-01:40 中有所描述。

一个缺陷使得某些信号处理程序在子进程从其父进程 exec 之后仍在子进程中生效。这允许攻击者在 setuid 二进制文件的上下文中执行任意代码。更多细节及修复方法在安全公告 FreeBSD-SA-01:42 中有所描述。

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 中的一个远程缓冲区溢出，可通过向目标机器发送特定数据包触发。更多细节及修复方法可在安全公告 FreeBSD-SA-01:48 中找到。

[telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 中的一个远程缓冲区溢出，可能导致在目标机器上运行任意代码。更多细节及修复方法可在安全公告 FreeBSD-SA-01:49 中找到。

一个远程攻击者可以耗尽目标网络缓冲区池的漏洞已被修复。更多细节及修复方法可在安全公告 FreeBSD-SA-01:52 中找到。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 中存在一个缺陷，其中“me”过滤规则除了匹配预期的本地 IP 地址外，还会匹配点到点接口的远程 IP 地址。更多细节及修复方法可在安全公告 FreeBSD-SA-01:53 中找到。

[procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 中的一个漏洞可能允许进程读取另一进程内存空间中的敏感信息。更多细节及补丁信息，请参阅安全公告 FreeBSD-SA-01:55。

tcp_wrappers 中的 PARANOID 主机名检查无法正常工作。更多细节及补丁信息，请参阅安全公告 FreeBSD-SA-01:56。

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 存在一个本地 root 提权漏洞。更多细节及补丁信息，请参阅安全公告 FreeBSD-SA-01:57。

[lpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lpd&sektion=8&format=html) 包含一个可远程利用的缓冲区溢出。更多细节及此问题的修复方法，请参阅安全公告 FreeBSD-SA-01:58。

[rmuser(8)](https://man.freebsd.org/cgi/man.cgi?query=rmuser&sektion=8&format=html) 存在一个竞争条件，会短暂暴露全局可读的 **/etc/master.passwd**。更多细节以及变通方法和解决方案，请参阅安全公告 FreeBSD-SA-01:59。

## 系统更新信息

关于 ESS Maestro-3/Allegro 声音驱动的发行说明条目给出了通过 **/boot/loader.conf** 加载该驱动的错误命令。正确的命令是：

```sh
snd_maestro3_load="YES"
```

[ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html) 不再是 SUID root。此更改的主要表现是 `.shosts` 认证可能无法“开箱即用”。临时和永久的修复方法均在以下 FAQ 中描述：

<http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/admin.html#SSH-SHOSTS>

[返回发行版首页](../../)
