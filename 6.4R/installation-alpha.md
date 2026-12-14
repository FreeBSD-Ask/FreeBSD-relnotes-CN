# FreeBSD 6.4-RELEASE alpha 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

## 摘要

本文简要说明如何安装 FreeBSD/alpha 6.4-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节介绍安装全新 FreeBSD 发行版的过程。这些说明着重于获取 FreeBSD 6.4-RELEASE 发行版以及开始安装过程。[《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)章节提供了关于安装程序本身的更深入信息，包括带截图的引导式演练。

如果你是从早期版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#UPGRADING)获取升级说明。

### 1.1 准备工作

最重要的预安装步骤大概是阅读 FreeBSD 提供的各种说明文档。关于本次 FreeBSD 发行版的文档路线图可在 `README.TXT` 中找到，该文件通常与本文档位于同一位置；大多数文档（如发行说明和硬件兼容列表）也可在安装程序的文档菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。

这套文档看起来可能令人生畏，但花时间阅读它们所节省的时间很可能数倍于此。熟悉可用的资源在安装过程中遇到问题时也会有所帮助。

最周密的计划有时也会出错，因此如果遇到问题，请参阅[第 4 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#TROUBLE)，其中包含有价值的故障排除信息。你还应在安装前阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意特定发行版在此期间报告的任何问题。

> **重要**
>
> 尽管 FreeBSD 尽力防止数据意外丢失，但如果操作失误，使用此安装程序仍然极有可能**清除整个磁盘**。除非你已充分备份所有重要数据，否则请不要进入最终的 FreeBSD 安装菜单。

### 1.2 硬件要求

FreeBSD/alpha 支持 `HARDWARE.TXT` 中描述的平台。

你需要为 FreeBSD/alpha 准备一块专用磁盘。目前无法与其他操作系统共享一块磁盘。此磁盘需要连接到 SRM 固件支持的 SCSI 控制器，或者，如果机器的 SRM 支持从 IDE 磁盘启动，则也可以使用 IDE 磁盘。

根文件系统**必须**是磁盘上的第一个分区（分区 `a`），才能可引导。

你需要平台的 SRM 控制台固件。在某些情况下，可以在 AlphaBIOS（或 ARC）固件和 SRM 之间切换。在其他情况下，则需要从厂商网站下载新固件。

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

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，可以直接从 CDROM 引导 FreeBSD。将 CDROM 放入驱动器，然后输入以下命令开始安装（必要时替换为相应 CDROM 驱动器的名称）：

```sh
>>>boot dka0
```

或者，你也可以从软盘引导安装。你应该按照[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#FLOPPIES)中的说明，从 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件构建一组 FreeBSD 启动软盘来开始安装。在 SRM 控制台提示符（`>>>`）下，只需插入 `boot.flp` 软盘并输入以下命令开始安装：

```sh
>>>boot dva0
```

在提示时插入其他软盘，最终你会进入安装程序的第一个屏幕。

### 1.5 各种安装类型的详细说明

一旦你以某种方式进入初始安装屏幕，应该就能按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议阅读“文档”子菜单中的一些文档，以及第一个菜单上的通用“Usage”说明。

> **注意**
>
> 如果在某个屏幕卡住，按 **F1** 键可获取与该特定部分相关的在线文档。

如果你从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式也是最推荐的，因为它确保你会依次处理所有重要的检查清单项。如果你对 FreeBSD 安装过程非常熟悉，并且**确切**知道要做什么，可使用“Express”或“Custom”安装选项。如果要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下文列出了从每种介质安装的进一步提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，想使用另一台你有网络连接的机器上的 CDROM 驱动器中的 FreeBSD 发行版 CD，也有几种可行方式：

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

首先，按照[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#FLOPPIES)的说明制作启动软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#LAYOUT)，并特别注意“发行版格式”部分，因为它描述了哪些文件需要放到软盘上，哪些可以安全跳过。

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

现在按照[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#FLOPPIES)的说明创建启动软盘，然后继续安装。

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
ftp://216.66.64.162/pub/FreeBSD/releases/alpha/4.2-RELEASE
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
3. 如果串口控制台上没有任何输出，请重新插上键盘。如果从 CDROM 启动，听到蜂鸣声后即进入[第 5 步](https://www.freebsd.org/releases/6.4R/installation-alpha.html#HITSPACE)。
4. 如果从软盘启动，当磁盘访问停止时，插入第一张 `kernX.flp` 软盘并按 **Enter**。当此磁盘的访问完成后，插入下一张 `kernX.flp` 软盘并按 **Enter**，重复直到所有 `kernX.flp` 软盘都已插入。当磁盘活动结束后，重新插入 `boot.flp` 软盘并按 **Enter**。
5. 听到蜂鸣声后，按数字键 **6**，然后输入

```sh
boot -h
```

此时你肯定应该能在串口上看到所有内容。如果仍然不行，请检查串口电缆以及终端仿真程序或实际终端设备的设置。它应设置为 9600 波特、8 位、无奇偶校验。

安装过程完成后，你可以在 SRM 提示符下输入类似以下命令来启动 FreeBSD/alpha：

```sh
>>>boot dkc0
```

这会指示固件引导指定的磁盘。要查找机器中磁盘的 SRM 名称，请使用 `show device` 命令：

```sh
>>>show device
dka0.0.0.4.0               DKA0           TOSHIBA CD-ROM XM-57  3476
dkc0.0.0.1009.0            DKC0                       RZ1BB-BS  0658
dkc100.1.0.1009.0          DKC100             SEAGATE ST34501W  0015
dva0.0.0.0.1               DVA0
ewa0.0.0.3.0               EWA0              00-00-F8-75-6D-01
pkc0.7.0.1009.0            PKC0                  SCSI Bus ID 7  5.27
pqa0.0.0.4.0               PQA0                       PCI EIDE
pqb0.0.1.4.0               PQB0                       PCI EIDE
```

此示例来自一台 Digital Personal Workstation 433au，显示了连接到该机器的三块磁盘。第一块是名为 `dka0` 的 CDROM，另外两块分别是名为 `dkc0` 和 `dkc100` 的磁盘。

你可以使用 `-file` 和 `-flags` 选项指定要加载的核心文件以及要使用的引导选项，例如：

```sh
>>>boot -file kernel.old -flags s
```

要让 FreeBSD/alpha 自动引导，请使用以下命令：

```sh
>>>set boot_osflags a
>>>set bootdef_dev dkc0
>>>set auto_action BOOT
```

### 1.6 Alpha/AXP 架构用户的问答部分

#### 1.6.1. 我可以从 ARC 或 Alpha BIOS 控制台引导吗？

不可以。FreeBSD 与 Compaq Tru64 和 VMS 一样，只能从 SRM 控制台引导。

#### 1.6.2. 救命！我没有空间了！需要先删除所有内容吗？

很遗憾，是的。

#### 1.6.3. 我可以挂载我的 Compaq Tru64 或 VMS 扩展分区吗？

目前不可以。

#### 1.6.4. 对 Compaq Tru64（OSF/1）二进制程序的支持如何？

FreeBSD 可以通过 [emulators/osf1_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/osf1_base/pkg-descr) Port/软件包很好地运行 Tru64 应用程序。

#### 1.6.5. 对 Linux 二进制程序的支持如何？

FreeBSD 可以借助 [emulators/linux_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base/pkg-descr) Port/软件包运行 AlphaLinux 二进制程序。

#### 1.6.6. 对 NT Alpha 二进制程序的支持如何？

FreeBSD 无法原生运行 NT 应用程序，不过它可以挂载 NT 分区。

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

这些相同的文件也包含在多盘套件的第一张 CDROM 中，但它们在光盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行版文件外还包含一个“live 文件系统”。live 文件系统在修复或排查现有 FreeBSD 安装的问题时很有用（使用方法见[第 4 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#TROUBLE)）。

**floppies** 目录对无法从 CDROM 介质引导（但能通过其他方式读取 CDROM）的用户特别有用。从 **floppies** 目录很容易生成一组 1.44MB 的启动软盘（操作方法见[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#FLOPPIES)），并用它们从 CDROM、FTP 或 NFS 开始安装。安装过程中所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，你也应该阅读本文档（安装说明）的全部内容。

如果你想进行其他类型的安装，或者只是好奇发行版如何组织，下面更详细地介绍其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时以 `INSTALL.TXT` 和 `INSTALL.HTM` 提供），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是某些 Web 浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被拆分为较小的文件，以便（在必要时）轻松打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行集，以单个 gzip 压缩的 tar 文件分发——可以在发行时安装，也可以在之后运行其 `install.sh` 脚本安装。
5. **floppies/** 子目录包含软盘安装镜像；使用它们的更多信息见[第 1.3 节](https://www.freebsd.org/releases/6.4R/installation-alpha.html#FLOPPIES)。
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

### 4.2 Alpha/AXP 架构用户的常见安装问题

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
