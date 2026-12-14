# FreeBSD 5.2.1-RELEASE amd64 安装说明

- 原文链接：[FreeBSD/amd64 5.2.1-RELEASE Installation Instructions](https://www.freebsd.org/releases/5.2.1R/installation-amd64/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

> 本文简要说明如何安装 FreeBSD/amd64 5.2.1-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节介绍安装全新 FreeBSD 发行版的过程。这些说明着重于获取 FreeBSD 5.2.1-RELEASE 发行版以及开始安装过程。FreeBSD 手册中的 [“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html) 章节提供了关于安装程序本身的更深入信息，包括带截图的引导式操作演示。

如果你是从早期版本的 FreeBSD 升级，请参阅 [第 3 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#UPGRADING) 获取升级说明。

### 1.1 准备工作

最重要的预安装步骤可能是阅读 FreeBSD 提供的各种说明文档。关于本次 FreeBSD 发行版的文档路线图可在 **README.TXT** 中找到，该文件通常与本文档位于同一位置；大多数文档（如发行说明和硬件兼容列表）也可在安装程序的“文档”菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.freebsd.org/) 获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/) 的在线版本。

这套文档看起来可能令人生畏，但花时间阅读它们将以数倍回报。熟悉可用的资源在安装过程中遇到问题时也会有所帮助。

即使最周密的计划有时也会出错，因此如果遇到问题，请参阅 [第 4 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#TROUBLE)，其中包含有价值的故障排除信息。你还应该在安装前阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意特定发行版在此期间报告的任何问题。

> **重要：** 尽管 FreeBSD 尽力防止数据意外丢失，但如果操作失误，仍然极有可能*清除整个磁盘*。在进入最终的 FreeBSD 安装菜单之前，请确保已充分备份所有重要数据。

如果你以前从未安装过 FreeBSD，或即使安装过，“Standard”安装模式最值得推荐，因为它确保你会依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道你想做什么，请使用“Express”或“Custom”安装选项。如果你是在升级现有系统，请使用“Upgrade”选项。

### 1.2 硬件要求

用于 AMD64 的 FreeBSD 需要 Athlon64、Athlon64-FX、Opteron 或更好的处理器才能运行。

如果你的机器基于 nVidia nForce3 Pro-150，你**必须**使用 BIOS 设置禁用 IO APIC。如果没有相应选项，你很可能需要改为禁用 ACPI。Pro-150 芯片组中存在我们尚未找到变通方法的 bug。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；它包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

FreeBSD/amd64 不支持基于软盘的安装。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有 2 种方式从它开始安装：

- 如果你的系统支持可引导 CDROM 介质（通常是一个可在控制器设置菜单中或在某些系统的 PC BIOS 中选择性启用的选项）并且你已启用它，FreeBSD 支持“El Torito”可引导 CD 标准。只需将安装 CD 放入 CDROM 驱动器并引导系统即可开始安装。
- 从每个 FreeBSD 发行版的 `floppies/` 目录构建一套 FreeBSD 引导软盘。要么直接在 DOS 下使用 `makeflp.bat` 脚本，要么阅读[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#FLOPPIES)以了解在不同操作系统下创建可引导软盘的更多信息。然后只需从第一张软盘引导，很快就能进入 FreeBSD 安装程序。

### 1.5 各种安装类型的细节

无论你以何种方式进入初始安装屏幕，都应能按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读“文档”子菜单中的一些文档，以及第一个菜单上的一般“用法”说明。

> **注意：** 如果在某个屏幕卡住，请按 **F1** 键查看与该特定部分相关的联机文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式最值得推荐，因为它确保你会依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道你想做什么，请使用“Express”或“Custom”安装选项。如果你是在升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参见[第 1.4 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台有网络连接的机器上的 CDROM 驱动器中的 FreeBSD 发行 CD，也有几种方法可以实现：

- 如果你能够从某台 FreeBSD 机器的 CDROM 驱动器直接 FTP 安装 FreeBSD，那很简单：只需将以下行添加到密码文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装的机器上，进入 Options 菜单并将 Release Name 设置为 `any`。然后在 ftp 站点菜单中选择“URL”，选择 `FTP` 介质类型并输入 `ftp://machine`。

- 如果你更愿意使用 NFS 将 CDROM 直接导出到你要安装的机器，需要先在（带 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加条目。下面的例子允许机器 `ziggy.foo.com` 在安装期间直接通过 NFS 挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，带 CDROM 的机器还必须配置为 NFS 服务器，如果你不确定如何操作，那么 NFS 安装可能不是你最好的选择，除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并适当配置。假设这部分进展顺利，在安装目标机器时，你可以输入 `cdrom-host:/cdrom` 作为 NFS 安装的路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是由于硬件不受支持，还是纯粹因为你喜欢用困难的方式做事），首先必须准备一些软盘用于安装。

首先，按[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#FLOPPIES)所述制作引导软盘。

其次，请仔细阅读[第 2 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#LAYOUT)，特别注意“发行格式”一节，因为它描述了哪些文件需要放入软盘，哪些可以放心跳过。

接下来，你至少需要足够的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，那么这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘通常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题正是由使用格式不当的介质造成的。为了保险起见，请自己重新格式化。

如果你是从另一台 FreeBSD 机器制作软盘，格式化仍然是个好主意，尽管不必在每张软盘上放 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下命令序列所示：

```sh
# fdformat -f 1440 fd0.1440
# disklabel -w -r fd0.1440 floppy3
# newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，需要把文件复制到上面。发行版文件被切分成大小合适的块，5 块正好能装进一张常规的 1.44MB 软盘。逐张处理你的软盘，尽可能多装文件，直到所有需要的发行版都按这种方式打包完毕。每个发行版应放在软盘上自己的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要：** `bin.inf` 文件也必须放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取和拼接发行版时需要查找多少个额外分片。将发行版放入软盘时，`distname.inf` 文件*必须*占据每个发行版集的第一张软盘。`README.TXT` 中对此也有说明。

进入安装程序的介质选择屏幕后，选择“Floppy”，其余步骤会有提示。

#### 1.5.3 从 DOS 分区安装

要从 MS-DOS 分区安装，你只需将发行版中的文件复制到主 DOS 分区（`C:`）上名为 **FREEBSD** 的目录中。例如，要从 DOS 使用从 CDROM 复制的文件进行 FreeBSD 的最小安装，你可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

假设 `E:` 是你的 CD 挂载的位置。

对于你希望从 DOS 安装（且有足够可用空间）的每个发行版，将其安装到 **C:\FREEBSD** 下的一个目录中——`BIN` 发行版只是最低要求。

复制完目录后，你可以像平常一样从软盘启动安装，并在需要时选择“DOS”作为介质类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是被 tar 到磁带上，因此在获取你感兴趣的所有发行版文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们放到磁带上，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/rsa0 dist1 .. dist2
```

开始安装时，还应确保在某个临时目录（你可以自行选择）中留出足够的空间，以容纳你创建的磁带上的*全部*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预期所需的临时存储空间与你写入磁带的内容一样多。

> **注意：** 开始安装时，磁带必须在从引导软盘引导*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#FLOPPIES)所述创建引导软盘并继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作好引导软盘后，你可以通过串口、并口或以太网这 3 类连接之一，从网络加载其余安装内容。

##### 1.5.5.1 串行端口

SLIP 支持相当简陋，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须硬连线，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨号，或在连接前与链路进行其他交互，我建议改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程中很早就需要这些信息。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，可能可以直接从 ISP 获取此信息。

你还需要知道如何使用特定品牌调制解调器的各种“AT 命令”进行拨号，因为 PPP 拨号器只提供非常简单的终端仿真。

##### 1.5.5.2 并行端口

如果可以使用到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”风格的并行端口电缆安装。并行端口的数据速率远高于串行线路通常所能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并行电缆时，通常不需要使用“真实”IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，你还必须在 TCP/IP 设置屏幕的“ifconfig 额外选项”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的表格作为 FreeBSD 硬件兼容列表的一部分提供（请参见引导软盘上文档菜单中的 `HARDWARE.TXT`，或 CDROM 的顶级目录）。如果你使用受支持的 PCMCIA 以太网卡之一，也请确保在笔记本开机*之前*就已插入。遗憾的是，FreeBSD 目前不支持安装期间 PCMCIA 卡的“热插拔”。

你还需要知道网络上的 IP 地址、子网的 `netmask` 值以及你的机器名。系统管理员可以告诉你哪些值适合你的特定网络设置。如果你打算用名称而不是 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，就是你提供商的 IP 地址）以便与它通信。如果你想通过 HTTP 代理使用 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么真正应该做的是在尝试此类安装*之前*先询问系统管理员。在活动网络上使用随意选择的 IP 地址或子网掩码几乎肯定无法工作，而且很可能会招致系统管理员的说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将你想要的 FreeBSD 发行文件复制到某处服务器上，然后在 NFS 介质选择中指向它。

如果此服务器仅支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在 Options 菜单中设置此选项才能继续安装。

如果你的以太网卡质量不佳、传输速率很慢，你可能还需要切换相应的 Options 标志。

要使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 `/usr/archive/stuff/FreeBSD`，而不仅仅是 `/usr` 或 `/usr/archive/stuff`。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到 `Permission Denied` 消息，那很可能是你没有正确启用此功能。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间的 FTP 站点菜单中提供了几乎适用于世界任何地方的完整合理选项菜单。

如果你要从不在该菜单中的其他 FTP 站点安装，或者你的名称服务器配置有问题，你也可以在该菜单中选择“URL”选项来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，以下内容也可以工作：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/amd64/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，即由服务器发起对客户端的连接。这在大多数防火墙下无法工作，但通常最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下挂起，请尝试此模式。
- FTP 被动：这设置 FTP“被动”模式，防止服务器向客户端打开连接。此选项最适合需要通过不允许在随机端口地址上建立传入连接的防火墙的用户。

  在罕见的情况下，即你的 FTP 代理不经过 HTTP，你可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，*port* 是代理 FTP 服务器的端口号。

#### 1.5.6 串行控制台用户提示

如果你想仅使用串行端口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端仿真程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
1. 拔下键盘（没错，就是这样！），然后在键盘拔下的状态下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。
1. 如果串行控制台上没有任何输出，请重新插上键盘并等待几声蜂鸣。如果你是从 CDROM 引导，听到蜂鸣后立即跳到[第 5 步](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#HITSPACE)。
1. 对于软盘引导，第一声蜂鸣表示要取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，然后按 **Enter** 键并等待下一声蜂鸣。
1. 按下空格键，然后输入

  ```sh
  boot -h
  ```

   现在你肯定应该能在串行端口上看到所有内容。如果仍然不行，请检查串行电缆以及终端仿真程序或实际终端设备的设置。它应设置为 9600 波特、8 位、无奇偶校验。

### 1.6 AMD64 架构用户问答

**1.6.1. [救命！我没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#Q1.6.1.)**

**1.6.2. [我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#Q1.6.2.)**

**1.6.3. [我可以挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#Q1.6.3.)**

**1.6.4. [我可以在 FreeBSD 下运行 DOS 二进制程序吗？](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#Q1.6.4.)**

**1.6.1.** 救命！我没有空间了！我需要先删除所有内容吗？

如果你的机器已经运行 DOS，并且几乎没有可用空间供 FreeBSD 安装，那也不是没救了！你可能会发现 **FIPS** 工具相当有用，它位于 FreeBSD CDROM 的 `tools/` 子目录中，也可从各个 FreeBSD ftp 站点获取。

**FIPS** 允许你将现有的 DOS 分区一分为二，保留原分区，并允许你在第二个空闲分区上安装。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入其余所需信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你会看到原先只有一个 DOS 主分区的地方现在有两个。不要惊慌！你只需删除多余的 DOS 主分区（通过检查其大小确保删对了）。

**FIPS** 目前不支持 NTFS 风格的分区。要拆分此类分区，你需要 **Partition Magic** 之类的商业产品。抱歉，如果你的 Windows 分区占满整个磁盘而又不想从头重装，那就只能这样了。

**1.6.2.** 可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**™ 或 **DoubleSpace**™ 之类的工具，FreeBSD 只能使用文件系统中你保留未压缩的部分。文件系统的其余部分会显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除该文件*，否则你可能会后悔莫及！

如果你希望 DOS 与 FreeBSD 之间通信，最好另建一个未压缩的 DOS 扩展分区用于此目的。

**1.6.3.** 可以挂载我的 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射到其他“片”之后，例如你的 `D:` 盘可能是 `/dev/da0s5`，你的 `E:` 盘是 `/dev/da0s6`，以此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请适当地将 `ad` 替换 `da`。其他方面，挂载扩展分区与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 可以在 FreeBSD 下运行 DOS 二进制文件吗？

BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续开发在许多情况下已经够用，尽管它仍有一些粗糙之处。如果你有兴趣参与这项工作，请发邮件至 [FreeBSD-emulation 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)，表明你愿意加入这项持续进行的努力！

FreeBSD Ports Collection 中的 [emulators/pcemu](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可模拟 8088 以及足够的 BIOS 服务来运行 DOS 文本模式应用程序。它需要 X Window System（XFree86）才能运行。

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

如果你想从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（制作方法请参见[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#FLOPPIES)），引导它们并按提示操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，你还应通读本文件（安装说明）的全部内容。

如果你打算进行其他类型的安装，或只是好奇发行版是如何组织的，下面将更详细地描述其中一些内容：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时存在于 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是可以由几乎所有 Web 浏览器阅读的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
1. `docbook.css` 是层叠样式表（CSS）文件，某些 Web 浏览器用它来格式化 HTML 文档。
1. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被切分成较小的文件，以便（在必要时）轻松装入软盘。
1. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件形式分发——它们可以在发行时或之后通过运行各自的 `install.sh` 脚本安装。
1. `floppies/` 子目录包含软盘安装镜像；使用它们的更多信息可在[第 1.3 节](https://www.freebsd.org/releases/5.2.1R/installation-amd64.html#FLOPPIES)中找到。
1. `packages` 和 `ports` 目录包含 FreeBSD 的软件包和 Ports。软件包可以通过运行以下命令从 packages 目录安装：

  ```sh
  #/stand/sysinstall configPackages
  ```

  也可以通过将 `packages`/ 中的各个文件名传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。
  Ports 可以像其他发行版一样安装，解包后约需 100MB 空间。有关 Ports 的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.freebsd.org/ports/) 获取，或在你安装了 `doc` 发行版的情况下从本地的 `/usr/share/doc/handbook` 获取。

1. 最后，`tools` 目录包含各种用于探测磁盘几何参数、安装引导管理器等的 DOS 工具。它完全是可选的，仅为方便用户而提供。

一个典型的发行目录（例如 `info` 发行版）内部结构如下：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，在怀疑数据损坏时可以使用，仅供参照。实际安装不会使用它，也不需要随其他发行文件一起复制。`info.a*` 文件是分割的 gzip 压缩 tar 文件，其内容可以通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装过程中，安装程序会自动拼接并解压它们。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行版时需要查找多少分片。将发行版放入软盘时，`.inf` 文件*必须*占据每个发行版集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*已解包*发行文件的 MD5 签名，之后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，以验证安装权限和校验和，并对照文件可能发生的任何修改。与 `base` 发行版一起使用时，这是检测系统木马攻击的极佳方法。

最后，`install.sh` 文件供那些想在安装完成后安装发行版的用户使用。例如，要在系统安装后从 CDROM 安装 info 发行版，你可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从较旧版本的 FreeBSD 进行二进制升级的过程。

> **警告**
>
> 尽管 FreeBSD 升级过程尽力防止数据意外丢失，但使用此安装仍然极有可能*清除整个磁盘*！除非你已充分备份所有重要数据文件，否则请不要接受最终的确认请求。

> **重要**
>
> 这些说明假定你使用的是要升级到的 FreeBSD 版本所附带的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会引发问题，并且已知会使系统处于不可用状态。这方面最常见的错误是使用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到更新版本的 FreeBSD。这*不*推荐。

> **警告：** 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 5.2.1-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们可能造成干扰，但二进制升级不会将其删除。一个显著的例子是，旧的 `/usr/include/g++` 目录会导致 C++ 程序编译不正确（或根本无法编译）。
>
> 这些升级说明供从相对较新的 FreeBSD 5-CURRENT 快照升级的用户使用。

### 3.1 引言

升级过程会用对应于新 FreeBSD 发行版的文件替换用户选择的发行版。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过将新版本的组件解压覆盖到旧版本之上来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本来保存：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件对应新版本的副本会被移到 `/etc/upgrade/`。系统管理员可以查阅这些新版本并按需合并各部分。请注意，其中许多文件相互依赖，最好的合并方法是将当前文件中的所有站点特定数据复制到新文件中。

在升级过程中，系统会提示管理员指定一个位置，用于保存 `/etc/` 中的所有文件。如果对其他文件做过本地修改，之后可以从该位置取回。

### 3.2 过程

本节详细介绍升级过程，并特别关注与正常安装有实质差异的步骤。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。虽然升级过程会尽力避免意外失误，但仍有可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称及对应的挂载点，并在此处输入这些挂载点。*切勿*为任何文件系统设置“newfs 标志”，否则会造成数据丢失。

#### 3.2.3 选择发行版集

选择发行版时，对必须选择哪些没有限制。一般原则是：更新时应选择 *base* 发行版，如果已经安装了手册页则选择 *man* 发行版。如果管理员希望增加额外功能，也可以选择原本未安装的其他发行版。

#### 3.2.4 安装之后

安装过程完成后，系统会提示管理员检查新的配置文件。此时应进行检查，确保系统配置有效。尤其应检查 `/etc/rc.conf` 和 `/etc/fstab` 文件。

### 3.3 从源代码升级

对更灵活、更精细的升级方法感兴趣的人，应查看 FreeBSD 手册中的 [The Cutting Edge](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有优势。这与用于跟踪 -STABLE 或 -CURRENT 开发分支的过程大致相同。

**/usr/src/UPDATING** 包含关于从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 中的变更可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在引导软盘的顶级菜单中提供“Fixit”选项。要使用它，你还需要一张按制作引导软盘同样方式生成的 `fixit.flp` 镜像软盘，或“live filesystem” CDROM；通常是多张 FreeBSD 发行 CDROM 中的第二张。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中（在 `stand` 和 `/mnt2/stand` 目录中）有大量可用命令，用于检查、修复和查看文件系统及其内容。使用 fixit 选项需要一定的 UNIX 管理经验。

### 4.2 AMD64 架构用户的常见安装问题

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读 [文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
