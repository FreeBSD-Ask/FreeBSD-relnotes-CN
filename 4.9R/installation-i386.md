# FreeBSD 4.9-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

本文简要说明如何安装 FreeBSD/i386 4.9-RELEASE，特别着重于获取 FreeBSD 发行版。文中还给出了一些故障排除说明和常见问题解答。

## 1 安装 FreeBSD

本节记录安装新 FreeBSD 发行版的过程。这些说明特别强调获取 FreeBSD 4.9-RELEASE 发行版以及开始安装过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章对安装程序本身提供了更深入的信息，包括带截图的引导式演练。

如果你要从 FreeBSD 的先前版本升级，请参见[第 3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#UPGRADING)了解升级说明。

### 1.1 入门

安装前最重要的一步，大概就是阅读 FreeBSD 附带的各种说明文档。与本次 FreeBSD 发行相关的文档路线图可在 `README.TXT` 中找到，该文件通常与本文档位于同一位置；其中大多数文档（例如发行说明和硬件兼容列表）也可以通过安装程序的文档菜单访问。

请注意，如果你有互联网连接，FreeBSD 的[常见问题（FAQ）](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这些文档集看起来可能令人生畏，但花在阅读上的时间很可能会被成倍地节省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会有所帮助。

计划再周密也难免出错，因此如果遇到麻烦，请查看[第 4 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。安装前你还应阅读更新过的 `ERRATA.TXT` 副本，因为它会提醒你此特定发行版在此期间报告的任何问题。

> **重要：** 尽管 FreeBSD 会尽力防止意外数据丢失，但如果操作失误，此安装过程仍然*完全可能抹掉你的整个磁盘*。除非你已经充分备份了重要数据，否则请不要进入最后的 FreeBSD 安装菜单。

### 1.2 硬件需求

适用于 i386 的 FreeBSD 需要 80386 或更好的处理器。[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序需要 16MB 内存；安装完成后，配合精简的内核，FreeBSD 本身可以在 4-8MB 内存中运行。最小安装至少需要 100MB 的可用硬盘空间；更现实的底线是 250-350MB 左右。下文介绍了缩小现有 DOS 分区以便安装 FreeBSD 的方法。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常是两张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从互联网制作这些软盘。请注意，在常见情况下，即从 CDROM 在支持可启动 CDROM 的机器上安装 FreeBSD 时，本节所述的步骤并不需要，可以跳过。

对于普通的 CDROM 或网络安装，你只需从 **floppies/** 目录把 `kern.flp` 和 `mfsroot.flp` 镜像（用于 1.44MB 软盘）复制到实际的软盘上。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上，下载 **release/floppies/kern.flp** 和 **release/floppies/mfsroot.flp** 文件。

准备两张空白、刚格式化过的软盘，把 `kern.flp` 镜像复制到其中一张，把 `mfsroot.flp` 复制到另一张。这些镜像*不是* DOS 文件。你不能像普通文件那样把它们复制到 DOS 或 UFS 软盘上，而需要在 DOS 下用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 **tools/** 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令，把它们“镜像”复制到软盘上。

例如，要在 DOS 下制作内核软盘镜像，可以这样做：

```sh
C> fdimage kern.flp a:
```

前提是你已经把 `fdimage.exe` 和 `kern.flp` 复制到了某个目录中。当然，对 `mfsroot.flp` 也要做同样的操作。

如果你是在 UNIX 机器上制作启动软盘，可能会发现：

```sh
# dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
# dd if=floppies/kern.flp of=/dev/floppy
```

效果不错，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，那么有两种方式从它开始安装：

- 如果你的系统支持可启动 CDROM 介质（这通常是一个可以在控制器设置菜单中，或对某些系统在 PC BIOS 中选择性启用的选项），并且你已启用它，那么 FreeBSD 支持“El Torrito”可启动 CD 标准。只需把安装 CD 放入 CDROM 驱动器并启动系统，即可开始安装。
- 从每个 FreeBSD 发行版的 **floppies/** 目录制作一组 FreeBSD 启动软盘。你可以直接在 DOS 下使用 `makeflp.bat` 脚本，或阅读[第 1.3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FLOPPIES)了解在不同操作系统下制作可启动软盘的更多信息。然后从第一张软盘启动，很快你就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或你的计算机不支持从 CDROM 启动），只想通过 PPP、SLIP 或专线连接从网络安装。你应按照[第 1.3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FLOPPIES)中的说明，用 **floppies/kern.flp** 和 **floppies/mfsroot.flp** 文件制作一组 FreeBSD 启动软盘来开始安装。用 `kern.flp` 盘重启计算机；在提示时插入 `mfsroot.flp` 盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FTPNFS)获取通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的细节

一旦以某种方式进入初始安装屏幕，你应该能够按照各种菜单提示操作下去。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读文档子菜单中的一些文档，以及第一个菜单中的通用“Usage”说明。

> **注意：** 如果卡在某个屏幕，请按 **F1** 键获取与该特定部分相关的联机文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式也是最推荐的，因为它能确保你沿途访问所有重要的检查清单项。如果你对 FreeBSD 安装过程相当熟悉，并且*确切*知道自己想做什么，请使用“Express”或“Custom”安装选项。如果你要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从各类介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参见[第 1.4 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台与你网络连通机器上的 FreeBSD 发行 CD，也有几种方法：

- 如果你能从某台 FreeBSD 机器的 CDROM 驱动器直接 FTP 安装 FreeBSD，那就很简单：只需把下面这一行加入密码文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入 Options 菜单，把 Release Name 设为 `any`。然后你可以在 ftp 站点菜单中选择“URL”后，选择介质类型 `FTP` 并输入 `ftp://machine`。

  > **警告：** 这可能允许本地网络（或互联网）上的任何人对此机器进行“匿名 FTP”连接，而这可能并不是你想要的。

- 如果你更想用 NFS 把 CDROM 直接导出给要安装的机器，你需要先在（装有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间直接通过 NFS 挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定如何操作，那么 NFS 安装可能不是最好的选择，除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并做相应配置。假设这一部分顺利进行，那么在目标机器安装时，你应能以 **cdrom-host:/cdrom** 作为 NFS 安装的路径，例如 **wiggy:/cdrom**。

#### 1.5.2 从软盘安装

如果你必须从软盘安装，无论是由于硬件不受支持，还是仅仅因为你喜欢用困难的方式做事，你都必须先准备一些软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FLOPPIES)所述制作启动软盘。

其次，阅读[第 2 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#LAYOUT)，特别注意“发行版格式”一节，因为它描述了哪些文件需要放到软盘上，哪些可以安全跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，那么必须使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘常常是“出厂预格式化”的。这虽然方便，但过去用户报告的许多问题都源于使用了格式化不当的介质。请自行重新格式化，以确保无误。

如果你从另一台 FreeBSD 机器制作软盘，格式化一下也不是坏主意，尽管你不必在每张软盘上放 DOS 文件系统。你可以用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0.1440
# disklabel -w -r fd0.1440 floppy3
# newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

把软盘格式化为 DOS 或 UFS 之后，你需要把文件复制上去。发行文件被切分成大小合适的块，5 个块正好能放进一张常规 1.44MB 软盘。逐张处理所有软盘，每张尽量塞满文件，直到你需要的所有发行版都按这种方式打包完毕。每个发行版应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要：** `bin.inf` 文件也必须放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取和拼接发行版时要寻找多少个额外的分块。把发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集的第一张软盘。`README.TXT` 中也提到了这一点。

进入安装的介质选择屏幕后，选择“Floppy”，其余步骤会有提示。

#### 1.5.3 从 DOS 分区安装

为从 MS-DOS 分区安装做准备，你只需把发行文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要用从 CDROM 复制来的文件在 DOS 下进行 FreeBSD 最小安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BIN C:\FREEBSD\BIN
```

这里假设你的 CD 挂载在 `E:`。

对于你想从 DOS 安装的（并且有足够空闲空间的）每个发行版，都把它安装到 `C:\FREEBSD` 下的一个目录中——`BIN` 发行版只是最低要求。

复制完这些目录后，你可以像平常一样从软盘启动安装程序，届时选择“DOS”作为介质类型即可。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件已简单地用 tar 打包到磁带上，因此在获取你感兴趣的所有发行版文件后，只需用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 把它们写入磁带，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/rsa0 dist1 .. dist2
```

开始安装时，还应确保在某个临时目录（会允许你选择）中留出足够空间，以容纳你制作的磁带的*完整*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预期所需临时空间与你写在磁带上的内容一样多。

> **注意：** 开始安装时，磁带必须在从启动软盘启动*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FLOPPIES)所述制作一张启动软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作好启动软盘后，你可以通过三种连接类型之一从网络加载其余安装内容：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前以其他方式与链路对话，那么我建议改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为安装过程很早就会用到它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果提供商支持，它也许能直接从对方获取这些信息。

你还需要知道如何用你所使用品牌的调制解调器拨号时所需的各类“AT 命令”，因为 PPP 拨号器只提供一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果可以连接到另一台 FreeBSD 或 Linux 机器的硬连线，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率远高于串口通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不必使用“真实”的 IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要：** 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，你还必须在 TCP/IP 设置屏幕的“extra options for ifconfig”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的列表包含在 FreeBSD 硬件说明中（参见启动软盘文档菜单或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡，也务必在笔记本开机*之前*插好。遗憾的是，FreeBSD 目前不支持在安装期间“热插拔” PCMCIA 卡。

你还需要知道你在网络中的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的具体网络设置。如果你要通过名称而不是 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，就是提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理用 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试这种安装方式*之前*，你真的应该先问问系统管理员。在活动网络上随便选一个 IP 地址或子网掩码几乎肯定行不通，而且很可能会招来那位系统管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需把想要的 FreeBSD 发行文件复制到某台服务器上，然后在 NFS 介质选择中指向它。

如果该服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在安装继续之前，在 Options 菜单中设置此选项。

如果你有一块质量不佳、传输速率很慢的以太网卡，可能还需要切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 **wiggy:/usr/archive/stuff/FreeBSD**，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到 `Permission Denied` 消息，很可能是因为你没有正确启用这一项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中会为世界上几乎任何位置提供一份合理选择的完整菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者你的名称服务器配置遇到麻烦，你也可以在该菜单中选择“URL”选项来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也能用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这无法通过大多数防火墙，但通常最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下卡住，可以试试这种。
- FTP Passive：此模式设置 FTP 的“被动”模式，阻止服务器向客户端打开连接。对于要穿过不允许在随机端口地址上建立入站连接的防火墙的用户，此选项最合适。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 对所有 FTP 操作使用 HTTP 连接到代理。代理会转换请求并发送给 FTP 服务器。这允许用户穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在少数情况下，如果你的 FTP 代理不经过 HTTP，可以把 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想在一台仅使用串口的机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（没错，就是这样！），然后在键盘拔下的状态下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 启动。
3. 如果你的串口控制台没有任何输出，请重新插上键盘并等待几声蜂鸣。如果你从 CDROM 启动，听到蜂鸣后立即转到[第 5 步](https://www.freebsd.org/releases/4.9R/installation-i386.html#HITSPACE)。
4. 对于软盘启动，第一声蜂鸣表示应取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，之后应按下 **Enter** 并等待另一声蜂鸣。
5. 按下空格键，然后输入

   ```sh
   boot -h
   ```

   现在你肯定应该能在串口上看到所有内容了。如果仍然不行，请检查串行电缆以及终端模拟程序或实际终端设备的设置。它应设置为 9600 波特率、8 位、无校验。

### 1.6 i386 架构用户问答

- [1.6.1. 救命！我没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q1.6.1.)
- [1.6.2. 我能在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q1.6.2.)
- [1.6.3. 我能挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q1.6.3.)
- [1.6.4. 我能在 FreeBSD 下运行 DOS 二进制文件吗？](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q1.6.4.)

**1.6.1.** 救命！我没有空间了！我需要先删除所有内容吗？

如果你的机器已经运行 DOS，而且几乎没有可供 FreeBSD 安装的空闲空间，那也不是没办法！你可能会发现 FreeBSD CDROM 的 **tools/** 子目录或各个 FreeBSD ftp 站点上提供的 **FIPS** 工具相当有用。

**FIPS** 允许你把现有的 DOS 分区一分为二，保留原来的分区，并允许你把 FreeBSD 安装到第二个空闲分区上。首先用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入其余所需信息。之后，你可以重启并在新分区上安装 FreeBSD。还要注意，FIPS 会把第二个分区创建为第一个分区的“克隆”，所以你会看到原来只有一个 DOS 主分区的地方现在有了两个。别慌！你只需删除多余的 DOS 主分区（通过检查大小确保删的是正确的那一个）。

**FIPS** 目前不能处理 NTFS 风格的分区。要拆分这样的分区，你需要 **Partition Magic** 之类的商业产品。抱歉，如果你的 Windows 分区占满了整个磁盘而又不想从头重装，那只能这样了。

**1.6.2.** 我能在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不能。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分会显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你很可能会后悔莫及！

如果你希望 DOS 与 FreeBSD 之间通信，最好另外创建一个未压缩的 DOS 扩展分区来用于此目的。

**1.6.3.** 我能挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中会映射到其他“分片”的末尾，例如你的 `D:` 盘可能是 **/dev/da0s5**，`E:` 盘是 **/dev/da0s6**，依此类推。当然，这个例子假设你的扩展分区在 SCSI 0 号盘上。对于 IDE 盘，请相应地把 `da` 换成 `ad`。除此之外，挂载扩展分区的方式与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我能在 FreeBSD 下运行 DOS 二进制文件吗？

在许多情况下，基于 BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续工作足以应付，尽管它仍有一些粗糙之处。如果你有兴趣参与这项工作，请向 [FreeBSD-emulation 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)发送邮件，表明你有兴趣加入这项持续的努力！

FreeBSD Ports 集合中的 [`emulators/pcemu`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可模拟 8088 以及足够的 BIOS 服务来运行 DOS 文本模式应用程序。它需要 X Window 系统（XFree86）才能运行。

## 2 发行版格式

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

如果你要从这个发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 启动软盘（制作方法参见[第 1.3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FLOPPIES)），引导它们并按照说明操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应该读完整份本文档（安装说明）。

如果你想做其他类型的安装，或只是对发行版的组成感到好奇，下面更详细地描述其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是一个层叠样式表（CSS）文件，某些 Web 浏览器用它来格式化 HTML 文档。
3. `bin`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被切分为较小的文件，以便（在必要时）打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含用于兼容旧发行版的发行集，以单个 gzip 压缩的 tar 文件分发——可以在发行时安装，也可以稍后运行各自的 `install.sh` 脚本安装。
5. **floppies/** 子目录包含软盘安装镜像；使用它们的更多信息可在[第 1.3 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#FLOPPIES)中找到。
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   #/stand/sysinstall configPackages
   ```

   也可以把 `packages` 中的单个文件名交给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports 集合可以像其他发行版一样安装，解包后约需 100MB。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取；如果你安装了 `doc` 发行集，也可在本地 **/usr/share/doc/handbook** 查阅。
7. 最后，`tools` 目录包含各种用于侦测磁盘几何参数、安装引导管理器等的 DOS 工具。它完全是可选的，只是为了方便用户而提供。

典型的发行目录（例如 `info` 发行集）内部如下：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，在怀疑数据损坏时可以使用，它仅供参考。实际安装过程并不使用它，也不需要随其他发行文件一起复制。`info.a*` 文件是切分过的 gzip 压缩 tar 文件，可以这样查看其内容：

```sh
# cat info.a* | tar tvzf -
```

在安装过程中，安装程序会自动拼接并解压它们。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行版时要寻找多少个分块。把发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，之后可用 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序来校验安装权限和校验和，以发现文件是否有任何改动。与 `bin` 发行版一起使用时，这是检测系统是否遭受特洛伊木马攻击的极佳方法。

最后，`install.sh` 文件供那些想在安装完成后再安装发行集的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行集，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述从旧版 FreeBSD 进行二进制升级的过程。

> **警告：** 尽管 FreeBSD 升级过程会尽力防止意外数据丢失，但此安装仍然完全可能*抹掉你的整个磁盘*！除非你已经充分备份了所有重要数据文件，否则请不要接受最后的确认请求。

> **重要：** 这些说明假设你使用的是与要升级到的 FreeBSD 版本配套的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会导致问题，而且已知会让系统处于无法使用的状态。这方面最常见的错误，是用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到较新的 FreeBSD 版本。这*不*推荐。

### 3.1 引言

升级过程会用与新 FreeBSD 发行版对应的发行集替换用户选择的发行集。它会保留标准的系统配置数据，以及用户数据、已安装的软件包和其他软件。

准备升级的管理员应在开始前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过在旧版本之上解压新版本的组件来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本来保持：

`Xaccel.ini`, `XF86Config`, `adduser.conf`, `aliases`, `aliases.db`, `amd.map`, `crontab`, `csh.cshrc`, `csh.login`, `csh.logout`, `cvsupfile`, `dhclient.conf`, `disktab`, `dm.conf`, `dumpdates`, `exports`, `fbtab`, `fstab`, `ftpusers`, `gettytab`, `gnats`, `group`, `hosts`, `host.conf`, `hosts.allow`, `hosts.equiv`, `hosts.lpd`, `inetd.conf`, `kerberosIV`, `localtime`, `login.access`, `login.conf`, `mail`, `mail.rc`, `make.conf`, `manpath.config`, `master.passwd`, `modems`, `motd`, `namedb`, `networks`, `newsyslog.conf`, `nsmb.conf`, `pam.conf`, `passwd`, `periodic`, `ppp`, `printcap`, `profile`, `pwd.db`, `rc.conf`, `rc.conf.local`, `rc.firewall`, `rc.local`, `remote`, `resolv.conf`, `rmt`, `sendmail.cf`, `sendmail.cw`, `services`, `shells`, `skeykeys`, `spwd.db`, `ssh`, `syslog.conf`, `ttys`, `uucp`

这些文件与新版本对应的版本会被移到 **/etc/upgrade/**。系统管理员可以查看这些新版本并按需合并各部分。请注意，其中许多文件相互依赖，最好的合并方式是把当前文件中所有站点特定的数据复制到新文件中。

在升级过程中，管理员会被提示选择一个位置，用于保存 **/etc/** 中的所有文件。如果其他文件做过本地修改，之后可以从该位置取回。

### 3.2 操作步骤

本节详细介绍升级过程。特别关注与普通安装有重大差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程会尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。开始升级前，管理员应记下设备名和对应的挂载点。这些挂载点应在此处输入。*不要*为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行集

选择发行集时，没有必须选择哪些的限制。一般来说，更新时应选择 `bin` 发行集，如果已安装手册页，还应选择 `man` 发行集。如果管理员希望增加额外功能，也可以选择原本未安装的其他发行集。

#### 3.2.4 安装之后

安装过程完成后，管理员会被提示检查新的配置文件。此时应检查以确保系统配置有效。尤其应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你想要更灵活、更精细的升级方法，请参见 FreeBSD 手册中的[前沿技术（The Cutting Edge）](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在启动软盘的主菜单中提供了“Fixit”选项。要使用它，你还需要一张按制作启动软盘相同方式生成的 `fixit.flp` 镜像软盘，或“live 文件系统” CDROM；后者通常是多张光盘的 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中（在 **/stand** 和 **/mnt2/stand** 目录中）有大量命令可用于检查、修复和查看文件系统及其内容。使用 fixit 选项*确实*需要一些 UNIX 管理经验。

### 4.2 常见安装问题问答

- [4.2.1. 安装 FreeBSD 后第一次从硬盘启动，内核加载并探测硬件，但停在类似下面的消息处：](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.2.1.)
- [4.2.2. 安装 FreeBSD 后第一次从硬盘启动，但启动管理器提示符每次都在引导菜单处只打印 `F?`，无法继续启动。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.2.2.)

**4.2.1.** 安装 FreeBSD 后第一次从硬盘启动，内核加载并探测硬件，但停在类似下面的消息处：

```sh
changing root device to wd1s1a panic: cannot mount root
```

出了什么问题？我能做什么？

启动帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

在启动盘不是系统中第一块盘的情况下，这是一个长期存在的问题。BIOS 使用的编号方案与 FreeBSD 不同，弄清楚哪个编号对应哪个编号很不容易。

当启动盘不是系统中的第一块盘时，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情况，两种情况都需要你告诉 FreeBSD 根文件系统的位置。做法是指定 BIOS 磁盘编号、磁盘类型以及该类型对应的 FreeBSD 磁盘编号。

第一种情况是你有两块 IDE 盘，各自配置在对应 IDE 总线上的主盘位置，而你想从第二块盘启动 FreeBSD。BIOS 把它们视为 0 号盘和 1 号盘，而 FreeBSD 把它们视为 `wd0` 和 `wd2`。

FreeBSD 位于 BIOS 1 号盘，类型为 `wd`，FreeBSD 磁盘编号为 2，所以应输入：

```sh
1:wd(2,a)kernel
```

请注意，如果主总线上有从盘，则上述做法不必要（而且实际上是错误的）。

第二种情况是系统中有不止一块 IDE 盘时从 SCSI 盘启动。此时 FreeBSD 磁盘编号小于 BIOS 磁盘编号。如果你有两块 IDE 盘以及一块 SCSI 盘，则 SCSI 盘是 BIOS 2 号盘，类型为 `da`，FreeBSD 磁盘编号为 0，所以应输入：

```sh
2:da(0,a)kernel
```

以告诉 FreeBSD 你想从 BIOS 2 号盘（系统中第一块 SCSI 盘）启动。如果你只有一块 IDE 盘，则应改用 `1:`。

确定正确的值之后，你可以用标准文本编辑器把命令原样写入 **/boot.config** 文件。除非另有指示，FreeBSD 会把该文件的内容作为 `boot:` 提示符的默认响应。

**4.2.2.** 安装 FreeBSD 后第一次从硬盘启动，但启动管理器提示符每次都在引导菜单处只打印 `F?`，无法继续启动。

安装 FreeBSD 时，你在分区编辑器中设置错了硬盘几何参数。请回到分区编辑器，指定硬盘实际的几何参数。你必须用正确的几何参数从头重新安装 FreeBSD。

如果你实在搞不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小的 DOS 分区，然后在它之后安装 FreeBSD。安装程序会识别该 DOS 分区并尝试从中推断正确的几何参数，这通常有效。

以下提示已不再推荐，但保留于此供参考：

如果你正在配置一台完全专用的 FreeBSD 服务器或工作站，不在乎（将来）与 DOS、Linux 或其他操作系统的兼容性，你也可以选择使用整个磁盘（分区编辑器中的 `A`），选择 FreeBSD 从第一个到最后一个扇区占用整个磁盘的非标准选项。这样就不必考虑几何参数，但除非你永远只在这块盘上运行 FreeBSD，否则会有一定限制。

### 4.3 已知硬件问题问答

> **注意：** 请把本节的硬件提示发送给 Jordan K. Hubbard <[jkh@FreeBSD.org](mailto:jkh@FreeBSD.org)>。

- [4.3.1. mcd(4) 驱动程序一直以为找到了设备，导致我的 Intel EtherExpress 卡无法工作。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.1.)
- [4.3.2. FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本上时却无法识别。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.2.)
- [4.3.3. FreeBSD 找到了我的 PCMCIA 网卡，虽然它声称工作正常，但似乎没有发出任何数据包。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.3.)
- [4.3.4. 系统找到了我的 ed(4) 网卡，但我不断收到设备超时错误。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.4.)
- [4.3.5. 我在 IBM ThinkPad (tm) 笔记本上引导了安装软盘，键盘全乱了。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.5.)
- [4.3.6. 当我尝试引导安装软盘时，看到下面的消息，似乎什么也没有发生。我也无法从键盘输入任何内容。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.6.)
- [4.3.7. 我有 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.7.)
- [4.3.8. 我想从磁带驱动器安装，但屏幕上只显示类似下面的内容：](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.8.)
- [4.3.9. 我已把 FreeBSD 安装到系统上，但从硬盘启动时挂起，并显示消息：](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.9.)
- [4.3.10. 我的系统找不到 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.10.)
- [4.3.11. 在 EISA HP Netserver 上安装时，主板上的 AIC-7xxx SCSI 控制器未被检测到。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.11.)
- [4.3.12. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.12.)
- [4.3.13. 我有一个据说有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.13.)
- [4.3.14. 在 Compaq Aero 笔记本上，当我尝试从软盘安装时，收到消息“No floppy devices found! Please check ...”。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.14.)
- [4.3.15. 当我第一次从硬盘启动基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.15.)
- [4.3.16. 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.16.)
- [4.3.17. 我的以太网适配器被检测为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.17.)
- [4.3.18. 我有一块 IBM EtherJet PCI 卡，fxp(4) 驱动程序能正确检测到它，但卡上的指示灯不亮，也无法连接到网络。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.18.)
- [4.3.19. 在 IBM Netfinity 3500 上安装期间配置网络时，系统死机。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.19.)
- [4.3.20. 当我安装到由 Mylex PCI RAID 控制器管理的硬盘上时，系统无法启动（例如出现 `read error` 消息）。](https://www.freebsd.org/releases/4.9R/installation-i386.html#Q4.3.20.)

**4.3.1.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动程序一直以为找到了设备，导致我的 Intel EtherExpress 卡无法工作。

使用 UserConfig 工具（参见 `HARDWARE.TXT`），禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，内核中只应保留你将使用的设备为启用状态。

**4.3.2.** FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本上时却无法识别。

这可能有几个问题。首先，FreeBSD 不支持多功能卡，所以如果你有以太网/调制解调器组合卡（例如 3C562），它就无法工作。3C589 卡的默认驱动与 FreeBSD 中其他所有驱动一样编写，依赖于卡自身存储在 NVRAM 中的配置数据。你必须正确配置 FreeBSD 的驱动，使其与 NVRAM 中存储的 IRQ、端口和 IOMEM 相匹配。

遗憾的是，唯一能读取这些数据的程序是 3COM 提供的 DOS 程序。此程序必须在绝对干净的系统上运行（不能有其他驱动在运行），而且它会抱怨找不到 CARD-Services，但仍会继续运行。这是读取 NVRAM 值所必需的。你需要知道 IRQ、端口和 IOMEM 值（后者被 3COM 称为 CIS tuple）。前两个可以在程序中设置，第三个不可设置，只能读取。拿到这些值后，在 UserConfig 中设置它们，你的卡就能被识别了。

**4.3.3.** FreeBSD 找到了我的 PCMCIA 网卡，虽然它声称工作正常，但似乎没有发出任何数据包。

许多 PCMCIA 卡可以使用 10-Base2（BNC）或 10-BaseT 连接器连接到网络。驱动程序无法“自动选择”正确的连接器，因此你必须告诉它使用哪个连接器。为了在两个连接器之间切换，必须设置链路标志。根据卡的型号，`-link0 link1` 或 `-link0 -link1` 会选择正确的网络连接器。你可以在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中，通过网络设置屏幕的 `Extra options to ifconfig:` 字段来设置这些标志。

**4.3.4.** 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我不断收到设备超时错误。

你的卡所用的 IRQ 可能与内核配置中指定的不同。ed 驱动默认不使用“软”配置（在 DOS 下用 EZSETUP 输入的值），但如果你在内核配置文件的 IRQ 字段中指定 `?`，它就会使用软件配置。

要么把卡上的跳线移到硬配置设置（必要时修改内核设置），要么在 UserConfig 中把 IRQ 指定为 `-1`，或在内核配置文件中指定 `?`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9，该中断与 IRQ 2 共享，经常引起问题（尤其是当你有一块使用 IRQ 2 的 VGA 卡时！）。如有可能，不应使用 IRQ 2 或 9。

**4.3.5.** 我在 IBM ThinkPad (tm) 笔记本上引导了安装软盘，键盘全乱了。

较旧的 IBM 笔记本使用非标准的键盘控制器，因此你必须告诉键盘驱动（`atkbd0`）进入一种在 ThinkPad 上可用的特殊模式。在 UserConfig 中把 `atkbd0` 的“Flags”改为 `0x4`，应该就能正常工作。（在 Input 菜单中查找“Keyboard”。）

**4.3.6.** 当我尝试引导安装软盘时，看到下面的消息，似乎什么也没有发生。我也无法从键盘输入任何内容。

```sh
Keyboard: no
```

由于空间不足，引导块中不再提供对旧式 XT/AT（84 键）键盘的完整支持。某些笔记本电脑也可能使用这类键盘。如果你仍在使用这类硬件，从 CD-ROM 或安装软盘启动时就会看到上述消息。

一看到这条消息，就按空格键，然后你会看到提示符：

```sh
>> FreeBSD/i386 BOOT
Default: x:xx(x,x)/boot/loader 
boot:
```

然后输入 `-Dh`，一切就应该正常继续。

**4.3.7.** 我有 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。

这些 CD-ROM 驱动器目前不受 FreeBSD 支持。这些驱动器的命令集与双速 CR-562 和 CR-563 驱动器不兼容。

单速的 CR-522 和 CR-523 驱动器可以通过它们使用 CD 托盘盒来辨认。

**4.3.8.** 我想从磁带驱动器安装，但屏幕上只显示类似下面的内容：

```sh
sa0(aha0:1:0) NOT READY csi 40,0,0,0
```

当前的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 有一个限制：在启动 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 时，磁带*必须*已在驱动器中，否则不会被检测到。请让磁带全程留在驱动器里再试一次。

**4.3.9.** 我已把 FreeBSD 安装到系统上，但从硬盘启动时挂起，并显示消息：

```sh
Changing root to /dev/da0a
```

这个问题可能出现在装有 3com 3c509 以太网适配器的系统上。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 设备驱动似乎对同样使用地址 0x300 的其他设备的探测很敏感。请通过对机器断电再上电（关闭再打开）来启动 FreeBSD 系统。在 `Boot:` 提示符处指定 `-c`。这会调用 UserConfig（参见上文[第 4.1 节](https://www.freebsd.org/releases/4.9R/installation-i386.html#REPAIRING)）。使用 `disable` 命令禁用地址 0x300 上除 ep0 驱动之外所有设备的探测。退出后，你的机器应能成功启动 FreeBSD。

**4.3.10.** 我的系统找不到 Intel EtherExpress 16 卡。

你必须把 Intel EtherExpress 16 卡设置为在地址 0xD0000 处进行内存映射，并使用 Intel 提供的 `softset.exe` 程序把映射内存大小设为 32K。

**4.3.11.** 在 EISA HP Netserver 上安装时，主板上的 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能够修复。为了至少能安装系统，请用 `-c` 选项启动进入 UserConfig，但*不要*使用漂亮的图形模式，而要用朴素的旧式 CLI 模式。在提示符处输入：

```sh
eisa 12
quit
```

（除了 `quit`，你也可以输入 `visual`，然后在图形模式下继续其余的配置会话。）虽然推荐编译自定义内核，但现在 dset 也能理解并保存这个值。

关于问题的解释以及如何继续，请参见 FAQ 第 3.16 节。请记住，如果你安装了 `doc` 发行版，可以在本地系统的 /usr/share/doc/FAQ 中找到 FAQ。

**4.3.12.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请引导安装启动软盘，在出现第一个菜单（是否进入内核 UserConfig 模式的选择）时，选择命令行界面（“专家模式”）版本，并在其中输入：

```sh
flags npx0 1
```

然后正常继续启动。这会被保存到你的内核中，因此只需做一次。

**4.3.13.** 我有一个据说有问题的 CMD640 IDE 控制器。

是的，确实有问题。除了通过旧式 wdc 驱动之外，FreeBSD 不支持此控制器。

**4.3.14.** 在 Compaq Aero 笔记本上，当我尝试从软盘安装时，收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，Aero 笔记本不会在 CMOS RAM 中声明其软驱。因此软盘驱动便认为没有配置驱动器。请进入 UserConfig 屏幕，把 `fdc0` 设备的 Flags 值设为 `0x1`。这会向驱动假装存在第一个软驱（作为 1.44 MB 驱动器），而完全不询问 CMOS。

**4.3.15.** 当我第一次从硬盘启动基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。

至少其中一些主板的 BIOS 似乎存在 bug，该 bug 导致 FreeBSD 引导程序误以为自己是从软盘启动。只有在你没有使用 BootEasy 引导管理器时才会出现问题。请以“兼容”模式对磁盘进行分片，并在 FreeBSD 安装期间安装 BootEasy 以避免此 bug，或升级 BIOS（详情请参见 Intel 的网站）。

**4.3.16.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。

使用 EISA 配置工具把 DSA 配置为使用 AHA-1540 仿真模式。此后 FreeBSD 会把 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下，系统将使用 DSA RAID 磁盘，但无法使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.3.17.** 我的以太网适配器被检测为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）

[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动程序目前存在缺陷，常常无法与 PCnet-FAST 和 PCnet-FAST+ 正确配合。你需要安装一块不同的以太网适配器。

**4.3.18.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序能正确检测到它，但卡上的指示灯不亮，也无法连接到网络。

我们不明白为什么会这样，IBM 也不明白（我们问过他们）。这块卡是标准的 Intel EtherExpress Pro/100，只是贴了 IBM 的标签，而这些卡通常工作得很好。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是安装一块不同的以太网适配器。

**4.3.19.** 在 IBM Netfinity 3500 上安装期间配置网络时，系统死机。

Netfinity 3500 的板载以太网存在问题，我们目前还无法查明原因。这可能与该系统的 SMP 功能配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.3.20.** 当我安装到由 Mylex PCI RAID 控制器管理的硬盘上时，系统无法启动（例如出现 `read error` 消息）。

Mylex 驱动中存在一个 bug，导致它忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。

本文档及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
