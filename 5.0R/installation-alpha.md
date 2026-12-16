# FreeBSD 5.0-RELEASE alpha 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

本文简要介绍如何安装 FreeBSD/alpha 5.0-RELEASE，重点说明如何获取 FreeBSD 发行版，并给出一些故障排除说明和常见问题解答。

**目录**

- [1 安装 FreeBSD](https://www.freebsd.org/releases/5.0R/installation-alpha.html#INSTALL)
  - [1.1 开始之前](https://www.freebsd.org/releases/5.0R/installation-alpha.html#GETTING-STARTED)
  - [1.2 硬件要求](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN36)
  - [1.3 软盘镜像说明](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FLOPPIES)
  - [1.4 从 CDROM 或互联网安装 FreeBSD](https://www.freebsd.org/releases/5.0R/installation-alpha.html#START-INSTALLATION)
  - [1.5 各种安装类型的详细说明](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN209)
    - [1.5.1 从网络 CDROM 安装](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN248)
    - [1.5.2 从软盘安装](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN280)
    - [1.5.4 从 QIC/SCSI 磁带安装](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN350)
    - [1.5.5 通过 FTP 或 NFS 从网络安装](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FTPNFS)
      - [1.5.5.1 串行端口](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN375)
      - [1.5.5.2 并行端口](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN381)
      - [1.5.5.3 以太网](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN392)
      - [1.5.5.4 NFS 安装提示](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN403)
      - [1.5.5.5 FTP 安装提示](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN420)
    - [1.5.6 串行控制台用户提示](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN441)
  - [1.6 Alpha/AXP 架构用户问答](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN463)
- [2 发行版格式](https://www.freebsd.org/releases/5.0R/installation-alpha.html#LAYOUT)
- [3 升级 FreeBSD](https://www.freebsd.org/releases/5.0R/installation-alpha.html#UPGRADING)
  - [3.1 引言](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN664)
    - [3.1.1 升级概述](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN668)
  - [3.2 步骤](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN743)
    - [3.2.1 备份](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN746)
    - [3.2.2 挂载文件系统](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN749)
    - [3.2.3 选择发行版](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN754)
    - [3.2.4 安装之后](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FSTAB)
  - [3.3 从源代码升级](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN764)
- [4 故障排除](https://www.freebsd.org/releases/5.0R/installation-alpha.html#TROUBLE)
  - [4.1 修复现有的 FreeBSD 安装](https://www.freebsd.org/releases/5.0R/installation-alpha.html#REPAIRING)
  - [4.2 Alpha/AXP 架构用户的常见安装问题](https://www.freebsd.org/releases/5.0R/installation-alpha.html#AEN785)

## 1 安装 FreeBSD

本节记录安装新 FreeBSD 发行版的过程。这些说明着重介绍获取 FreeBSD 5.0-RELEASE 发行版以及开始安装的过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章更深入地介绍了安装程序本身，包括带截图的引导式演练。

如果你是从早期版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#UPGRADING)获取升级说明。

### 1.1 开始之前

最重要的预安装步骤大概是阅读 FreeBSD 随附的各种说明文档。关于本次 FreeBSD 发行版的文档路线图见 **README.TXT**，该文件通常与本文档位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可在安装程序的“文档”菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。

这套文档看起来可能令人生畏，但阅读它们所花的时间多半会成倍地省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会有所帮助。

最周密的计划有时也会出错，因此如果遇到麻烦，请参阅[第 4 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#TROUBLE)，其中包含有价值的故障排除信息。安装前你还应阅读最新的 **ERRATA.TXT**，因为它会提醒你注意在此期间针对你这个发行版报告的任何问题。

> **重要**
>
> 尽管 FreeBSD 尽力防止数据意外丢失，但如果操作失误，本次安装仍然完全可能*清除整个磁盘*。在进入最终的 FreeBSD 安装菜单之前，请先充分备份所有重要数据。

### 1.2 硬件要求

用于 Alpha/AXP 的 FreeBSD 支持 **HARDWARE.TXT** 中描述的各个平台。

你需要为 FreeBSD/alpha 准备一块专用磁盘，目前无法与另一个操作系统共享磁盘。该磁盘需要连接到 SRM 固件支持的 SCSI 控制器，或者，如果你机器中的 SRM 支持从 IDE 磁盘引导，也可以是一块 IDE 磁盘。

根文件系统*必须*是磁盘上的第一个分区（分区 `a`），系统才能引导。

你需要适用于你平台的 SRM 控制台固件。某些情况下可以在 AlphaBIOS（或 ARC）固件与 SRM 之间切换；另一些情况下则需要从厂商的网站下载新固件。

如果你不熟悉如何为 FreeBSD 配置硬件，请务必阅读 **HARDWARE.TXT** 文件；其中包含关于 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，可能需要制作一组软盘（通常是两张）来开始安装过程。本节简要介绍如何从 CDROM 安装或通过互联网制作这些软盘。请注意，对于从 CDROM 安装到支持可引导 CDROM 的机器的常见情形，不需要本节所述的步骤，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 `floppies/` 目录把 `kern.flp` 和 `mfsroot.flp` 镜像（用于 1.44MB 软盘）复制到实际软盘上。取决于你的硬件，可能还需要制作第三张 `drivers.flp` 镜像，以提供必要的设备驱动。

通过网络获取这些镜像很容易。只需从 <ftp://ftp.FreeBSD.org/>、手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或 <http://mirrorlist.FreeBSD.org/> 网页上获取 `release/floppies/kern.flp`、`release/floppies/mfsroot.flp` 和 `release/floppies/drivers.flp` 文件。

取两张空白、刚格式化好的软盘，把 `kern.flp` 镜像复制到其中一张，把 `mfsroot.flp` 复制到另一张。这些镜像*不是* DOS 文件。你不能把它们当作普通文件直接复制到 DOS 或 UFS 软盘上，而要在 DOS 下用 `fdimage.exe`（见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令以“镜像”方式复制到软盘。

例如，要在 DOS 下制作内核软盘镜像，可以这样做：

```sh
    C> fdimage kern.flp a:
```

这里假设你已经把 `fdimage.exe` 和 `kern.flp` 复制到了某个目录。当然，对 `mfsroot.flp` 也要照此处理。

如果你是在 UNIX 机器上制作引导软盘，你可能会发现：

```sh
    # dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
    # dd if=floppies/kern.flp of=/dev/floppy
```

两种写法都能正常工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器使用不同的名称）。

如果你的 alpha 机器能从网络引导其软盘镜像，或者你在 x86 机器上有能容纳 2.88MB 镜像的 2.88MB 或 LS-120 软驱，可以考虑使用单张（但容量加倍）的 `boot.flp` 镜像。它把 `kern.flp` 和 `mfsroot.flp` 的内容装在同一张软盘上。制作“El Torito”可引导 CD 镜像时，也应把此文件用作引导文件。更多信息请参见 [mkisofs(8)](https://man.freebsd.org/cgi/man.cgi?query=mkisofs&sektion=8&format=html) 命令。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，可以直接从 CDROM 引导 FreeBSD。把 CDROM 放入驱动器，输入以下命令开始安装（必要时替换为相应 CDROM 驱动器的名称）：

```sh
    >>>boot dka0
```

或者，你也可以从软盘引导安装。应先按[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FLOPPIES)中的说明，用 `floppies/kern.flp` 和 `floppies/mfsroot.flp` 文件制作一组 FreeBSD 引导软盘，以此开始安装。在 SRM 控制台提示符（`>>>`）下，插入 `kern.flp` 软盘并输入以下命令开始安装：

```sh
    >>>boot dva0
```

出现提示时插入 `mfsroot.flp` 软盘，随后你会进入安装程序的第一个屏幕。

### 1.5 各种安装类型的详细说明

一旦你以某种方式进入初始安装屏幕，就应该能按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读“文档”子菜单中的一些文档，以及第一个菜单上的通用“用法”说明。

> **注意**
>
> 如果在某个屏幕上卡住了，请按 **F1** 键查看与该部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式最值得推荐，因为它能确保你依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道自己想做什么，请使用“Express”或“Custom”安装选项。如果你是在升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出从每种介质安装的更多提示。

安装过程结束后，你可以在 SRM 提示符下输入类似下面的命令来启动 FreeBSD/alpha：

```sh
    >>>boot dkc0
```

这会指示固件引导指定的磁盘。要查找机器中各磁盘的 SRM 名称，请使用 `show device` 命令：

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

此示例来自一台 Digital Personal Workstation 433au，显示连接到该机器的三块磁盘。第一块是名为 `dka0` 的 CDROM，另外两块是磁盘，分别名为 `dkc0` 和 `dkc100`。

可以用 `-file` 和 `-flags` 选项指定要加载的内核文件以及要使用的引导选项，例如：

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

如果你只想从本机的 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想通过网络使用另一台机器 CDROM 驱动器中的 FreeBSD 发行光盘，也有几种办法：

- 如果你能直接从某台 FreeBSD 机器的 CDROM 驱动器通过 FTP 安装 FreeBSD，那就很简单：只需把下面这一行添加到密码文件中（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入 Options 菜单，把 Release Name 设为 `any`。然后在 ftp 站点菜单中选择“URL”，把介质类型选为 `FTP`，再输入 `ftp://machine`。

  > **警告**
  >
  > 这可能会允许本地网络（或互联网）上的任何人以“匿名 FTP”方式连接这台机器，而这可能并非你所愿。

- 如果你更愿意用 NFS 把 CDROM 直接导出给要安装的机器，需要先在（装有 CDROM 驱动器的）机器上的 **/etc/exports** 文件中添加一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载该 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定该怎么做，那么除非你愿意研读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并进行适当配置，NFS 安装大概不适合你。假设这一步顺利完成，在安装目标机时，你就可以输入 `cdrom-host:/cdrom` 作为 NFS 安装路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是由于硬件不受支持，还是仅仅因为你喜欢用费劲的方式做事），都必须先准备一些软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#LAYOUT)，尤其注意“发行版格式”一节，因为它说明哪些文件需要放到软盘上、哪些可以放心跳过。

接下来，你至少需要足够的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，那么这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘常常是“出厂预格式化”的。这样虽然方便，但过去用户报告的许多问题都源于使用了格式不正确的介质。请务必自己重新格式化一遍，以确保无误。

如果你是从另一台 FreeBSD 机器制作软盘，格式化一下仍然不失为好主意，尽管不必在每张软盘上放 DOS 文件系统。你可以用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上建立 UFS 文件系统，如下命令序列所示：

```sh
    # fdformat -f 1440 fd0.1440
    # disklabel -w -r fd0.1440 floppy3
    # newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

把软盘格式化为 DOS 或 UFS 格式后，需要把文件复制上去。发行版文件被切成大小合适的块，5 块正好能装进一张常规 1.44MB 软盘。依次处理所有软盘，每张尽量装满，直到把所有需要的发行版都按这种方式打包完毕。每个发行版应放在软盘上自己的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要**
>
> `bin.inf` 文件还必须放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取并拼接发行版时要查找多少个附加分片。把发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集的第一张软盘。**README.TXT** 中也对此作了说明。

到达安装程序的介质选择屏幕时，选择“Floppy”，其余步骤会有提示引导你操作。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是被 tar 到磁带上，因此，在获取你感兴趣的所有发行版文件后，只需用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 把它们写到磁带上，命令大致如下：

```sh
    # cd /where/you/have/your/dists
    # tar cvf /dev/rsa0 dist1 .. dist2
```

进行安装时，还要确保在某个临时目录（安装时会让你选择）中留出足够空间，以容纳所创建磁带的*全部*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预计所需临时空间与磁带上写入的内容一样多。

> **注意**
>
> 进行安装时，磁带*必须*在从引导软盘引导*之前*放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FLOPPIES)所述制作引导软盘，然后继续安装。

#### 1.5.5 通过 FTP 或 NFS 从网络安装

按第一节所述制作好引导软盘后，你可以通过网络用三种连接方式之一加载其余的安装内容：串行端口、并行端口或以太网。

##### 1.5.5.1 串行端口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或者在连接之前需要与链路进行交互，那么我建议改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为安装过程很早就需要这些信息。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，也许能直接从 ISP 那里获取这些信息。

你还需要知道如何用你所使用品牌的调制解调器的各种“AT 命令”进行拨号，因为 PPP 拨号器只提供非常简单的终端仿真。

##### 1.5.5.2 并行端口

如果可以连接到另一台 FreeBSD 或 Linux 机器，你也可以考虑通过“laplink”风格的并行端口电缆安装。并行端口的数据传输速率远高于串行线路通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并行电缆时，通常不需要使用“真实”的 IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还需要在 TCP/IP 设置界面的“ifconfig 额外选项”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的列表见 FreeBSD 硬件兼容列表（见引导软盘“文档”菜单或 CDROM 根目录中的 **HARDWARE.TXT**）。如果你使用的是受支持的 PCMCIA 以太网卡，请务必在笔记本电脑开机*之前*插好。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡的“热插拔”。

你还需要知道网络上的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的网络设置。如果你要通过名称而非 IP 地址访问其他主机，还需要一个名称服务器，可能还需要网关地址（如果使用 PPP，就是提供商的 IP 地址）以便与之通信。如果你想通过 HTTP 代理（见下文）用 FTP 安装，还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试这类安装*之前*，确实应该先询问系统管理员。在运行中的网络上使用随意选择的 IP 地址或子网掩码几乎肯定行不通，而且很可能会招来系统管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需把你想要的 FreeBSD 发行文件复制到某处的一台服务器上，然后让 NFS 介质选择指向它。

如果这台服务器只允许“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在 Options 菜单中设置该选项，安装才能继续。

如果你的以太网卡质量不佳、传输速率非常慢，可能也需要切换相应的 Options 标志。

要使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不能只允许挂载 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能采用不同的约定。如果服务器返回 `Permission Denied` 消息，很可能是因为你没有正确启用此选项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含较新版本 FreeBSD 的镜像站点进行。安装期间的 FTP 站点菜单提供了几乎适用于世界任何地点的完整合理选项。

如果你要从菜单中未列出的其他 FTP 站点安装，或者你的名称服务器配置有问题，也可以在该菜单中选择“URL”来指定自己的 URL。URL 中可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，如下内容也能正常工作：

```sh
    ftp://216.66.64.162/pub/FreeBSD/releases/alpha/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这种方式无法穿过大多数防火墙，但通常最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下挂起，可以试试这种。
- FTP Passive：此选项设置 FTP 的“被动”模式，避免服务器向客户端发起连接。对于需要穿过不允许在随机端口上建立入站连接的防火墙的用户，此选项最合适。
- 通过 HTTP 代理的 FTP：此选项让 FreeBSD 通过 HTTP 连接到代理，以完成所有 FTP 操作。代理会转换请求并将其发送给 FTP 服务器。这样用户就能穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在少数情况下，如果你所用的 FTP 代理不经过 HTTP，可以这样指定 URL：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上述 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串行控制台用户提示

如果你想仅使用串行端口在一台机器上安装 FreeBSD（例如没有 VGA 卡，或不打算使用 VGA 卡），请按以下步骤操作：

1. 把某种 ANSI（vt100）兼容的终端或终端仿真程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔掉键盘（没错，就是这样！），然后根据你拥有的安装介质类型，在键盘拔掉的情况下尝试从软盘或安装 CDROM 引导。
3. 如果串行控制台上没有任何输出，请重新插上键盘并等待几声蜂鸣。如果是从 CDROM 引导，听到蜂鸣后立即转到[第 5 步](https://www.freebsd.org/releases/5.0R/installation-alpha.html#HITSPACE)。
4. 如果是软盘引导，第一声蜂鸣表示应取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，然后按 **Enter** 并等待下一声蜂鸣。
5. 按空格键，然后输入以下命令：

   ```sh
       boot -h
   ```

   此时你应该能在串行端口上看到全部输出。如果仍然不行，请检查串行线缆，以及终端仿真程序或实际终端设备的设置。应设为 9600 波特、8 位、无奇偶校验。

### 1.6 Alpha/AXP 架构用户问答

- [1.6.1. 可以从 ARC 或 Alpha BIOS 控制台引导吗？](https://www.freebsd.org/releases/5.0R/installation-alpha.html#Q1.6.1.)
- [1.6.2. 救命！我没有空间了！需要先删除所有内容吗？](https://www.freebsd.org/releases/5.0R/installation-alpha.html#Q1.6.2.)
- [1.6.3. 可以挂载 Compaq Tru64 或 VMS 扩展分区吗？](https://www.freebsd.org/releases/5.0R/installation-alpha.html#Q1.6.3.)
- [1.6.4. 对 Compaq Tru64（OSF/1）二进制文件的支持情况如何？](https://www.freebsd.org/releases/5.0R/installation-alpha.html#Q1.6.4.)
- [1.6.5. 对 Linux 二进制文件的支持情况如何？](https://www.freebsd.org/releases/5.0R/installation-alpha.html#Q1.6.5.)
- [1.6.6. 对 NT Alpha 二进制文件的支持情况如何？](https://www.freebsd.org/releases/5.0R/installation-alpha.html#Q1.6.6.)

**1.6.1.** 可以从 ARC 或 Alpha BIOS 控制台引导吗？

不可以。与 Compaq Tru64 和 VMS 一样，FreeBSD 只能从 SRM 控制台引导。

**1.6.2.** 救命！我没有空间了！需要先删除所有内容吗？

很遗憾，是的。

**1.6.3.** 可以挂载 Compaq Tru64 或 VMS 扩展分区吗？

不可以，目前还不行。

**1.6.4.** 对 Compaq Tru64（OSF/1）二进制文件的支持情况如何？

借助 [emulators/osf1_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/osf1_base/pkg-descr) Port/软件包，FreeBSD 可以很好地运行 Tru64 应用程序。

**1.6.5.** 对 Linux 二进制文件的支持情况如何？

借助 [emulators/linux_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base/pkg-descr) Port/软件包，FreeBSD 可以运行 AlphaLinux 二进制文件。

**1.6.6.** 对 NT Alpha 二进制文件的支持情况如何？

FreeBSD 无法原生运行 NT 应用程序，不过能够挂载 NT 分区。

## 2 发行版格式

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

如果你想从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（制作方法见[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FLOPPIES)），引导它们并按说明操作。安装期间所需的其余数据会根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应该完整阅读本文档（安装说明）。

如果你想进行其他类型的安装，或者只是好奇发行版是如何组织的，下面会更详细地说明其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何网络浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是某些网络浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，它们被分割成较小的文件，以便（在必要时）打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含用于兼容旧发行版的发行文件，以单个 gzip 压缩的 tar 文件分发——它们可以在安装发行版时安装，也可以稍后运行各自的 `install.sh` 脚本安装。
5. `floppies/` 子目录包含软盘安装镜像；有关使用它们的更多信息，见[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-alpha.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 的软件包和 Ports Collection。可以在 `packages` 目录中运行以下命令来安装软件包：

   ```sh
       # /stand/sysinstall configPackages
   ```

   也可以把 `packages/` 中各文件的文件名逐个传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports Collection 可以像其他任何发行版一样安装，解包后约需 100MB 空间。关于 Ports Collection 的更多信息，可从 <http://www.FreeBSD.org/ports/> 获取；如果你安装了 `doc` 发行版，也可在本地 **/usr/share/doc/handbook** 中获取。
7. 最后，`tools` 目录包含各种 DOS 工具，用于探测磁盘几何参数、安装引导管理器等。它完全是可选的，只是为了方便用户而提供。

典型的发行目录（例如 `info` 发行版）内部如下所示：

```sh
    CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
    info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，供怀疑数据损坏时使用，仅供参考。实际安装不会使用它，也无需随其他发行文件一起复制。`info.a*` 文件是分割的 gzip 压缩 tar 文件，其内容可以通过以下方式查看：

```sh
    # cat info.a* | tar tvzf -
```

安装期间，安装过程会自动把它们拼接并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行版时要查找多少个分片。把发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集的第一张软盘！

`info.mtree` 文件是另一个可有可无的文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，之后可以与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序配合，验证安装权限和校验和，并对照文件可能发生的任何改动。与 `base` 发行版配合使用时，这是检测系统是否遭受特洛伊木马攻击的绝佳方法。

最后，`install.sh` 文件供那些想在安装完成之后安装该发行版的用户使用。例如，要在系统安装完之后从 CDROM 安装 `info` 发行版，可以这样做：

```sh
    # cd /cdrom/info
    # sh install.sh
```

## 3 升级 FreeBSD

这些说明介绍从较旧版本的 FreeBSD 进行二进制升级的步骤。

> **警告**
>
> 尽管 FreeBSD 升级过程尽力防止数据意外丢失，但使用本次安装仍然完全可能*清除整个磁盘*！除非已经充分备份所有重要数据文件，否则请不要接受最后的确认请求。

> **重要**
>
> 这些说明假定你使用的是要升级到的 FreeBSD 版本所附带的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会导致问题，并且已知会让系统陷入无法使用的状态。这方面最常见的错误，是用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 升级到较新的 FreeBSD 版本。这*不*推荐。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 5.0-RELEASE。FreeBSD 4-STABLE 中存在某些文件，它们可能造成干扰，但二进制升级不会删除它们。一个显著的例子是，旧的 **/usr/include/g++** 目录会导致 C++ 程序编译出错（或根本无法编译）。
>
> 以下升级说明供从较新的 FreeBSD 5-CURRENT 快照升级的用户使用。

### 3.1 引言

升级过程会把用户选择的发行版替换为与新 FreeBSD 发行版对应的版本。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

打算升级的管理员，最好在开始升级之前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概述

发行版的升级通过把组件的新版本解压覆盖到旧版本上来完成。属于旧发行版的文件不会被删除。

系统会保留并恢复以下文件的原有版本，从而保持系统配置不变：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`kerberosIV`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

与新版本对应的这些文件版本会被移到 **/etc/upgrade/**。系统管理员可以细读这些新版本，并按需合并其中的内容。请注意，其中许多文件相互依赖，最好的合并办法是把当前文件中的所有站点特定数据复制到新文件中。

升级过程中，系统会提示管理员选择一个位置，用于保存来自 **/etc/** 的所有文件。如果其他文件做过本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详细说明升级过程，特别关注与普通安装有实质差别的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称及对应的挂载点，这些挂载点要在这里输入。*不要*为任何文件系统设置“newfs 标志”，因为那会导致数据丢失。

#### 3.2.3 选择发行版

选择发行版时，没有必须选择哪些的限制。一般规则是：升级时应选择 `base` 发行版；如果已经安装了手册页，还应选择 `man` 发行版。如果管理员希望增加额外功能，也可以选择原先未安装的其他发行版。

#### 3.2.4 安装之后

安装过程完成后，系统会提示管理员检查新的配置文件。此时应做些检查，以确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更精细的升级方法感兴趣，可以看看 FreeBSD 手册中的 [The Cutting Edge](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。这一过程涉及从源代码重新构建整个 FreeBSD，需要可靠的网络连接、额外的磁盘空间和时间，但对网络及其他较复杂的安装有优势。它与用来跟踪 -STABLE 或 -CURRENT 开发分支的过程大致相同。

**/usr/src/UPDATING** 包含关于从源代码更新 FreeBSD 系统的重要信息，其中列出了 FreeBSD 的各种变更可能影响升级的问题。

## 4 故障排除

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在引导软盘的顶级菜单中提供“Fixit”选项。要使用它，你还需要一张按制作引导软盘的同样方式生成的 `fixit.flp` 镜像软盘，或“live filesystem” CDROM；通常是多张盘组成的 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在系统提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中有大量命令（位于 **/stand** 和 **/mnt2/stand** 目录中）可用于检查、修复和查看文件系统及其内容。使用 fixit 选项需要一定的 UNIX 管理经验。

### 4.2 Alpha/AXP 架构用户的常见安装问题

本文件及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
