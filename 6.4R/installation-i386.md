# FreeBSD 6.4-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

## 摘要

本文简要说明如何安装 FreeBSD/i386 6.4-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节介绍安装全新 FreeBSD 发行版的过程。这些说明着重于获取 FreeBSD 6.4-RELEASE 发行版以及开始安装过程。[《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)章节提供了关于安装程序本身的更深入信息，包括带截图的引导式演练。

如果你是从早期版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#UPGRADING)获取升级说明。

### 1.1 准备工作

最重要的预安装步骤大概是阅读 FreeBSD 提供的各种说明文档。关于本次 FreeBSD 发行版的文档路线图可在 `README.TXT` 中找到，该文件通常与本文档位于同一位置；大多数文档（如发行说明和硬件兼容列表）也可在安装程序的文档菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。

这套文档看起来可能令人生畏，但花时间阅读它们所节省的时间很可能数倍于此。熟悉可用的资源在安装过程中遇到问题时也会有所帮助。

最周密的计划有时也会出错，因此如果遇到问题，请参阅[第 4 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。你还应在安装前阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意特定发行版在此期间报告的任何问题。

> **重要**
>
> 尽管 FreeBSD 尽力防止数据意外丢失，但如果操作失误，使用此安装程序仍然极有可能**清除整个磁盘**。除非你已充分备份所有重要数据，否则请不要进入最终的 FreeBSD 安装菜单。

### 1.2 硬件要求

FreeBSD/i386 需要 486 或更好的处理器以及至少 24 MB 内存。最小安装至少需要 150MB 的可用硬盘空间。有关缩减现有 DOS 分区以安装 FreeBSD 的方法，请见下文。

如果你不熟悉为 FreeBSD 配置硬件，务必阅读 `HARDWARE.TXT` 文件；其中包含 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

根据你选择安装 FreeBSD 的方式，你可能需要制作一组软盘（通常为四张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从互联网创建这些软盘。注意，在常见的从 CDROM 安装 FreeBSD 的情况下，如果机器支持可启动 CDROM，则本节所述的步骤并不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 **floppies/** 目录将 `boot.flp` 和 `kernX.flp` 镜像（用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些镜像很简单。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或[手册 FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页获取 `release/floppies/boot.flp` 以及所有 `release/floppies/kernX.flp` 文件。

准备几张空白的新格式化软盘，将 `boot.flp` 镜像复制到一张上，将 `kernX.flp` 文件复制到其余软盘上。这些镜像**不是** DOS 文件。你不能像普通文件那样将它们复制到 DOS 或 UFS 软盘上，而需要在 DOS 下使用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或在 UNIX 中使用 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令将它们“镜像”复制到软盘上。

例如，要在 DOS 下创建内核软盘镜像，你可以这样做：

```sh
C> fdimage boot.flp a:
```

这里假设你已将 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件也要做同样的操作。

如果你在 UNIX 机器上制作启动软盘，你可能会发现：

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

这些命令都能很好地工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器的命名不同）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有两种方式可以从它启动安装：

- 如果你的系统支持可启动 CDROM 介质的“CDBOOT”标准，并且已启用从 CD 启动，只需将 FreeBSD 安装 CD 放入 CDROM 驱动器并启动系统即可开始安装。
- 从每个 FreeBSD 发行版的 **floppies/** 目录构建一组 FreeBSD 启动软盘。阅读[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FLOPPIES)了解在不同操作系统下创建可启动软盘的更多信息。然后从第一张软盘启动，很快你就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或者你的计算机不支持从 CDROM 启动），只想通过 PPP、SLIP 或专用连接从网络安装，你应该先按照[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FLOPPIES)中的说明，从 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件构建一组 FreeBSD 启动软盘来开始安装。使用 `boot.flp` 磁盘重启计算机；在提示时按要求插入其他磁盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FTPNFS)，获取通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的详细说明

一旦你以某种方式进入初始安装屏幕，应该就能按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议阅读“文档”子菜单中的一些文档，以及第一个菜单上的通用“Usage”说明。

> **注意**
>
> 如果在某个屏幕卡住，按 **F1** 键可获取与该特定部分相关的在线文档。

如果你从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式也是最推荐的，因为它确保你会依次处理所有重要的检查清单项。如果你对 FreeBSD 安装过程非常熟悉，并且**确切**知道要做什么，可使用“Express”或“Custom”安装选项。如果要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下文列出了从每种介质安装的进一步提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，想使用另一台你有网络连接的机器上的 CDROM 驱动器中的 FreeBSD 发行版 CD，也有几种可行方式：

- 如果你能直接从某台 FreeBSD 机器的 CDROM 驱动器通过 FTP 安装 FreeBSD，那很简单：确保 FTP 服务器正在运行，然后（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）在密码文件中添加以下行：

```sh
ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
```

在运行安装程序的机器上，进入 Options 菜单，将 Release Name 设置为 `any`。然后可以在 FTP 站点菜单中选择“URL”后，选择 `FTP` 作为介质类型，并输入 `ftp://machine`。

> **警告**
>
> 这可能允许本地网络（或互联网）上的任何人对此机器进行“匿名 FTP”连接，这也许并非你所希望的。

- 如果你更愿意使用 NFS 将 CDROM 直接导出给你要安装的机器，需要先（在带有 CDROM 驱动器的机器上）向 **/etc/exports** 文件添加条目。以下示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：

```sh
/cdrom          -ro             ziggy.foo.com
```

当然，带有 CDROM 的机器还必须配置为 NFS 服务器。如果你不确定如何操作，那么 NFS 安装可能不是最佳选择，除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并进行适当配置。假设这一部分顺利完成，目标机器安装时你应该能够输入 `cdrom-host:/cdrom` 作为 NFS 安装路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是由于硬件不受支持，还是仅仅因为你喜欢用困难的方式做事），必须先为安装准备一些软盘。

首先，按照[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FLOPPIES)的说明制作启动软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#LAYOUT)，并特别注意“发行版格式”部分，因为它描述了哪些文件需要放到软盘上，哪些可以安全跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果在 DOS 下准备这些软盘，这些软盘**必须**使用 MS-DOS 的 `FORMAT` 命令格式化。如果使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘通常以“出厂预格式化”形式出售。虽然方便，但过去用户报告的许多问题都源于使用了格式化不当的介质。请自行重新格式化以确保无误。

如果从另一台 FreeBSD 机器创建软盘，格式化仍然是个好主意，尽管你不必在每张软盘上放置 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

为 DOS 或 UFS 格式化软盘后，需要将文件复制到它们上面。发行版文件的大小经过安排，使一张软盘可容纳一个文件。每个发行集应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要**
>
> `bin.inf` 文件也需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取并拼接发行版时需要查找多少个额外分片。将发行版放到软盘上时，`distname.inf` 文件**必须**占用每个发行集的第一张软盘。

进入安装程序的介质选择屏幕后，选择“Floppy”，其余步骤会提示你完成。

#### 1.5.3 从 DOS 分区安装

要从 MS-DOS 分区安装，你应该直接将发行版文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要从 DOS 使用从 CDROM 复制的文件进行 FreeBSD 最小安装，你可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

这里假设 `E:` 是你的 CD 挂载的位置。

对于你想从 DOS 安装的每个发行版（并且你有足够空间），将其安装到 `C:\FREEBSD` 下的一个目录中——`BIN` 发行集只是最低要求。

复制完目录后，你可以像平常一样从软盘启动安装程序，并在需要时选择“DOS”作为介质类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件已简单地以 tar 格式打包到磁带上，因此在获取你感兴趣的发行版的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们放到磁带上，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（你可以自行选择）中留出足够空间，以容纳所创建磁带的**完整**内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应该预计所需的临时存储空间与磁带上写入的内容一样多。

> **注意**
>
> 进行安装时，磁带**必须**在从启动软盘引导**之前**放入驱动器。否则安装程序的“探测”可能找不到它。

现在按照[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FLOPPIES)的说明创建启动软盘，然后继续安装。

#### 1.5.5 通过网络使用 FTP 或 NFS 安装

按照第一节的说明制作启动软盘后，你可以通过以下三种连接类型之一从网络加载其余安装内容：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前与链路进行其他对话，则应改用 PPP 工具。

如果使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程的早期就需要用到它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，它可能可以直接从 ISP 获取此信息。

你还需要知道如何使用各种“AT 命令”来用你特定品牌的调制解调器拨出，因为 PPP 拨号器只提供非常简单的终端仿真器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率远高于串口通常能达到的速率（可达 50k/s），因此安装更快。以这种方式使用点对点并口电缆时，通常不需要使用“真实”的 IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置屏幕的“extra options for ifconfig”字段中指定 `link0`，才能与 Linux 略有不同的 PLIP 协议兼容。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见以太网卡；受支持网卡的表格在 FreeBSD 硬件说明中提供（参见启动软盘文档菜单中或 CDROM 根目录下的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡之一，也请务必在笔记本电脑开机**之前**将其插入。遗憾的是，FreeBSD 目前不支持安装期间 PCMCIA 卡的“热插入”。

你还需要知道自己在网络上的 IP 地址、子网的 `netmask` 值以及机器名称。系统管理员可以告诉你哪些值适合你特定的网络设置。如果你要通过名称而不是 IP 地址引用其他主机，还需要一个名称服务器，以及可能与它通信所需的网关地址（如果使用 PPP，则是提供商的 IP 地址）。如果你想通过 HTTP 代理（见下文）使用 FTP 安装，还需要代理的地址。

如果你不知道这些问题的答案，那么真正应该做的是**先**咨询你的系统管理员，再尝试这种安装方式。在活动网络中使用随意选择的 IP 地址或子网掩码几乎肯定不会成功，还可能会招来系统管理员的一顿训斥。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将你想要的 FreeBSD 发行版文件复制到某台服务器上，然后将 NFS 介质选择指向它。

如果此服务器仅支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要在 Options 菜单中设置此选项，安装才能继续。

如果你的以太网卡质量较差、传输速率很慢，可能还需要切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如如果你的 FreeBSD 发行版目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到 `Permission Denied` 消息，很可能是因为你没有正确启用此功能。

##### 1.5.5.5 FTP 安装提示

可以从任何包含相当新版本 FreeBSD 的镜像站点进行 FTP 安装。安装期间的 FTP 站点菜单提供了几乎适用于世界上任何位置的合理选择列表。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者在正确配置名称服务器时遇到问题，还可以通过在该菜单中选择“URL”选项来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似以下的内容也能工作：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“Active”传输模式，由服务器向客户端发起连接。这在大多数防火墙下无法工作，但通常在不支持被动模式的旧 FTP 服务器上效果最佳。如果被动模式连接挂起，请尝试此模式。
- FTP Passive：此模式设置 FTP 的“Passive”模式，阻止服务器向客户端打开连接。此选项最适合需要通过不允许在随机端口地址上建立传入连接的防火墙的用户。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 使用 HTTP 连接到代理，以处理所有 FTP 操作。代理会转换请求并将其发送到 FTP 服务器。这使用户能够穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

在极少数情况下，如果你的 FTP 代理不经过 HTTP，可以将 URL 指定为类似以下形式：

```sh
ftp://foo.bar.com:port/pub/FreeBSD
```

在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想在仅使用串口的机器上安装 FreeBSD（例如你没有或不想使用 VGA 卡），请按照以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端仿真程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（是的，没错！），然后在键盘拔下的状态下尝试从软盘或安装 CDROM 启动，具体取决于你拥有的安装介质类型。
3. 如果串口控制台上没有任何输出，请重新插上键盘。如果从 CDROM 启动，听到蜂鸣声后即进入[第 5 步](https://www.freebsd.org/releases/6.4R/installation-i386.html#HITSPACE)。
4. 如果从软盘启动，当磁盘访问停止时，插入第一张 `kernX.flp` 软盘并按 **Enter**。当此磁盘的访问完成后，插入下一张 `kernX.flp` 软盘并按 **Enter**，重复直到所有 `kernX.flp` 软盘都已插入。当磁盘活动结束后，重新插入 `boot.flp` 软盘并按 **Enter**。
5. 听到蜂鸣声后，按数字键 **6**，然后输入

```sh
boot -h
```

此时你肯定应该能在串口上看到所有内容。如果仍然不行，请检查串口电缆以及终端仿真程序或实际终端设备的设置。它应设置为 9600 波特、8 位、无奇偶校验。

### 1.6 i386 架构用户的问答部分

#### 1.6.1. 救命！我没有空间了！需要先删除所有内容吗？

如果你的机器已经在运行 DOS，且几乎没有可用空间用于 FreeBSD 安装，有几种替代方案可以调整现有分区大小，以便安装 FreeBSD。

FreeBSD CDROM 的 **tools/** 子目录或各 FreeBSD FTP 站点提供的 **FIPS** 工具可以调整现有 FAT 分区的大小。它允许你将现有的 DOS 分区拆分为两部分，保留原分区，并允许你在第二部分空闲空间上安装。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入所需的其余信息。之后，你可以重启并在新分区上安装 FreeBSD。还要注意，FIPS 会创建第一个分区的“克隆”，因此你会看到原来一个 DOS 主分区现在变成了两个。不要惊慌！你可以直接删除多余的 DOS 主分区（通过检查其大小确保删对）。

对于 NTFS 分区，则需要不同的工具，例如 **ntfsresize** 或商用的 **Partition Magic**。**ntfsresize** 以及用于调整分区大小的 **GParted** 图形界面可在多个 Live CD Linux 发行版上找到，例如 [SystemRescueCD](http://www.sysresccd.org/)。

调整 Microsoft Vista 分区时曾有问题的报告。建议在进行此类操作时手边备有 Vista 安装 CDROM。与所有此类磁盘维护任务一样，强烈建议备有最新的备份。

#### 1.6.2. 我可以从 FreeBSD 使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**（tm）或 **DoubleSpace**（tm）之类的工具，FreeBSD 只能使用你保留为未压缩的那部分文件系统。文件系统的其余部分将显示为一个大文件（堆叠/压缩后的文件！）。**不要删除该文件**，否则你可能会非常后悔！

如果你有此需求，最好另建一个未压缩的 DOS 扩展分区，用于 DOS 和 FreeBSD 之间的通信。

#### 1.6.3. 我可以挂载我的 DOS 扩展分区吗？

可以。DOS 扩展分区映射到 FreeBSD 中其他“slice”之后的位置，例如你的 `D:` 盘可能是 `/dev/da0s5`，`E:` 盘是 `/dev/da0s6`，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `da` 替换为 `ad`。除此之外，挂载扩展分区的方式与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

#### 1.6.4. 我可以在 FreeBSD 下运行 DOS 二进制程序吗？

在许多情况下，BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续开发工作就足够了，尽管它仍有一些粗糙之处。可以在 FreeBSD Ports Collection 中找到 [emulators/doscmd](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/doscmd/pkg-descr) Port/软件包。如果你有兴趣参与这项工作，请发送邮件至 [FreeBSD-emulation 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)，并说明你有兴趣加入这项持续进行的工作！

FreeBSD Ports Collection 中的 [emulators/pcemu](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可模拟 8088 以及足够多的 BIOS 服务，以运行 DOS 文本模式应用程序。它需要 X Window 系统（XFree86）才能运行。

#### 1.6.5. 我可以在 FreeBSD 下运行 Microsoft Windows 应用程序吗？

FreeBSD Ports Collection 中有几个 Port/软件包可以让你使用许多 Windows 应用程序。[emulators/wine](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/wine/pkg-descr) Port/软件包在 FreeBSD 之上提供兼容层，使许多 Windows 应用程序可以在 X Windows（XFree86）中运行。

#### 1.6.6. 我可以在 FreeBSD 下运行其他操作系统吗？

同样，FreeBSD Ports Collection 中有几个 Port/软件包可以模拟“虚拟机”，让其他操作系统运行在 FreeBSD 之上。[emulators/bochs](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/bochs/pkg-descr) Port/软件包允许 Microsoft Windows、Linux 甚至其他 FreeBSD 副本在 FreeBSD 桌面的一个窗口中运行。[emulators/vmware2](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/vmware2/pkg-descr) 和 [emulators/vmware3](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/vmware3/pkg-descr) Port/软件包允许商业 VMware 虚拟机软件在 FreeBSD 上运行。

## 2 发行版格式

典型的 FreeBSD 发行版目录大致如下（确切内容可能因版本、架构和其他因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

这些相同的文件也包含在多盘套件的第一张 CDROM 中，但它们在光盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行版文件外还包含一个“live 文件系统”。live 文件系统在修复或排查现有 FreeBSD 安装的问题时很有用（使用方法见[第 4 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#TROUBLE)）。

**floppies** 目录对无法从 CDROM 介质引导（但能通过其他方式读取 CDROM）的用户特别有用。从 **floppies** 目录很容易生成一组 1.44MB 的启动软盘（操作方法见[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FLOPPIES)），并用它们从 CDROM、FTP 或 NFS 开始安装。安装过程中所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，你也应该阅读本文档（安装说明）的全部内容。

如果你想进行其他类型的安装，或者只是好奇发行版如何组织，下面更详细地介绍其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时以 `INSTALL.TXT` 和 `INSTALL.HTM` 提供），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是某些 Web 浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被拆分为较小的文件，以便（在必要时）轻松打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行集，以单个 gzip 压缩的 tar 文件分发——可以在发行时安装，也可以在之后运行其 `install.sh` 脚本安装。
5. **floppies/** 子目录包含软盘安装镜像；使用它们的更多信息见[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-i386.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包和 Ports Collection。可以通过运行以下命令从 packages 目录安装软件包：

```sh
# sysinstall configPackages
```

也可以通过将 `packages` 目录中的各个文件名传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

Ports Collection 可以像任何其他发行集一样安装，解包后约需 190MB 空间。有关 Ports Collection 的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取，如果你安装了 `doc` 发行集，也可在本地 **/usr/share/doc/handbook** 中找到。

7. 最后，`tools` 目录包含各种用于探测磁盘几何参数、安装引导管理器等的 DOS 工具。它完全是可选的，仅为方便用户而提供。

典型的发行版目录（例如 `info` 发行集）内部结构如下：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名（以备怀疑数据损坏时使用），仅供参考。它不用于实际安装，也无需随其他发行版文件一起复制。`info.a*` 文件是拆分后的 gzip 压缩 tar 文件，可通过以下方式查看其内容：

```sh
# cat info.a* | tar tvzf -
```

安装期间，安装程序会自动拼接并解压它们。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取并拼接发行版时需要查找多少个分片。将发行版放到软盘上时，`.inf` 文件**必须**占用每个发行集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含**解包后**的发行版文件的 MD5 签名，之后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序配合使用，以验证安装权限和校验和，检查文件是否有任何可能的修改。与 `base` 发行集配合使用时，这可以成为检测系统木马攻击的绝佳方式。

最后，`install.sh` 文件供那些想在安装完成之后再安装发行集的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行集，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从旧版 FreeBSD 进行二进制升级的步骤。

> **警告**
>
> 尽管 FreeBSD 升级过程尽力防止数据意外丢失，但使用此安装程序仍然极有可能**清除整个磁盘**！除非你已充分备份任何重要数据文件，否则请不要接受最终的确认请求。

> **重要**
>
> 这些说明假设你使用的是与你要升级到的 FreeBSD 版本配套提供的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎必然会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是使用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到更新版本的 FreeBSD。这**不**推荐。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 6.4-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们的存在可能造成干扰，但二进制升级不会将其删除。一个显著的例子是旧的 **/usr/include/g++** 目录会导致 C++ 程序编译不正确（或根本无法编译）。
>
> 这些升级说明供从相对较新的 FreeBSD 6.4-STABLE 快照升级的用户使用。

### 3.1 引言

升级过程会用新 FreeBSD 发行版对应的发行集替换用户选择的发行集。它会保留标准系统配置数据、用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整研读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概述

发行集的升级是通过将新版本的组件解压覆盖到旧版本之上来完成的。属于旧发行集的文件不会被删除。

系统配置通过保留并恢复以下文件的旧版本来保持：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`。

这些文件对应于新版本的副本会被移动到 **/etc/upgrade/**。系统管理员可以浏览这些新版本并按需合并各个部分。注意，这些文件中有许多相互依赖，最好的合并方法是将所有站点特定数据从当前文件复制到新文件中。

在升级过程中，管理员会被提示选择一个位置，用于保存 **/etc/** 中的所有文件。如果其他文件已被本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详细介绍升级步骤，特别关注与普通安装有显著不同的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程尽力避免意外错误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。开始升级前，管理员应记下设备名称及对应的挂载点。应在此处输入这些挂载点。**不要**为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行集

选择发行集时，对必须选择哪些没有限制。一般规则是，更新时应选择 `base` 发行集，如果已安装手册页，则还应选择 `man` 发行集。如果管理员希望增加额外功能，也可以选择原本未安装的其他发行集。

#### 3.2.4 安装之后

安装过程完成后，管理员会被提示检查新的配置文件。此时应进行检查，确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更精细的升级方式感兴趣，请参阅《FreeBSD 手册》中的[前沿](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 更改可能影响升级的各种问题。

## 4 疑难解答

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序顶部菜单中有一个“fixit”选项。它提供一个带有 FreeBSD 基本系统常用程序的 shell；此环境可用于修复或排查现有 FreeBSD 安装的问题。要使用 fixit 模式，你还需要以制作启动软盘的同样方式生成的 `fixit.flp` 软盘，或“live 文件系统”CDROM。在多盘 FreeBSD 发行版中，live 文件系统镜像通常位于安装盘上。注意，使用 fixit 选项需要一定的 UNIX 系统管理经验。

一般而言，有两种进入 fixit 模式的方式。能够从 FreeBSD 安装 CDROM 引导的用户应这样做，然后从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单选择“fixit”项。接着在 fixit 菜单中选择“CDROM/DVD”选项。

无法从 CDROM 引导、但可以从软盘引导的用户需要多几个步骤。除了安装所需的 `boot.flp` 和 `kernX.flp` 磁盘外，还要像其他软盘一样制作 `fixit.flp` 软盘。按照从软盘引导安装程序的说明操作，直到进入 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单。此时，从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单选择“fixit”项。然后在 fixit 菜单中选择“Floppy”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘 fixit 环境相似，但并不完全相同。两者都提供一个 shell，其中包含各种可用于检查、修复和查看文件系统及其内容的命令。CDROM 版 fixit 通过 live 文件系统提供 FreeBSD 基本系统中的所有命令和程序。相比之下，由于空间限制，软盘 fixit 环境只能提供命令的一个子集。

在软盘版 fixit 中，一些独立工具位于 **/stand** 或 **/mnt2/stand**。在 CDROM 版 fixit 中，这些相同的程序位于 **/stand** 或 **/mnt2/rescue**（此外，live 文件系统中的其余程序可在 **/mnt** 下找到）。

### 4.2 i386 架构用户的常见安装问题

#### 4.2.1. 我的系统在启动探测硬件时挂起，或者安装时行为异常，或者软盘驱动器没有被探测到。

如果启动时检测到 ACPI，FreeBSD 5.0 及以上版本会在 i386、amd64 和 ia64 平台上广泛使用系统 ACPI 服务来协助系统配置。不幸的是，ACPI 驱动以及系统主板和 BIOS 中仍然存在一些缺陷。可以通过在第三阶段引导加载程序中设置 `hint.acpi.0.disabled` 提示来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

此设置每次系统启动时都会重置，因此有必要将 `hint.acpi.0.disabled="1"` 添加到 **/boot/loader.conf** 文件中。有关引导加载程序的更多信息可在《FreeBSD 手册》中找到。

#### 4.2.3. 我的传统 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不行了。发生了什么？

一些设备驱动（如 matcd）由于缺乏维护者或其他原因，随着时间推移被移除了。其他驱动仍然存在，但由于其侵入性的硬件探测例程而被禁用。以下 ISA 设备驱动属于这一类，可以从第三阶段引导加载程序重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。要这样做，请在加载器的 10 秒倒计时期间停止它，并在提示符下输入：

```sh
unset hint.foo.0.disabled
```

其中 `foo` 是要重新启用的驱动名称。也可以通过编辑 **/boot/device.hints** 文件并删除相应的“disabled”条目来永久设置。

#### 4.2.4. 安装 FreeBSD 后第一次从硬盘启动时，内核加载并探测我的硬件，但停在了类似以下的消息处：

```sh
changing root device to ad1s1a panic: cannot mount root
```

出了什么问题？我该怎么办？

启动帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

这是一个由来已久的问题，出现在启动盘不是系统中的第一块磁盘的情况下。BIOS 使用的编号方案与 FreeBSD 不同，而弄清哪个编号对应哪个编号并不容易。

当启动盘不是系统中的第一块磁盘时，FreeBSD 可能需要一些帮助才能找到它。此处有两种常见情况，在这两种情况下，你都需要告诉 FreeBSD 根文件系统在哪里。你需要通过指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号来完成。

第一种情况是：你有两块 IDE 磁盘，各自配置为其 IDE 总线上的主盘，并且希望从第二块磁盘启动 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 磁盘 1，类型为 `ad`，FreeBSD 磁盘号为 2，因此你会这样输入：

```sh
1:ad(2,a)kernel
```

注意，如果主总线上有从盘，则不需要上述做法（而且实际上是错误的）。

第二种情况是从 SCSI 磁盘启动，而系统中有一块或多块 IDE 磁盘。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及那块 SCSI 磁盘，那么 SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘号为 0，因此你会这样输入：

```sh
2:da(0,a)kernel
```

这是告诉 FreeBSD 你想从 BIOS 磁盘 2 启动，即系统中的第一块 SCSI 磁盘。如果你只有一块 IDE 磁盘，则应改用 `1:`。

一旦确定了要使用的正确值，你就可以用标准文本编辑器将命令原样输入到 **/boot.config** 文件中。除非另有指示，FreeBSD 会将此文件的内容作为 `boot:` 提示符的默认响应。

#### 4.2.5. 安装 FreeBSD 后第一次从硬盘启动时，Boot Manager 提示符每次都在引导菜单打印 `F?`，但启动不再继续。

安装 FreeBSD 时，你在分区编辑器中设置的硬盘几何参数不正确。请重新进入分区编辑器，指定硬盘的实际几何参数。你必须使用正确的几何参数从头重新安装 FreeBSD。

如果你完全弄不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小型 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何参数，这通常有效。

以下提示不再推荐，但保留在此供参考：

> 如果你要搭建一台真正专用的 FreeBSD 服务器或工作站，不关心与 DOS、Linux 或其他操作系统的（未来）兼容性，你也可以选择使用整个磁盘（分区编辑器中的 `A'），选择让 FreeBSD 占据从第一个扇区到最后一个扇区的整个非标准选项。这样就不必考虑几何参数问题，但除非你永远只在这块磁盘上运行 FreeBSD，否则会有些限制。

#### 4.2.6. [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是认为它找到了一个设备，这使我的 Intel EtherExpress 卡无法工作。

在第三阶段引导加载程序中设置提示 `hint.mcd.0.disabled="1"` 和 `hint.mcd.1.disabled="1"`，以禁用对 `mcd0` 和 `mcd1` 设备的探测。一般而言，你应该只在核心中保留将要使用的设备处于启用状态。

#### 4.2.7. 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我一直收到设备超时错误。

你的网卡可能使用的 IRQ 与 **/boot/device.hints** 文件中指定的不同。默认情况下，ed 驱动不使用“soft”配置（在 DOS 中用 EZSETUP 输入的值），但如果你在接口的 hints 中指定 `-1`，它将使用软件配置。

可以要么将网卡上的跳线改为硬配置设置（必要时修改内核设置），要么通过设置提示 `hint.ed.0.irq="-1"` 将 IRQ 指定为 `-1`。这将告诉内核使用软件配置。

另一种可能是你的网卡位于 IRQ 9，该中断与 IRQ 2 共享，经常导致问题（特别是当你有一块使用 IRQ 2 的 VGA 卡时！）。如有可能，不应使用 IRQ 2 或 9。

#### 4.2.8. 我在 IBM ThinkPad（tm）笔记本电脑上引导安装软盘，键盘全乱了。

较旧的 IBM 笔记本电脑使用非标准键盘控制器，因此你必须告诉键盘驱动（atkbd0）进入一种在 ThinkPad 上可用的特殊模式。设置提示 `hint.atkbd.0.flags="4"`，应该就能正常工作。

#### 4.2.9. 我的系统找不到我的 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 进行内存映射，并将映射内存量设置为 32K。

#### 4.2.10. 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器没有被检测到。

这是一个已知问题，希望将来能够修复。为了至少能安装系统，请在第三阶段加载器中设置提示 `hw.eisa_slots="12"`。

#### 4.2.11. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，我发现现在系统在进入安装程序之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请设置提示 `hint.npx.0.flags="1"`。

#### 4.2.12. 我有一块据说有问题的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

#### 4.2.13. 在 Compaq Aero 笔记本电脑上，尝试从软盘安装时，我收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，它们不在 Aero 笔记本的 CMOS RAM 中声明软盘驱动器。因此，软盘驱动假定没有配置驱动器。设置提示 `hint.fdc.0.flags="1"`。这会在完全不询问 CMOS 的情况下，向驱动假装第一个软盘驱动器（作为 1.44 MB 驱动器）存在。

#### 4.2.14. 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

使用 EISA 配置工具将 DSA 配置为使用 AHA-1540 仿真。之后 FreeBSD 会将 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，IRQ 为 11，端口为 340。在仿真模式下，系统将使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如监视 RAID 健康状况。

#### 4.2.15. 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接到网络。

我们不明白为什么会这样，IBM 也不明白（我们问过他们）。此卡是贴有 IBM 标签的标准 Intel EtherExpress Pro/100，这类卡通常工作正常。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换用其他以太网适配器。

#### 4.2.16. 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。

Netfinity 3500 的板载以太网存在问题，我们目前尚未查明原因。这可能与该系统的 SMP 特性配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

#### 4.2.17. 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法启动（例如出现 `read error` 消息）。

Mylex 驱动中有一个缺陷，导致它忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
