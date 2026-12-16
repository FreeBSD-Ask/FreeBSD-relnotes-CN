# FreeBSD 6.2-RELEASE alpha 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

本文简要说明如何安装 FreeBSD/alpha 6.2-RELEASE，特别侧重于获取 FreeBSD 发行版。文中还给出了一些故障排除说明和常见问题解答。

## 1 安装 FreeBSD

本节记录安装新 FreeBSD 发行版的过程。这些说明特别侧重于获取 FreeBSD 6.2-RELEASE 发行版以及开始安装程序的过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了关于安装程序本身的更深入信息，包括带截图的引导式演练。

如果你是从旧版本 FreeBSD 升级，请参阅[第 3 节](#UPGRADING)了解升级说明。

### 1.1 准备工作

安装前最重要的一步，大概就是阅读 FreeBSD 提供的各种说明文档。与本次 FreeBSD 发行版相关的文档路线图可在 `README.TXT` 中找到，它通常与本文件位于同一位置；其中大多数文档，如发行说明和硬件兼容列表，也可在安装程序的“文档”菜单中访问。

请注意，如果你有互联网连接，FreeBSD 的在线版 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这堆文档看起来可能令人生畏，但花时间阅读它们，日后很可能会成倍地省下时间。熟悉有哪些可用资源，在安装过程中遇到问题时也会有所帮助。

再周密的计划有时也会出岔子，所以如果遇到麻烦，请查看[第 4 节](#TROUBLE)，其中包含有价值的故障排除信息。安装之前，你还应阅读更新过的 `ERRATA.TXT` 副本，因为它会提醒你针对此特定发行版在此期间报告的任何问题。

> **重要**
>
> 虽然 FreeBSD 会尽力防止意外丢失数据，但在本次安装中，如果你犯错，仍完全可能**抹掉整个磁盘**。除非你事先已充分备份任何重要数据，否则请不要继续进入最后的 FreeBSD 安装菜单。

### 1.2 硬件要求

Alpha/AXP 平台的 FreeBSD 支持 `HARDWARE.TXT` 中描述的各类平台。

FreeBSD/alpha 需要一块专用磁盘。目前无法与另一个操作系统共用磁盘。该磁盘需要连接到 SRM 固件支持的 SCSI 控制器上；如果你的机器中的 SRM 支持从 IDE 磁盘启动，也可以使用 IDE 磁盘。

根文件系统**必须**是磁盘上的第一个分区（分区 `a`），磁盘才能引导。

你需要适用于你平台的 SRM 控制台固件。在某些情况下，可以在 AlphaBIOS（或 ARC）固件与 SRM 之间切换。在另一些情况下，则需要从厂商网站下载新的固件。

如果你不熟悉为 FreeBSD 配置硬件，务必阅读 `HARDWARE.TXT` 文件；其中包含关于 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常为三张）来开始安装过程。本节简要说明如何从 CDROM 安装或通过互联网创建这些软盘。请注意，在常见的情况下，即从 CDROM 在支持可引导 CDROM 的机器上安装 FreeBSD 时，本节所述的步骤并不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 **floppies/** 目录复制 `boot.flp` 和 `kernX.flp` 镜像（用于 1.44MB 软盘）到实际的软盘上即可。

通过网络获取这些镜像很容易。只需从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 或手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页，下载 `release`**/floppies/boot.flp** 以及全部 `release`**/floppies/kernX.flp** 文件。

准备几张空白、刚格式化过的软盘，将 `boot.flp` 镜像复制到其中一张，其余的 `kernX.flp` 文件复制到其他软盘上。这些镜像**不是** DOS 文件。你不能像普通文件那样简单地将它们复制到 DOS 或 UFS 软盘上，而需要在 DOS 下用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 **tools** 目录）或 UNIX 中的 [dd(1)](http://www.FreeBSD.org/cgi/man.cgi?query=dd&sektion=1&manpath=FreeBSD+6.2-RELEASE) 命令对软盘进行“镜像”复制。

例如，要在 DOS 下制作内核软盘镜像，你可以这样做：

```sh
C> fdimage boot.flp a:
```

前提是你已将 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件你也应做同样的处理。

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

都能很好地工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 进行。如果你有受支持的 CDROM 驱动器以及 FreeBSD 安装 CDROM，就可以直接从 CDROM 引导 FreeBSD。将 CDROM 放入驱动器，输入以下命令开始安装（必要时替换为相应 CDROM 驱动器的名称）：

```sh
>>>boot dka0
```

你也可以从软盘引导安装。应按[第 1.3 节](#FLOPPIES)中的说明，用 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件构建一组 FreeBSD 引导软盘，以开始安装。在 SRM 控制台提示符（`>>>`）下，只需插入 `boot.flp` 软盘并输入以下命令开始安装：

```sh
>>>boot dva0
```

在提示时插入其他软盘，你最终会进入安装程序的第一个屏幕。

### 1.5 各类安装方式的细节

一旦通过某种方式进入初始安装屏幕，你应当能够按照各个菜单提示进行操作。如果你以前从未使用过 FreeBSD 安装程序，建议你还阅读“文档”子菜单中的一些文档，以及首个菜单中的通用“用法”说明。

> **注意**
>
> 如果在某个屏幕卡住了，请按 **F1** 键获取与该部分相关的在线文档。

即使你以前从未安装过 FreeBSD（或者即使安装过），“标准”安装模式也是最值得推荐的，因为它会确保你依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程相当熟悉，并且**确切**知道自己想做什么，请使用“快速”或“自定义”安装选项。如果你要升级现有系统，请使用“升级”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下文列出了从每种介质安装的更多提示。

安装过程完成后，你可以通过在 SRM 提示符下输入类似下面的命令来启动 FreeBSD/alpha：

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

此示例来自一台 Digital Personal Workstation 433au，显示该机器连接了三块磁盘。第一块是名为 `dka0` 的 CDROM，另外两块是磁盘，分别名为 `dkc0` 和 `dkc100`。

你可以用 `-file` 和 `-flags` 选项指定要加载的内核文件以及要使用的引导选项，例如：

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

如果你只是希望从本地 CDROM 驱动器安装，请参阅[第 1.4 节](#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台与你有网络连接的系统的 CDROM 驱动器中的 FreeBSD 发行版 CD，也有几种做法：

- 如果你能从某台 FreeBSD 机器上直接通过 FTP 安装 FreeBSD 的 CDROM 驱动器安装，那相当容易：确保 FTP 服务器正在运行，然后（使用 [vipw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=vipw&sektion=8&manpath=FreeBSD+6.2-RELEASE) 命令）向密码文件中添加以下行：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在你运行安装程序的机器上，进入“选项”菜单，将发行版名称设为 `any`。然后在 FTP 站点菜单中选择“URL”后，选择介质类型 `FTP` 并输入 `ftp://machine`。

  > **警告**
  >
  > 这可能允许本地网络（或互联网）上的任何人对此机器进行“匿名 FTP”连接，而这未必是你想要的。

- 如果你更愿意使用 NFS 将 CDROM 直接导出给你要安装的机器，需要先（在带有 CDROM 驱动器的机器上）向 **/etc/exports** 文件添加条目。以下示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，带有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定如何操作，那么 NFS 安装大概不是你最好的选择，除非你愿意阅读 [rc.conf(5)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.conf&sektion=5&manpath=FreeBSD+6.2-RELEASE) 的相关内容并妥善配置。假设这一步顺利进行，在目标机器安装时，你应能输入 `cdrom-host`**:/cdrom** 作为 NFS 安装的路径，例如 `wiggy`**:/cdrom**。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是由于硬件不受支持，还是只是因为你就喜欢用最难的方式做事），首先必须为安装准备一些软盘。

首先，按[第 1.3 节](#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](#LAYOUT)，特别注意“发行版格式”一节，因为它说明了哪些文件需要放到软盘上，哪些可以放心跳过。

接下来，你至少需要足够的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你是在 DOS 下准备这些软盘，则这些软盘**必须**使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘经常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式化不当的介质。请自己重新格式化一遍，以确保无误。

如果你是从另一台 FreeBSD 机器制作软盘，格式化仍然是个好主意，尽管你不需要在每张软盘上放置 DOS 文件系统。你可以使用 [disklabel(8)](http://www.FreeBSD.org/cgi/man.cgi?query=disklabel&sektion=8&manpath=FreeBSD+6.2-RELEASE) 和 [newfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=newfs&sektion=8&manpath=FreeBSD+6.2-RELEASE) 命令在软盘上建立 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，你需要把文件复制到其中。发行版文件的大小经过设计，一张软盘刚好容纳一个文件。每个发行集应放到软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab` 等。

> **重要**
>
> `bin.inf` 文件还需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取并拼接发行版时还要查找多少个分片。将发行版放到软盘上时，`distname.inf` 文件**必须**占据每个发行集的第一张软盘。

进入安装程序的选择介质屏幕后，选择“软盘”，其余步骤会给出提示。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是被 tar 到磁带上，因此在获取你所需的全部发行集文件后，只需用 [tar(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tar&sektion=1&manpath=FreeBSD+6.2-RELEASE) 将其写入磁带，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

进行安装时，你还应确保在某个临时目录（届时可自行选择）中留出足够空间，以容纳所创建磁带上的**全部**内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预计所需临时存储空间与磁带上写入的内容一样多。

> **注意**
>
> 进行安装时，磁带必须**在**从引导软盘启动**之前**就放入驱动器。否则安装过程的“探测”可能找不到它。

现在按[第 1.3 节](#FLOPPIES)所述制作一张引导软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作好引导软盘后，你可以通过网络加载其余的安装内容，连接方式有三种：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要局限于硬连线，例如连接两台计算机的串行线缆。链路必须是硬连线，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前先与链路对话，则应改用 PPP 工具。

如果你使用 PPP，请确保手边有你的互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程相当早的阶段就会用到。你可能还需要知道自己的 IP 地址，尽管 PPP 支持动态地址协商，如果 ISP 支持，它可能直接从 ISP 那里取得这些信息。

你还需要知道如何使用针对你所用调制解调器品牌的各类“AT 命令”拨出，因为 PPP 拨号器只提供一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑使用“laplink”式并口线缆安装。并口的数据传输速率远高于串行线通常可达到的速率（最高可达 50k/秒），因此安装更快。以这种方式使用点对点并口线缆时，通常不需要使用“真正的” IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置屏幕的“ifconfig 的额外选项”字段中指定 `link0`，以便与 Linux 略有不同的 PLIP 协议兼容。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见的以太网卡；受支持网卡的表格作为 FreeBSD 硬件说明的一部分提供（参见引导软盘上“文档”菜单中或 CDROM 根目录下的 `HARDWARE.TXT`）。如果你使用的是受支持的 PCMCIA 以太网卡之一，还要确保在笔记本电脑开机**之前**就把它插好。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡的“热插拔”。

你还需要知道自己在网络上的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你特定的网络配置。如果你打算用名称而不是 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，就是提供商的 IP 地址）以便与它通信。如果你想通过 HTTP 代理用 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试此类安装之前，你确实应该**先**问问你的系统管理员。在活动网络上使用随意选取的 IP 地址或子网掩码几乎肯定无法工作，而且很可能招来这位系统管理员的一顿说教。

一旦某种网络连接可用，安装即可通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将你想要的 FreeBSD 发行版文件复制到某台服务器上，然后在选择 NFS 介质时指向它。

如果该服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要在“选项”菜单中设置此选项，安装才能继续。

如果你有一块质量较差、传输速率很慢的以太网卡，也许还希望切换相应的“选项”标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行版目录位于 `wiggy`**:/usr/archive/stuff/FreeBSD**，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能采用不同的约定。如果你收到服务器返回的 `Permission Denied` 消息，很可能是你没有正确启用这一项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间的 FTP 站点菜单提供了几乎适用于世界任何地点的合理选择。

如果你要从该菜单未列出的其他 FTP 站点安装，或者在正确配置名称服务器时遇到麻烦，也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的写法也能工作：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/alpha/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这在大多数防火墙下无法工作，但通常在不支持被动模式的旧 FTP 服务器上效果最佳。如果你的连接在被动模式下挂起，请尝试这种模式。
- FTP Passive：此模式设置 FTP 的“被动”模式，阻止服务器向客户端打开连接。此选项最适合需要通过不允许在随机端口地址上建立传入连接的防火墙的用户。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 使用 HTTP 连接到代理，以处理所有 FTP 操作。代理会转换请求并将其发送到 FTP 服务器。这使用户能够穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在罕见的情况下，如果你的 FTP 代理不经过 HTTP，你可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串行控制台用户的提示

如果你想仅使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

- 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
- 拔下键盘（是的，没错！），然后在拔下键盘的情况下，根据你所用安装介质的类型，尝试从软盘或安装 CDROM 启动。
- 如果串行控制台上没有任何输出，请重新插上键盘。如果你是从 CDROM 启动，听到蜂鸣声后立即转到第 5 步。
- 如果从软盘启动，当磁盘访问停止时，插入第一张 `kernX.flp` 软盘并按 **Enter**。当对该磁盘的访问结束后，插入下一张 `kernX.flp` 软盘并按 **Enter**，如此重复，直到插入全部 `kernX.flp` 软盘。当磁盘活动结束后，重新插入 `boot.flp` 软盘并按 **Enter**。
- 听到蜂鸣声后，按数字 **6**，然后输入

  ```sh
  boot -h
  ```

  此时你应该肯定能在串口上看到所有内容了。如果仍然不行，请检查串行线缆，以及终端模拟程序或实际终端设备的设置。它应设置为 9600 波特率、8 位、无校验。

### 1.6 Alpha/AXP 架构用户的问答

#### 1.6.1 我能从 ARC 或 Alpha BIOS 控制台启动吗？

不能。FreeBSD 与 Compaq Tru64 和 VMS 一样，只能从 SRM 控制台启动。

#### 1.6.2 帮助！我没有空间了！我需要先删除所有东西吗？

很遗憾，是的。

#### 1.6.3 我能挂载 Compaq Tru64 或 VMS 扩展分区吗？

目前不能。

#### 1.6.4 支持 Compaq Tru64（OSF/1）二进制程序吗？

FreeBSD 可以使用 [emulators/osf1_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/osf1_base/pkg-descr) Port/软件包很好地运行 Tru64 应用程序。

#### 1.6.5 支持 Linux 二进制程序吗？

FreeBSD 可以借助 [emulators/linux_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base/pkg-descr) Port/软件包运行 AlphaLinux 二进制程序。

#### 1.6.6 支持 NT Alpha 二进制程序吗？

FreeBSD 无法原生运行 NT 应用程序，但它能够挂载 NT 分区。

## 2 发行版格式

典型的 FreeBSD 发行版目录大致如下（确切细节可能因版本、架构和其他因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

这些相同的文件也包含在多盘套装的第一张 CDROM 中，但它们在光盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行版文件外还包含一个“live 文件系统”。live 文件系统在修复或排查现有 FreeBSD 安装时很有用（如何使用请参见[第 4 节](#TROUBLE)）。

无法从 CDROM 介质启动（但能以其他方式读取 CDROM）的用户会特别关注 **floppies** 目录。从 **floppies** 目录生成一组 1.44MB 引导软盘很容易（操作说明见[第 1.3 节](#FLOPPIES)），并可用它们从 CDROM、FTP 或 NFS 开始安装。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还建议你阅读本文件（安装说明）的全部内容。

如果你正在进行其他类型的安装，或者只是好奇发行版是如何组织的，下面会更详细地描述其中一些项目：

- `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版可能还包含其他格式的文档，如 PDF 或 PostScript。
- `docbook.css` 是某些 Web 浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。
- `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 自身的主要发行组件，并被拆分为较小的文件，以便（必要时）轻松装入软盘。
- `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含用于兼容旧发行版的发行集，以单个 gzip 压缩的 tar 文件分发——它们可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。
- **floppies/** 子目录包含软盘安装镜像；使用它们的更多信息见[第 1.3 节](#FLOPPIES)。
- `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可以从 packages 目录通过运行以下命令安装软件包：

  ```sh
  # sysinstall configPackages
  ```

  也可以通过将 `packages`/ 中的各个文件名提供给 [pkg_add(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_add&sektion=1&manpath=FreeBSD+6.2-RELEASE) 命令来安装软件包。

  Ports 集合可以像其他任何发行集一样安装，解压后约需 190MB。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取；如果你已安装 `doc` 发行集，也可在本地从 **/usr/share/doc/handbook** 获取。
- 最后，`tools` 目录包含各种 DOS 工具，用于探测磁盘几何参数、安装引导管理器等。它完全是可选的，只是为了方便用户而提供。

典型的发行版目录（例如 `info` 发行集）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，以备怀疑数据损坏时使用，仅供参照。实际安装过程并不使用它，也不需要随其余发行版文件一起复制。`info.a*` 文件是拆分并 gzip 压缩的 tar 文件，其内容可通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，安装程序会自动拼接并解压它们。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取并拼接发行版时要查找多少个分片。将发行版放到软盘上时，`.inf` 文件**必须**占据每个发行集的第一张软盘！

`info.mtree` 文件是另一个非必需的文件，供用户参考。它包含**解压后**发行版文件的 MD5 签名，日后可与 [mtree(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mtree&sektion=8&manpath=FreeBSD+6.2-RELEASE) 程序一起使用，以校验安装权限和校验和，检查文件是否被改动。用于 `base` 发行集时，这是检测系统遭受木马攻击的极佳方法。

最后，`install.sh` 文件供那些想在安装时点之后安装发行集的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行集，你可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从旧版本 FreeBSD 进行二进制升级的步骤。

> **警告**
>
> 虽然 FreeBSD 升级程序会尽力防止意外丢失数据，但本次安装仍完全可能**抹掉整个磁盘**！除非你已充分备份任何重要数据文件，否则请不要接受最后的确认请求。

> **重要**
>
> 这些说明假定你使用的是与你要升级到的 FreeBSD 版本一同提供的 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.2-RELEASE) 版本。使用版本不匹配的 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.2-RELEASE) 几乎肯定会引发问题，而且已知会让系统陷入无法使用的状态。这方面最常犯的错误，是从现有安装中使用旧的 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.2-RELEASE) 副本来升级到更新的 FreeBSD 版本。这**不**被推荐。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 6.2-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们的存在可能造成破坏，但二进制升级不会将其删除。一个显著例子是旧的 **/usr/include/g++** 目录会导致 C++ 程序编译不正确（或完全无法编译）。
>
> 这些升级说明供从相对较新的 FreeBSD 6.2-STABLE 快照升级的用户使用。

### 3.1 引言

升级过程会用与新 FreeBSD 发行版对应的发行集替换用户所选的发行集。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

打算升级的管理员应鼓励在开始升级之前通读本节全部内容。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行集的升级是通过将新版本的组件解压覆盖到旧版本之上来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的旧版本来保持：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

与新版对应的这些文件版本会被移动到 **/etc/upgrade/**。系统管理员可以细看这些新版本，并按需合并各部分。注意其中许多文件相互依赖，最好的合并做法是将当前文件中的所有站点特定数据复制到新文件中。

在升级过程中，管理员会被要求指定一个位置，用于保存 **/etc/** 中的所有文件。如果其他文件被本地修改过，之后也可以从该位置取回。

### 3.2 步骤

本节详述升级过程。特别注意与常规安装有实质不同的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。虽然升级过程尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入 disklabel 编辑器时，会列出所选磁盘的文件系统设备。在开始升级之前，管理员应记下设备名和对应的挂载点。这些挂载点应在此处输入。**不要**为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行集

选择发行集时，对必须选哪些没有限制。一般而言，更新时应选择 `base` 发行集；如果已安装手册页，还应选择 `man` 发行集。如果管理员希望增加额外功能，也可以选择原先未安装的其他发行集。

#### 3.2.4 安装之后

安装过程完成后，管理员会被要求检查新的配置文件。此时应进行检查，确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更完善的升级方式感兴趣，请参阅 FreeBSD 手册中的[前沿技术](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络及其他更复杂的安装有其优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 的更改所引发的、可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.2-RELEASE) 安装程序主菜单中提供“fixit”选项。它提供一个带有 FreeBSD 基本系统中常用程序的 shell；这个环境对修复或排查现有 FreeBSD 安装很有用。要使用 fixit 模式，你还需要 `fixit.flp` 软盘（制作方式与引导软盘相同）或“live 文件系统”CDROM。在多盘 FreeBSD 发行版中，live 文件系统镜像通常位于安装光盘上。请注意，使用 fixit 选项需要一定的 UNIX 系统管理经验。

通常有两种进入 fixit 模式的方式。能够从 FreeBSD 安装 CDROM 启动的用户应这样做，然后从 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.2-RELEASE) 主菜单选择“fixit”项。接着在 fixit 菜单中选择“CDROM/DVD”选项。

无法从 CDROM 启动、但能从软盘启动的用户需要多几个步骤。除安装所需的 `boot.flp` 和 `kernX.flp` 软盘外，还要像其他软盘一样制作 `fixit.flp` 软盘。按照从软盘启动安装程序的说明操作，直到出现 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.2-RELEASE) 主菜单。此时从主菜单选择“fixit”项。然后在 fixit 菜单中选择“软盘”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘两种 fixit 环境相似但不完全相同。两者都提供一个 shell，其中带有多种可用于检查、修复和查看文件系统及其内容的命令。CDROM 版的 fixit 通过 live 文件系统提供 FreeBSD 基本系统中的所有命令和程序。相比之下，由于空间限制，软盘版 fixit 环境只能提供一部分命令。

在软盘版 fixit 中，一些独立的实用程序位于 `/stand` 或 `/mnt2/stand`。在 CDROM 版 fixit 中，同样的程序位于 `/stand` 或 `/mnt2/rescue`（此外，live 文件系统中的其余程序可在 `/mnt` 下找到）。

### 4.2 Alpha/AXP 架构用户的常见安装问题

---

本文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 6.2-STABLE 用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
