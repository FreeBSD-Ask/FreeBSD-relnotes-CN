# FreeBSD 4.7-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

本文简要介绍了安装 FreeBSD/i386 4.7-RELEASE 的步骤，特别侧重于如何获取 FreeBSD 发行版。文中还提供了一些故障排除和常见问题的说明。

## 1 安装 FreeBSD

本节记录了安装新 FreeBSD 发行版的过程。这些说明特别强调获取 FreeBSD 4.7-RELEASE 发行版以及开始安装的过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了关于安装程序本身的更深入信息，包括带截图的引导式演示。

如果你是从之前的 FreeBSD 版本升级，请参阅[第 3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#UPGRADING)了解升级说明。

## 1.1 入门

安装前最重要的一步，大概是阅读 FreeBSD 附带的各种说明文档。与本次 FreeBSD 发行相关的文档路线图见 `README.TXT`，它通常与本文件位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可以从安装程序的 Documentation 菜单访问。

请注意，如果你有 Internet 连接，还可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。

这一组文档看起来可能令人生畏，但阅读它们所花的时间很可能会成倍地节省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会很有帮助。

周密的计划有时也会出错，所以如果遇到麻烦，请查看[第 4 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。安装前还应阅读更新过的 `ERRATA.TXT`，因为其中会提醒你针对你这个版本在期间报告过的任何问题。

> **重要：** 尽管 FreeBSD 尽力防止意外数据丢失，但如果操作失误，这次安装仍然*完全可能抹掉你的整个磁盘*。在充分备份任何重要数据之前，请不要进入 FreeBSD 安装的最终菜单。

## 1.2 硬件要求

IA-32 架构的 FreeBSD 需要 80386 或更好的处理器。[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序需要 16MB 内存；安装完成后，FreeBSD 本身在精简内核的情况下可以在 4-8MB 内存中运行。最小安装至少需要 100MB 的可用硬盘空间；更现实的底线大约是 250-350MB。有关缩小现有 DOS 分区以安装 FreeBSD 的方法，请参见下文。

如果你不熟悉如何为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含有关 FreeBSD 支持哪些硬件的重要信息。

## 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常两张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从 Internet 安装时制作这些软盘。请注意，在从 CDROM 安装 FreeBSD、且机器支持可引导 CDROM 的常见情形下，本节所述的步骤并不需要，可以跳过。

对于普通的 CDROM 或网络安装，你只需要把 **floppies/** 目录中的 `kern.flp` 和 `mfsroot.flp` 镜像（用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上，下载 `*release*`**/floppies/kern.flp** 和 `*release*`**/floppies/mfsroot.flp** 文件。

准备两张空白的、刚格式化过的软盘，将 `kern.flp` 镜像复制到其中一张，`mfsroot.flp` 复制到另一张。这些镜像*不是* DOS 文件。你不能把它们当作普通文件简单复制到 DOS 或 UFS 软盘上，而需要在 DOS 下使用 `fdimage.exe`（见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或在 UNIX 中使用 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令对软盘做“镜像”复制。

例如，要在 DOS 下制作内核软盘镜像，可以这样做：

```sh
    C> fdimage kern.flp a:
```

前提是你已把 `fdimage.exe` 和 `kern.flp` 复制到某个目录中。当然，`mfsroot.flp` 也照此处理。

如果在 UNIX 机器上制作引导软盘，你可能会发现：

```sh
    # dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
    # dd if=floppies/kern.flp of=/dev/floppy
```

都能很好地工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软驱有不同的命名）。

## 1.4 从 CDROM 或 Internet 安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有 2 种方式从它启动安装：

- 如果你的系统支持可引导 CDROM 介质（通常是可在控制器设置菜单或某些系统的 PC BIOS 中选择启用的选项），并且你已启用它，FreeBSD 支持“El Torrito”可引导 CD 标准。只需把安装 CD 放入 CDROM 驱动器并引导系统，即可开始安装。
- 在每一个 FreeBSD 发行版中都可从 **floppies/** 目录制作一组 FreeBSD 引导软盘。你可以直接在 DOS 下使用 `makeflp.bat` 脚本，或阅读[第 1.3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FLOPPIES)了解在不同操作系统下制作引导软盘的更多信息。然后只需从第一张软盘引导，很快你就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或者计算机不支持从 CDROM 引导），而想简单地通过 PPP、SLIP 或专线连接联网安装，你应按照[第 1.3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FLOPPIES)中的说明，用 **floppies/kern.flp** 和 **floppies/mfsroot.flp** 文件制作一组 FreeBSD 引导软盘来开始安装。用 `kern.flp` 盘重启计算机；出现提示时，插入 `mfsroot.flp` 盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FTPNFS)，了解通过 FTP 或 NFS 安装的更多提示。

## 1.5 各种安装类型的细节

无论你以何种方式进入初始安装屏幕，都应该能够按照各个菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读 Documentation 子菜单中的一些文档，以及第一个菜单上的通用“Usage”说明。

> **注意：** 如果卡在某个屏幕，按 **F1** 键可获取与该特定部分相关的在线文档。

如果你以前从未安装过 FreeBSD，甚至即使安装过，“Standard”安装模式也是最推荐的，因为它能确保你沿途访问所有重要的清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道自己想做什么，请使用“Express”或“Custom”安装选项。如果要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装媒体；下面列出了从各类媒体安装的更多提示。

### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台与你网络相连的机器上的 CDROM 驱动器中的 FreeBSD 发行 CD，也有几种方法：

- 如果你能从某台 FreeBSD 机器的 CDROM 驱动器直接 FTP 安装 FreeBSD，那就相当简单：只需将以下行加入密码文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：在运行安装程序的机器上，进入 Options 菜单，将 Release Name 设为 `any`。然后可以选择媒体类型 `FTP`，并在 ftp 站点菜单中选择“URL”后输入 **ftp://*machine***。

  ```sh
      ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  > **警告：** 这可能允许本地网络（或 Internet）上的任何人与这台机器建立“匿名 FTP”连接，而这可能并不合意。
- 如果你更愿意用 NFS 将 CDROM 直接导出给要安装的机器，你需要先在（装有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：当然，装有 CDROM 的机器还必须配置为 NFS 服务器，如果你不确定如何操作，那么 NFS 安装可能不是你的最佳选择，除非你愿意研读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并进行适当的配置。假设这部分进展顺利，在安装目标机器时，你应该可以为 NFS 安装输入：**`*cdrom-host*`:/cdrom** 作为路径，例如 **wiggy:/cdrom**。

  ```sh
      /cdrom          -ro             ziggy.foo.com
  ```

### 1.5.2 从软盘安装

如果你必须从软盘安装，无论是因为硬件不受支持，还是只是喜欢用费劲的方式做事，都必须先准备一些安装软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#LAYOUT)，并特别注意“发行格式”一节，因为它描述了哪些文件需要放到软盘上，哪些可以放心跳过。

接下来，你至少需要足够的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，则*必须*使用 MS-DOS 的 `FORMAT` 命令格式化；如果使用 Windows，则使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘常常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式不正确的介质。请自己重新格式化一遍，以确保无误。

如果你从另一台 FreeBSD 机器制作软盘，格式化一下仍然不是坏主意，尽管不一定要在每张软盘上放 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上建立 UFS 文件系统，如下面的命令序列所示：

```sh
    # fdformat -f 1440 fd0.1440
    # disklabel -w -r fd0.1440 floppy3
    # newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 后，你需要把文件复制到上面。发行文件被切分为大小合适的块，5 个块正好可以装入一张常规 1.44MB 软盘。把所有软盘都过一遍，每张尽量塞满文件，直到你所需的所有发行组件都以这种方式打包完毕。每个发行组件应放在软盘上各自的子目录中，例如：**a:\bin\bin.inf**、**a:\bin\bin.aa**、**a:\bin\bin.ab**……

> **重要：** `bin.inf` 文件也必须放在 `bin` 集合的第一张软盘上，因为安装程序会读取它，以确定在获取和拼接发行组件时需要查找多少个附加块。把发行组件放到软盘上时，`distname.inf` 文件*必须*占据每个发行组件集合的第一张软盘。`README.TXT` 中也提到了这一点。

进入安装程序的 Media（媒体）屏幕后，选择“Floppy”，其余步骤会给出提示。

### 1.5.3 从 DOS 分区安装

要准备从 MS-DOS 分区安装，你只需把发行文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要用从 CDROM 复制的文件从 DOS 进行 FreeBSD 的最小安装，可以这样做：

```sh
    C:\> MD C:\FREEBSD
    C:\> XCOPY /S E:\BIN C:\FREEBSD\BIN
```

前提是 `E:` 是你的 CD 挂载所在。

对于你希望从 DOS 安装的（且有足够空间的）每个发行组件，都把它安装到 **C:\FREEBSD** 下的一个目录中——`BIN` 发行组件只是最低要求。

复制完目录后，你就可以像平常一样从软盘启动安装程序，并在需要时选择“DOS”作为媒体类型。

### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件已直接 tar 到磁带上，因此在获取你所需发行组件的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 用类似下面的命令把它们写到磁带上：

```sh
    # cd /where/you/have/your/dists
    # tar cvf /dev/rsa0 dist1 .. dist2
```

安装时，还应确保在某个临时目录（会允许你选择）中留出足够空间，以容纳所创建磁带的*全部*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预期所需的临时空间与你写入磁带的内容一样多。

> **注意：** 安装时，磁带必须在从引导软盘引导*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FLOPPIES)所述制作引导软盘，然后继续安装。

### 1.5.5 通过 FTP 或 NFS 从网络安装

按第一节所述制作引导软盘后，你可以通过 3 种连接方式之一从网络加载其余安装内容：串口、并口或以太网。

#### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连接链路，例如两台计算机之间的串行电缆。链路必须是硬连接的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前与链路进行其他对话，那么我建议改用 PPP 工具。

如果使用 PPP，请确保手边有 Internet 服务提供商的 IP 地址和 DNS 信息，因为在安装过程中很早就需要用到。你可能还需要知道自己机器的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，也许能直接从它那里获取这些信息。

你还需要了解如何针对你所用品牌的调制解调器使用各种“AT 命令”拨号，因为 PPP 拨号器只提供一个非常简单的终端模拟器。

#### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连接，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率远高于串行线路通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不必使用“真正的” IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要：** 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置屏幕的“extra options for ifconfig”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

#### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的列表是 FreeBSD 硬件说明的一部分（见引导软盘上 Documentation 菜单或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡之一，还请务必在笔记本电脑开机*之前*插好。遗憾的是，FreeBSD 目前不支持安装期间 PCMCIA 卡的“热插拔”。

你还需要知道自己在网络上的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的特定网络设置。如果你要按名称而不是 IP 地址引用其他主机，还需要一个域名服务器，可能还需要网关地址（如果使用 PPP，那就是你提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理用 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试这种安装方式*之前*，你确实应该先与系统管理员沟通。在正在运行的网络上随意选一个 IP 地址或掩码几乎注定无法工作，很可能还会招来系统管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

#### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需把所需的 FreeBSD 发行文件复制到某台服务器上，然后把 NFS 媒体选择指向它。

如果此服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在 Options 菜单中设置此选项，安装才能继续。

如果你的以太网卡质量较差、传输速率非常慢，可能还需要切换相应的 Options 标志。

为使 NFS 安装能够工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 **wiggy:/usr/archive/stuff/FreeBSD**，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果服务器返回 `Permission Denied` 消息，很可能是因为你没有正确启用此功能。

#### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装时，FTP 站点菜单中为世界上几乎所有地区都提供了一个包含合理选项的完整菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者域名服务器配置遇到麻烦，也可以在菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有域名服务器的情况下，类似下面的写法也能工作：

```sh
    ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这无法穿透大多数防火墙，但往往最适合不支持被动模式的旧 FTP 服务器。如果被动模式下连接挂起，可以试试这种。
- FTP Passive：此模式设置 FTP 的“被动”模式，防止服务器向客户端发起连接。对于要穿过不允许在随机端口地址上建立入站连接的防火墙的用户，此选项最佳。
- 经由 HTTP 代理的 FTP：此选项指示 FreeBSD 使用 HTTP 连接到代理来执行所有 FTP 操作。代理会转换请求并发送给 FTP 服务器。这使用户能够穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除 FTP 服务器外，还必须指定代理的主机名。在极少数情况下，如果你有一个不经过 HTTP 的 FTP 代理，可以这样指定 URL：在上面的 URL 中，`*port*` 是代理 FTP 服务器的端口号。

  ```sh
      ftp://foo.bar.com:port/pub/FreeBSD
  ```

### 1.5.6 串口控制台用户提示

如果你只想通过串口在机器上安装 FreeBSD（例如没有 VGA 卡或不想使用），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端仿真程序连接到要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（是的，没错！），然后在键盘拔下的状态下，视安装媒体类型从软盘或安装 CDROM 引导。
3. 如果串口控制台上没有任何输出，请重新插上键盘并等待几声蜂鸣。如果你从 CDROM 引导，一听到蜂鸣声就请转到[第 5 步](https://www.freebsd.org/releases/4.7R/installation-i386.html#HITSPACE)。
4. 对于软盘引导，第一声蜂鸣表示应取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，之后你应按 **Enter** 键并等待另一声蜂鸣。
5. 按空格键，然后按回车，现在你肯定应该能在串口上看到所有内容了。如果仍然不行，请检查串行线缆以及终端仿真程序或实际终端设备的设置。应设置为 9600 波特率、8 位、无校验。

   ```sh
       boot -h
   ```

## 1.6 IA-32 体系结构用户的问答部分

- [1.6.1. 救命！我没有空间了！需要先删除所有内容吗？](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q1.6.1.)
- [1.6.2. 我能在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q1.6.2.)
- [1.6.3. 我能挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q1.6.3.)
- [1.6.4. 我能在 FreeBSD 下运行 DOS 二进制程序吗？](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q1.6.4.)

**1.6.1.** 救命！我没有空间了！需要先删除所有内容吗？

如果你的机器已经在运行 DOS，并且几乎没有可供 FreeBSD 安装的空闲空间，那也并非无路可走！你可能会发现 **FIPS** 工具相当有用，它位于 FreeBSD CDROM 的 **tools/** 子目录或各个 FreeBSD FTP 站点上。

**FIPS** 允许你将现有 DOS 分区一分为二，保留原分区并允许你安装到第二个空闲部分。首先用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你提供所需的其余信息。之后，你可以重新引导并在新分区上安装 FreeBSD。还要注意，FIPS 会把第二个分区创建为第一个分区的“克隆”，所以实际上你会看到原先的一个 DOS 主分区变成了两个。不必惊慌！你只需删除多余的那个 DOS 主分区（通过查看大小确认删对）。

**FIPS** 目前*不*适用于较新版本 Windows 95 所使用的 FAT32 或 VFAT 风格分区。要拆分这样的分区，你需要 **Partition Magic** 之类的商业软件。抱歉，如果你的 Windows 分区占满了整个磁盘而又不想从头重装，那就只能这样了。

**1.6.2.** 我能在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不能。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分会显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除该文件*，否则你多半会后悔莫及！

如果确有需要，较好的做法是另建一个未压缩的 DOS 扩展分区，用于 DOS 和 FreeBSD 之间的通信。

**1.6.3.** 我能挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射在其他“切片”之后，例如你的 `D:` 盘可能是 **/dev/da0s5**，`E:` 盘是 **/dev/da0s6**，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请酌情用 `ad` 代替 `da`。其他方面，挂载扩展分区与挂载任何其他 DOS 盘完全相同，例如：

```sh
    # mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我能在 FreeBSD 下运行 DOS 二进制程序吗？

在多数情况下，持续开发中的 BSDI [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具已经够用，尽管它仍有一些粗糙之处。如果你有兴趣参与这项工作，请给 FreeBSD 仿真邮件列表 <[freebsd-emulation@FreeBSD.org](mailto:freebsd-emulation@FreeBSD.org)> 发邮件，并说明你愿意加入这项持续进行的工作！

FreeBSD Ports 集合中的 [emulators/pcemu](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可以仿真 8088 以及足以运行 DOS 文本模式应用程序的 BIOS 服务。它需要 X Window 系统（XFree86）才能运行。

## 2 发行格式

典型的 FreeBSD 发行目录大致如下：

```sh
    ERRATA.HTM      README.TXT      compat1x        dict            manpages
    ERRATA.TXT      RELNOTES.HTM    compat20        doc             packages
    HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     ports
    HARDWARE.TXT    XF86336         compat22        floppies        proflibs
    INSTALL.HTM     bin             compat3x        games           src
    INSTALL.TXT     catpages        compat4x        info            tools
    README.HTM      cdrom.inf       crypto          kernel
```

如果你想从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（如何操作见[第 1.3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FLOPPIES)），引导它们并按提示操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还想通读整个本文档（安装说明）。

如果你打算进行其他类型的安装，或者只是好奇发行版是如何组织的，下面会更详细地逐项说明：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版可能还包含其他格式的文档，如 PDF 或 PostScript。
2. `docbook.css` 是某些 Web 浏览器用来格式化 HTML 文档的层叠样式表（CSS）文件。
3. `XF86336` 目录包含 XFree86 项目的 3.3.6 发行版，由一系列 gzip 压缩的 tar 文件组成，每个文件包含 XFree86 发行版的一个组件。
4. `bin`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被切分为更小的文件，以便（在必要时）轻松打包到软盘上。
5. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行组件，以单个 gzip 压缩的 tar 文件分发——它们可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。
6. **floppies/** 子目录包含软盘安装镜像；关于如何使用它们的更多信息见[第 1.3 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#FLOPPIES)。
7. `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可以从 packages 目录运行以下命令安装软件包：

   ```sh
       #/stand/sysinstall configPackages
   ```

   也可以通过将 `packages`/ 中的单个文件名提供给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。Ports 集合可以像任何其他发行组件一样安装，解包后约需 100MB。关于 ports 集合的更多信息可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取，如果你安装了 `doc` 发行组件，也可在本地 **/usr/share/doc/handbook** 查阅。
8. 最后，`tools` 目录包含各种 DOS 工具，用于探测磁盘几何参数、安装引导管理器等。它完全是可选的，仅为方便用户而提供。

典型的发行目录（例如 `info` 发行组件）内部如下所示：

```sh
    CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
    info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，以便在怀疑数据损坏时使用，仅供参考。实际安装过程不使用它，也无需随其余发行文件一起复制。`info.a*` 文件是切分后的 gzip 压缩 tar 文件，其内容可以通过以下方式查看：

```sh
    # cat info.a* | tar tvzf -
```

安装时，安装程序会自动将它们拼接并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行组件时需要查找多少个分块。把发行组件放到软盘上时，`.inf` 文件*必须*占据每个发行组件集合的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，日后可用 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序来对照文件可能发生的任何修改，验证安装权限和校验和。与 `bin` 发行组件一起使用时，这是检测系统是否遭受特洛伊木马攻击的极佳方法。

最后，`install.sh` 文件供那些希望在安装时点之后安装发行组件的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行组件，可以这样做：

```sh
    # cd /cdrom/info
    # sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从较旧版本 FreeBSD 进行二进制升级的过程。

> **警告：** 尽管 FreeBSD 升级过程尽力防止意外数据丢失，但这次安装仍然*完全可能抹掉你的整个磁盘*！在充分备份所有重要数据文件之前，请不要接受最终的确认请求。

> **重要：** 这些说明假定你使用的是打算升级到的 FreeBSD 版本所附带的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎必然会导致问题，并且已知会使系统陷入无法使用的状态。这方面最常见的错误是用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 升级到较新的 FreeBSD 版本。这*不*推荐。

## 3.1 引言

升级过程会用新 FreeBSD 发行版对应的组件替换用户所选的发行组件。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

计划升级的管理员应在开始升级前完整研读本节。否则可能导致升级失败或数据丢失。

### 3.1.1 升级概览

发行版的升级是通过将新版本组件解压到上一版本之上来完成的。属于旧发行组件的文件不会被删除。

系统配置通过保留并恢复以下文件的上一版本来保持：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`host.conf`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`kerberosIV`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`modems`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件对应新版本的副本会被移到 **/etc/upgrade/**。系统管理员可以翻阅这些新版本并按需合并各部分。请注意，其中许多文件相互依赖，最佳合并方法是把当前文件中的所有站点特有数据复制到新文件中。

升级过程中，系统会提示管理员选择一个位置来保存 **/etc/** 中的所有文件。如果其他文件做过本地修改，之后可以从该位置取回。

## 3.2 步骤

本节详述升级过程，特别关注与普通安装有重大差异的项目。

### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出指定磁盘的文件系统设备。开始升级前，管理员应记下设备名及对应的挂载点。这些挂载点应在此处输入。*不要*为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

### 3.2.3 选择发行组件

选择发行组件时，没有必须选择哪些的限制。一般规则是：更新时应选择 `bin` 发行组件；如果已经安装了手册页，还应选择 `man` 发行组件。如果管理员希望增加额外功能，也可以选择原先未安装的其他发行组件。

### 3.2.4 安装之后

安装过程完成后，系统会提示管理员查看新的配置文件。此时应进行检查，确保系统配置有效。尤其应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

## 3.3 从源代码升级

如果你感兴趣的是更灵活、更精细的升级方式，请参阅 FreeBSD 手册中的[前沿技术](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这大致与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程相同。

**/usr/src/UPDATING** 包含关于从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更可能影响升级的各种问题。

## 4 故障排除

## 4.1 修复现有的 FreeBSD 安装

FreeBSD 在引导软盘的顶级菜单中提供了“Fixit”选项。要使用它，你还需要一张按制作引导软盘同样方式生成的 `fixit.flp` 镜像软盘，或“live 文件系统”CDROM；后者通常是多盘 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中有大量命令可用（位于 **/stand** 和 **/mnt2/stand** 目录中），可用于检查、修复和查看文件系统及其内容。使用 fixit 选项*确实*需要一些 UNIX 管理经验。

## 4.2 常见安装问题问答

- [4.2.1. 安装 FreeBSD 后第一次从硬盘引导，内核加载并探测我的硬件，但停在类似下面的消息处：](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.2.1.)
- [4.2.2. 安装 FreeBSD 后第一次从硬盘引导，但引导管理器提示每次都在引导菜单处打印 `F?`，引导无法继续。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.2.2.)

**4.2.1.** 安装 FreeBSD 后第一次从硬盘引导，内核加载并探测我的硬件，但停在类似下面的消息处：

```sh
    changing root device to wd1s1a panic: cannot mount root
```

出了什么问题？我该怎么办？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

在引导盘不是系统中第一块磁盘的情况下，存在一个由来已久的问题。BIOS 使用与 FreeBSD 不同的编号方案，要弄清哪些编号对应哪些编号很困难。

在引导盘不是系统中第一块磁盘的情况下，FreeBSD 可能需要一些帮助才能找到它。这里有常见两种情况，而在这两种情况下，你都需要告诉 FreeBSD 根文件系统在哪里。为此，需指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号。

第一种情况是你有两块 IDE 磁盘，各自配置为相应 IDE 总线上的主盘，并希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `wd0` 和 `wd2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `wd`，FreeBSD 磁盘号为 2，因此你可以输入：

```sh
    1:wd(2,a)kernel
```

注意，如果主总线上有从盘，则上述做法并不必要（实际上是错误的）。

第二种情况涉及在有不止一块 IDE 磁盘的系统中从 SCSI 磁盘引导。此时，FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘和一块 SCSI 磁盘，SCSI 磁盘是 BIOS 磁盘 2、类型 `da`、FreeBSD 磁盘号 0，因此可以输入：

```sh
    2:da(0,a)kernel
```

以告诉 FreeBSD 你想从 BIOS 磁盘 2 引导，即系统中的第一块 SCSI 磁盘。如果只有一块 IDE 磁盘，则应改用 `1:`。

确定正确的值后，你可以用标准文本编辑器把该命令原样写入 **/boot.config** 文件。除非另有指示，FreeBSD 会将该文件的内容作为 `boot:` 提示符的默认响应。

**4.2.2.** 安装 FreeBSD 后第一次从硬盘引导，但引导管理器提示每次都在引导菜单处打印 `F?`，引导无法继续。

安装 FreeBSD 时，分区编辑器中的硬盘几何参数设置不正确。请重新进入分区编辑器，指定硬盘实际的几何参数。你必须用正确的几何参数从头重新安装 FreeBSD。

如果你完全弄不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小 DOS 分区，然后在它之后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何参数，这通常有效。

以下提示不再推荐，但保留在此供参考：

如果你正在搭建真正专用的 FreeBSD 服务器或工作站，不在乎与（未来的）DOS、Linux 或其他操作系统的兼容性，你也可以选择使用整个磁盘（分区编辑器中的 `A`），选择非标准选项，让 FreeBSD 从第一个扇区一直占据到最后一个扇区。这样就完全不必考虑几何参数，但除非你永远只在这块磁盘上运行 FreeBSD，否则会有所限制。

## 4.3 已知硬件问题问答

> **注意：** 请将本节的硬件提示发送给 Jordan K. Hubbard `<[jkh@FreeBSD.org](mailto:jkh@FreeBSD.org)>`。

- [4.3.1. mcd(4) 驱动一直认为它找到了设备，导致我的 Intel EtherExpress 卡无法工作。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.1.)
- [4.3.2. FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本电脑上时却不被识别。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.2.)
- [4.3.3. FreeBSD 能找到我的 PCMCIA 网卡，但它声称工作正常，却似乎没有发出任何数据包。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.3.)
- [4.3.4. 系统能找到我的 ed(4) 网卡，但我不断收到设备超时错误。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.4.)
- [4.3.5. 我有一台 Matsushita/Panasonic 驱动器，但系统无法识别。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.5.)
- [4.3.6. 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，键盘全乱了。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.6.)
- [4.3.7. 我试着引导安装软盘时，看到以下消息，似乎什么也没有发生。我也无法从键盘输入任何内容。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.7.)
- [4.3.8. 我有一台 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，即使设置了正确的 I/O 端口也无法识别。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.8.)
- [4.3.9. 我试着从磁带机安装，但屏幕上只出现类似这样的内容：](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.9.)
- [4.3.10. 我已将 FreeBSD 安装到系统上，但从硬盘引导时挂起，消息为：](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.10.)
- [4.3.11. 我的系统找不到 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.11.)
- [4.3.12. 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.12.)
- [4.3.13. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装程序之前就挂起了。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.13.)
- [4.3.14. 我有这块据说有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.14.)
- [4.3.15. 在 Compaq Aero 笔记本上从软盘安装时，我收到消息“No floppy devices found! Please check ...”。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.15.)
- [4.3.16. 第一次从硬盘引导基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.16.)
- [4.3.17. 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.17.)
- [4.3.18. 我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.18.)
- [4.3.19. 我有一块 IBM EtherJet PCI 卡，fxp(4) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.19.)
- [4.3.20. 在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.20.)
- [4.3.21. 我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。](https://www.freebsd.org/releases/4.7R/installation-i386.html#Q4.3.21.)

**4.3.1.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动一直认为它找到了设备，导致我的 Intel EtherExpress 卡无法工作。

使用 UserConfig 工具（见 `HARDWARE.TXT`）禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，内核中应只保留你将使用的设备为启用状态。

**4.3.2.** FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本电脑上时却不被识别。

可能有几个原因。首先，FreeBSD 不支持多功能卡，因此如果你有一块以太网/调制解调器组合卡（如 3C562），它无法工作。3C589 卡的默认驱动与 FreeBSD 中所有其他驱动一样编写，依赖存储在 NVRAM 中的卡自身配置数据来工作。你必须正确配置 FreeBSD 的驱动，使其与 NVRAM 中存储的 IRQ、端口和 IOMEM 相匹配。

不幸的是，能读取它们的唯一程序是 3COM 提供的 DOS 程序。此程序必须在绝对干净的系统上运行（不能有其他驱动在运行），而且程序会抱怨找不到 CARD-Services，但仍会继续。这是读取 NVRAM 值所必需的。你需要知道 IRQ、端口和 IOMEM 值（后者被 3COM 称为 CIS 元组）。前两者可以在程序中设置，第三者无法设置，只能读取。拿到这些值后，在 UserConfig 中设置它们，你的卡就能被识别了。

**4.3.3.** FreeBSD 能找到我的 PCMCIA 网卡，但它声称工作正常，却似乎没有发出任何数据包。

许多 PCMCIA 卡可以使用 10-Base2（BNC）或 10-BaseT 连接器连接网络。驱动无法“自动选择”正确的连接器，因此你必须告诉它使用哪个连接器。要在两种连接器之间切换，必须设置链路标志。取决于卡的型号，`-link0 link1` 或 `-link0 -link1` 会选择正确的网络连接器。你可以在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的网络设置屏幕中，使用 `Extra options to ifconfig:` 字段进行设置。

**4.3.4.** 系统能找到我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我不断收到设备超时错误。

你的卡可能位于与内核配置中指定的不同的 IRQ 上。ed 驱动默认不使用“软”配置（在 DOS 中使用 EZSETUP 输入的值），但如果你在内核配置文件中的 IRQ 字段指定 `?`，它就会使用软件配置。

要么将卡上的跳线移到硬配置设置（必要时调整内核设置），要么在 UserConfig 中将 IRQ 指定为 `-1`，或在内核配置文件中指定为 `?`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9，该中断与 IRQ 2 共享，经常引发问题（尤其是当你有使用 IRQ 2 的 VGA 卡时！）。如有可能，应避免使用 IRQ 2 或 9。

**4.3.5.** 我有一台 Matsushita/Panasonic 驱动器，但系统无法识别。

请确认 [matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动所设置的 I/O 端口与你所用主机接口卡相符。（某些 SoundBlaster 的 DOS 驱动报告的 CD-ROM 接口硬件 I/O 端口地址比实际低 0x10。）

如果你无法通过检查板卡或文档确定卡的设置，可以使用 UserConfig 将 'port' 地址（I/O 端口）改为 -1 并启动系统。此设置会让驱动检查各厂商为其 Matsushita/Panasonic/Creative CD-ROM 接口使用的多个 I/O 端口。一旦驱动定位到地址，你应再次运行 UserConfig 并指定正确的地址。将 'port' 参数保持为 -1 会增加系统引导所需的时间，并可能干扰其他设备。

仅支持倍速的 Matsushita CR-562 和 CR-563 驱动器。

**4.3.6.** 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，键盘全乱了。

较旧的 IBM 笔记本电脑使用非标准键盘控制器，因此你必须告诉键盘驱动（atkbd0）进入一种适用于 ThinkPad 的特殊模式。在 UserConfig 中将 atkbd0 的 'Flags' 改为 0x4，应该就能正常工作。（在 Input Menu 中查找 'Keyboard'。）

**4.3.7.** 我试着引导安装软盘时，看到以下消息，似乎什么也没有发生。我也无法从键盘输入任何内容。

```sh
    Keyboard: no
```

由于空间不足，引导块中不再提供对旧式 XT/AT（84 键）键盘的完整支持。某些笔记本电脑也可能使用此类键盘。如果你仍在使用这类硬件，从 CD-ROM 或安装软盘引导时就会出现上述消息。

一看到此消息，就按空格键，然后会出现提示符：

```sh
    >> FreeBSD/i386 BOOT
    Default: x:xx(x,x)/boot/loader 
    boot:
```

然后输入 `-Dh`，一切应能正常继续。

**4.3.8.** 我有一台 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，即使设置了正确的 I/O 端口也无法识别。

FreeBSD 目前不支持这些 CD-ROM 驱动器。这些驱动器的命令集与倍速 CR-562 和 CR-563 驱动器不兼容。

单速的 CR-522 和 CR-523 驱动器可以通过使用 CD 托盘来辨认。

**4.3.9.** 我试着从磁带机安装，但屏幕上只出现类似这样的内容：

```sh
    sa0(aha0:1:0) NOT READY csi 40,0,0,0
```

当前的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 有一个限制：在启动 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 时磁带*必须*已在驱动器中，否则不会被检测到。请让磁带全程留在驱动器中再试一次。

**4.3.10.** 我已将 FreeBSD 安装到系统上，但从硬盘引导时挂起，消息为：

```sh
    Changing root to /dev/da0a
```

此问题可能出现在装有 3com 3c509 以太网适配器的系统中。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 设备驱动似乎对同样使用地址 0x300 的其他设备的探测很敏感。通过断电重启（关掉再打开）来引导 FreeBSD 系统。在 `Boot:` 提示符处指定 `-c`。这会调用 UserConfig（见上文[第 4.1 节](https://www.freebsd.org/releases/4.7R/installation-i386.html#REPAIRING)）。使用 `disable` 命令禁用除 ep0 驱动外所有位于地址 0x300 的设备探测。退出后，你的机器应能成功引导 FreeBSD。

**4.3.11.** 我的系统找不到 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 处内存映射，并将映射内存大小设置为 32K。

**4.3.12.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能够修复。为了至少能完成系统安装，请用 `-c` 选项引导进入 UserConfig，但*不要*使用漂亮的图形模式，而应使用朴素的 CLI 模式。在提示符处输入：

```sh
    eisa 12
    quit
```

（你也可以输入 `visual` 而不是 `quit`，然后在可视化模式下继续其余的配置。）虽然建议编译自定义内核，但 dset 现在也懂得保存此值。

有关该问题的解释以及如何继续，请参阅 FAQ 主题 3.16。请记住，如果你安装了 `doc` 发行组件，可以在本地系统的 **/usr/share/doc/FAQ** 中找到 FAQ。

**4.3.13.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装程序之前就挂起了。

不知何故，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它，请引导安装引导软盘，在出现第一个菜单（选择是否进入内核 UserConfig 模式）时，选择命令行界面（“expert mode”）版本，并输入：

```sh
    flags npx0 1
```

然后正常继续引导。此设置会保存在内核中，因此只需做一次。

**4.3.14.** 我有这块据说有问题的 CMD640 IDE 控制器。

是的，它确实有问题。除通过旧式 wdc 驱动外，FreeBSD 不支持此控制器。

**4.3.15.** 在 Compaq Aero 笔记本上从软盘安装时，我收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，它们不在 Aero 笔记本的 CMOS RAM 中声明软驱。因此，软盘驱动假定没有配置驱动器。进入 UserConfig 屏幕，将 fdc0 设备的 Flags 值设为 0x1。这会向驱动假装存在第一个软驱（作为 1.44 MB 驱动器），完全不询问 CMOS。

**4.3.16.** 第一次从硬盘引导基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。

至少在某些此类主板上，BIOS 似乎存在错误，该错误导致 FreeBSD 引导加载程序误以为正在从软盘引导。只有在你未使用 BootEasy 引导管理器时，这才会成为问题。以“兼容”模式对磁盘分区，并在 FreeBSD 安装期间安装 BootEasy 以避开该错误，或者升级 BIOS（详情见 Intel 网站）。

**4.3.17.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。

使用 EISA 配置工具将 DSA 配置为使用 AHA-1540 仿真。之后 FreeBSD 会将 DSA 识别为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下，系统将使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.3.18.** 我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）

[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动目前有缺陷，常常无法与 PCnet-FAST 和 PCnet-FAST+ 正常配合。你需要换用其他以太网适配器。

**4.3.19.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样。IBM 也不明白（我们问过他们）。该卡其实是贴了 IBM 标签的标准 Intel EtherExpress Pro/100，而这些卡通常工作正常。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换用其他以太网适配器。

**4.3.20.** 在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。

Netfinity 3500 的板载以太网存在问题，我们目前无法查明原因。这可能与该系统 SMP 特性的错误配置有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.3.21.** 我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。

Mylex 驱动中存在错误，导致它忽略 BIOS 中的“8GB”几何参数模式设置。请改用 2GB 模式。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
