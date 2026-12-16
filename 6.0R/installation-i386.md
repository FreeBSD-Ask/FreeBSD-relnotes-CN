# FreeBSD 6.0-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

本文简要说明如何安装 FreeBSD/i386 6.0-RELEASE，特别着重于获取 FreeBSD 发行版。文中还给出了一些故障排除说明和常见问题解答。

## 1 安装 FreeBSD

本节记述安装新 FreeBSD 发行版的过程。这些说明特别着重于获取 FreeBSD 6.0-RELEASE 发行版以及开始安装的过程。《FreeBSD 手册》中的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了关于[安装程序](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)本身的更深入信息，包括带截图的引导式演练。

如果你要从早期版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#UPGRADING)了解升级说明。

### 1.1 准备工作

安装前最重要的步骤大概是阅读 FreeBSD 随附的各种说明文档。本 FreeBSD 发行版相关文档的路线图见 `README.TXT`，它通常与本文件位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可在安装程序的 Documentation 菜单中访问。

请注意，如果你有互联网连接，FreeBSD 的 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)在线版本也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这组文档可能看起来令人生畏，但花时间阅读它们很可能物超所值。熟悉有哪些可用资源，在安装期间遇到问题时也会有所帮助。

再周密的计划有时也会出错，因此如果遇到问题，请参阅[第 4 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。安装前你还应阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意此发行版在此期间报告的任何问题。

> **重要：** 虽然 FreeBSD 会尽力防止意外数据丢失，但如果操作失误，此安装过程仍然完全可能*抹掉整个磁盘*。在妥善备份任何重要数据之前，请不要继续进入最后的 FreeBSD 安装菜单。

### 1.2 硬件要求

i386 上的 FreeBSD 需要 486 或更好的处理器，以及至少 24 MB 内存。最小安装也需要至少 150MB 的可用硬盘空间。有关缩小现有 DOS 分区以便安装 FreeBSD 的方法，请参见下文。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；它包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘映像说明

根据你选择安装 FreeBSD 的方式，你可能需要创建一组软盘（通常三张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从互联网创建这些软盘。请注意，在常见的从 CDROM 安装 FreeBSD 的情况下，如果机器支持可引导 CDROM，则无需执行本节所述的步骤，可以跳过。

对大多数 CDROM 或网络安装而言，你只需把 `floppies/` 目录中的 `boot.flp` 和 `kernX.flp` 映像（用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些映像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册中 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或从 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页获取 `release/floppies/boot.flp` 以及所有 `release/floppies/kernX.flp` 文件。

准备几张空白、刚格式化好的软盘，将 `boot.flp` 映像复制到其中一张，将 `kernX.flp` 文件复制到其余软盘上。这些映像*不是* DOS 文件。你不能把它们当作普通文件简单地复制到 DOS 或 UFS 软盘上，而需要在 DOS 下使用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录），或在 UNIX 中使用 [dd(1)](http://www.FreeBSD.org/cgi/man.cgi?query=dd&sektion=1&manpath=FreeBSD+6.0-RELEASE) 命令，把它们“映像”复制到软盘上。

例如，要在 DOS 下创建内核软盘映像，可以这样做：

```sh
C> fdimage boot.flp a:
```

假设你已将 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件也应照此办理。

如果你在 UNIX 机器上创建启动软盘，可能会发现：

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

都能正常工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有两种从它开始安装的方式：

- 如果你的系统支持可引导 CDROM 介质的“CDBOOT”标准，且已启用从 CD 引导，只需将 FreeBSD 安装 CD 放入 CDROM 驱动器并引导系统即可开始安装。

- 从每个 FreeBSD 发行版的 `floppies/` 目录构建一组 FreeBSD 启动软盘。阅读[第 1.3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FLOPPIES)了解在不同操作系统下创建可引导软盘的更多信息。然后从第一张软盘引导，应该很快就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或计算机不支持从 CDROM 引导），而想简单地通过 PPP、SLIP 或专线连接从网络安装，应按照[第 1.3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FLOPPIES)中的说明，使用 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件构建一组 FreeBSD 启动软盘来开始安装。使用 `boot.flp` 磁盘重新启动计算机；在提示时插入其他磁盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FTPNFS)获取通过 FTP 或 NFS 安装的其他提示。

### 1.5 各种安装类型的细节

一旦以某种方式进入初始安装画面，你应该就能按照各种菜单提示操作。如果你以前从未使用过 FreeBSD 安装程序，也建议阅读 Documentation 子菜单中的部分文档，以及第一个菜单中的通用“Usage”说明。

> **注意：** 如果某个画面卡住了，按 `F1` 键可查看与该部分相关的在线文档。

无论你以前是否安装过 FreeBSD，“Standard”安装模式都是最推荐的，因为它确保你沿途访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道自己想做什么，请使用“Express”或“Custom”安装选项。如果你要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质安装的进一步提示。

#### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台有网络连接的系统的 CDROM 驱动器中的 FreeBSD 发行版 CD，也有几种方法：

- 如果你能够从某台 FreeBSD 机器的 CDROM 驱动器直接通过 FTP 安装 FreeBSD，那就很简单：确保 FTP 服务器正在运行，然后只需将以下行添加到口令文件中（使用 [vipw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=vipw&sektion=8&manpath=FreeBSD+6.0-RELEASE) 命令）：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，转到 Options 菜单并将 Release Name 设置为 `any`。然后可以在 ftp 站点菜单中选择“URL”，选择媒体类型 `FTP`，并输入 `ftp://machine`。

  > **警告：** 这可能允许本地网络（或互联网）上的任何人对此机器发起“匿名 FTP”连接，这或许并非你所愿。

- 如果你更愿意使用 NFS 将 CDROM 直接导出到要安装的机器，首先需要在（有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加一个条目。下面的示例允许机器 `ziggy.foo.com` 在安装期间直接通过 NFS 挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，带有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定如何配置，那么除非你愿意研读 [rc.conf(5)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.conf&sektion=5&manpath=FreeBSD+6.0-RELEASE) 并进行适当配置，否则 NFS 安装可能不是最佳选择。假设这部分顺利进行，在安装目标机器时，你可以将 `cdrom-host:/cdrom` 作为 NFS 安装的路径输入，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（因为硬件不受支持，或只是因为你喜欢以困难的方式做事），必须先准备一些软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FLOPPIES)所述制作启动软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#LAYOUT)，并特别注意“发行版格式”部分，因为它说明哪些文件需要放到软盘上、哪些可以安全跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，则这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘经常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式不正确介质。请自己重新格式化，以确保无误。

如果你从另一台 FreeBSD 机器创建软盘，格式化仍然是个好主意，尽管你不需要在每张软盘上放 DOS 文件系统。你可以使用 [disklabel(8)](http://www.FreeBSD.org/cgi/man.cgi?query=disklabel&sektion=8&manpath=FreeBSD+6.0-RELEASE) 和 [newfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=newfs&sektion=8&manpath=FreeBSD+6.0-RELEASE) 命令在软盘上建立 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，你需要把文件复制到上面。发行版文件的大小经过安排，使一张软盘恰好容纳一个文件。每个发行版应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要：** `bin.inf` 文件也需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取并拼接发行版时需要查找多少个额外的分片。将发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集的第一张软盘。

进入安装程序的 Media 画面后，选择“Floppy”，其余步骤会有提示。

#### 1.5.3 从 DOS 分区安装

要从 MS-DOS 分区安装，你只需把发行版文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要用从 CDROM 复制的文件从 DOS 进行 FreeBSD 的最小安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

这里假定 `E:` 是你的 CD 挂载的位置。

你可以从 DOS 安装任意多个发行版（只要有足够的空闲空间），每个都装在 `C:\FREEBSD` 下的一个目录中——`BIN` 发行版只是最低要求。

复制好这些目录后，你可以像平常一样从软盘启动安装，并在需要时选择“DOS”作为介质类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是简单地用 tar 打包到磁带上，因此在获取了你感兴趣的所有发行版文件之后，只需使用 [tar(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tar&sektion=1&manpath=FreeBSD+6.0-RELEASE) 把它们写到磁带上，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

进行安装时，你还应确保在某个临时目录（你可以自行选择）中留出足够空间，以容纳所创建磁带的*完整*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。预计所需的临时存储空间与你写到磁带上的内容一样多。

> **注意：** 进行安装时，磁带必须*在*从启动软盘引导*之前*放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FLOPPIES)所述制作启动软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作好启动软盘后，你可以通过串口、并口或以太网这三种连接之一，从网络加载其余的安装内容。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线连接，例如两台计算机之间的串行电缆。连接必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接之前以其他方式与链路对话，则应改用 PPP 工具。

如果你使用 PPP，请确保手边有你的互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程的早期就会用到。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，它可能可以直接从 ISP 那里获得这些信息。

你还需要知道如何针对你所用品牌的调制解调器使用各种“AT 命令”拨号，因为 PPP 拨号器只提供了一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有一条硬连线连接到另一台 FreeBSD 或 Linux 机器，你也可以考虑通过“laplink”式并口电缆安装。并口的数据传输速率远比串口通常能达到的高（最高 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不需要“真正的” IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（例如 **10.0.0.1**、**10.0.0.2** 等）。

> **重要：** 如果你使用 Linux 机器而非 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置画面的“extra options for ifconfig”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见的以太网卡；受支持网卡表见 FreeBSD 硬件兼容列表（参见启动软盘上 Documentation 菜单中或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡之一，还要确保在笔记本电脑开机*之前*就把它插好。遗憾的是，FreeBSD 目前不支持在安装期间“热插拔” PCMCIA 卡。

你还需要知道自己在网络上的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你特定的网络设置。如果你要用名称而不是 IP 地址来引用其他主机，还需要名称服务器，可能还需要网关地址（如果你使用 PPP，那就是你提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理以 FTP 方式安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那就真的应该在尝试这种安装方式*之前*先去问系统管理员。在运行中的网络上随便选一个 IP 地址或子网掩码几乎肯定不会奏效，而且很可能招来那位管理员的一顿训话。

一旦某种网络连接工作正常，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需把你想要的 FreeBSD 发行版文件复制到某台服务器上，然后把 NFS 介质选择指向它即可。

如果这台服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要在 Options 菜单中设置此选项，才能继续安装。

如果你的以太网卡质量不佳、传输速率很慢，你可能还想切换相应的 Options 标志。

要使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行版目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，则 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你收到服务器返回的 `Permission Denied` 消息，那很可能是因为没有正确启用此项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中提供了几乎适用于世界任何地方的完整合理选择菜单。

如果你从该菜单中未列出的其他 FTP 站点安装，或者在正确配置名称服务器时遇到困难，也可以通过选择该菜单中的“URL”项来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也能用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。它无法穿过大多数防火墙，但通常最适合不支持被动模式的旧 FTP 服务器。如果被动模式下连接挂起，请试试这个。

- FTP Passive：此项设置 FTP 的“被动”模式，阻止服务器向客户端发起连接。对于需要穿过不允许在随机端口地址上建立传入连接的防火墙的用户，此选项最佳。

- FTP via an HTTP proxy：此选项指示 FreeBSD 使用 HTTP 连接代理来执行所有 FTP 操作。代理会转换请求并转发给 FTP 服务器。这允许用户穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  罕见情况下，如果你有一个不经过 HTTP 的 FTP 代理，可以这样指定 URL：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想只通过串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。

2. 拔掉键盘（没错，就是这样！），然后在键盘拔掉的状态下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。

3. 如果串口控制台上没有任何输出，请重新插上键盘。如果你从 CDROM 引导，请在听到蜂鸣声后立即转到[第 5 步](https://www.freebsd.org/releases/6.0R/installation-i386.html#HITSPACE)。

4. 如果从软盘引导，当磁盘访问停止时，插入第一张 `kernX.flp` 磁盘并按 **Enter**。当此磁盘访问结束后，插入下一张 `kernX.flp` 磁盘并按 **Enter**，如此反复，直到所有 `kernX.flp` 磁盘都已插入。磁盘活动结束后，重新插入 `boot.flp` 软盘并按 **Enter**。

5. 听到蜂鸣声后，按数字键 **6**，然后输入：

   ```sh
   boot -h
   ```

   此时你应该肯定能在串口上看到所有内容了。如果仍然不行，请检查串行线缆，以及终端模拟程序或实际终端设备的设置。它应设置为 9600 波特率、8 位、无校验。

### 1.6 i386 架构用户的问答

#### 1.6.1 帮助！我没有空间了！我需要先删除所有东西吗？

如果你的机器已经在运行 DOS，并且几乎没有或完全没有可用空间供 FreeBSD 安装，那也不必绝望！你可能会发现 FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD ftp 站点上提供的 **FIPS** 工具相当有用。

**FIPS** 允许你将现有 DOS 分区一分为二，保留原分区，并让你在第二个空闲分区上安装。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入所需的其余信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你实际上会看到原先只有一个 DOS 主分区的地方现在有两个。不必惊慌！你只需删除多余的 DOS 主分区即可（通过检查其大小确保删的是对的那个）。

**FIPS** 目前*不能*处理 NTFS 风格的分区。要拆分这类分区，你需要 **Partition Magic** 之类的商业软件。抱歉，如果你的 Windows 分区占满了整块磁盘而又不想从头重装，那也只能如此。

**FIPS** 不能在 DOS 扩展分区上工作。支持 Windows 95/98/ME 的 FAT32 主分区。

#### 1.6.2 我能在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不能。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用你未压缩的那部分文件系统。其余部分将显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你大概会后悔莫及！

如果你有此需求，更好的做法大概是另建一个未压缩的 DOS 扩展分区，用它在 DOS 与 FreeBSD 之间通信。

#### 1.6.3 我能挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射在其他“slice”之后，例如你的 `D:` 盘可能是 `/dev/da0s5`，`E:` 盘是 `/dev/da0s6`，依此类推。当然，此例假定你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `da` 换成 `ad`。除此之外，挂载扩展分区的方式与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

#### 1.6.4 我能在 FreeBSD 下运行 DOS 二进制程序吗？

在 BSDI 的 [doscmd(1)](http://www.FreeBSD.org/cgi/man.cgi?query=doscmd&sektion=1&manpath=FreeBSD+6.0-RELEASE) 工具上持续进行的工作在许多情况下已足够使用，尽管它仍有一些粗糙之处。FreeBSD Ports 集合中有 [emulators/doscmd](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/doscmd/pkg-descr) Port/软件包。如果你有兴趣参与这项工作，请向 [FreeBSD 模拟邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)发送邮件，说明你有意加入这项持续进行的工作！

FreeBSD Ports 集合中的 [emulators/pcemu](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包模拟 8088 及足够的 BIOS 服务，可运行 DOS 文本模式应用程序。它需要 X Window 系统（XFree86）才能运行。

#### 1.6.5 我能在 FreeBSD 下运行 Microsoft Windows 应用程序吗？

FreeBSD Ports 集合中有若干 Port/软件包可以让你使用许多 Windows 应用程序。[emulators/wine](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/wine/pkg-descr) Port/软件包在 FreeBSD 之上提供了一层兼容层，使许多 Windows 应用程序可以在 X Windows（XFree86）中运行。

#### 1.6.6 我能在 FreeBSD 下运行其他操作系统吗？

同样，FreeBSD Ports 集合中有若干 Port/软件包模拟“虚拟机”，允许其他操作系统在 FreeBSD 之上运行。[emulators/bochs](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/bochs/pkg-descr) Port/软件包允许在 FreeBSD 桌面的窗口中运行 Microsoft Windows、Linux，甚至其他 FreeBSD 副本。[emulators/vmware2](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/vmware2/pkg-descr) 和 [emulators/vmware3](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/vmware3/pkg-descr) Port/软件包允许商业 VMware 虚拟机软件在 FreeBSD 上运行。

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

这些相同的文件也包含在多盘套装的第一张 CDROM 中，但它们在光盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行版文件外还包含一个“live 文件系统”。live 文件系统在修复或排查现有 FreeBSD 安装时很有用（如何使用请参见[第 4 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#TROUBLE)）。

无法从 CDROM 介质引导（但能以其他方式读取 CDROM）的用户会特别关注 `floppies` 目录。从 `floppies` 目录生成一组 1.44MB 启动软盘很容易（操作说明见[第 1.3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FLOPPIES)），并可用它们从 CDROM、FTP 或 NFS 开始安装。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还建议你阅读本文件（安装说明）的全部内容。

如果你正在进行其他类型的安装，或者只是好奇发行版是如何组织的，下面会更详细地描述其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版可能还包含其他格式的文档，如 PDF 或 PostScript。

2. `docbook.css` 是某些 Web 浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。

3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 自身的主要发行组件，并被拆分为较小的文件，以便（必要时）轻松装入软盘。

4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含用于兼容旧发行版的发行集，以单个 gzip 压缩的 tar 文件分发——它们可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。

5. `floppies/` 子目录包含软盘安装映像；使用它们的更多信息见[第 1.3 节](https://www.freebsd.org/releases/6.0R/installation-i386.html#FLOPPIES)。

6. `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可以从 packages 目录通过运行以下命令安装软件包：

   ```sh
   # /stand/sysinstall configPackages
   ```

   也可以通过将 `packages`/ 中的各个文件名传给 [pkg_add(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_add&sektion=1&manpath=FreeBSD+6.0-RELEASE) 命令来安装软件包。

   Ports 集合可以像任何其他发行版一样安装，解包后约需 190MB。有关 Ports 集合的更多信息可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取；如果你安装了 `doc` 发行版，也可以在本地 **/usr/share/doc/handbook** 中找到。

7. 最后，`tools` 目录包含各种 DOS 工具，用于发现磁盘几何参数、安装引导管理器等。它完全是可选的，只是为了方便用户而提供。

典型的发行版目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含各文件的 MD5 签名，供怀疑数据损坏时使用，纯粹供参考。实际安装过程不使用它，也无需随其余发行版文件一起复制。`info.a*` 文件是拆分后的 gzip 压缩 tar 文件，其内容可以通过以下命令查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，它们会由安装过程自动拼接并解包。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取并拼接发行版时需要查找多少个分片。将发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行版文件的 MD5 签名，日后可以用 [mtree(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mtree&sektion=8&manpath=FreeBSD+6.0-RELEASE) 程序来对照文件的任何可能改动，验证安装权限和校验和。配合 `base` 发行版使用时，这是检测系统是否遭受特洛伊木马攻击的极佳方法。

最后，`install.sh` 文件供那些想在安装之后安装发行版的人使用。例如，要在系统安装完成后从 CDROM 安装 info 发行版，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从旧版本 FreeBSD 进行二进制升级的步骤。

> **警告：** 虽然 FreeBSD 升级过程会尽力防止意外数据丢失，但此安装过程仍然完全可能*抹掉整个磁盘*！除非你已充分备份任何重要数据文件，否则请不要接受最后的确认请求。

> **重要：** 这些说明假定你使用的是打算升级到的 FreeBSD 版本所附带的 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.0-RELEASE)。使用版本不匹配的 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.0-RELEASE) 几乎肯定会导致问题，并且已知会使系统陷入无法使用的状态。这方面最常见的错误，是使用现有安装中的旧 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.0-RELEASE) 副本来升级到更新的 FreeBSD 版本。这*不*被推荐。

> **警告：** 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 6.0-RELEASE。FreeBSD 4-STABLE 中存在某些文件，它们的存在可能造成干扰，但二进制升级不会将其删除。一个明显的例子是旧的 **/usr/include/g++** 目录会导致 C++ 程序编译不正确（或根本无法编译）。

> 这些升级说明供从相对较新的 FreeBSD 6-STABLE 快照升级的用户使用。

### 3.1 引言

升级过程会用新 FreeBSD 发行版对应的发行组件替换用户选定的发行组件。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

考虑升级的管理员，欢迎在开始升级前完整研读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过将新版本的组件解包覆盖到旧版本之上来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本来保存：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件对应新版本的副本会被移到 **/etc/upgrade/** 中。系统管理员可以研读这些新版本，并按需合并各部分。请注意，其中许多文件相互依赖，最好的合并方法是把当前文件中所有特定于本站点的数据复制到新文件中。

在升级过程中，系统会提示管理员选择一个位置，用于保存 **/etc/** 中的所有文件。如果其他文件做了本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详细介绍升级步骤。特别关注与普通安装有显著差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。虽然升级过程会尽力防止意外错误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出指定磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称及对应的挂载点。应在此处输入这些挂载点。*不要*为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行组件

选择发行组件时，对必须选择哪些没有限制。一般规则是：更新时应选择 `base` 发行版，如果已安装手册页，还应选择 `man` 发行版。如果管理员希望增加额外功能，也可以选择原本未安装的其他发行组件。

#### 3.2.4 安装之后

安装过程完成后，系统会提示管理员检查新的配置文件。此时应进行检查，以确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更精细的升级方式感兴趣，请参阅《FreeBSD 手册》中的 [The Cutting Edge](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。这一过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络环境和其他更复杂的安装有其优势。其步骤与跟踪 -STABLE 或 -CURRENT 开发分支大致相同。

**/usr/src/UPDATING** 包含从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 的变更可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.0-RELEASE) 安装程序顶部菜单中提供了“fixit”选项。它提供一个带有 FreeBSD 基本系统常用程序的 shell；这一环境可用于修复或排查现有的 FreeBSD 安装。要使用 fixit 模式，你还需要在 `fixit.flp` 软盘（按与启动软盘相同的方式生成）或“live 文件系统”CDROM 二者中选其一。在多盘 FreeBSD 发行版中，live 文件系统映像通常位于安装盘上。请注意，使用 fixit 选项需要具备一定的 UNIX 系统管理经验。

一般来说，调用 fixit 模式有两种方式。能从 FreeBSD 安装 CDROM 引导的用户，应当这样做，然后从 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.0-RELEASE) 主菜单中选择“fixit”项。然后在 fixit 菜单中选择“CDROM/DVD”选项。

不能从 CDROM 引导、但能从软盘引导的用户则需要多几个步骤。除安装所需的 `boot.flp` 和 `kernX.flp` 磁盘外，还要像其他软盘一样创建 `fixit.flp` 软盘。按照从软盘引导安装程序的说明操作，直到出现 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+6.0-RELEASE) 主菜单。此时，从主菜单选择“fixit”项。然后在 fixit 菜单中选择“Floppy”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘两种 fixit 环境相似但不完全相同。两者都提供一个 shell，其中带有多种可用于检查、修复和查看文件系统及其内容的命令。CDROM 版的 fixit 通过 live 文件系统提供 FreeBSD 基本系统中的所有命令和程序。相比之下，由于空间限制，软盘版 fixit 环境只能提供一部分命令。

在软盘版 fixit 中，一些独立的实用程序位于 **/stand** 或 **/mnt2/stand**。在 CDROM 版 fixit 中，同样的程序位于 **/stand** 或 **/mnt2/rescue**（此外，live 文件系统中的其余程序可在 **/mnt** 下找到）。

### 4.2 i386 架构用户的常见安装问题

#### 4.2.1 我的系统在启动探测硬件时卡住，或安装时行为怪异，或软盘驱动器没有被探测到。

FreeBSD 5.0 及更高版本在 i386、amd64 和 ia64 平台上，如果启动时检测到系统 ACPI 服务，就会大量利用它来协助系统配置。不幸的是，ACPI 驱动以及系统主板和 BIOS 中仍存在一些缺陷。可以在第三阶段引导加载程序中设置“hint.acpi.0.disabled”提示来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

每次系统启动时此设置都会重置，因此有必要将 `hint.acpi.0.disabled="1"` 添加到 **/boot/loader.conf** 文件中。关于引导加载程序的更多信息可在 FreeBSD 手册中找到。

#### 4.2.3 我的传统 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不能了。发生了什么？

一些设备驱动（如 matcd）因缺乏维护或其他原因而随时间被移除。其他驱动仍然存在，但由于其侵入性的硬件探测例程而被禁用。以下 ISA 设备驱动属于此类，可以在第三阶段引导加载程序中重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。要这样做，请在加载程序的 10 秒倒计时期间停止它，并在提示符下输入：

```sh
unset hint.foo.0.disabled
```

其中 `foo` 是要重新启用的驱动名。也可以通过编辑 **/boot/device.hints** 文件并移除相应的“disabled”条目来永久设置。

#### 4.2.4 安装 FreeBSD 后第一次从硬盘启动时，内核加载并探测了我的硬件，但停在了类似这样的消息上：

```sh
changing root device to ad1s1a panic: cannot mount root
```

出了什么问题？我该怎么办？

启动帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

这是一个长期存在的问题，出现在引导盘不是系统中第一块盘的情况下。BIOS 使用的编号方案与 FreeBSD 不同，而要弄清哪个编号对应哪个，很难做到正确。

在引导盘不是系统中第一块盘的情况下，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情形，两种情形下你都需要告诉 FreeBSD 根文件系统在哪里。做法是指定 BIOS 磁盘号、磁盘类型以及该类型在 FreeBSD 中的磁盘号。

第一种情形是：你有两块 IDE 磁盘，各自配置为其 IDE 总线上的主盘，并且希望从第二块盘启动 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `ad`，FreeBSD 磁盘号为 2，因此你应输入：

```sh
1:ad(2,a)kernel
```

注意，如果主总线上有从盘，则上述做法没有必要（而且实际上是错的）。

第二种情形涉及系统中有一块或多块 IDE 盘时从 SCSI 盘启动。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 盘以及那块 SCSI 盘，SCSI 盘是 BIOS 磁盘 2、类型 `da`、FreeBSD 磁盘号 0，因此你应输入：

```sh
2:da(0,a)kernel
```

以此告诉 FreeBSD 你要从 BIOS 磁盘 2 启动，即系统中第一块 SCSI 盘。如果你只有一块 IDE 盘，则应改用“1:”。

确定正确的值之后，你可以用标准文本编辑器把该命令原样写入 **/boot.config** 文件，就像在提示符下输入一样。除非另有指示，FreeBSD 将使用此文件的内容作为对 `boot:` 提示的默认响应。

#### 4.2.5 安装 FreeBSD 后第一次从硬盘启动时，引导管理器提示每次只在启动菜单打印 `F?`，启动无法继续。

你在安装 FreeBSD 时，分区编辑器中的硬盘几何参数设置不正确。请回到分区编辑器，指定硬盘的实际几何参数。你必须用正确的几何参数从头重新安装 FreeBSD。

如果你完全弄不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何参数，这通常都能奏效。

以下提示已不再推荐，但保留在此供参考：

> 如果你要建立一台真正专用的 FreeBSD 服务器或工作站，不在乎与 DOS、Linux 或其他操作系统（将来）的兼容性，你也可以选择使用整个磁盘（在分区编辑器中选择“A”），选择 FreeBSD 从第一个扇区到最后一个扇区占据整个磁盘的非标准选项。这样就不必考虑任何几何参数问题，但除非你永远不会在磁盘上运行 FreeBSD 以外的任何东西，否则这多多少少有些局限。

#### 4.2.6 mcd(4) 驱动总是认为它找到了设备，导致我的 Intel EtherExpress 网卡无法工作。

在第三阶段引导加载程序中设置提示“hint.mcd.0.disabled="1"”和“hint.mcd.1.disabled="1"”，以禁用对 `mcd0` 和 `mcd1` 设备的探测。一般而言，你只应保留将要使用的设备在内核中启用。

#### 4.2.7 系统能找到我的 ed(4) 网卡，但我总是收到设备超时错误。

你的网卡所用的 IRQ 可能与 **/boot/device.hints** 文件中指定的不同。ed 驱动默认不使用“软”配置（在 DOS 下用 EZSETUP 输入的值），但如果你在接口的提示中指定 `-1`，它将使用软件配置。

你可以将网卡上的跳线改到硬配置设置（必要时修改内核设置），或者通过设置提示“hint.ed.0.irq="-1"”将 IRQ 指定为 `-1`。这会告诉内核使用软配置。

另一种可能是你的网卡位于 IRQ 9 上，该中断与 IRQ 2 共用，经常是问题的根源（特别是当你的 VGA 卡使用 IRQ 2 时！）。只要可能，就不要使用 IRQ 2 或 9。

#### 4.2.8 我在 IBM ThinkPad (tm) 笔记本电脑上引导安装软盘，键盘完全错乱。

较旧的 IBM 笔记本电脑使用非标准的键盘控制器，因此你必须告诉键盘驱动（atkbd0）进入一种在 ThinkPad 上可用的特殊模式。设置提示“hint.atkbd.0.flags="4"”，它应能正常工作。

#### 4.2.9 我的系统找不到 Intel EtherExpress 16 网卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 网卡设置为在地址 0xD0000 进行内存映射，并将映射内存大小设为 32K。

#### 4.2.10 在 EISA HP Netserver 上安装时，板载的 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能够修复。为了至少能完成系统安装，请在第三阶段加载程序中设置提示“hw.eisa_slots="12"”。

#### 4.2.11 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，发现系统现在在进入安装程序之前就卡住了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请设置提示“hint.npx.0.flags="1"”。

#### 4.2.12 我有这块据说有问题的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

#### 4.2.13 在 Compaq Aero 笔记本电脑上，尝试从软盘安装时出现消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，它们不会在 Aero 笔记本电脑的 CMOS RAM 中公布其软盘驱动器。因此，软盘驱动假定没有配置驱动器。请设置提示“hint.fdc.0.flags="1"”。这会向驱动假装第一台软盘驱动器（作为 1.44 MB 驱动器）存在，而完全不询问 CMOS。

#### 4.2.14 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

请使用 EISA 配置工具将 DSA 配置为 AHA-1540 仿真。之后 FreeBSD 会将 DSA 识别为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下，系统将使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如查看 RAID 健康状况。

#### 4.2.15 我有一块 IBM EtherJet PCI 网卡，fxp(4) 驱动能正确检测到它，但网卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样。IBM 也不明白（我们问过他们）。这块网卡实际上是贴了 IBM 标签的标准 Intel EtherExpress Pro/100，这类网卡通常工作正常。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换一块以太网适配器。

#### 4.2.16 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。

Netfinity 3500 的板载以太网存在问题，我们目前还无法确定其原因。它可能与系统的 SMP 功能配置不当有关。你将不得不安装另一块以太网适配器，并且任何时候都不要尝试配置板载适配器。

#### 4.2.17 安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法启动（例如出现 `read error` 消息）。

Mylex 驱动中有一个缺陷，导致它忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。

---

本文件及其他与发布相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
