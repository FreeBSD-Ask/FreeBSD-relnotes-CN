# FreeBSD 1.1.5.1-RELEASE 发行说明（1994 年 7 月）

来自 [jkh@whisker.hubbard.ie](mailto:jkh@whisker.hubbard.ie) 的邮件，1994 年 7 月 8 日（星期五）16:09:47：

- **路径**：sran230.sra.co.jp!sranhd.sra.co.jp!sranha.sra.co.jp!news.iij.ad.jp!wnoc-tyo-news!news.u-tokyo.ac.jp!sinetnews!daffy!uwvax!uwm.edu!math.ohio-state.edu!howland.reston.ans.net!agate!agate!usenet
- **发件人**：[jkh@whisker.hubbard.ie](mailto:jkh@whisker.hubbard.ie)（Jordan Hubbard）
- **新闻组**：comp.os.386bsd.announce
- **主题**：[FreeBSD] FreeBSD 1.1.5.1 现已在 gatekeeper.dec.com 上提供
- **后续讨论发至**：poster
- **日期**：1994 年 7 月 5 日 10:06:53 -0700
- **组织**：Jordan Hubbard
- **行数**：19
- **发送者**：[cgd@agate.berkeley.edu](mailto:cgd@agate.berkeley.edu)
- **批准**：[386bsd-announce-request@agate.berkeley.edu](mailto:386bsd-announce-request@agate.berkeley.edu)
- **消息 ID**：`<JKH.94Jul4121944@whisker.hubbard.ie>`
- **回复地址**：[freebsd-hackers@freefall.cdrom.com](mailto:freebsd-hackers@freefall.cdrom.com)
- **NNTP 发布主机**：agate.berkeley.edu

这是一个便利版本，主要面向尚未升级到 FreeBSD 1.1.5R 的用户。它修复了发布流程中几个琐碎却恼人的问题（并非源代码本身的问题）。

**gatekeeper.dec.com:~ftp/pub/BSD/FreeBSD/FreeBSD-1.1.5.1-RELEASE**

已经升级到 1.1.5R 的用户应阅读 `WHATS_NEW-1.1.5.1` 文件，了解要采取哪些步骤才能达到 1.1.5.1R 的水平（步骤非常简单，不必惊慌）。

谢谢！

Jordan

--

Jordan K. Hubbard，FreeBSD 核心团队，软体动物之友

--

请将 comp.os.386bsd.announce 的投稿发送至：[386bsd-announce@agate.berkeley.edu](mailto:386bsd-announce@agate.berkeley.edu)

来自 [jkh@whisker.hubbard.ie](mailto:jkh@whisker.hubbard.ie) 的邮件，1994 年 7 月 10 日（星期日）16:23:15：

- **路径**：sran230.sra.co.jp!sranhd.sra.co.jp!sranha.sra.co.jp!news.iij.ad.jp!wnoc-tyo-news!news.u-tokyo.ac.jp!sinetnews!daffy!uwvax!uwm.edu!math.ohio-state.edu!howland.reston.ans.net!agate!agate!usenet
- **发件人**：[jkh@whisker.hubbard.ie](mailto:jkh@whisker.hubbard.ie)（Jordan Hubbard）
- **新闻组**：comp.os.386bsd.announce
- **主题**：[FreeBSD] FreeBSD 1.1.5.1 现已在 gatekeeper.dec.com 上提供
- **后续讨论发至**：poster
- **日期**：1994 年 7 月 5 日 10:06:53 -0700
- **组织**：Jordan Hubbard
- **行数**：19
- **发送者**：[cgd@agate.berkeley.edu](mailto:cgd@agate.berkeley.edu)
- **批准**：[386bsd-announce-request@agate.berkeley.edu](mailto:386bsd-announce-request@agate.berkeley.edu)
- **消息 ID**：`<JKH.94Jul4121944@whisker.hubbard.ie>`
- **回复地址**：[freebsd-hackers@freefall.cdrom.com](mailto:freebsd-hackers@freefall.cdrom.com)
- **NNTP 发布主机**：agate.berkeley.edu

这是一个便利版本，主要面向尚未升级到 FreeBSD 1.1.5R 的用户。它修复了发布流程中几个琐碎却恼人的问题（并非源代码本身的问题）。

**gatekeeper.dec.com:~ftp/pub/BSD/FreeBSD/FreeBSD-1.1.5.1-RELEASE**

已经升级到 1.1.5R 的用户应阅读 `WHATS_NEW-1.1.5.1` 文件，了解要采取哪些步骤才能达到 1.1.5.1R 的水平（步骤非常简单，不必惊慌）。

谢谢！

Jordan

--

Jordan K. Hubbard，FreeBSD 核心团队，软体动物之友

--

请将 comp.os.386bsd.announce 的投稿发送至：[386bsd-announce@agate.berkeley.edu](mailto:386bsd-announce@agate.berkeley.edu)

```ini
$FreeBSD: head/en_US.ISO8859-1/htdocs/releases/1.1.5.1/ANNOUNCEMENT.FreeBSD.txt 53705 2019-12-22 10:49:07Z carlavilla $
```

## WHATS_NEW-1.1.5.1 文件内容

是的，这是距上一个版本仅 3 天就推出的点发布！这对我们来说是个新纪录！:-) 一般来说，我们实际上并不会这么做，但 1.1.5 是个特例：它是我们在这个分支上的最后一个版本，而且很可能会被使用相当长一段时间。把尽可能多的明显障碍清除掉是值得的，哪怕只是为了减轻我们的答疑负担！:)

那些在下载了整个 1.1.5R 版本后，正以毫不掩饰的惊恐目光盯着这个版本的人不必担心——从 1.1.5R 升级到 1.1.5.1R 很容易，我在下面记录每一项更改时会逐步说明。

### 已修复的（已报告的）问题列表

**问题 1**：Telnet/rlogin/su 崩溃，报错如下：

```sh
ld.so: vi: libcrypt.so.1.1: No such file or directory
```

**原因**：在 `non-crypt` 构建期间，只移除了 `libcrypt.a` 库，却留下了对 `libcrypt.so.1.1` 的依赖。出于显而易见的原因，可出口的发行版中并不包含该库。

**1.1.5R 用户的修复方法**：1.1.5R 用户必须安装 secrdist。在美国境内这很简单——只需安装 1.1.5R 附带的那个，然后跳到问题 2，因为以下其余内容仅针对美国境外用户。

在美国境外则稍嫌麻烦：用户必须从以下两个站点之一获取“海外”（foreign）版 secrdist：

- 南非：**braae.ru.ac.za:/pub/FreeBSD/securedist/**、**owl.und.ac.za**（目前尚不确定）
- 冰岛：**ftp.veda.is:/pub/crypt/FreeBSD/**

这些 secrdist 是为 FreeBSD 1.1R 编译的，因此其中 libcrypt 的共享库修订号为 1.0。该库并未发生变化，所以我建议不要用 `EXTRACT` 脚本安装整个 secrdist，而是随便找个临时目录，简单地执行以下操作：

按如下方式解压 des 压缩包：

```sh
cat des_tgz.a* | tar xvzf -
```

将 1.1 的 libcrypt 共享库（尽管版本号有变动，但内容并未改变）移动到相应位置：

```sh
mv usr/lib/libcrypt.so.1.0 /usr/lib/libcrypt.so.1.1
```

这样你将拥有一整套 1.1.5R 二进制文件，以及可用的 crypt 库。

**问题 2**：插入文件系统盘后，安装到 `wd1` 失败。

**原因**：文件系统软盘上没有 `wd1` 的设备条目，导致安装到第二个 IDE 驱动器时失败（对 SCSI 驱动器则正常，而那正是我的测试用例 :-(）。

**1.1.5R 用户的修复方法**：只需获取 1.1.5.1R 的文件系统软盘。

**问题 3**：srcdist 的 `sys.*` 集合中存在 `.o` 文件。

**原因**：安装过程中的 `src-tarball` 目标在打包前忘记清理 `GENERIC*` 内核了！:(

**1.1.5R 用户的修复方法**：如果你已经下载了，别担心——删掉多余的文件就好！如果还没下载（比如你已经下载了 1.1.5R 的 bindist 但还没下载 srcdist），那就直接获取 1.1.5.1R 的 srcdist。

**问题 4**：srcdist 中的 `EXTRACT.sh` 找不到 `bin.*` 文件。

**原因**：为了避免 `extract` 命令出问题，我把 `bin.aa` 和 `bin.ab` 文件移到了 `srcbin.aa` 和 `srcbin.ab`，却忘了更新 `EXTRACT.sh` 脚本。

**1.1.5R 用户的修复方法**：直接对 `srcbin` 使用 `extract` 命令，或者编辑 `EXTRACT.sh` 脚本，让它查找 `srcbin.*` 而不是 `bin.*`（它是从上往下数第二个 `extract`，位于 `base.*` 之后）。你也可以直接从 1.1.5.1 的 srcdist 中获取 `EXTRACT.sh` 文件。

**问题 5**：Kerberos 源代码缺失。

**原因**：与其说是问题，不如说是有意省略。从二进制发行版的角度看，Kerberos 支持从未被完整集成，我最初的决定就是干脆不收录。后来我对此重新做了考虑，决定至少提供可直接使用的源代码，因为这样做并无坏处，而且它们运行得相当不错。当然，这属于加密软件，受与 DES 代码相同的出口限制。如果你不在美国境内，切勿获取 secrdist 发行包！

**1.1.5R 用户的修复方法**：获取 1.1.5.1 的 secrdist。

就是这样！看吧，我说过没那么糟！:-) 纯粹出于学术兴趣，你可能也会关注我为修复上述所有问题而对 **/usr/src/etc/Makefile** 所做的改动（这些全都是发布问题，而非源代码问题）。我很快会在此目录中附上一份 diff。

谢谢，对于其中某些问题可能给 1.1.5R 用户带来的不便，深表歉意！

Jordan

```ini
$FreeBSD: head/en_US.ISO8859-1/htdocs/releases/1.1.5.1/WHATS_NEW-1.1.5.1.txt 53705 2019-12-22 10:49:07Z carlavilla $
```
