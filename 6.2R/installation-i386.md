# FreeBSD 6.2-RELEASE i386 安装说明

- 原文链接：[FreeBSD/i386 6.2-RELEASE Installation Instructions](https://www.freebsd.org/releases/6.2R/installation-i386/)

**The FreeBSD Project**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 The FreeBSD Documentation Project

本文简要说明如何安装 FreeBSD/i386 6.2-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节记录安装 FreeBSD 新发行版的过程。这些说明着重于获取 FreeBSD 6.2-RELEASE 发行版以及开始安装过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了关于安装程序本身的更深入信息，包括带截图的引导式演练。

如果你要从 FreeBSD 的先前发行版升级，请参阅[第 3 节](https://www.freebsd.org/releases/6.2R/installation-i386.html#UPGRADING)了解升级说明。

### 1.1 入门

安装前最重要的一步，大概就是阅读 FreeBSD 随附的各种说明文档。关于本 FreeBSD 发行版的文档路线图可在 `README.TXT` 中找到，该文件通常与本文件位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可在安装程序的“文档”菜单中访问。

请注意，如果你有互联网连接，FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这堆文档可能看起来令人生畏，但花在阅读上的时间很可能会成倍地节省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会很有帮助。

再周密的计划有时也会出错，因此如果遇到麻烦，请查看[第 4 节](https://www.freebsd.org/releases/6.2R/installation-i386.html#TROUBLE)，其中包含有价值的故障排查信息。在安装之前，你还应阅读更新后的 `ERRATA.TXT` 副本，因为这会提醒你针对你所安装发行版在此期间报告的任何问题。

> **重要**
>
> 虽然 FreeBSD 尽力防止意外数据丢失，但如果在安装过程中出错，仍然完全可能*抹掉整个磁盘*。除非你先充分备份了重要数据，否则请不要进入最后的 FreeBSD 安装菜单。

### 1.2 硬件要求

用于 i386 的 FreeBSD 需要 486 或更好的处理器，以及至少 24 MB 内存。进行最小化安装至少需要 150MB 的空闲硬盘空间。下面介绍了缩小现有 DOS 分区以安装 FreeBSD 的方法。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含关于 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

根据你选择安装 FreeBSD 的方式，可能需要制作一组软盘（通常是三张）来开始安装过程。本节简要介绍如何从 CDROM 安装或通过互联网制作这些软盘。请注意，常见情况下从 CDROM 在支持可引导 CDROM 的机器上安装 FreeBSD 时，本节所述的步骤并不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需要从 `floppies/` 目录将 `boot.flp` 和 `kernX.flp` 镜像（用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些镜像很容易。只需从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/)、手册中 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页获取 `release/floppies/boot.flp` 以及所有 `release/floppies/kernX.flp` 文件。

准备几张空白、刚格式化好的软盘，将一个 `boot.flp` 镜像复制到其中一张上，将 `kernX.flp` 文件复制到其余的软盘上。这些镜像*不是* DOS 文件。你不能像普通文件那样简单地将它们复制到 DOS 或 UFS 软盘上，而需要在 DOS 下用 `fdimage.exe`（见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令将它们“镜像”复制到软盘上。

例如，在 DOS 下创建内核软盘镜像，可以这样做：

```sh
C> fdimage boot.flp a:
```

这里假设你已经将 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件也要同样处理。

如果你是在 UNIX 机器上制作引导软盘，你可能会发现：

```sh
# dd if=floppies/boot.flp of=/dev/rfd0
```

或

```sh
# dd if=floppies/boot.flp of=/dev/fd0
```

或

```sh
# dd if=floppies/boot.flp of=/dev/floppy
```

都能正常工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器的命名不同）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器以及 FreeBSD 安装 CDROM，有两种方式从中启动安装：

- 如果你的系统支持可引导 CDROM 介质的“CDBOOT”标准，并且已启用从 CD 引导，只需将 FreeBSD 安装 CD 放入 CDROM 驱动器，引导系统即可开始安装。
- 从每个 FreeBSD 发行版中的 `floppies/` 目录制作一组 FreeBSD 引导软盘。有关在不同操作系统下制作可引导软盘的更多信息，请阅读第 1.3 节。然后你只需从第一张软盘引导，很快就能进入 FreeBSD 安装程序。

如果你没有 CDROM（或你的计算机不支持从 CDROM 引导），只想通过 PPP、SLIP 或专线连接通过网络安装，应按第 1.3 节中的说明，从 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件制作一组 FreeBSD 引导软盘来开始安装。使用 `boot.flp` 软盘重新启动计算机；在提示时按需插入其他软盘。然后请参阅第 1.5.5 节，了解通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的细节

无论你是如何进入初始安装界面的，都应能跟随各个菜单提示进行操作。如果你以前从未使用过 FreeBSD 安装程序，还建议你阅读“文档”子菜单中的一些文档，以及第一个菜单上的通用“用法”说明。

> **注意**
>
> 如果在某个界面卡住了，请按 **F1** 键查看与该部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使你安装过，“标准”安装模式也是最受推荐的，因为它能确保你访问沿途所有重要的检查清单项。如果你对 FreeBSD 安装过程很熟悉，并且*确切*知道自己想做什么，请使用“快速”或“自定义”安装选项。如果你要升级现有系统，请使用“升级”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从各类介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参阅第 1.4 节。如果你的系统没有 CDROM 驱动器，想使用另一台有网络连接的系统的 CDROM 驱动器中的 FreeBSD 发行 CD，也有几种做法：

- 如果你能直接从某台 FreeBSD 机器的 CDROM 驱动器通过 FTP 安装 FreeBSD，那就很简单：确保 FTP 服务器正在运行，然后（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）向密码文件添加以下行：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入“选项”菜单，将 Release Name 设为 `any`。然后你可以在 ftp 站点菜单中选择“URL”，选择介质类型 `FTP`，并输入 `ftp://machine`。

  > **警告**
  >
  > 这可能允许本地网络（或互联网）上的任何人对此机器进行“匿名 FTP”连接，这可能并非你所希望。

- 如果你更愿意用 NFS 将 CDROM 直接导出给要安装的机器，需要先（在有 CDROM 驱动器的机器上）向 **/etc/exports** 文件添加一个条目。下面的示例允许机器 `ziggy.foo.com` 在安装期间直接通过 NFS 挂载该 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，带 CDROM 的机器还必须配置为 NFS 服务器。如果你不确定如何配置，那么除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并做相应设置，否则 NFS 安装可能并非你的最佳选择。假设这一步顺利进行，在安装目标机器时，你应该可以输入 `cdrom-host:/cdrom` 作为 NFS 安装的路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是由于硬件不受支持，还是仅仅因为你就喜欢用费劲的方式做事），必须先准备一些软盘。

首先，按第 1.3 节所述制作引导软盘。

其次，仔细阅读第 2 节，特别注意“发行格式”一节，因为它说明了哪些文件需要放到软盘上，哪些可以放心跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行集）目录中的所有文件。如果你在 DOS 下准备这些软盘，则这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘经常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式不正确的介质。请自己重新格式化一遍，以确保无误。

如果你是在另一台 FreeBSD 机器上制作软盘，格式化仍然是个好主意，虽然不必在每张软盘上放置 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，你需要将文件复制上去。发行文件的大小经过设计，使一张软盘恰好容纳一个文件。每个发行集应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要**
>
> `bin.inf` 文件也需要放在 `bin` 集的第一张软盘上，因为安装程序要读取它来确定在获取并拼接发行集时还需要寻找多少额外的片段。将发行集放到软盘上时，`distname.inf` 文件*必须*占据每个发行集的第一张软盘。

进入安装程序的介质界面后，选择“Floppy”，随后会提示你完成其余步骤。

#### 1.5.3 从 DOS 分区安装

为了从 MS-DOS 分区安装，你只需将发行文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要使用从 CDROM 复制的文件从 DOS 进行 FreeBSD 的最小化安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

这里假设 `E:` 是你的 CD 挂载位置。

对于你想从 DOS 安装的每个发行集（并且有足够空间），都将其安装到 `C:\FREEBSD` 下的一个目录中。`BIN` 发行集只是最低要求。

复制完目录后，照常从软盘启动安装程序，并在需要时选择“DOS”作为介质类型即可。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是被打包成 tar 格式写在上面，因此在获取你感兴趣的发行集的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 用类似下面的命令将它们写入磁带：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

进行安装时，你还应确保在某个临时目录（安装时你可以选择）中留出足够的空间，以容纳你所创建磁带的*全部*内容。由于磁带不具备随机访问特性，这种安装方式需要相当多的临时存储空间。你应预期需要与磁带上所写内容同样多的临时存储空间。

> **注意**
>
> 进行安装时，磁带必须在从引导软盘引导*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按第 1.3 节所述制作一张引导软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作好引导软盘后，你可以使用三种连接类型之一通过网络加载安装的其余部分：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线连接，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号能力。如果你需要用调制解调器拨号，或在连接前与链路进行交互，则应改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程早期你就要用到它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，也许能直接从 ISP 处获得这些信息。

你还需要知道如何使用各种“AT 命令”用你特定品牌的调制解调器拨号，因为 PPP 拨号器只提供一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并口线安装。并口的数据速率远高于串口通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点到点并口线时，通常不需要使用“真实”的 IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而非 FreeBSD 机器作为 PLIP 对端，还需要在 TCP/IP 设置界面的“ifconfig 额外选项”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见的以太网卡；受支持网卡的列表作为 FreeBSD 硬件说明的一部分提供（见引导软盘或 CDROM 根目录下的 `HARDWARE.TXT`，可在“文档”菜单中找到）。如果你使用受支持的 PCMCIA 以太网卡，也请务必在笔记本开机*之前*插好。遗憾的是，FreeBSD 目前不支持在安装期间“热插拔” PCMCIA 卡。

你还需要知道自己在网络中的 IP 地址、子网的 `netmask` 值以及机器名称。系统管理员可以告诉你哪些值适合你特定的网络设置。如果你要通过名称而非 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果使用 PPP，则是提供商的 IP 地址）以便与之通信。如果你想通过 HTTP 代理以 FTP 方式安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那在尝试此类安装之前，你大概真的应该*先*咨询系统管理员。在正在运行的网络上随意使用一个 IP 地址或子网掩码几乎注定不会成功，很可能还会招来那位系统管理员的一顿训话。

一旦某种网络连接正常运行，安装就可以通过 NFS 或 FTP 继续。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将所需的 FreeBSD 发行文件复制到某台服务器上，然后在 NFS 介质选择中指向它。

如果该服务器仅支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要在“选项”菜单中设置此选项，安装才能继续。

如果你的以太网卡质量较差、传输速率很慢，你可能还需要切换相应的“选项”标志。

要使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 `/usr/archive/stuff/FreeBSD`，而不仅仅是 `/usr` 或 `/usr/archive/stuff`。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果服务器返回 `Permission Denied` 消息，很可能是因为你没有正确启用此项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中会提供一份几乎涵盖世界任何地点的合理选择的完整菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者在正确配置名称服务器时遇到麻烦，也可以在菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也可以使用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方式使用标准的“主动”传输模式，即由服务器向客户端发起连接。这无法穿过大多数防火墙，但通常与不支持被动模式的旧 FTP 服务器配合最好。如果被动模式下连接挂起，可试试这一种。
- FTP Passive：此方式设置 FTP 的“被动”模式，可防止服务器向客户端发起连接。此选项最适合需要通过不允许在随机端口地址上进行入站连接的防火墙的用户。
- FTP via an HTTP proxy：此选项指示 FreeBSD 对所有 FTP 操作使用 HTTP 连接代理。代理会转换请求并将其发送到 FTP 服务器。这允许用户穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在极少数情况下，如果你有一个不经过 HTTP 的 FTP 代理，可以这样指定 URL：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你只想使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（没错，就是这样！），然后在键盘拔下的情况下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。
3. 如果串口控制台上没有任何输出，请重新插上键盘。如果从 CDROM 引导，听到蜂鸣声后就转到第 5 步。
4. 如果从软盘引导，当磁盘访问停止时，插入第一张 `kernX.flp` 软盘并按 **Enter**。该磁盘访问结束后，插入下一张 `kernX.flp` 软盘并按 **Enter**，重复直到所有 `kernX.flp` 软盘都插入完毕。磁盘活动结束后，重新插入 `boot.flp` 软盘并按 **Enter**。
5. 听到蜂鸣声后，按数字键 **6**，然后输入

  ```sh
  boot -h
  ```

  此时你肯定应该能在串口上看到所有内容了。如果仍然不行，请检查串口线缆，以及终端模拟程序或实际终端设备的设置。它应设置为 9600 波特、8 位、无奇偶校验。

### 1.6 i386 架构用户的问答

- [1.6.1. 救命！没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q1.6.1.)
- [1.6.2. 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q1.6.2.)
- [1.6.3. 我可以挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q1.6.3.)
- [1.6.4. 我可以在 FreeBSD 下运行 DOS 二进制程序吗？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q1.6.4.)
- [1.6.5. 我可以在 FreeBSD 下运行 Microsoft® Windows® 应用程序吗？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q1.6.5.)
- [1.6.6. 我可以在 FreeBSD 下运行其他操作系统吗？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q1.6.6.)

**1.6.1.** 救命！没有空间了！我需要先删除所有内容吗？

如果你的机器已经在运行 DOS，并且几乎没有或完全没有可用于安装 FreeBSD 的空闲空间，也不必绝望！你可能会发现 FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD ftp 站点提供的 **FIPS** 工具相当有用。

**FIPS** 允许你将现有 DOS 分区拆分为两部分，保留原分区，并允许你安装到第二块空闲部分。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入所需的其他信息。之后，你可以重新启动并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你实际上会看到原先只有一个 DOS 主分区的地方现在有两个。不要惊慌！你可以直接删除多余的 DOS 主分区（通过检查其大小确保删的是正确的那一个）。

**FIPS** 目前不能处理 NTFS 风格的分区。要拆分此类分区，你需要 **Partition Magic** 之类的商业产品。抱歉，如果你的 Windows 分区占满了整个磁盘而又不想从头重装，事情就是这样。

**FIPS** 不适用于 DOS 扩展分区。支持 Windows 95/98/ME 的 FAT32 主分区。

**1.6.2.** 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分将显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你很可能追悔莫及！

如果你确有需要，最好创建另一个未压缩的 DOS 扩展分区，并将其用于 DOS 与 FreeBSD 之间的通信。

**1.6.3.** 我可以挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射到其他“slice”之后，例如你的 `D:` 盘可能是 `/dev/da0s5`，`E:` 盘可能是 `/dev/da0s6`，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `da` 替换为 `ad`。除此之外，挂载扩展分区的方式与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我可以在 FreeBSD 下运行 DOS 二进制程序吗？

在许多情况下，BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续开发工作已经足够，尽管它仍有一些粗糙之处。FreeBSD Ports Collection 中有 `emulators/doscmd` Port/软件包。如果你有兴趣参与这项工作，请发送邮件至 [FreeBSD-emulation 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)，并表明你有兴趣加入这项持续进行的工作！

FreeBSD Ports Collection 中的 `emulators/pcemu` Port/软件包可模拟 8088 以及足够的 BIOS 服务来运行 DOS 文本模式应用程序。它需要 X Window System（XFree86）才能运行。

**1.6.5.** 我可以在 FreeBSD 下运行 Microsoft® Windows® 应用程序吗？

FreeBSD Ports Collection 中有若干 Port/软件包可以支持使用许多 Windows 应用程序。`emulators/wine` Port/软件包在 FreeBSD 之上提供兼容层，使许多 Windows 应用程序可以在 X Windows（XFree86）中运行。

**1.6.6.** 我可以在 FreeBSD 下运行其他操作系统吗？

同样，FreeBSD Ports Collection 中有若干 Port/软件包可模拟“虚拟机”，允许其他操作系统在 FreeBSD 之上运行。`emulators/bochs` Port/软件包允许 Microsoft Windows、Linux 甚至其他 FreeBSD 副本在 FreeBSD 桌面上的窗口中运行。`emulators/vmware2` 和 `emulators/vmware3` Port/软件包允许商业 VMware 虚拟机软件在 FreeBSD 上运行。

## 2 发行格式

典型的 FreeBSD 发行目录大致如下（具体细节可能因版本、架构和其他因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

这些相同的文件包含在多盘套件的第一张 CDROM 中，但它们在磁盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行文件外还包含一个“Live 文件系统”。Live 文件系统在修复或排查现有 FreeBSD 安装问题时很有用（其用法见[第 4 节](https://www.freebsd.org/releases/6.2R/installation-i386.html#TROUBLE)）。

`floppies` 目录对无法从 CDROM 介质引导（但能通过其他方式读取 CDROM）的用户特别有用。很容易从 `floppies` 目录生成一组 1.44MB 引导软盘（操作方法见[第 1.3 节](https://www.freebsd.org/releases/6.2R/installation-i386.html#FLOPPIES)），并使用它们从 CDROM、FTP 或 NFS 启动安装。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应通读本文件（安装说明）。

如果你正在尝试其他类型的安装，或者只是对发行版的组织方式感到好奇，下面更详细地描述了其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是某些 Web 浏览器用于格式化 HTML 文档的层叠样式表（CSS）文件。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并拆分为较小的文件以便打包到软盘上（如有必要）。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧发行版兼容的发行集，以单个 gzip 压缩的 tar 文件形式分发——它们可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。
5. `floppies/` 子目录包含软盘安装镜像；有关使用它们的更多信息，请参阅[第 1.3 节](https://www.freebsd.org/releases/6.2R/installation-i386.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

  ```sh
  # sysinstall configPackages
  ```

  也可以将 `packages`/ 中的单个文件名传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

  Ports 集合可以像其他发行集一样安装，解包后约需 190MB。有关 Ports 集合的更多信息，请参阅 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/)，或者如果你安装了 `doc` 发行集，可在本地 **/usr/share/doc/handbook** 中查阅。
7. 最后，`tools` 目录包含各种用于探测磁盘几何结构、安装引导管理器等的 DOS 工具。它完全可选，仅为方便用户而提供。

典型的发行目录（例如 `info` 发行集）内部结构如下：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名（以备怀疑数据损坏时使用），仅供参考。实际安装不会使用它，也不需要随其余发行文件一起复制。`info.a*` 文件是拆分、gzip 压缩的 tar 文件，其内容可通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，安装过程会自动将它们拼接并解压。

`info.inf` 文件也是必需的，因为安装程序要读取它来确定在获取并拼接发行集时需要寻找多少个片段。将发行集放到软盘上时，`.inf` 文件*必须*占据每个发行集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，稍后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起用于对照文件的任何可能修改来验证安装权限和校验和。与 `base` 发行集配合使用时，这是检测系统是否遭受木马攻击的绝佳方法。

最后，`install.sh` 文件供那些想在安装完成后再安装发行集的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行集，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从较旧版本的 FreeBSD 进行二进制升级的过程。

> **警告**
>
> 虽然 FreeBSD 升级过程尽力防止意外数据丢失，但这次安装仍然完全可能*抹掉整个磁盘*！除非你已充分备份所有重要数据文件，否则请不要接受最后的确认请求。

> **重要**
>
> 这些说明假设你使用的是与你要升级到的 FreeBSD 版本配套的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本几乎必然会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是从现有安装中使用旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到更新版本的 FreeBSD。这*不*被推荐。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 6.2-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们的存在可能造成干扰，但二进制升级不会将其删除。一个显著的例子是旧的 **/usr/include/g++** 目录会导致 C++ 程序编译不正确（或根本无法编译）。

这些升级说明供从相对较新的 FreeBSD 6.2-STABLE 快照升级的用户使用。

### 3.1 引言

升级过程会用新 FreeBSD 发行版对应的发行集替换用户所选的发行集。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整研读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行集的升级是通过将新版本的组件解压覆盖到旧版本之上来完成的。属于旧发行集的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本来保留：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

与新版本对应的这些文件版本会被移到 **/etc/upgrade/** 中。系统管理员可以研读这些新版本并按需合并各部分。请注意，其中许多文件相互依赖，最好的合并方式是：将当前文件中的所有站点特定数据复制到新文件中。

在升级过程中，管理员会被提示输入一个位置，用于保存 **/etc/** 中的所有文件。如果对其他文件做过本地修改，之后可以从该位置取回。

### 3.2 过程

本节详述升级过程，特别关注与常规安装有显著不同的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。虽然升级过程尽力避免意外错误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出指定磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称和对应的挂载点。应在此处输入这些挂载点。*不要*为任何文件系统设置“newfs 标志”，因为这会导致数据丢失。

#### 3.2.3 选择发行集

选择发行集时，对必须选择哪些没有限制。一般规则是：更新时应选择 `base` 发行集，如果已安装手册页则选择 `man` 发行集。如果管理员希望增加额外功能，也可以选择原先未安装的其他发行集。

#### 3.2.4 安装之后

安装过程完成后，管理员会被提示检查新的配置文件。此时应进行检查，以确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更精细的升级方式感兴趣，请参阅《FreeBSD 手册》中的[前沿技术](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。该过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有好处。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含关于从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更引起的、可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有 FreeBSD 安装

FreeBSD 在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序的主菜单中提供“fixit”选项。它提供一个带有 FreeBSD 基本系统常用程序的 shell；该环境可用于修复或排查现有 FreeBSD 安装。要使用 fixit 模式，你还需要 `fixit.flp` 软盘（制作方式与引导软盘相同）或“Live 文件系统” CDROM。在多盘 FreeBSD 发行版中，Live 文件系统镜像通常位于安装盘上。请注意，使用 fixit 选项需要一定的 UNIX 系统管理经验。

通常有两种进入 fixit 模式的方式。能够从 FreeBSD 安装 CDROM 引导的用户应这样做，然后从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中选择“fixit”项，再在 fixit 菜单中选择“CDROM/DVD”选项。

无法从 CDROM 引导、但能从软盘引导的用户需要多几个步骤。除了安装所需的 `boot.flp` 和 `kernX.flp` 软盘外，还要像其他软盘一样制作 `fixit.flp` 软盘。按照从软盘引导安装程序的说明操作，直到进入 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单。此时，从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中选择“fixit”项，然后在 fixit 菜单中选择“Floppy”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘的 fixit 环境相似但不完全相同。两者都提供一个 shell，其中有各种可用于检查、修复和查看文件系统及其内容的命令。CDROM 版的 fixit 通过 Live 文件系统提供 FreeBSD 基本系统中所有可用的命令和程序。相比之下，由于空间限制，软盘 fixit 环境只能提供一部分命令。

在软盘版的 fixit 中，一些独立工具位于 **/stand** 或 **/mnt2/stand** 中。在 CDROM 版的 fixit 中，这些相同的程序位于 **/stand** 或 **/mnt2/rescue** 中（Live 文件系统的其余程序则位于 **/mnt** 下）。

### 4.2 i386 架构用户的常见安装问题

- [4.2.1. 我的系统在引导时探测硬件时挂起，或者安装时行为异常，或者软盘驱动器没有被探测到。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.1.)
- [4.2.3. 我的传统 ISA 设备在以前版本的 FreeBSD 中能被识别，现在却不能了。发生了什么？](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.3.)
- [4.2.4. 安装 FreeBSD 后我第一次从硬盘引导，内核加载并探测硬件，但停在这样的消息上：](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.4.)
- [4.2.5. 安装 FreeBSD 后我第一次从硬盘引导，但引导管理器提示符每次都在引导菜单打印 `F?`，引导再也进行不下去。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.5.)
- [4.2.6. mcd(4) 驱动总是认为自己找到了设备，这使我的 Intel EtherExpress 卡无法工作。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.6.)
- [4.2.7. 系统找到了我的 ed(4) 网卡，但我总是收到设备超时错误。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.7.)
- [4.2.8. 我在 IBM ThinkPad (tm) 笔记本上引导安装软盘，键盘全部乱套了。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.8.)
- [4.2.9. 我的系统找不到我的 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.9.)
- [4.2.10. 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器没有被检测到。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.10.)
- [4.2.11. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.11.)
- [4.2.12. 我有一块据说已损坏的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.12.)
- [4.2.13. 在一台 Compaq Aero 笔记本上，尝试从软盘安装时出现消息“No floppy devices found! Please check ...”。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.13.)
- [4.2.14. 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.14.)
- [4.2.15. 我有一块 IBM EtherJet PCI 卡，fxp(4) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接网络。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.15.)
- [4.2.16. 在 IBM Netfinity 3500 上安装时配置网络，系统冻结。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.16.)
- [4.2.17. 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。](https://www.freebsd.org/releases/6.2R/installation-i386.html#Q4.2.17.)

**4.2.1.** 我的系统在引导时探测硬件时挂起，或者安装时行为异常，或者软盘驱动器没有被探测到。

如果引导时检测到 ACPI，FreeBSD 5.0 及更高版本会在 i386、amd64 和 ia64 平台上大量使用系统 ACPI 服务来辅助系统配置。遗憾的是，ACPI 驱动本身以及系统主板和 BIOS 中仍然存在一些缺陷。可以在第三阶段引导加载程序中设置“hint.acpi.0.disabled”提示来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

此设置在每次系统引导时都会被重置，因此有必要将 `hint.acpi.0.disabled="1"` 添加至 **/boot/loader.conf** 文件。有关引导加载程序的更多信息可在《FreeBSD 手册》中找到。

**4.2.3.** 我的传统 ISA 设备在以前版本的 FreeBSD 中能被识别，现在却不能了。发生了什么？

一些设备驱动（如 matcd）因缺乏维护者或其他原因而随时间被移除。其他驱动仍然存在，但由于其侵入式的硬件探测例程而被禁用。以下 ISA 设备驱动属于此类，可从第三阶段引导加载程序重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。做法是在加载程序的 10 秒倒计时期间停止它，并在提示符下输入：

```sh
unset hint.foo.0.disabled
```

其中 `foo` 是要重新启用的驱动名称。可以通过编辑 **/boot/device.hints** 文件并删除相应的“disabled”条目来永久设置。

**4.2.4.** 安装 FreeBSD 后我第一次从硬盘引导，内核加载并探测硬件，但停在这样的消息上：

```sh
changing root device to ad1s1a panic: cannot mount root
```

出了什么问题？我能做什么？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么？

当引导磁盘不是系统中的第一块磁盘时，存在一个长期存在的问题。BIOS 使用的编号方案与 FreeBSD 不同，而弄清哪些编号相互对应是很难做对的。

在引导磁盘不是系统第一块磁盘的情况下，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情形，两种情形下你都需要告诉 FreeBSD 根文件系统的位置。方法是：指定 BIOS 磁盘号、磁盘类型以及该类型下的 FreeBSD 磁盘号。

第一种情形是：你有两块 IDE 磁盘，各自配置为对应 IDE 总线上的主盘，并且希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `ad`，FreeBSD 磁盘号为 2，因此你可以这样写：

```sh
1:ad(2,a)kernel
```

请注意，如果主总线上有从盘，则上述写法没有必要（而且实际上是错误的）。

第二种情形是：系统中有一块或多块 IDE 磁盘时从 SCSI 磁盘引导。此时 FreeBSD 磁盘号低于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及 SCSI 磁盘，则 SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘号为 0，因此你可以这样写：

```sh
2:da(0,a)kernel
```

以告诉 FreeBSD 你想从 BIOS 磁盘 2 引导，即系统中的第一块 SCSI 磁盘。如果只有一块 IDE 磁盘，则应使用 `1:`。

确定正确的值后，你可以使用标准文本编辑器将在 `/boot.config` 文件中完全按输入的方式写入该命令。除非另有指示，FreeBSD 会将此文件的内容作为 `boot:` 提示符的默认响应。

**4.2.5.** 安装 FreeBSD 后我第一次从硬盘引导，但引导管理器提示符每次都在引导菜单打印 `F?`，引导再也进行不下去。

安装 FreeBSD 时，分区编辑器中的硬盘几何结构设置不正确。请回到分区编辑器，指定硬盘实际的几何结构。你必须从头开始，用正确的几何结构重新安装 FreeBSD。

如果你完全无法确定机器的正确几何结构，这里有一个提示：在磁盘开头安装一个小 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何结构，这通常有效。

以下提示不再推荐，但保留在此供参考：

如果你要设置一台真正专用的 FreeBSD 服务器或工作站，不在乎（将来）与 DOS、Linux 或其他操作系统的兼容性，你也可以选择使用整个磁盘（分区编辑器中为 `A`），选择非标准选项，让 FreeBSD 从第一个扇区一直占据到最后一个扇区。这样就可以抛开所有几何结构的顾虑，但除非你打算在磁盘上只运行 FreeBSD，否则会有一定的局限性。

**4.2.6.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是认为自己找到了设备，这使我的 Intel EtherExpress 卡无法工作。

在第三阶段引导加载程序中设置提示 `hint.mcd.0.disabled="1"` 和 `hint.mcd.1.disabled="1"` 以禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，你应只在内核中保留将要使用的设备为启用状态。

**4.2.7.** 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我总是收到设备超时错误。

你的卡很可能使用了与 **/boot/device.hints** 文件中指定不同的 IRQ。ed 驱动默认不使用“软”配置（在 DOS 下用 EZSETUP 输入的值），但如果你在接口的 hints 中指定 `-1`，它就会使用软件配置。

要么将卡上的跳线移到硬件配置设置（必要时修改内核设置），要么通过设置提示 `hint.ed.0.irq="-1"` 将 IRQ 指定为 `-1`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9，它与 IRQ 2 共享，经常是问题的根源（尤其是当你的 VGA 卡使用 IRQ 2 时！）。如果可能，应避免使用 IRQ 2 或 9。

**4.2.8.** 我在 IBM ThinkPad (tm) 笔记本上引导安装软盘，键盘全部乱套了。

较旧的 IBM 笔记本使用非标准的键盘控制器，因此必须告诉键盘驱动（atkbd0）进入一种在 ThinkPad 上可用的特殊模式。设置提示 `hint.atkbd.0.flags="4"`，应该就能正常工作。

**4.2.9.** 我的系统找不到我的 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 处进行内存映射，并将映射内存量设为 32K。

**4.2.10.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器没有被检测到。

这是一个已知问题，有望在将来修复。为了至少能把系统装上，请在第三阶段加载程序中设置提示 `hw.eisa_slots="12"`。

**4.2.11.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请设置提示 `hint.npx.0.flags="1"`。

**4.2.12.** 我有一块据说已损坏的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

**4.2.13.** 在一台 Compaq Aero 笔记本上，尝试从软盘安装时出现消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，他们不在 Aero 笔记本的 CMOS RAM 中宣告软盘驱动器的存在。因此，软盘驱动假定没有配置驱动器。请设置提示 `hint.fdc.0.flags="1"`。这会向驱动假装第一块软盘驱动器（作为 1.44 MB 驱动器）存在，而完全不去询问 CMOS。

**4.2.14.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

使用 EISA 配置工具将 DSA 配置为使用 AHA-1540 仿真。之后 FreeBSD 会将 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下，系统将使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如查看 RAID 健康状况。

**4.2.15.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样。IBM 也不明白（我们问过他们）。这块卡是贴有 IBM 标签的标准 Intel EtherExpress Pro/100，而这些卡通常工作得很好。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换装一块不同的以太网适配器。

**4.2.16.** 在 IBM Netfinity 3500 上安装时配置网络，系统冻结。

Netfinity 3500 的板载以太网存在一个问题，我们目前还无法确定其原因。它可能与系统的 SMP 功能配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.2.17.** 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。

Mylex 驱动中存在一个缺陷，导致它忽略 BIOS 中的“8GB”几何结构模式设置。请改用 2GB 模式。

---

此文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

FreeBSD 6.2-STABLE 的所有用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
