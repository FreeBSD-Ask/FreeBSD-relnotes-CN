# FreeBSD 4.3-RELEASE 勘误

在安装此版本 FreeBSD 之前，如果你不打算阅读其他任何文档，至少无论如何都应该**阅读勘误**，以免遇到已经发现并修复的问题。这个 `ERRATA.TXT` 文件按定义显然已经过时，但其他副本会在网络上持续更新，应作为你所用发行版的“当前勘误”查阅。这些勘误副本位于：

1. <http://www.FreeBSD.org/releases/>
2. ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/<your-release>/ERRATA.TXT（以及任何保持此位置最新镜像的站点）。

对此文件的任何更改也会自动通过电子邮件发送到：

    freebsd-current@FreeBSD.org

有关所有 FreeBSD 安全公告，请参见：

    http://www.FreeBSD.org/security/

以获取最新的安全事件信息。

## 安全公告

安全公告 FreeBSD-SA-01:39 中记录的漏洞已在 FreeBSD 4.3-RELEASE 中修复。发行说明提到了该修复，但没有提到安全公告。

fts(3) 例程（被应用程序用于递归遍历文件系统）中的一个漏洞可能允许程序操作预期目录层级之外的文件。此错误以及修复方案在安全公告 FreeBSD-SA-01:40 中描述。

一个缺陷使某些信号处理程序在子进程从其父进程 exec 之后仍然生效。这允许攻击者在 setuid 二进制程序的上下文中执行任意代码。更多细节以及修复方案在安全公告 FreeBSD-SA-01:42 中描述。

tcpdump(1) 中的一处远程缓冲区溢出可以通过向目标机器发送某些数据包触发。更多细节以及修复方案可在安全公告 FreeBSD-SA-01:48 中找到。

telnetd(8) 中的一处远程缓冲区溢出可能导致任意代码在目标机器上运行。更多细节以及修复方案可在安全公告 FreeBSD-SA-01:49 中找到。

一处漏洞已堵上，远程攻击者可利用它耗尽目标的网络缓冲区池。更多细节以及修复方案可在安全公告 FreeBSD-SA-01:52 中找到。

ipfw(8) 中存在一个缺陷，其中“me”过滤规则除了匹配预期的本地 IP 地址外，还会匹配点对点接口的远端 IP 地址。更多细节以及修复方案可在安全公告 FreeBSD-SA-01:53 中找到。

procfs(5) 中的一个漏洞可能允许进程从另一个进程的内存空间读取敏感信息。更多细节以及补丁信息请参见安全公告 FreeBSD-SA-01:55。

tcp_wrappers 中的 PARANOID 主机名检查工作不正常。更多细节以及补丁信息请参见安全公告 FreeBSD-SA-01:56。

sendmail(8) 存在一个本地 root 漏洞。更多细节以及补丁信息请参见安全公告 FreeBSD-SA-01:57。

lpd(8) 包含一处可远程利用的缓冲区溢出。更多细节以及此问题的修复方案请参见安全公告 FreeBSD-SA-01:58。

rmuser(8) 存在一处竞态条件，曾短暂地使 /etc/master.passwd 可被所有用户读取。更多细节以及变通方案和解决方案请参见安全公告 FreeBSD-SA-01:59。

## 系统更新信息

关于 ESS Maestro-3/Allegro 声音驱动程序的发行说明条目给出了通过 /boot/loader.conf 加载该驱动程序的错误命令。正确的命令是：

    snd_maestro3_load="YES"

ssh(1) 不再是 SUID root。此变更的主要表现是 .shosts 认证可能无法“开箱即用”。临时和永久修复方案均在 FAQ 中描述：

    http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/admin.html#SSH-SHOSTS

[发行版主页](https://www.freebsd.org/releases/)
