# FreeBSD 4.8-RELEASE alpha 安装说明

**FreeBSD 项目**
版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目
本文简要说明如何安装 FreeBSD/alpha 4.8-RELEASE，特别侧重于获取 FreeBSD 发行版。还给出了一些关于故障排查和常见问题的说明。

## 1 安装 FreeBSD

本节介绍安装新 FreeBSD 发行版的过程。这些说明特别侧重于获取 FreeBSD 4.8-RELEASE 发行版并开始安装过程。FreeBSD 手册的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了关于安装程序本身的更深入信息，包括带截图的引导式演练。
如果你要从以前版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#UPGRADING)了解升级说明。

### 1.1 入门

安装前最重要的一步，大概就是阅读 FreeBSD 随附的各种说明文件。关于此 FreeBSD 发行版的文件导览可以在 `README.TXT` 中找到，它通常与本文件位于同一位置；其中大多数文档（如发行说明和硬件兼容性列表）也可以在安装程序的 Documentation 菜单中访问。
注意，如果你有互联网连接，也可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。
这堆文档可能看起来令人生畏，但花在阅读上的时间很可能会成倍地节省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会很有帮助。
再周密的计划有时也会出岔子，所以如果遇到麻烦，请看看[第 4 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#TROUBLE)，其中包含有价值的故障排查信息。安装前你还应阅读更新过的 `ERRATA.TXT`，它会提醒你针对此发行版在此期间报告的任何问题。
> **重要：** 虽然 FreeBSD 尽力防止意外丢失数据，但如果操作失误，这次安装仍很可能抹掉你整个磁盘。除非你先充分备份了重要数据，否则请不要进入最后的 FreeBSD 安装菜单。
>
### 1.2 硬件需求

用于 Alpha/AXP 的 FreeBSD 支持 `HARDWARE.TXT` 中描述的平台。
FreeBSD/alpha 需要一块专用磁盘。目前无法与其他操作系统共享磁盘。这块磁盘需要连接到 SRM 固件支持的 SCSI 控制器，或者，假设你机器中的 SRM 支持从 IDE 磁盘启动，也可以使用 IDE 磁盘。
为了能够启动，你的根文件系统*必须*是磁盘上的第一个分区（分区 `a`）。
你需要适用于你平台的 SRM 控制台固件。在某些情况下，可以在 AlphaBIOS（或 ARC）固件与 SRM 之间切换。在其他情况下，则需要从厂商网站下载新固件。
如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；它包含关于 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘映像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常是两张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从互联网制作这些软盘。注意，在常见的从 CDROM 安装 FreeBSD 的情况下，如果机器支持可启动 CDROM，则本节所述的步骤并不需要，可以跳过。
对于普通的 CDROM 或网络安装，你只需从 `floppies/` 目录把 `kern.flp` 和 `mfsroot.flp` 映像复制到实际软盘上（适用于 1.44MB 软盘）。
通过网络获取这些映像很简单。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分列出的众多镜像站点之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上获取 `release/floppies/kern.flp` 和 `release/floppies/mfsroot.flp` 文件。
准备两张空白且刚格式化好的软盘，把 `kern.flp` 映像复制到一张，`mfsroot.flp` 复制到另一张。这些映像*不是* DOS 文件。你不能像普通文件那样简单地把它们复制到 DOS 或 UFS 软盘，而需要在 DOS 下用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或在 UNIX 下用 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令对软盘进行“映像”复制。
例如，要在 DOS 下创建内核软盘映像，可以这样做：

```sh
    C> fdimage kern.flp a:
```

前提是你已经把 `fdimage.exe` 和 `kern.flp` 复制到某个目录中。当然，`mfsroot.flp` 也照此办理。
如果你是在 UNIX 机器上制作启动软盘，可能会发现：

```sh
    # dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
    # dd if=floppies/kern.flp of=/dev/floppy
```

都可以正常工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。
如果你所在的 alpha 机器可以通过网络启动其软盘映像，或者你在 x86 机器上有能容纳 2.88MB 映像的 2.88MB 或 LS-120 软驱，可能想使用单个（但大了一倍）的 `boot.flp` 映像。它在单张软盘上包含了 `kern.flp` 和 `mfsroot.flp` 的内容。制作“El Torito”可启动 CD 映像时也应将此文件用作启动文件。更多信息请参见 [mkisofs(8)](https://man.freebsd.org/cgi/man.cgi?query=mkisofs&sektion=8&format=html) 命令。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，可以直接从 CDROM 启动 FreeBSD。把 CDROM 放入驱动器，输入以下命令开始安装（如有必要，替换为相应 CDROM 驱动器的名称）：

```sh
    >>>boot dka0
```

或者，你可以从软盘启动安装。你应使用[第 1.3 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#FLOPPIES)中的说明，从 `floppies/kern.flp` 和 `floppies/mfsroot.flp` 文件制作一组 FreeBSD 启动软盘来开始安装。在 SRM 控制台提示符（`>>>`）下，只需插入 `kern.flp` 软盘并输入以下命令开始安装：

```sh
    >>>boot dva0
```

在提示时插入 `mfsroot.flp` 软盘，你最终会到达安装程序的第一个屏幕。

### 1.5 各种安装类型的详细说明

当你以某种方式进入初始安装屏幕后，应该可以按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读 Documentation 子菜单中的一些文档，以及第一个菜单上的一般“用法”说明。
> **注意：** 如果卡在某个屏幕上，按 F1 键可查看与该特定部分相关的在线文档。
如果你以前从未安装过 FreeBSD，或即使安装过，“标准”安装模式也是最推荐的，因为它会确保你走遍沿途所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道自己想做什么，请使用“Express”或“Custom”安装选项。如果你要升级现有系统，请使用“Upgrade”选项。
安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质安装的更多提示。
安装过程结束后，你可以在 SRM 提示符下输入类似下面的命令来启动 FreeBSD/alpha：

```sh
    >>>boot dkc0
```

这会指示固件启动指定的磁盘。要查找机器中磁盘的 SRM 名称，请使用 `show device` 命令：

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

此示例来自一台 Digital Personal Workstation 433au，显示了连接到该机器的三块磁盘。第一块是名为 `dka0` 的 CDROM，另外两块是磁盘，分别名为 `dkc0` 和 `dkc100`。
你可以用 `-file` 和 `-flags` 选项指定要加载的内核文件以及要使用的启动选项，例如：

```sh
    >>> boot -file kernel.old -flags s
```

要让 FreeBSD/alpha 自动启动，请使用以下命令：

```sh
    >>> set boot_osflags a
    >>> set bootdef_dev dkc0
    >>> set auto_action BOOT
```

#### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参见[第 1.4 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台有网络连接的系统的 CDROM 驱动器中的 FreeBSD 发行光盘，也有几种办法：

- 如果你能从某台 FreeBSD 机器的 CDROM 驱动器直接 FTP 安装 FreeBSD，那就很简单：只需把以下行加入口令文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```sh
      ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入 Options 菜单并把 Release Name 设为 `any`。然后你可以在 ftp 站点菜单中选择“URL”后，选择介质类型 `FTP` 并输入 `ftp://machine`。
  > **警告：** 这可能允许本地网络（或互联网）上的任何人对此机器建立“匿名 FTP”连接，这可能不是你想要的。
- 如果你更想用 NFS 把 CDROM 直接导出给要安装的机器，需要先在（装有 CDROM 驱动器的机器上的）`/etc/exports` 文件中添加一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：

  ```sh
      /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器。如果你不确定该怎么做，那么 NFS 安装可能不是你最佳的选择，除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并做相应配置。假设这部分顺利进行，在安装目标机器时，你应该能够输入 `cdrom-host:/cdrom` 作为 NFS 安装的路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装，无论是由于硬件不受支持，还是只是因为喜欢硬来的方式，都必须先准备一些软盘。
首先，按[第 1.3 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#FLOPPIES)所述制作启动软盘。
其次，请仔细阅读[第 2 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#LAYOUT)，特别关注“发行格式”一节，因为它说明了你需要把哪些文件放在软盘上，哪些可以放心跳过。
接下来，至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，那么这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。
> **重要：** 软盘常常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式化不当的介质。请自己重新格式化一遍，以确保无误。
如果你从另一台 FreeBSD 机器制作软盘，格式化仍不失为好主意，尽管不必在每张软盘上放 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上建立 UFS 文件系统，如下面的命令序列所示：

```sh
    # fdformat -f 1440 fd0.1440
    # disklabel -w -r fd0.1440 floppy3
    # newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

把软盘格式化为 DOS 或 UFS 之后，需要把文件复制上去。发行文件被分成大小合适的块，5 个块正好能装进一张常规 1.44MB 软盘。请遍历所有软盘，每张尽可能多地装入文件，直到把所有想要的发行版都按这种方式打包完毕。每个发行版应放在软盘上自己的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……
> **重要：** bin.inf 文件还必须放在 bin 集合的第一张软盘上，因为安装程序会读取它，以确定在获取并拼接发行版时要查找多少个额外分片。把发行版放到软盘上时，distname.inf 文件必须占据每个发行版集合的第一张软盘。`README.TXT` 中也提到了这一点。
进入安装的 Media 屏幕后，选择“Floppy”，其余步骤会有提示。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件是直接 tar 到磁带上的，因此在获取了感兴趣发行版的所有文件后，只需用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 把它们写入磁带，命令大致如下：

```sh
    # cd /where/you/have/your/dists
    # tar cvf /dev/rsa0 dist1 .. dist2
```

进行安装时，还要确保在某个临时目录（会让你选择）中留出足够空间，以容纳所创建磁带的*完整*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储。你应预计所需的临时存储与你写在磁带上的内容一样多。
> **注意：** 进行安装时，磁带必须在从启动软盘启动之前就放入驱动器。否则安装程序的“探测”可能找不到它。
现在按[第 1.3 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#FLOPPIES)所述制作一张启动软盘，然后继续安装。

#### 1.5.5 通过 FTP 或 NFS 从网络安装

按第一节所述制作好启动软盘后，你可以通过 3 种连接类型之一从网络加载其余安装内容：串行端口、并行端口或以太网。

##### 1.5.5.1 串行端口

SLIP 支持相当简陋，主要限于硬连线链路，例如两台计算机之间的串行线缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号能力。如果你需要用调制解调器拨出，或在连接前与链路进行交互，那么我建议改用 PPP 工具。
如果你使用 PPP，请准备好你的互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程早期就会用到。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，它也许能直接从 ISP 那里获得这些信息。
你还需要知道如何使用针对你所用调制解调器品牌的“AT 命令”拨出，因为 PPP 拨号器只提供了一个非常简单的终端仿真器。

##### 1.5.5.2 并行端口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并行端口线缆安装。并行端口的数据速率远高于串行线通常能达到的速度（最高 50k/秒），因此安装更快。以这种方式使用点对点并行线缆时，通常不需要使用“真正的” IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。
> **重要：** 如果你使用 Linux 机器而非 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置屏幕的“ifconfig 额外选项”字段中指定 link0，以兼容 Linux 略有不同的 PLIP 协议。
>
##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持卡的表格作为 FreeBSD 硬件说明的一部分提供（参见启动软盘上 Documentation 菜单或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡之一，也请务必在笔记本开机*之前*将其插好。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡“热插拔”。
你还需要知道你在网络上的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的特定网络设置。如果你打算用名称而非 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，就是提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理用 FTP 安装（见下文），还需要代理的地址。
如果你不知道这些问题的答案，那么在尝试这种安装方式*之前*，你真的应该先咨询系统管理员。在活跃网络上随意选择 IP 地址或子网掩码几乎注定无法工作，而且很可能招来这位系统管理员的一顿训斥。
一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需把想要的 FreeBSD 发行文件复制到某台服务器上，然后在 NFS 介质选择中指向它。
如果此服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要先在 Options 菜单中设置此选项，安装才能继续。
如果你有一块质量不佳、传输速率很慢的以太网卡，可能还需要切换相应的 Options 标志。
要让 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。
在 FreeBSD 的 `/etc/exports` 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到 `Permission Denied` 消息，很可能是因为你没有正确启用此项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中提供了几乎适用于世界任何地方的合理选项的完整菜单。
如果你要从该菜单未列出的其他 FTP 站点安装，或在正确配置名称服务器时遇到问题，也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器时，如下内容可以工作：

```sh
    ftp://216.66.64.162/pub/FreeBSD/releases/alpha/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这无法穿过大多数防火墙，但在不支持被动模式的较旧 FTP 服务器上往往效果最好。如果你的连接在被动模式下挂起，可以试试这个。
- FTP Passive：这会设置 FTP 的“被动”模式，防止服务器向客户端发起连接。对于要通过不允许在随机端口地址上建立入站连接的防火墙的用户，此选项最合适。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 对所有 FTP 操作使用 HTTP 连接到代理。代理会转换请求并将其发送到 FTP 服务器。这允许用户穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除了 FTP 服务器之外，你还必须指定代理的主机名。
  在少数情况下，如果你的 FTP 代理不经过 HTTP，可以把 URL 指定为类似：

  ```sh
      ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串行控制台用户提示

如果你想只通过串行端口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 把某种兼容 ANSI（vt100）的终端或终端仿真程序连接到正在安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔掉键盘（没错，就是这样！），然后在不插键盘的情况下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 启动。
3. If you don't get any output on your serial console, plug the keyboard in again and wait for some beeps. If you are booting from the CDROM, proceed to [step 5](https://www.freebsd.org/releases/4.8R/installation-alpha.html#HITSPACE) as soon as you hear the beep.
4. 对于软盘启动，第一声蜂鸣表示取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，之后应按 **Enter** 并等待另一声蜂鸣。
5. 按空格键，然后输入

  ```sh
      boot -h
  ```

现在你肯定应该能在串行端口上看到所有内容。如果仍不行，请检查串行线缆以及终端仿真程序或实际终端设备的设置。应设置为 9600 波特、8 位、无奇偶校验。

### 1.6 Alpha/AXP 架构用户问答

**1.6.1.** 我可以从 ARC 或 Alpha BIOS 控制台启动吗？

不可以。与 Compaq Tru64 和 VMS 一样，FreeBSD 只能从 SRM 控制台启动。
**1.6.2.** 救命！没有空间了！我需要先删除所有东西吗？

很遗憾，是的。
**1.6.3.** 我可以挂载 Compaq Tru64 或 VMS 扩展分区吗？

目前不行。
**1.6.4.** 支持 Compaq Tru64（OSF/1）二进制程序吗？

借助 [emulators/osf1_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/osf1_base/pkg-descr) Port/软件包，FreeBSD 可以很好地运行 Tru64 应用程序。
**1.6.5.** 支持 Linux 二进制程序吗？

在 [emulators/linux_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base/pkg-descr) Port/软件包的帮助下，FreeBSD 可以运行 AlphaLinux 二进制程序。
**1.6.6.** 支持 NT Alpha 二进制程序吗？

FreeBSD 无法原生运行 NT 应用程序，但它可以挂载 NT 分区。

## 2 发行格式

典型的 FreeBSD 发行目录大致如下：

```sh
    ERRATA.HTM      README.TXT      compat1x        dict            kernel
    ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
    HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
    HARDWARE.TXT    bin             compat22        filename.txt    ports
    INSTALL.HTM     boot            compat3x        floppies        proflibs
    INSTALL.TXT     catpages        compat4x        games           src
    README.HTM      cdrom.inf       crypto          info            tools
```

如果你想从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 启动软盘（操作方法见[第 1.3 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#FLOPPIES)），启动它们并按说明操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，也不妨通读整个本文档（安装说明）。
如果你在做其他类型的安装，或只是好奇发行版是如何组织的，下面会更详细地说明其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎所有 Web 浏览器都能阅读的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是级联样式表（CSS）文件，被某些 Web 浏览器用于格式化 HTML 文档。
3. `bin`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被分割成较小的文件以便（必要时）打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含用于兼容旧发行版的发行套件，以单个 gzip 压缩的 tar 文件分发——可以在发行时或之后运行其 `install.sh` 脚本进行安装。
5. The `floppies/` subdirectory contains the floppy installation images; further information on using them can be found in [Section 1.3](https://www.freebsd.org/releases/4.8R/installation-alpha.html#FLOPPIES).
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可通过运行以下命令从 packages 目录安装软件包：

  ```sh
      #/stand/sysinstall configPackages
  ```

也可以通过把 `packages/` 中的各个文件名传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。
Ports 集合可以像其他任何发行套件一样安装，解包后约需 100MB 空间。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取，或在你安装了 `doc` 发行套件的情况下从本地的 **/usr/share/doc/handbook** 获取。
7. 最后，`tools` 目录包含各种用于探测磁盘几何结构、安装引导管理器等的 DOS 工具。它完全是可选的，只是为了方便用户而提供。
典型的发行目录（例如 `info` 发行套件）内部如下所示：

```sh
    CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
    info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，以便在怀疑数据损坏时使用，仅供参考。实际安装不会使用它，也不需要随其余发行文件一起复制。`info.a*` 文件是分割的 gzip 压缩 tar 文件，可通过以下方式查看其内容：

```sh
    # cat info.a* | tar tvzf -
```

安装期间，安装程序会自动拼接并解压它们。
`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取并拼接发行版时要查找多少个分片。把发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集合的第一张软盘！
`info.mtree` 是另一个非必需文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，之后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序配合使用，以校验安装权限和校验和，检查文件是否被改动。用于 `bin` 发行版时，这可以极好地检测针对系统的特洛伊木马攻击。
最后，`install.sh` 文件供那些想在安装时间之后安装发行套件的人使用。例如，要在系统安装完成后从 CDROM 安装 info 发行套件，可以这样做：

```sh
    # cd /cdrom/info
    # sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从旧版 FreeBSD 进行二进制升级的过程。
> **警告：** 虽然 FreeBSD 升级过程尽力防止意外丢失数据，但这次安装仍很可能抹掉你整个磁盘！除非你已充分备份重要数据文件，否则请不要确认最后的确认请求。
> **重要：** 这些说明假定你使用的是与要升级到的 FreeBSD 版本配套的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎必然会导致问题，并且已知会让系统陷入不可用状态。这方面最常见的错误，是使用现有安装中的旧 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 副本去升级到更新的 FreeBSD 版本。不建议这样做。
>
### 3.1 引言

升级过程会把用户选择的发行套件替换为新 FreeBSD 发行版对应的版本。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。
建议考虑升级的管理员在开始升级前通读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过把新版本的组件解压覆盖到旧版本之上来完成的。属于旧发行版的文件不会被删除。
系统配置通过保留并恢复以下文件的旧版本来保存：
`Xaccel.ini`, `XF86Config`, `adduser.conf`, `aliases`, `aliases.db`, `amd.map`, `crontab`, `csh.cshrc`, `csh.login`, `csh.logout`, `cvsupfile`, `dhclient.conf`, `disktab`, `dm.conf`, `dumpdates`, `exports`, `fbtab`, `fstab`, `ftpusers`, `gettytab`, `gnats`, `group`, `hosts`, `host.conf`, `hosts.allow`, `hosts.equiv`, `hosts.lpd`, `inetd.conf`, `kerberosIV`, `localtime`, `login.access`, `login.conf`, `mail`, `mail.rc`, `make.conf`, `manpath.config`, `master.passwd`, `modems`, `motd`, `namedb`, `networks`, `newsyslog.conf`, `nsmb.conf`, `pam.conf`, `passwd`, `periodic`, `ppp`, `printcap`, `profile`, `pwd.db`, `rc.conf`, `rc.conf.local`, `rc.firewall`, `rc.local`, `remote`, `resolv.conf`, `rmt`, `sendmail.cf`, `sendmail.cw`, `services`, `shells`, `skeykeys`, `spwd.db`, `ssh`, `syslog.conf`, `ttys`, `uucp`
与新版本对应的这些文件版本会被移到 **/etc/upgrade/**。系统管理员可以查阅这些新版本并按需合并各部分。注意其中许多文件相互依赖，最好的合并方法是将当前文件中的所有站点特定数据复制到新文件中。
在升级过程中，管理员会被提示选择保存 **/etc/** 中所有文件的位置。如果其他文件也做过本地修改，之后可以从该位置取回。

### 3.2 过程

本节详述升级过程。特别关注与正常安装有较大差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。虽然升级过程尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入 disklabel 编辑器时，会列出所选磁盘的文件系统设备。开始升级前，管理员应记下设备名和对应的挂载点。应在此处输入这些挂载点。*不要*为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行套件

选择发行套件时，对必须选择哪些没有限制。一般规则是，更新时应选择 `bin` 发行套件，如果已安装手册页则选择 `man` 发行套件。如果管理员希望增加额外功能，也可以选择最初安装之外的其他发行套件。

#### 3.2.4 安装之后

安装过程完成后，管理员会被提示检查新的配置文件。此时应进行检查，确保系统配置有效。特别要检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

有兴趣采用更灵活、更精细的升级方法的人，可以参阅 FreeBSD 手册中的[前沿技术](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。
**/usr/src/UPDATING** 包含从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更可能影响升级的各种问题。

## 4 故障排查

### 4.1 修复现有 FreeBSD 安装

FreeBSD 在启动软盘的顶级菜单中提供“Fixit”选项。要使用它，你还需要一张按制作启动软盘同样方式生成的 `fixit.flp` 映像软盘，或“live 文件系统”CDROM；通常是多张 FreeBSD 发行版光盘中的第二张。
要调用 fixit，只需启动 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中有大量可用命令（位于 **/stand** 和 **/mnt2/stand** 目录中），用于检查、修复和研究文件系统及其内容。使用 fixit 选项*确实*需要一些 UNIX 管理经验。

### 4.2 常见安装问题问答

**4.2.1.** 安装 FreeBSD 后第一次从硬盘启动时，内核会加载并探测我的硬件，但随后停在如下消息处：

```sh
    changing root device to wd1s1a panic: cannot mount root
```

哪里出错了？我能做什么？
启动帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？
当启动磁盘不是系统中的第一块磁盘时，存在一个由来已久的问题。BIOS 使用的编号方案与 FreeBSD 不同，要弄清哪些编号相互对应并不容易。
当启动磁盘不是系统中的第一块磁盘时，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情况，两种情况下你都需要告诉 FreeBSD 根文件系统的位置。方法是依次指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号。
第一种情况是你有两块 IDE 磁盘，各自配置为所在 IDE 总线上的主盘，并希望从第二块磁盘启动 FreeBSD。BIOS 把它们视为磁盘 0 和磁盘 1，而 FreeBSD 把它们视为 `wd0` 和 `wd2`。
FreeBSD 位于 BIOS 磁盘 1，类型为 `wd`，FreeBSD 磁盘号为 2，因此你应输入：

```sh
    1:wd(2,a)kernel
```

注意，如果主总线上有从盘，则上述做法没有必要（而且实际上是错误的）。
第二种情况是系统中有不止一块 IDE 磁盘时从 SCSI 磁盘启动。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及 SCSI 磁盘，SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘号为 0，因此你应输入：

```sh
    2:da(0,a)kernel
```

以告诉 FreeBSD 你想从 BIOS 磁盘 2 启动，即系统中的第一块 SCSI 磁盘。如果你只有一块 IDE 磁盘，则应改用 `1:`。
确定正确的值后，你可以用标准文本编辑器把命令原样写入 **/boot.config** 文件。除非另有指示，FreeBSD 会把这个文件的内容作为 `boot:` 提示符的默认响应。
**4.2.2.** 安装 FreeBSD 后第一次从硬盘启动时，Boot Manager 提示符在引导菜单每次都只打印 `F?`，启动无法继续。

安装 FreeBSD 时，分区编辑器中的硬盘几何参数设置不正确。请回到分区编辑器，指定硬盘的实际几何参数。你必须用正确的几何参数从头重新安装 FreeBSD。
如果你完全弄不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何参数，这通常有效。
以下提示已不再推荐，但保留在此供参考：
如果你要搭建真正专用的 FreeBSD 服务器或工作站，不在乎（将来）与 DOS、Linux 或其他操作系统的兼容性，也可以选择使用整个磁盘（在分区编辑器中选择 `A`），并选择非标准选项，让 FreeBSD 占据从第一个到最后一个扇区的整个磁盘。这样就不必考虑几何参数，但除非你永远只在这个磁盘上运行 FreeBSD，否则会有所限制。

### 4.3 已知硬件问题问答
>
> **注意：** 请把本节的硬件提示发送给 Jordan K. Hubbard <jkh@FreeBSD.org>。

**4.3.1.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动程序总是认为它找到了设备，导致我的 Intel EtherExpress 卡无法工作。

使用 UserConfig 实用程序（参见 `HARDWARE.TXT`）并禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，内核中应只保留你将要使用的设备处于启用状态。
**4.3.2.** FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本上时却无法识别。

可能有几个问题。首先，FreeBSD 不支持多功能卡，因此如果你有的是组合式以太网/调制解调器卡（如 3C562），它无法工作。3C589 卡的默认驱动程序与其他 FreeBSD 驱动程序一样，依赖卡自身存储在 NVRAM 中的配置数据来工作。你必须正确配置 FreeBSD 的驱动程序，使其与 NVRAM 中存储的 IRQ、端口和 IOMEM 匹配。
遗憾的是，唯一能读取这些数据的程序是 3COM 提供的 DOS 程序。此程序必须在完全干净的系统上运行（不能有其他驱动程序在运行），而且程序会抱怨找不到 CARD-Services，但会继续运行。要读取 NVRAM 值，这是必需的。你需要知道 IRQ、端口和 IOMEM 值（后者被 3COM 称为 CIS tuple）。前两项可在程序中设置，第三项无法设置，只能读取。得到这些值后，在 UserConfig 中设置它们，你的卡就能被识别。
**4.3.3.** FreeBSD 能找到我的 PCMCIA 网卡，虽然它声称正在工作，但似乎没有发出任何数据包。

许多 PCMCIA 卡可以使用 10-Base2（BNC）或 10-BaseT 连接器接入网络。驱动程序无法“自动选择”正确的连接器，因此你必须告诉它使用哪个连接器。要在两个连接器之间切换，必须设置 link 标志。视卡的型号而定，`-link0 link1` 或 `-link0 -link1` 会选择正确的网络连接器。你可以在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中通过网络设置屏幕的 `Extra options to ifconfig:` 字段进行设置。
**4.3.4.** 系统能找到我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我总是收到设备超时错误。

你的卡可能使用了与内核配置中指定的不同的 IRQ。ed 驱动程序默认不使用“软”配置（在 DOS 下用 EZSETUP 输入的值），但如果你在内核配置文件的 IRQ 字段中指定 `?`，它就会使用软件配置。
要么把卡上的跳线改到硬配置设置（必要时修改内核设置），要么在 UserConfig 中把 IRQ 指定为 `-1`，或在内核配置文件中指定为 `?`。这会告诉内核使用软配置。
另一种可能是你的卡位于 IRQ 9，它与 IRQ 2 共享，常常是问题的根源（特别是当你有使用 IRQ 2 的 VGA 卡时！）。如有可能，应避免使用 IRQ 2 或 9。
**4.3.5.** 我在 IBM ThinkPad (tm) 笔记本上启动了安装软盘，但键盘完全混乱。

较旧的 IBM 笔记本使用非标准键盘控制器，因此你必须告诉键盘驱动程序（atkbd0）进入一种在 ThinkPad 上可用的特殊模式。在 UserConfig 中把 atkbd0 的“Flags”改为 0x4，应该就能正常工作。（在 Input 菜单中查找“Keyboard”。）
**4.3.6.** 当我尝试启动安装软盘时，看到以下消息，似乎什么也没有发生。我也无法从键盘输入任何内容。

```sh
    Keyboard: no
```

由于空间不足，引导块中不再提供对旧 XT/AT（84 键）键盘的完整支持。某些笔记本电脑也可能使用这种键盘。如果你仍在使用这类硬件，从 CD-ROM 或安装软盘启动时就会看到上述消息。
一看到此消息，就按空格键，然后你会看到提示符：

```sh
    >> FreeBSD/i386 BOOT
    Default: x:xx(x,x)/boot/loader
    boot:
```

接着输入 `-Dh`，之后应能正常继续。
**4.3.7.** 我有 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。

FreeBSD 目前不支持这些 CD-ROM 驱动器。这些驱动器的命令集与双速的 CR-562 和 CR-563 驱动器不兼容。
单速的 CR-522 和 CR-523 驱动器可以通过使用 CD 托盘（caddy）来辨认。
**4.3.8.** 我尝试从磁带驱动器安装，但屏幕上只显示类似这样的内容：

```sh
    sa0(aha0:1:0) NOT READY csi 40,0,0,0
```

当前的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 有一个限制：在启动 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 时磁带*必须*已在驱动器中，否则无法检测到。请在磁带始终留在驱动器中的情况下重试。
**4.3.9.** 我已把 FreeBSD 安装到系统上，但从硬盘启动时挂起，并显示消息：

```sh
    Changing root to /dev/da0a
```

此问题可能出现在使用 3com 3c509 以太网适配器的系统中。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 设备驱动程序似乎对同样使用地址 0x300 的其他设备的探测很敏感。请通过断电重启（关闭再打开）来启动 FreeBSD 系统。在 `Boot:` 提示符下指定 `-c`。这会调用 UserConfig（参见上文[第 4.1 节](https://www.freebsd.org/releases/4.8R/installation-alpha.html#REPAIRING)）。使用 `disable` 命令禁用除 ep0 驱动程序外所有位于地址 0x300 的设备的探测。退出后，你的机器应能成功启动 FreeBSD。
**4.3.10.** 我的系统找不到 Intel EtherExpress 16 卡。

你必须把 Intel EtherExpress 16 卡设为在地址 0xD0000 处进行内存映射，并使用 Intel 提供的 `softset.exe` 程序把映射内存大小设为 32K。
**4.3.11.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器无法被检测到。

这是已知问题，希望将来能修复。为了至少把系统装上，请用 `-c` 选项启动进入 UserConfig，但*不要*使用漂亮的图形模式，而要用朴素的老式 CLI 模式。输入：

```sh
    eisa 12
    quit
```

于提示符下。（除了 `quit`，你也可以输入 `visual`，然后在图形模式下继续其余配置。）虽然建议编译自定义内核，但 dset 现在也懂得保存这个值。
关于此问题的解释以及如何继续，请参阅 FAQ 主题 3.16。记住，如果你安装了 `doc` 发行套件，可以在本地系统的 **/usr/share/doc/FAQ** 中找到 FAQ。
**4.3.12.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在发现系统在进入安装之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请启动安装启动软盘，当出现第一个菜单（选择是否进入内核 UserConfig 模式）时，选择命令行界面（“expert mode”）版本，并在其中输入：

```sh
    flags npx0 1
```

然后正常启动。此设置会保存到内核中，因此只需做一次。
**4.3.13.** 我有这个据说有问题的 CMD640 IDE 控制器。

是的，确实有问题。除通过旧式 wdc 驱动程序外，FreeBSD 不支持此控制器。
**4.3.14.** 在 Compaq Aero 笔记本上，从软盘安装时我收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，它们不在 Aero 笔记本的 CMOS RAM 中声明软盘驱动器。因此，软盘驱动程序假定没有配置驱动器。请进入 UserConfig 屏幕，把 fdc0 设备的 Flags 值设为 0x1。这样就会向驱动程序假装第一个软盘驱动器（作为 1.44 MB 驱动器）存在，而完全不询问 CMOS。
**4.3.15.** 第一次从硬盘启动基于 Intel AL440LX（“Atlanta”）的系统时，它停下来并显示 `Read Error` 消息。

至少其中一些主板的 BIOS 似乎有 bug，该 bug 会让 FreeBSD 引导加载程序误以为是从软盘启动。只有在你没有使用 BootEasy 引导管理器时才会出现此问题。请以“兼容”模式对磁盘进行 slice，并在 FreeBSD 安装期间安装 BootEasy 以避免该 bug，或升级 BIOS（详情见 Intel 网站）。
**4.3.16.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。

使用 EISA 配置实用程序把 DSA 配置为使用 AHA-1540 仿真。之后 FreeBSD 会把 DSA 识别为 Adaptec AHA-1540 SCSI 控制器，irq 11，端口 340。在仿真模式下，系统会使用 DSA RAID 磁盘，但无法使用 DSA 特有的功能，例如监控 RAID 健康状态。
**4.3.17.** 我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网。）

[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动程序目前有缺陷，常常无法与 PCnet-FAST 和 PCnet-FAST+ 正确配合。你需要安装一块不同的以太网适配器。
**4.3.18.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序能正确检测到它，但卡上的指示灯不亮，也无法连接到网络。

我们不明白为什么会这样。IBM 也不知道（我们问过他们）。这块卡是标准的 Intel EtherExpress Pro/100，只是贴了 IBM 标签，而这些卡通常工作良好。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是安装一块不同的以太网适配器。
**4.3.19.** 在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。

Netfinity 3500 的板载以太网存在问题，我们目前无法确定原因。这可能与该系统的 SMP 功能配置不当有关。你将不得不安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。
**4.3.20.** 安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法启动（例如显示 `read error` 消息）。

Mylex 驱动程序有一个 bug，会忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。
本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。
有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。
所有 FreeBSD 4-STABLE 用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。
有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
