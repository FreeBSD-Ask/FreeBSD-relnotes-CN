# FreeBSD 5.0-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

本文简要介绍如何安装 FreeBSD/i386 5.0-RELEASE，重点说明如何获取 FreeBSD 发行版，并给出一些故障排除说明和常见问题解答。

**目录**

- [1 安装 FreeBSD](https://www.freebsd.org/releases/5.0R/installation-i386.html#INSTALL)
  - [1.1 开始之前](https://www.freebsd.org/releases/5.0R/installation-i386.html#GETTING-STARTED)
  - [1.2 硬件要求](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN36)
  - [1.3 软盘镜像说明](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)
  - [1.4 从 CDROM 或互联网安装 FreeBSD](https://www.freebsd.org/releases/5.0R/installation-i386.html#START-INSTALLATION)
  - [1.5 各种安装类型的详细说明](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN209)
    - [1.5.1 从网络 CDROM 安装](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN248)
    - [1.5.2 从软盘安装](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN280)
    - [1.5.3 从 DOS 分区安装](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN322)
    - [1.5.4 从 QIC/SCSI 磁带安装](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN350)
    - [1.5.5 通过 FTP 或 NFS 从网络安装](https://www.freebsd.org/releases/5.0R/installation-i386.html#FTPNFS)
      - [1.5.5.1 串行端口](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN375)
      - [1.5.5.2 并行端口](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN381)
      - [1.5.5.3 以太网](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN392)
      - [1.5.5.4 NFS 安装提示](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN403)
      - [1.5.5.5 FTP 安装提示](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN420)
    - [1.5.6 串行控制台用户提示](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN441)
  - [1.6 i386 架构用户问答](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN463)
- [2 发行版格式](https://www.freebsd.org/releases/5.0R/installation-i386.html#LAYOUT)
- [3 升级 FreeBSD](https://www.freebsd.org/releases/5.0R/installation-i386.html#UPGRADING)
  - [3.1 引言](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN664)
    - [3.1.1 升级概述](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN668)
  - [3.2 步骤](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN743)
    - [3.2.1 备份](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN746)
    - [3.2.2 挂载文件系统](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN749)
    - [3.2.3 选择发行版](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN754)
    - [3.2.4 安装之后](https://www.freebsd.org/releases/5.0R/installation-i386.html#FSTAB)
  - [3.3 从源代码升级](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN764)
- [4 故障排除](https://www.freebsd.org/releases/5.0R/installation-i386.html#TROUBLE)
  - [4.1 修复现有的 FreeBSD 安装](https://www.freebsd.org/releases/5.0R/installation-i386.html#REPAIRING)
  - [4.2 i386 架构用户的常见安装问题](https://www.freebsd.org/releases/5.0R/installation-i386.html#AEN785)

## 1 安装 FreeBSD

本节记录安装新 FreeBSD 发行版的过程。这些说明着重介绍获取 FreeBSD 5.0-RELEASE 发行版以及开始安装的过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章更深入地介绍了安装程序本身，包括带截图的引导式演练。

如果你是从早期版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#UPGRADING)获取升级说明。

### 1.1 开始之前

最重要的预安装步骤大概是阅读 FreeBSD 随附的各种说明文档。关于本次 FreeBSD 发行版的文档路线图见 **README.TXT**，该文件通常与本文档位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可在安装程序的“文档”菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。

这套文档看起来可能令人生畏，但阅读它们所花的时间多半会成倍地省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会有所帮助。

最周密的计划有时也会出错，因此如果遇到麻烦，请参阅[第 4 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。安装前你还应阅读最新的 **ERRATA.TXT**，因为它会提醒你注意在此期间针对你这个发行版报告的任何问题。

> **重要**
>
> 尽管 FreeBSD 尽力防止数据意外丢失，但如果操作失误，本次安装仍然完全可能*清除整个磁盘*。在进入最终的 FreeBSD 安装菜单之前，请先充分备份所有重要数据。

### 1.2 硬件要求

用于 i386 的 FreeBSD 需要 386 或更好的处理器才能运行（抱歉，不支持 286 处理器），安装至少需要 5 MB 内存，运行至少需要 4 MB 内存。即使是规模最小的安装，也至少需要 100MB 可用硬盘空间。关于缩减现有 DOS 分区以安装 FreeBSD 的方法，见下文。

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

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，可以通过两种方式从它开始安装：

- 如果你的系统支持可引导 CDROM 介质（通常是控制器设置菜单中的可启用选项，某些系统可在 PC BIOS 中启用）并且启用了它，FreeBSD 支持“El Torito”可引导 CD 标准。只需把安装 CD 放入 CDROM 驱动器并引导系统，即可开始安装。
- 从每个 FreeBSD 发行版的 `floppies/` 目录构建一组 FreeBSD 引导软盘。可以直接使用 DOS 下的 `makeflp.bat` 脚本，或阅读[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)了解在不同操作系统下制作可引导软盘的更多信息。然后从第一张软盘引导，很快就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或你的计算机不支持从 CDROM 引导），只想通过 PPP、SLIP 或专线连接从网络安装，应先按[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)中的说明，用 `floppies/kern.flp` 和 `floppies/mfsroot.flp` 文件制作一组 FreeBSD 引导软盘，以此开始安装。用 `kern.flp` 软盘重启计算机；出现提示时插入 `mfsroot.flp` 软盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FTPNFS)，查看通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的详细说明

一旦你以某种方式进入初始安装屏幕，就应该能按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读“文档”子菜单中的一些文档，以及第一个菜单上的通用“用法”说明。

> **注意**
>
> 如果在某个屏幕上卡住了，请按 **F1** 键查看与该部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式最值得推荐，因为它能确保你依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道自己想做什么，请使用“Express”或“Custom”安装选项。如果你是在升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出从每种介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本机的 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想通过网络使用另一台机器 CDROM 驱动器中的 FreeBSD 发行光盘，也有几种办法：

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

首先，按[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#LAYOUT)，尤其注意“发行版格式”一节，因为它说明哪些文件需要放到软盘上、哪些可以放心跳过。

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

#### 1.5.3 从 DOS 分区安装

要从 MS-DOS 分区安装，你只需把发行版中的文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要从 DOS 用从 CDROM 复制的文件进行 FreeBSD 的最小安装，可以这样做：

```sh
    C:\> MD C:\FREEBSD
    C:\> XCOPY /S E:\BIN C:\FREEBSD\BIN
```

这里假设 `E:` 是 CD 挂载的位置。

对于你希望从 DOS 安装（并且有足够可用空间）的每个发行版，都把它放进 `C:\FREEBSD` 下的一个单独目录——`BIN` 发行版只是最低要求。

复制完这些目录后，你可以像平常一样从软盘启动安装，到时选择“DOS”作为介质类型即可。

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

现在按[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)所述制作引导软盘，然后继续安装。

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
    ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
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
3. 如果串行控制台上没有任何输出，请重新插上键盘并等待几声蜂鸣。如果是从 CDROM 引导，听到蜂鸣后立即转到[第 5 步](https://www.freebsd.org/releases/5.0R/installation-i386.html#HITSPACE)。
4. 如果是软盘引导，第一声蜂鸣表示应取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，然后按 **Enter** 并等待下一声蜂鸣。
5. 按空格键，然后输入以下命令：

   ```sh
       boot -h
   ```

   此时你应该能在串行端口上看到全部输出。如果仍然不行，请检查串行线缆，以及终端仿真程序或实际终端设备的设置。应设为 9600 波特、8 位、无奇偶校验。

### 1.6 i386 架构用户问答

- [1.6.1. 救命！我没有空间了！需要先删除所有内容吗？](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q1.6.1.)
- [1.6.2. 可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q1.6.2.)
- [1.6.3. 可以挂载我的 DOS 扩展分区吗？](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q1.6.3.)
- [1.6.4. 可以在 FreeBSD 下运行 DOS 二进制文件吗？](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q1.6.4.)

**1.6.1.** 救命！我没有空间了！需要先删除所有内容吗？

如果你的机器已经在运行 DOS，而且几乎没有空闲空间供 FreeBSD 安装，事情并非没有转机！你可能会发现 **FIPS** 工具非常有用，它位于 FreeBSD CDROM 的 `tools/` 子目录中，也可从各个 FreeBSD FTP 站点获取。

**FIPS** 可以把现有的 DOS 分区一分为二，保留原分区，并让你在分出的空闲部分上安装。先使用 DOS 6.xx 的 `DEFRAG` 实用程序或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS，它会提示你输入其余所需信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会把第二个分区创建为第一个分区的“克隆”，因此你会看到，原先只有一个 DOS 主分区的地方现在有了两个。不要惊慌！你只需删除多余的那个 DOS 主分区（通过查看大小确认删对了）。

**FIPS** 目前*不*适用于 NTFS 风格的分区。要拆分这类分区，你需要 **Partition Magic** 之类的商业产品。很抱歉，如果你的 Windows 分区占满了整块磁盘，而你又不愿从头重装，那就只能接受这个现实了。

**1.6.2.** 可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用了 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中你保留为未压缩的那部分。其余部分会显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你很可能会追悔莫及！

如果你确实需要在 DOS 与 FreeBSD 之间通信，最好另外创建一个未压缩的 DOS 扩展分区，用它来完成通信。

**1.6.3.** 可以挂载我的 DOS 扩展分区吗？

可以。DOS 扩展分区依次映射到 FreeBSD 中其他“slice”的后面，例如你的 `D:` 盘可能是 **/dev/da0s5**，`E:` 盘是 **/dev/da0s6**，依此类推。当然，这个示例假设你的扩展分区位于 0 号 SCSI 磁盘上。对于 IDE 磁盘，请相应地把 `da` 替换为 `ad`。除此之外，挂载扩展分区的方式与其他任何 DOS 盘完全相同，例如：

```sh
    # mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 可以在 FreeBSD 下运行 DOS 二进制文件吗？

在许多情况下，BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 实用程序目前的开发进展已足以应付，尽管它仍有一些粗糙之处。如果你有兴趣参与这项工作，请向 FreeBSD 模拟邮件列表 [freebsd-emulation@FreeBSD.org](mailto:freebsd-emulation@FreeBSD.org) 发邮件，并说明你有意加入这项持续进行的工作！

FreeBSD Ports Collection 中的 [emulators/pcemu](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可模拟 8088 以及足够的 BIOS 服务，以运行 DOS 文本模式应用程序。它需要 X Window System（XFree86）才能运行。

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

如果你想从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（制作方法见[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)），引导它们并按说明操作。安装期间所需的其余数据会根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应该完整阅读本文档（安装说明）。

如果你想进行其他类型的安装，或者只是好奇发行版是如何组织的，下面会更详细地说明其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何网络浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是某些网络浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，它们被分割成较小的文件，以便（在必要时）打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含用于兼容旧发行版的发行文件，以单个 gzip 压缩的 tar 文件分发——它们可以在安装发行版时安装，也可以稍后运行各自的 `install.sh` 脚本安装。
5. `floppies/` 子目录包含软盘安装镜像；有关使用它们的更多信息，见[第 1.3 节](https://www.freebsd.org/releases/5.0R/installation-i386.html#FLOPPIES)。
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

### 4.2 i386 架构用户的常见安装问题

- [4.2.1. 系统在引导探测硬件时挂起，或安装时行为异常，或软盘驱动器未被探测到。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.1.)
- [4.2.2. 我的旧式 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不行了。这是怎么回事？](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.2.)
- [4.2.3. 安装 FreeBSD 后第一次从硬盘引导时，内核加载并探测硬件，但停在类似下面的消息上。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.3.)
- [4.2.4. 安装 FreeBSD 后第一次从硬盘引导，但引导管理器每次都在引导菜单打印 `F?`，无法继续引导。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.4.)
- [4.2.5. **mcd(4)** 驱动总是认为自己找到了设备，导致我的 Intel EtherExpress 卡无法工作。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.5.)
- [4.2.6. 系统找到了我的 **ed(4)** 网卡，但总是出现设备超时错误。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.6.)
- [4.2.7. 我在 IBM ThinkPad (tm) 笔记本电脑上用安装软盘引导，键盘全乱了。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.7.)
- [4.2.8. 我的系统找不到 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.8.)
- [4.2.9. 在 EISA HP Netserver 上安装时，检测不到板载 AIC-7xxx SCSI 控制器。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.9.)
- [4.2.10. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.10.)
- [4.2.11. 我有这块据说有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.11.)
- [4.2.12. 在 Compaq Aero 笔记本上尝试从软盘安装时，出现 `No floppy devices found! Please check ...` 消息。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.12.)
- [4.2.13. 在 Dell Poweredge XE 上安装时，识别不到 Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.13.)
- [4.2.14. 我有一块 IBM EtherJet PCI 卡，**fxp(4)** 驱动能正确检测到它，但卡上的灯不亮，也无法连接网络。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.14.)
- [4.2.15. 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.15.)
- [4.2.16. 安装到由 Mylex PCI RAID 控制器管理的磁盘时，系统无法引导（例如出现 `read error` 消息）。](https://www.freebsd.org/releases/5.0R/installation-i386.html#Q4.2.16.)

**4.2.1.** 系统在引导探测硬件时挂起，或安装时行为异常，或软盘驱动器未被探测到。

如果在引导时检测到 ACPI，FreeBSD 5.0 及更高版本会在 i386 平台上大量使用系统 ACPI 服务来协助系统配置。遗憾的是，ACPI 驱动以及系统主板和 BIOS 中仍存在一些 bug。可以在第三阶段引导加载器中设置 `hint.acpi.0.disabled` 提示，以禁用 ACPI：

```sh
    set hint.acpi.0.disabled="1"
```

该设置每次系统引导时都会重置，因此需要把 `hint.acpi.0.disabled="1"` 添加到 **/boot/loader.conf** 文件中。有关引导加载器的更多信息，可参阅 FreeBSD 手册。

**4.2.2.** 我的旧式 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不行了。这是怎么回事？

有些设备驱动（如 `matcd`）由于缺乏维护者或其他原因，已随时间被移除。另一些驱动仍然存在，但因为其侵入式的硬件探测例程而被禁用。以下 ISA 设备驱动属于这一类，可以从第三阶段引导加载器重新启用：`aha`、`ahv`、`aic`、`bt`、`ed`、`cs`、`sn`、`ie`、`fe`、`le` 和 `lnc`。要做到这一点，请在加载器 10 秒倒计时期间中断它，并在提示符下输入：

```sh
    unset hint.foo.0.disabled
```

其中 `foo` 是要重新启用的驱动名称。可以编辑 **/boot/device.hints** 文件并删除相应的“disabled”条目，使这一设置永久生效。

**4.2.3.** 安装 FreeBSD 后第一次从硬盘引导时，内核加载并探测硬件，但停在类似下面的消息上：

```sh
    changing root device to ad1s1a panic: cannot mount root
```

出了什么问题？我该怎么办？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么？

当引导磁盘不是系统中的第一块磁盘时，会遇到一个由来已久的问题。BIOS 使用与 FreeBSD 不同的编号方案，要弄清哪种编号对应哪种并不容易。

在这种情况下，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情形，两种情形都需要告诉 FreeBSD 根文件系统的位置。做法是指定 BIOS 磁盘号、磁盘类型，以及该类型对应的 FreeBSD 磁盘号。

第一种情形：你有两块 IDE 磁盘，分别配置为各自 IDE 总线上的主盘，并希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为 0 号和 1 号磁盘，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 的 1 号磁盘，类型为 `ad`，对应的 FreeBSD 磁盘号为 2，因此应这样写：

```sh
    1:ad(2,a)kernel
```

请注意，如果主总线上还有从盘，上述做法就没有必要（而且实际上是错误的）。

第二种情形：系统中有一块或多块 IDE 磁盘时，从 SCSI 磁盘引导。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及一块 SCSI 磁盘，那么该 SCSI 磁盘是 BIOS 的 2 号磁盘，类型为 `da`，FreeBSD 磁盘号为 0，因此应这样写：

```sh
    2:da(0,a)kernel
```

这样就是告诉 FreeBSD：你要从 BIOS 的 2 号磁盘（即系统中的第一块 SCSI 磁盘）引导。如果你只有一块 IDE 磁盘，则应改用 `1:`。

确定正确的值之后，你可以用标准文本编辑器把这条命令按你原本要输入的样子写进 **/boot.config** 文件。除非另有指示，FreeBSD 会把该文件的内容作为 `boot:` 提示符的默认响应。

**4.2.4.** 安装 FreeBSD 后第一次从硬盘引导，但引导管理器每次都在引导菜单打印 `F?`，无法继续引导。

安装 FreeBSD 时，分区编辑器中的硬盘几何参数设置不正确。请回到分区编辑器，指定硬盘的实际几何参数。你必须以正确的几何参数从头重新安装 FreeBSD。

如果你完全弄不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小型 DOS 分区，然后把 FreeBSD 安装在其后。安装程序会看到该 DOS 分区并尝试从中推断正确的几何参数，这通常有效。

以下提示不再推荐，但保留在这里供参考：

> 如果你要搭建一台真正专用的 FreeBSD 服务器或工作站，不在乎与 DOS、Linux 或其他操作系统的（未来）兼容性，也可以选择使用整块磁盘（分区编辑器中的 `A`），即选择非标准选项，让 FreeBSD 从第一个扇区到最后一个扇区占据整块磁盘。这样便完全不必考虑几何参数，但除非你打算在这块磁盘上只运行 FreeBSD，否则会有所限制。

**4.2.5.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是认为自己找到了设备，导致我的 Intel EtherExpress 卡无法工作。

使用 UserConfig 实用程序（见 **HARDWARE.TXT**），禁用对 `mcd0` 和 `mcd1` 设备的探测。一般而言，内核中只应保留你将使用的设备为启用状态。

**4.2.6.** 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但总是出现设备超时错误。

你的卡可能使用了与内核配置中指定的不同的 IRQ。`ed` 驱动默认不使用“软”配置（在 DOS 中用 EZSETUP 输入的值），但如果你在内核配置文件的 IRQ 字段中指定 `?`，它就会使用软件配置。

要么把卡上的跳线移到硬配置设置（必要时修改内核设置），要么在 UserConfig 中把 IRQ 指定为 `-1`，或在内核配置文件中指定 `?`。这会告诉内核使用软配置。

另一种可能是你的卡使用 IRQ 9，该中断与 IRQ 2 共用，常常是问题的根源（尤其是当你的 VGA 卡也使用 IRQ 2 时！）。只要有可能，就不要使用 IRQ 2 或 9。

**4.2.7.** 我在 IBM ThinkPad (tm) 笔记本电脑上用安装软盘引导，键盘全乱了。

较旧的 IBM 笔记本电脑使用非标准键盘控制器，因此必须让键盘驱动（`atkbd0`）进入一种在 ThinkPad 上可用的特殊模式。在 UserConfig 中把 `atkbd0` 的“Flags”改为 `0x4`，应该就能正常工作。（在 Input 菜单中查找“Keyboard”。）

**4.2.8.** 我的系统找不到 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，把 Intel EtherExpress 16 卡设置为在地址 `0xD0000` 处进行内存映射，并把映射内存大小设为 32K。

**4.2.9.** 在 EISA HP Netserver 上安装时，检测不到板载 AIC-7xxx SCSI 控制器。

这是已知问题，希望将来能够修复。为了至少能把系统装上，请用 `-c` 选项引导进入 UserConfig，但*不要*使用漂亮的图形模式，而要用朴素的 CLI 模式。输入：

```sh
    eisa 12
    quit
```

（除了 `quit`，你也可以输入 `visual`，然后在图形模式下继续其余的配置会话。）虽然建议编译自定义内核，但 `dset` 现在也能保存这个值。

关于该问题的解释以及如何继续，请参阅 FAQ 主题 3.16。请记住，只要你安装了 `doc` 发行版，就可以在本地系统的 **/usr/share/doc/FAQ** 中找到 FAQ。

**4.2.10.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请引导安装软盘，在出现第一个菜单（选择是否进入内核 UserConfig 模式）时，选择命令行界面（“专家模式”）版本，并在其中输入：

```sh
    flags npx0 1
```

然后照常继续引导。此设置会保存到内核中，因此只需执行一次。

**4.2.11.** 我有这块据说有问题的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

**4.2.12.** 在 Compaq Aero 笔记本上尝试从软盘安装时，出现 `No floppy devices found! Please check ...` 消息。

Compaq 一向与其他系统有些不同：Aero 笔记本不会在 CMOS RAM 中声明其软盘驱动器。因此，软盘驱动会认为没有配置驱动器。请进入 UserConfig 屏幕，把 `fdc0` 设备的 Flags 值设为 `0x1`。这会向驱动假装第一个软盘驱动器（作为 1.44 MB 驱动器）存在，而完全不询问 CMOS。

**4.2.13.** 在 Dell Poweredge XE 上安装时，识别不到 Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）。

使用 EISA 配置实用程序把 DSA 配置为使用 AHA-1540 仿真。此后，FreeBSD 会把 DSA 识别为 Adaptec AHA-1540 SCSI 控制器，irq 为 11、端口为 340。在仿真模式下，系统会使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.2.14.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确检测到它，但卡上的灯不亮，也无法连接网络。

我们不明白为什么会这样，IBM 也不明白（我们问过他们）。这块卡其实是贴有 IBM 标签的标准 Intel EtherExpress Pro/100，这类卡通常工作正常。你可能只会在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换用其他以太网适配器。

**4.2.15.** 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。

Netfinity 3500 的板载以太网存在问题，我们目前还无法查明原因。这可能与该系统的 SMP 功能配置不当有关。你必须安装另一块以太网适配器，并始终避免尝试配置板载适配器。

**4.2.16.** 安装到由 Mylex PCI RAID 控制器管理的磁盘时，系统无法引导（例如出现 `read error` 消息）。

Mylex 驱动存在一个 bug，导致它忽略 BIOS 中的“8GB”几何参数模式设置。请改用 2GB 模式。

本文件及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
