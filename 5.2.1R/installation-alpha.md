# FreeBSD 5.2.1-RELEASE alpha 安装说明

- 原文链接：[FreeBSD/alpha 5.2.1-RELEASE Installation Instructions](https://www.freebsd.org/releases/5.2.1R/installation-alpha/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

> 本文简要说明如何安装 FreeBSD/alpha 5.2.1-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节介绍安装全新 FreeBSD 发行版的过程。这些说明着重于获取 FreeBSD 5.2.1-RELEASE 发行版以及开始安装过程。FreeBSD 手册中的 [“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html) 章节提供了关于安装程序本身的更深入信息，包括带截图的引导式操作演示。

如果你是从早期版本的 FreeBSD 升级，请参阅 [第 3 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#UPGRADING) 获取升级说明。

### 1.1 开始之前

安装前最重要的一步大概是阅读 FreeBSD 提供的各种说明文档。与本 FreeBSD 发行版相关的文档路线图可在 `README.TXT` 中找到，它通常与本文件位于同一位置；这些文档中的大多数，如发行说明和硬件兼容列表，也可以在安装程序的“文档”菜单中访问。

请注意，如果你有互联网连接，FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这堆文档可能看起来令人生畏，但花在阅读上的时间很可能会被成倍地节省回来。熟悉可用的资源在安装过程中遇到问题时也会有所帮助。

即使最周密的计划有时也会出错，因此如果遇到问题，请参阅 [第 4 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#TROUBLE)，其中包含有价值的故障排除信息。你还应该在安装前阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意特定发行版在此期间报告的任何问题。

> **重要：** 虽然 FreeBSD 尽最大努力防止意外数据丢失，但如果操作失误，这次安装仍*完全可能抹掉你整个磁盘*。除非你先充分备份了重要数据，否则请不要进入最终的 FreeBSD 安装菜单。

### 1.2 硬件要求

适用于 Alpha/AXP 的 FreeBSD 支持 `HARDWARE.TXT` 中描述的平台。

你需要为 FreeBSD/alpha 准备一块专用磁盘。目前无法与其他操作系统共享磁盘。这块磁盘需要连接到 SRM 固件支持的 SCSI 控制器，或者，假定你机器的 SRM 支持从 IDE 磁盘引导，也可以使用 IDE 磁盘。

根文件系统*必须*是磁盘上的第一个分区（分区 *a*），否则无法引导。

你需要适用于你平台的 SRM 控制台固件。在某些情况下，可以在 AlphaBIOS（或 ARC）固件和 SRM 之间切换。在其他情况下，则需要从厂商网站下载新固件。

如果你不熟悉为 FreeBSD 配置硬件，务必阅读 `HARDWARE.TXT` 文件；它包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要创建一组软盘（通常是两张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从互联网创建这些软盘。请注意，在常见的从 CDROM 安装 FreeBSD 的情况下，如果机器支持可引导 CDROM，则本节概述的步骤不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 `floppies/` 目录复制到实际软盘上的，是 `kern.flp` 和 `mfsroot.flp` 镜像（用于 1.44MB 软盘）。取决于你的硬件，你可能还需要制作第三张 `drivers.flp` 镜像以提供必要的设备驱动。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上，获取 *release*`/floppies/kern.flp`、*release*`/floppies/mfsroot.flp` 和 *release*`/floppies/drivers.flp` 文件。

取两张空白、刚格式化过的软盘，将 `kern.flp` 镜像复制到一张，`mfsroot.flp` 复制到另一张。这些镜像*不是* DOS 文件。你不能简单地把它们当作普通文件复制到 DOS 或 UFS 软盘上，而需要在 DOS 下用 `fdimage.exe`（见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或在 UNIX 下用 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令将它们“镜像”复制到软盘。

例如，要从 DOS 创建内核软盘镜像，你会这样做：

```sh
C> fdimage kern.flp a:
```

假设你已将 `fdimage.exe` 和 `kern.flp` 复制到某个目录中。当然，对 `mfsroot.flp` 你也应做同样的操作。

如果你在 UNIX 机器上创建引导软盘，你可能会发现：

```sh
# dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
# dd if=floppies/kern.flp of=/dev/floppy
```

效果不错，这取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。

如果你的 alpha 机器能通过网络引导其软盘镜像，或者你在 x86 机器上有能容纳 2.88MB 镜像的 2.88MB 或 LS-120 软盘，你可能想使用单个（但大一倍）的 `boot.flp` 镜像。它在单张软盘上包含 `kern.flp` 和 `mfsroot.flp` 的内容。制作“El Torito”可引导 CD 镜像时，此文件也应作为引导文件使用。更多信息请参阅 [mkisofs(8)](https://man.freebsd.org/cgi/man.cgi?query=mkisofs&sektion=8&format=html) 命令。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装类型是从 CDROM。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，可以直接从 CDROM 引导 FreeBSD。将 CDROM 放入驱动器并输入以下命令开始安装（如有必要，替换为相应 CDROM 驱动器的名称）：

```sh
>>>boot dka0
```

或者，你也可以从软盘引导安装。应按[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#FLOPPIES)中的说明，用 `floppies/kern.flp` 和 `floppies/mfsroot.flp` 文件制作一套 FreeBSD 引导软盘来开始安装。在 SRM 控制台提示符（*>>>*）下，插入 `kern.flp` 软盘并输入以下命令开始安装：

```sh
>>>boot dva0
```

出现提示时插入 `mfsroot.flp` 软盘，你将进入安装程序的第一个屏幕。

### 1.5 各种安装类型的细节

一旦你以某种方式进入初始安装屏幕，就应该能按照各种菜单提示继续。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读“文档”子菜单中的一些文档，以及第一个菜单上的一般“用法”说明。

> **注意：** 如果你在某个屏幕卡住了，请按 **F1** 键获取与该特定部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“标准”安装模式也是最推荐的，因为它确保你会依次访问所有重要的检查表项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道你想做什么，请使用“快速”或“自定义”安装选项。如果你要升级现有系统，请使用“升级”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质安装的进一步提示。

安装过程完成后，你可以在 SRM 提示符下输入类似以下内容来启动 FreeBSD/alpha：

```sh
>>>boot dkc0
```

这会指示固件引导指定的磁盘。要查找机器中磁盘的 SRM 名称，请使用 *show device* 命令：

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

此示例来自一台 Digital Personal Workstation 433au，显示机器上连接了三块磁盘。第一块是名为 `dka0` 的 CDROM，另外两块是磁盘，分别名为 `dkc0` 和 `dkc100`。

你可以用 *-file* 和 *-flags* 选项指定要加载的内核文件和使用的引导选项，例如：

```sh
>>> boot -file kernel.old -flags s
```

要让 FreeBSD/alpha 自动引导，请使用以下命令：

```sh
>>> set boot_osflags a
>>> set bootdef_dev dkc0
>>> set auto_action BOOT
```

#### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参见[第 1.4 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台有网络连接的机器上的 CDROM 驱动器中的 FreeBSD 发行 CD，也有几种方法可以实现：

- 如果你能够从某台 FreeBSD 机器的 CDROM 驱动器直接 FTP 安装 FreeBSD，那很简单：只需将以下行添加到密码文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装的机器上，进入“选项”菜单，将 Release Name 设为 *any*。然后你可以选择 *FTP* 媒体类型，并在 FTP 站点菜单中选择“URL”后输入 `ftp://machine`。
  > **警告：** 这可能允许本地网络（或互联网）上的任何人对此机器建立“匿名 FTP”连接，这可能并不理想。

- 如果你更想用 NFS 将 CDROM 直接导出到要安装的机器，你需要先在（装有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加条目。下面的示例允许机器 `ziggy.foo.com` 在安装期间直接通过 NFS 挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定该怎么做，那么 NFS 安装可能不是你的最佳选择，除非你愿意研读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并进行适当配置。假设这部分顺利，你在安装目标机器时应能输入：`cdrom-host:/cdrom` 作为 NFS 安装的路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装，无论是由于硬件不受支持，还是只是因为你喜欢用困难的方式做事，都必须先准备一些软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#FLOPPIES)所述制作引导软盘。

其次，请仔细阅读[第 2 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#LAYOUT)，特别注意“发行格式”一节，因为它描述了哪些文件需要放入软盘，哪些可以放心跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，那么这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘常常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式不正确的介质。请自己重新格式化一遍，以确保无误。

如果你是在另一台 FreeBSD 机器上制作软盘，格式化仍然不是坏主意，尽管你不必在每个软盘上放 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0.1440
# disklabel -w -r fd0.1440 floppy3
# newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，你需要把文件复制到上面。发行版文件被分割成大小合适的块，以便 5 个块能放进一张常规的 1.44MB 软盘。处理所有软盘，在每张上尽可能多地装入文件，直到你想要的发行版都以这种方式打包完毕。每个发行版应放在软盘上自己的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要：** `bin.inf` 文件还需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取和拼接发行版时要查找多少个附加片段。将发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集的第一张软盘。`README.TXT` 中也涵盖了这一点。

进入安装的“介质”屏幕后，选择“软盘”，其余部分会有提示。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是被 tar 到磁带上，因此在获取了你感兴趣的发行版的所有文件之后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们放到磁带上，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/rsa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（你可以选择）中留出足够空间，以容纳你所创建磁带的*全部*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储。你应该预计所需临时存储与你写在磁带上的内容一样多。

> **注意：** 进行安装时，磁带必须*先*放入驱动器，然后才能从引导软盘引导。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#FLOPPIES)所述创建引导软盘并继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作好引导软盘后，你可以通过 3 种连接类型之一在网络上加载其余的安装内容：串行端口、并行端口或以太网。

##### 1.5.5.1 串行端口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号能力。如果你需要用调制解调器拨出，或在连接前与链路进行其他对话，则建议改用 PPP 工具。

如果你使用 PPP，请确保手边有你的互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程的早期就需要知道它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，PPP 可能能够直接从 ISP 获取此信息。

你还需要知道如何用你所用的调制解调器品牌的各种“AT 命令”拨出，因为 PPP 拨号器只提供非常简单的终端仿真。

##### 1.5.5.2 并行端口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”风格的并行端口电缆安装。并行端口的数据速率远高于串行线通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并行电缆时，通常不需要使用“真实”的 IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（例如 **10.0.0.1**、**10.0.0.2** 等）。

> **重要：** 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，你还必须在 TCP/IP 设置屏幕的“ifconfig 额外选项”字段中指定 *link0*，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的表格作为 FreeBSD 硬件兼容列表的一部分提供（参见引导软盘上的“文档”菜单或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡之一，还要确保在笔记本电脑开机*之前*就插好它。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡的“热插拔”。

你还需要知道你在网络上的 IP 地址、子网的 *netmask* 值以及你的机器名。你的系统管理员可以告诉你哪些值适合你的特定网络设置。如果你打算通过名称而不是 IP 地址引用其他主机，你还需要一个名称服务器，可能还需要一个网关地址（如果你使用 PPP，那就是你提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理（见下文）用 FTP 安装，还需要代理的地址。

如果你不知道这些问题的答案，那么你真的应该*先*与系统管理员谈谈，再尝试此类安装。在活动网络上使用随机选择的 IP 地址或子网掩码几乎注定行不通，而且很可能会招来系统管理员的一顿说教。

一旦你建立了某种网络连接，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将你想要的 FreeBSD 发行版文件复制到某台服务器上，然后在选择 NFS 介质时指向它即可。

如果此服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在“选项”菜单中设置此项，然后才能继续安装。

如果你有一块质量不佳、传输速率非常慢的以太网卡，你可能还想切换相应的“选项”标志。

要让 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行版目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 *-alldirs* 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到*权限被拒绝*的消息，那么很可能是因为你没有正确启用此项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何含有相当新的 FreeBSD 版本的镜像站点进行。安装期间，FTP 站点菜单中提供了几乎适用于世界任何地点的合理选择的完整菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者你在正确配置名称服务器时遇到困难，你也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容即可工作：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/alpha/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，即由服务器向客户端发起连接。它无法穿过大多数防火墙，但通常对不支持被动模式的旧 FTP 服务器效果最好。如果你的连接在被动模式下挂起，请尝试这一种。
- FTP Passive（被动）：此选项设置 FTP 的“被动”模式，避免服务器向客户端发起连接。对于需要穿过不允许在随机端口上建立入站连接的防火墙的用户，这个选项最合适。
- 通过 HTTP 代理的 FTP：此选项让 FreeBSD 使用 HTTP 连接到代理，以完成所有 FTP 操作。代理会转换请求并将其发送给 FTP 服务器。这样用户可以穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在罕见的情况下，即你的 FTP 代理不经过 HTTP，你可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，*port* 是代理 FTP 服务器的端口号。

#### 1.5.6 串行控制台用户提示

如果你只想用串行端口（例如你没有或不打算使用 VGA 卡）在机器上安装 FreeBSD，请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端仿真程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
1. 拔下键盘（没错，就是这样！），然后在键盘拔下的状态下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。
1. 如果串行控制台上没有任何输出，请重新插上键盘并等待几声蜂鸣。如果你是从 CDROM 引导，听到蜂鸣后立即跳到[第 5 步](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#HITSPACE)。
1. 对于软盘引导，第一声蜂鸣表示要取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，然后按 **Enter** 键并等待下一声蜂鸣。
1. 按下空格键，然后输入

  ```sh
  boot -h
  ```

  现在你肯定应该能在串行端口上看到一切。如果仍不行，请检查你的串行线缆以及终端仿真程序或实际终端设备的设置。它应设置为 9600 波特率、8 位、无奇偶校验。

### 1.6 Alpha/AXP 架构用户问答

**1.6.1. [我可以从 ARC 或 Alpha BIOS 控制台引导吗？](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#Q1.6.1.)**

**1.6.2. [救命！我没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#Q1.6.2.)**

**1.6.3. [我可以挂载 Compaq Tru64 或 VMS 扩展分区吗？](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#Q1.6.3.)**

**1.6.4. [对 Compaq Tru64（OSF/1）二进制程序的支持如何？](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#Q1.6.4.)**

**1.6.5. [对 Linux 二进制程序的支持如何？](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#Q1.6.5.)**

**1.6.6. [对 NT Alpha 二进制程序的支持如何？](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#Q1.6.6.)**

**1.6.1.** 我可以从 ARC 或 Alpha BIOS 控制台引导吗？

不可以。与 Compaq Tru64 和 VMS 一样，FreeBSD 只能从 SRM 控制台引导。

**1.6.2.** 救命！我没空间了！我需要先删除所有东西吗？

很遗憾，是的。

**1.6.3.** 我可以挂载我的 Compaq Tru64 或 VMS 扩展分区吗？

不可以，目前不行。

**1.6.4.** 对 Compaq Tru64（OSF/1）二进制文件的支持如何？

FreeBSD 可以使用 [`emulators/osf1_base`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/osf1_base/pkg-descr) Port/软件包很好地运行 Tru64 应用程序。

**1.6.5.** 对 Linux 二进制文件的支持如何？

FreeBSD 在 [`emulators/linux_base`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base/pkg-descr) Port/软件包的帮助下可以运行 AlphaLinux 二进制文件。

**1.6.6.** 对 NT Alpha 二进制文件的支持如何？

FreeBSD 无法原生运行 NT 应用程序，尽管它可以挂载 NT 分区。

## 2 发行版格式

典型的 FreeBSD 发行版目录大致如下（具体细节可能因版本、架构和其他因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

如果你想从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（制作方法请参见[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#FLOPPIES)），引导它们并按提示操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，你还应通读本文件（安装说明）的全部内容。

如果你在尝试其他类型的安装，或者只是好奇发行版是如何组织的，下面会更详细地描述其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时存在于 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是可以由几乎所有 Web 浏览器阅读的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
1. `docbook.css` 是层叠样式表（CSS）文件，某些 Web 浏览器用它来格式化 HTML 文档。
1. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被切分成较小的文件，以便（在必要时）轻松装入软盘。
1. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件形式分发——它们可以在发行时或之后通过运行各自的 `install.sh` 脚本安装。
1. `floppies/` 子目录包含软盘安装镜像；使用它们的更多信息可在[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-alpha.html#FLOPPIES)中找到。
1. `packages` 和 `ports` 目录包含 FreeBSD 的软件包和 Ports。软件包可以通过运行以下命令从 packages 目录安装：

  ```sh
  #/stand/sysinstall configPackages
  ```

  也可以通过将 `packages`/ 中的单个文件名传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。
  Ports 集合可以像任何其他发行版一样安装，解包后需要约 100MB。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取，如果你安装了 `doc` 发行版，也可从本地的 **/usr/share/doc/handbook** 获取。

典型的发行版目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，以备怀疑数据损坏时使用，仅供参考。它不被实际安装过程使用，也不需要与其余发行版文件一起复制。`info.a*` 文件是分割的 gzip 压缩 tar 文件，其内容可以通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，它们会由安装过程自动拼接并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行版时要查找多少个片段。将发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行版文件的 MD5 签名，之后可以与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，对照文件的任何可能修改来验证安装权限和校验和。与 `base` 发行版一起使用时，这是检测系统上特洛伊木马攻击的绝佳方式。

最后，`install.sh` 文件供那些想在安装之后安装发行版的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行版，你可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从旧版 FreeBSD 进行二进制升级的过程。

> **警告：** 虽然 FreeBSD 升级过程尽最大努力防止意外数据丢失，但这次安装仍完全可能*抹掉你整个磁盘*！除非你已充分备份所有重要数据文件，否则请不要接受最终的确认请求。

> **重要：** 这些说明假定你使用打算升级到的 FreeBSD 版本所附带的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本。使用不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本几乎注定会出问题，并且已知会使系统陷入不可用状态。这方面最常见的错误是使用现有安装中的旧 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 副本升级到较新的 FreeBSD 版本。这*不*推荐。

> **警告：** 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 5.2.1-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们可能造成干扰，但二进制升级不会将其删除。一个显著的例子是，旧的 `/usr/include/g++` 目录会导致 C++ 程序编译不正确（或根本无法编译）。
>
> 这些升级说明供从相对较新的 FreeBSD 5-CURRENT 快照升级的用户使用。

### 3.1 引言

升级过程将用户选择的发行版替换为对应新 FreeBSD 版本的发行版。它保留标准系统配置数据以及用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整研读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过在先前版本之上解压新版本的组件来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本来保存：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

与新版本对应的这些文件版本会被移动到 **/etc/upgrade/**。系统管理员可以研读这些新版本并按要求合并组件。请注意，其中许多文件相互依赖，最好的合并过程是将当前文件中所有站点特定的数据复制到新文件中。

在升级过程中，管理员会被提示选择一个位置，用于保存 **/etc/** 中的所有文件。如果对其他文件做了本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详细介绍升级过程。特别注意与普通安装有实质差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。虽然升级过程尽最大努力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时会列出指定磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称和对应的挂载点。应在此处输入这些挂载点。*不要*为任何文件系统设置“newfs 标志”，因为这将导致数据丢失。

#### 3.2.3 选择发行版

选择发行版时，没有必须选择哪些的限制。一般规则是：更新时应选择 `base` 发行版，如果已安装手册页则应选择 `man` 发行版。如果管理员希望增加附加功能，也可以选择最初安装之外的发行版。

#### 3.2.4 安装之后

安装过程完成后，管理员会被提示检查新的配置文件。此时应进行检查，确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

有兴趣采用更灵活、更精细的升级方法的人，应查看 FreeBSD 手册中的[最新技术与前沿](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有优势。这大致与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程相同。

**/usr/src/UPDATING** 包含有关从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有 FreeBSD 安装

FreeBSD 在引导软盘的主菜单中提供了“Fixit”选项。要使用它，你还需要一张以与引导软盘相同方式生成的 `fixit.flp` 镜像软盘，或“live filesystem”CDROM；通常是多碟 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中有各种命令可用（在 **/stand** 和 **/mnt2/stand** 目录中），用于检查、修复和检视文件系统及其内容。使用 fixit 选项*确实*需要一些 UNIX 管理经验。

### 4.2 Alpha/AXP 架构用户的常见安装问题

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
