# FreeBSD 4.6-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

本文简要说明如何安装 FreeBSD/i386 4.6-RELEASE，特别着重于获取 FreeBSD 发行版。还给出了一些故障排查说明和常见问题。

## 1 安装 FreeBSD

本节介绍安装新 FreeBSD 发行版的过程。这些说明特别着重于获取 FreeBSD 4.6-RELEASE 发行版以及开始安装程序的过程。[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了有关安装程序本身的更深入信息，包括带截图的分步指南。

如果你要从先前的 FreeBSD 发行版升级，请参阅[第 3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#UPGRADING)了解升级说明。

### 1.1 入门

安装前最重要的一步，大概就是阅读 FreeBSD 随附的各种说明文档。与本 FreeBSD 发行版相关文档的路线图可在 `README.TXT` 中找到，该文件通常与此文件位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可在安装程序的文档菜单中访问。

请注意，如果你有互联网连接，FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这批文档可能看起来令人生畏，但花时间阅读它们，往往能省下数倍的时间。熟悉有哪些可用资源，在安装过程中遇到问题时也会很有帮助。

再周密的计划有时也会出错，因此如果遇到麻烦，请查看[第 4 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#TROUBLE)，其中包含有价值的故障排查信息。安装前还应阅读更新过的 `ERRATA.TXT`，因为它会提醒你此发行版在发布后临时报告的任何问题。

> **重要：** 尽管 FreeBSD 会尽力防止意外数据丢失，但如果你操作失误，此安装过程仍完全可能*抹掉整个磁盘*。除非你已充分备份重要数据，否则请不要进入 FreeBSD 安装的最终菜单。

### 1.2 硬件需求

IA-32 平台的 FreeBSD 需要 80386 或更好的处理器。[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序需要 16MB 内存；安装完成后，使用精简内核时 FreeBSD 本身可在 4-8MB 内存中运行。最小安装至少需要 100MB 可用硬盘空间；更现实的最低需求约为 250-350MB。有关缩小现有 DOS 分区以安装 FreeBSD 的方法，请参见下文。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常是两张）来开始安装过程。本节简要说明如何从 CDROM 安装或从互联网获取并制作这些软盘。请注意，在从 CDROM 安装 FreeBSD 的常见情形下，如果机器支持可引导 CDROM，则本节所述的步骤并不需要，可以跳过。

对于普通的 CDROM 或网络安装，你只需从 **floppies/** 目录将 `kern.flp` 和 `mfsroot.flp` 镜像（适用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases) 或手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页上获取 **release/floppies/kern.flp** 和 **release/floppies/mfsroot.flp** 文件。

取两张空白且刚格式化过的软盘，将 `kern.flp` 镜像复制到其中一张，将 `mfsroot.flp` 复制到另一张。这些镜像*不是* DOS 文件。你不能把它们当作普通文件简单复制到 DOS 或 UFS 软盘上，而需要在 DOS 下使用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令对软盘进行“镜像”复制。

例如，要在 DOS 下制作内核软盘镜像，你可以这样做：

```sh
C> fdimage kern.flp a:
```

前提是你已将 `fdimage.exe` 和 `kern.flp` 复制到某个目录中。对 `mfsroot.flp` 当然也要做同样的处理。

如果你在 UNIX 机器上制作引导软盘，可能会发现以下命令：

```sh
# dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
# dd if=floppies/kern.flp of=/dev/floppy
```

很好用，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的名称）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有以下两种方式从中开始安装：

- 如果你的系统支持可引导 CDROM 介质（通常是可在控制器设置菜单或某些系统的 PC BIOS 中选择启用的选项），并且已启用它，FreeBSD 支持“El Torrito”可引导 CD 标准。只需将安装 CD 放入 CDROM 驱动器并引导系统即可开始安装。

- 从每个 FreeBSD 发行版的 **floppies/** 目录制作一组 FreeBSD 引导软盘。可以直接使用 DOS 下的 `makeflp.bat` 脚本，或阅读[第 1.3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FLOPPIES)了解在不同操作系统下制作引导软盘的更多信息。然后只需从第一张软盘引导，很快你就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或你的计算机不支持从 CDROM 引导），而想简单地通过 PPP、SLIP 或专用连接从网络安装，则应使用[第 1.3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FLOPPIES)中的说明，从 `floppies/kern.flp` 和 `floppies/mfsroot.flp` 文件制作一组 FreeBSD 引导软盘来开始安装。使用 `kern.flp` 软盘重启计算机；在提示时插入 `mfsroot.flp` 软盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FTPNFS)获取有关通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的详细说明

一旦你以某种方式进入初始安装界面，就应该能够按照各个菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，还建议阅读“文档”子菜单中的一些文档，以及第一个菜单中的通用“用法”说明。

> **注意：** 如果在某个界面卡住了，请按 **F1** 键查看与该部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“标准”安装模式也是最受推荐的，因为它确保你沿途访问所有重要的检查清单项。如果你对 FreeBSD 安装过程相当熟悉，并且*确切*知道你想做什么，请使用“快速”或“自定义”安装选项。如果你要升级现有系统，请使用“升级”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质类型安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参见[第 1.4 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台有网络连接的机器上的 CDROM 驱动器中的 FreeBSD 发行版 CD，也有几种方法：

- 如果你能从某台 FreeBSD 机器的 CDROM 驱动器直接进行 FTP 安装，那相当简单：只需将以下行添加到密码文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```ini
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在执行安装的机器上，进入 Options 菜单，将 Release Name 设为 `any`。然后在 ftp 站点菜单中选择“URL”，将 Media 类型选为 `FTP`，并输入 `ftp://`*`machine`*。

  > **警告：** 这可能允许本地网络（或互联网）上的任何人以此机器进行“匿名 FTP”连接，而这可能并非你所希望的结果。

- 如果你更愿意使用 NFS 将 CDROM 直接导出给要安装的机器，需要先在（装有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载该 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定该怎么做，那么除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并适当配置，NFS 安装大概不是你最好的选择。假设这一部分进展顺利，安装目标机器时，你应能输入 *`cdrom-host`*`:/cdrom` 作为 NFS 安装的路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装，无论是由于硬件不受支持，还是只是因为你喜欢用困难的方式做事，都必须先准备一些用于安装的软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#LAYOUT)，尤其注意“发行版格式”一节，因为它说明了哪些文件需要放到软盘上，哪些可以放心跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，则*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘常常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了格式化不当的介质。请自己重新格式化，以确保无误。

如果你在另一台 FreeBSD 机器上制作软盘，格式化仍然是个好主意，尽管不必在每张软盘上放置 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上创建 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0.1440
# disklabel -w -r fd0.1440 floppy3
# newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，你需要把文件复制上去。发行文件被切分成大小合适的块，5 个块正好能装进一张常规的 1.44MB 软盘。遍历所有软盘，在每张上尽可能多地装入文件，直到你想要的各发行版都按这种方式打包完毕。每个发行版应放入软盘上各自的子目录中，例如：**a:\bin\bin.inf**、**a:\bin\bin.aa**、**a:\bin\bin.ab**……

> **重要：** `bin.inf` 文件也必须放在 `bin` 集合的第一张软盘上，因为安装程序会读取它以确定在获取和拼接发行版时需要查找多少个附加片段。将发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集合的第一张软盘。`README.TXT` 中对此也有说明。

进入安装的 Media 界面后，选择“Floppy”，其余部分会提示你操作。

#### 1.5.3 从 DOS 分区安装

要从 MS-DOS 分区安装，你只需将发行版中的文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要从 DOS 使用从 CDROM 复制的文件进行 FreeBSD 的最小安装，你可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BIN C:\FREEBSD\BIN
```

前提是 `E:` 是你挂载 CD 的位置。

对于你想从 DOS 安装的每个发行版（并且有足够空闲空间），请将它们分别安装到 `C:\FREEBSD` 下的一个目录中；`BIN` 发行版只是最低要求。

复制完目录后，你可以像平常一样从软盘启动安装，并在需要时选择“DOS”作为介质类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件已简单地 tar 到磁带上，因此在获取了所需发行版的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们放到磁带上，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/rsa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（你可以自行选择）中留出足够空间，以容纳你所创建磁带的*完整*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预计所需的临时空间与磁带上写入的内容一样多。

> **注意：** 进行安装时，磁带必须在从引导软盘引导*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FLOPPIES)所述制作引导软盘，然后继续安装。

#### 1.5.5 通过 FTP 或 NFS 从网络安装

按第一节所述制作引导软盘后，你可以通过三种连接类型之一从网络加载其余安装内容：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接链路之前与之交互，那么我建议改用 PPP 工具。

如果你使用 PPP，请确保手边有你的互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程中较早的时候就会需要它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，它可以直接从 ISP 那里获取此信息。

你还需要知道如何使用你所使用品牌调制解调器的各种“AT 命令”进行拨号，因为 PPP 拨号器只提供非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率远高于串口通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不需要使用“真正的”IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址即可（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要：** 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置界面的“ifconfig 额外选项”字段中指定 `link0`，以便兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的表格包含在 FreeBSD 硬件说明中（参见引导软盘文档菜单或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡，请务必在笔记本电脑开机*之前*将其插入。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡的“热插拔”。

你还需要知道你在网络上的 IP 地址、子网的 `netmask` 值以及你的机器名。你的系统管理员可以告诉你哪些值适合你特定的网络设置。如果你要通过名称而不是 IP 地址来引用其他主机，还需要一个名称服务器以及可能的网关地址（如果你使用 PPP，那就是你提供商的 IP 地址）来与之通信。如果你想通过 HTTP 代理进行 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试此类安装之前，你真的应该*先*询问你的系统管理员。在活动网络上随机选择一个 IP 地址或子网掩码几乎注定无法工作，而且很可能会招来那位系统管理员的一顿说教。

一旦某种网络连接正常工作，就可以通过 NFS 或 FTP 继续安装。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将你想要的 FreeBSD 发行版文件复制到某台服务器上，然后在 NFS 介质选择中指向它。

如果此服务器仅支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在 Options 菜单中设置此选项才能继续安装。

如果你的以太网卡质量较差、传输速率非常慢，你可能还想切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能使用不同的约定。如果你收到来自服务器的 `Permission Denied` 消息，很可能是你没有正确启用此功能。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中提供了几乎适用于世界任何地方的完整合理选项菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者在正确配置名称服务器时遇到麻烦，也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也可以使用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器发起与客户端的连接。这无法穿过大多数防火墙，但通常与不支持被动模式的旧 FTP 服务器配合最好。如果你的连接在被动模式下挂起，请尝试此模式。

- FTP Passive：此模式设置 FTP“被动”模式，阻止服务器向客户端打开连接。对于要通过不允许在随机端口地址上建立入站连接的防火墙的用户，此选项最佳。

- FTP via an HTTP proxy：此选项指示 FreeBSD 对所有 FTP 操作使用 HTTP 连接到代理。代理会转换请求并将其发送到 FTP 服务器。这允许用户穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除 FTP 服务器外，还必须指定代理的主机名。

  在少见的 FTP 代理不经过 HTTP 的情况下，你可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，*`port`* 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想仅使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。

2. 拔下键盘（没错，就是这样！），然后在键盘拔下的情况下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。

3. 如果串口控制台上没有任何输出，请重新插上键盘并等待几声蜂鸣。如果你从 CDROM 引导，听到蜂鸣后立即转到[第 5 步](https://www.freebsd.org/releases/4.6R/installation-i386.html#HITSPACE)。

4. 对于软盘引导，第一声蜂鸣表示应取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，然后按 **Enter** 并等待另一声蜂鸣。

5. 敲空格键，然后输入

   ```sh
   boot -h
   ```

   现在你肯定应该能在串口上看到所有内容。如果仍然不行，请检查串口线缆以及终端模拟程序或实际终端设备的设置。应设置为 9600 波特率、8 位、无奇偶校验。

### 1.6 IA-32 架构用户问答

- 1.6.1. [救命！我没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q1.6.1.)
- 1.6.2. [我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q1.6.2.)
- 1.6.3. [我可以挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q1.6.3.)
- 1.6.4. [我可以在 FreeBSD 下运行 DOS 二进制程序吗？](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q1.6.4.)

**1.6.1.** 救命！我没有空间了！我需要先删除所有内容吗？

如果你的机器已经在运行 DOS，并且几乎没有或完全没有空闲空间供 FreeBSD 安装，那也并非无计可施！你可能会发现 FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD ftp 站点上提供的 **FIPS** 工具相当有用。

**FIPS** 允许你将现有的 DOS 分区一分为二，保留原分区，并允许你安装到第二个空闲部分。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对你的 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你提供其余所需信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你实际上会看到原来只有一个 DOS 主分区的地方现在有两个。不要惊慌！你只需删除多余的 DOS 主分区即可（通过检查其大小确保删对了）。

**FIPS** 目前不适用于较新版本 Windows 95 所使用的 FAT32 或 VFAT 风格分区。要拆分此类分区，你需要 **Partition Magic** 之类的商业产品。抱歉，如果你的 Windows 分区占满了整个磁盘而又不想从头重新安装，那就只能接受这个现实了。

**1.6.2.** 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的那部分。文件系统的其余部分会显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你很可能会非常后悔！

如果你希望如此，最好另外创建一个未压缩的 DOS 扩展分区，用于 DOS 与 FreeBSD 之间的通信。

**1.6.3.** 我可以挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射到其他“slice”的末尾，例如你的 `D:` 盘可能是 `/dev/da0s5`，`E:` 盘是 `/dev/da0s6`，依此类推。当然，此示例假定你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `da` 替换为 `ad`。除此之外，挂载扩展分区与挂载任何其他 DOS 驱动器完全一样，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我可以在 FreeBSD 下运行 DOS 二进制程序吗？

与 BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具相关的持续工作在许多情况下已经够用，尽管它仍有一些粗糙之处。如果你有兴趣参与这项工作，请发送邮件到 FreeBSD 模拟邮件列表 <freebsd-emulation@FreeBSD.org>，并说明你有兴趣加入这项持续的努力！

FreeBSD Ports 集合中的 [`emulators/pcemu`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可模拟 8088 以及足够的 BIOS 服务，以运行 DOS 文本模式应用程序。它需要 X Window System（XFree86）才能运行。

## 2 发行版格式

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

如果你想从此发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（制作方法参见[第 1.3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FLOPPIES)），引导它们并按说明操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应阅读本文档（安装说明）的全部内容。

如果你要尝试其他类型的安装，或者只是对发行版的组织方式感到好奇，下面会更详细地逐一说明每一项：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。一些发行版还可能包含其他格式的文档，如 PDF 或 PostScript。

2. `docbook.css` 是一个层叠样式表（CSS）文件，某些 Web 浏览器用它来格式化 HTML 文档。

3. `XF86336` 目录包含 XFree86 项目的 3.3.6 发行版，由一系列 gzip 压缩的 tar 文件组成，其中包含 XFree86 发行版的各个组件。

4. `bin`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被切分为较小的文件，以便（在需要时）打包到软盘上。

5. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件分发——可在发行时或之后运行其 `install.sh` 脚本来安装。

6. **floppies/** 子目录包含软盘安装镜像；有关使用它们的更多信息，请参见[第 1.3 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#FLOPPIES)。

7. `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   # /stand/sysinstall configPackages
   ```

   也可以通过将 `packages/` 中的各个文件名提供给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports 集合可以像任何其他发行版一样安装，解包后约需 100MB 空间。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取，如果你安装了 `doc` 发行版，也可从本地的 **/usr/share/doc/handbook** 获取。

8. 最后，`tools` 目录包含用于探测磁盘几何结构、安装引导管理器等的各种 DOS 工具。它完全是可选的，仅为方便用户而提供。

典型的发行目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，供怀疑数据损坏时参考，纯粹用于参照。它不被实际安装过程使用，也无需随其余发行文件一起复制。`info.a*` 文件是切分后的 gzip 压缩 tar 文件，其内容可通过以下命令查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，它们会被安装程序自动拼接并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它以确定在获取和拼接发行版时需要查找多少个片段。将发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集合的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，之后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，对照文件可能发生的任何修改来验证安装权限和校验和。与 `bin` 发行版一起使用时，这是检测系统是否遭受特洛伊木马攻击的绝佳方法。

最后，`install.sh` 文件供那些希望在安装时点之后安装发行版的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行版，你可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明介绍从较旧版本的 FreeBSD 进行二进制升级的过程。

> **警告：** 尽管 FreeBSD 升级过程会尽力防止意外数据丢失，但此安装过程仍完全可能*抹掉整个磁盘*！除非你已充分备份重要数据文件，否则请不要接受最终的确认请求。

> **重要：** 这些说明假定你使用的是打算升级到的 FreeBSD 版本所附带的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎必然会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是从现有安装中使用旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到更新的 FreeBSD 版本。这*不*推荐。

### 3.1 引言

升级过程会用新 FreeBSD 发行版对应的发行版替换用户选择的发行版。它会保留标准系统配置数据以及用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整研究本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过在旧版本之上解压新版本的组件来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本得以保留：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`host.conf`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`kerberosIV`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`modems`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

与新版本对应的这些文件版本会被移到 **/etc/upgrade/**。系统管理员可以浏览这些新版本并按需合并组件。请注意，其中许多文件相互依赖，最好的合并方法是将当前文件中的所有站点特定数据复制到新文件中。

在升级过程中，系统会提示管理员选择一个位置，以保存 **/etc/** 中的所有文件。如果对其他文件做了本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详细介绍升级过程。特别关注与正常安装有实质差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程会尽力防止意外错误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出指定磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称和对应的挂载点。这些挂载点应在此处输入。*不要*为任何文件系统设置“newfs 标志”，因为这会导致数据丢失。

#### 3.2.3 选择发行版

选择发行版时，对必须选择哪些没有限制。一般规则是，更新时应选择 `bin` 发行版；如果已安装手册页，还应选择 `man` 发行版。如果管理员希望增加额外功能，可以选择原先未安装的其他发行版。

#### 3.2.4 安装之后

安装过程完成后，系统会提示管理员检查新的配置文件。此时应进行检查，确保系统配置有效。尤其应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更高级的升级方法感兴趣，请参阅 FreeBSD 手册中的[前沿（The Cutting Edge）](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含有关从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更可能导致的各种升级问题。

## 4 故障排查

### 4.1 修复现有 FreeBSD 安装

FreeBSD 在引导软盘的主菜单中提供“Fixit”选项。要使用它，你还需要一张 `fixit.flp` 镜像软盘（制作方式与引导软盘相同），或“live 文件系统”CDROM；通常是多张光盘的 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中（在 **/stand** 和 **/mnt2/stand** 目录下）有大量命令可用于检查、修复和查看文件系统及其内容。使用 fixit 选项需要一定的 UNIX 管理经验。

### 4.2 常见安装问题问答

- 4.2.1. [安装 FreeBSD 后第一次从硬盘引导，内核加载并探测硬件，但停在类似以下的消息处：](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.2.1.)
- 4.2.2. [安装 FreeBSD 后第一次从硬盘引导，但引导管理器提示每次只在引导菜单打印 `F?`，无法继续引导。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.2.2.)

**4.2.1.** 安装 FreeBSD 后第一次从硬盘引导，内核加载并探测硬件，但停在类似以下的消息处：

```sh
changing root device to wd1s1a panic: cannot mount root
```

出了什么问题？我该怎么办？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

当引导磁盘不是系统中的第一块磁盘时，存在一个长期存在的问题。BIOS 使用的编号方案与 FreeBSD 不同，而要弄清哪些编号相互对应是件很难做对的事。

在引导磁盘不是系统中第一块磁盘的情况下，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情况，在两种情况下，你都需要告诉 FreeBSD 根文件系统在哪里。你需要指定 BIOS 磁盘编号、磁盘类型以及该类型对应的 FreeBSD 磁盘编号。

第一种情况是：你有两块 IDE 磁盘，各自配置为相应 IDE 总线上的主盘，并希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `wd0` 和 `wd2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `wd`，FreeBSD 磁盘编号为 2，因此你应输入：

```sh
1:wd(2,a)kernel
```

请注意，如果主总线上有从盘，则上述做法既非必要（实际上也是错误的）。

第二种情况涉及在系统中有不止一块 IDE 磁盘时从 SCSI 磁盘引导。此时，FreeBSD 磁盘编号小于 BIOS 磁盘编号。如果你有两块 IDE 磁盘以及一块 SCSI 磁盘，则 SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘编号为 0，因此你应输入：

```sh
2:da(0,a)kernel
```

以告诉 FreeBSD 你想从 BIOS 磁盘 2 引导，即系统中的第一块 SCSI 磁盘。如果你只有一块 IDE 磁盘，则应改用 `1:`。

一旦确定了要使用的正确值，你就可以用标准文本编辑器将命令原样写入 **/boot.config** 文件。除非另有指示，FreeBSD 会将此文件的内容作为 `boot:` 提示的默认响应。

**4.2.2.** 安装 FreeBSD 后第一次从硬盘引导，但引导管理器提示每次只在引导菜单打印 `F?`，无法继续引导。

安装 FreeBSD 时，你在分区编辑器中设置硬盘几何结构有误。请回到分区编辑器，指定硬盘的实际几何结构。你必须使用正确的几何结构从头重新安装 FreeBSD。

如果你完全无法弄清机器的正确几何结构，这里有个提示：在磁盘开头安装一个小 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到该 DOS 分区，并尝试从中推断正确的几何结构，这通常可行。

以下提示已不再推荐，但保留在此供参考：

> 如果你要搭建一台真正专用的 FreeBSD 服务器或工作站，不在乎与 DOS、Linux 或其他操作系统的（未来）兼容性，也可以选择使用整个磁盘（分区编辑器中的“A”），选择 FreeBSD 从第一个到最后一个扇区占据整个磁盘的非标准选项。这将完全抛开几何结构的考虑，但除非你永远只在这块磁盘上运行 FreeBSD，否则会有些限制。

### 4.3 已知硬件问题问答

> **注意：** 请将本节的硬件提示发送给 Jordan K. Hubbard `<jkh@FreeBSD.org>`。

- [4.3.1.](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.1.) [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是以为找到了设备，导致我的 Intel EtherExpress 网卡无法工作。
- 4.3.2. [FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本电脑上时却无法识别。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.2.)
- 4.3.3. [FreeBSD 找到了我的 PCMCIA 网卡，但尽管它声称工作正常，却似乎没有数据包发出。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.3.)
- 4.3.4. [系统找到了我的 ed(4) 网卡，但我总是遇到设备超时错误。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.4.)
- 4.3.5. [我有一台 Matsushita/Panasonic 驱动器，但系统无法识别它。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.5.)
- 4.3.6. [我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，键盘完全错乱。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.6.)
- 4.3.7. [当我尝试引导安装软盘时，看到以下消息，似乎什么也没有发生。我也无法从键盘输入任何内容。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.7.)
- 4.3.8. [我有一台 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.8.)
- 4.3.9. [我尝试从磁带驱动器安装，但屏幕上只显示类似这样的内容：](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.9.)
- 4.3.10. [我已将 FreeBSD 安装到系统上，但从硬盘引导时挂起，消息为：](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.10.)
- 4.3.11. [我的系统找不到 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.11.)
- 4.3.12. [在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.12.)
- 4.3.13. [我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.13.)
- 4.3.14. [我有一块据说有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.14.)
- 4.3.15. [在 Compaq Aero 笔记本上，尝试从软盘安装时，我收到消息“No floppy devices found! Please check ...”](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.15.)
- 4.3.16. [当我第一次从硬盘引导基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.16.)
- 4.3.17. [在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.17.)
- 4.3.18. [我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.18.)
- [4.3.19.](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.19.) 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。
- 4.3.20. [在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.20.)
- 4.3.21. [当我安装到由 Mylex PCI RAID 控制器管理的驱动器上时，系统无法引导（例如出现 `read error` 消息）。](https://www.freebsd.org/releases/4.6R/installation-i386.html#Q4.3.21.)

**4.3.1.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是以为找到了设备，导致我的 Intel EtherExpress 网卡无法工作。

使用 UserConfig 工具（参见 `HARDWARE.TXT`）并禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，内核中应只保留你将使用的设备为启用状态。

**4.3.2.** FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本电脑上时却无法识别。

可能有几个问题。首先，FreeBSD 不支持多功能卡，因此如果你有一块以太网/调制解调器组合卡（如 3C562），它将无法工作。3C589 卡的默认驱动与 FreeBSD 中所有其他驱动一样编写，依赖卡自身存储在 NVRAM 中的配置数据来工作。你必须正确配置 FreeBSD 的驱动，使其与 NVRAM 中存储的 IRQ、端口和 IOMEM 匹配。

不幸的是，唯一能读取它们的程序是 3COM 提供的 DOS 程序。此程序必须在绝对干净的系统上运行（不能有其他驱动在运行），并且程序会抱怨找不到 CARD-Services，但仍会继续。这对于读取 NVRAM 值是必要的。你需要知道 IRQ、端口和 IOMEM 值（后者被 3COM 称为 CIS tuple）。前两个可以在程序中设置，第三个无法设置，只能读取。一旦获得这些值，在 UserConfig 中设置它们，你的卡就能被识别。

**4.3.3.** FreeBSD 找到了我的 PCMCIA 网卡，但尽管它声称工作正常，却似乎没有数据包发出。

许多 PCMCIA 卡可以使用 10-Base2（BNC）或 10-BaseT 连接器连接到网络。驱动无法“自动选择”正确的连接器，因此必须告诉它使用哪个连接器。要在两种连接器之间切换，必须设置链路标志。取决于卡的型号，`-link0 link1` 或 `-link0 -link1` 会选择正确的网络连接器。你可以在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中通过网络设置界面的 `Extra options to ifconfig:` 字段来设置这些标志。

**4.3.4.** 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我总是遇到设备超时错误。

你的卡可能位于与内核配置中指定的不同的 IRQ 上。ed 驱动默认不使用“软”配置（在 DOS 下使用 EZSETUP 输入的值），但如果你在内核配置文件中的 IRQ 字段指定 `?`，它就会使用软件配置。

要么将卡上的跳线移到硬配置设置（必要时修改内核设置），要么在 UserConfig 中将 IRQ 指定为 `-1`，或在内核配置文件中指定为 `?`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9 上，它与 IRQ 2 共享，常常是问题的根源（尤其是当你有一块使用 IRQ 2 的 VGA 卡时！）。如有可能，应避免使用 IRQ 2 或 9。

**4.3.5.** 我有一台 Matsushita/Panasonic 驱动器，但系统无法识别它。

请确认 [matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动所设置的 I/O 端口与你所拥有主机接口卡相匹配。（某些 SoundBlaster DOS 驱动报告的 CD-ROM 接口硬件 I/O 端口地址比实际低 0x10。）

如果你通过检查板卡或文档无法确定卡的设置，可以使用 UserConfig 将 `port` 参数（I/O 端口）改为 -1 并启动系统。此设置会使驱动查看各厂商用于其 Matsushita/Panasonic/Creative CD-ROM 接口的多个 I/O 端口。一旦驱动定位到地址，你应再次运行 UserConfig 并指定正确的地址。将 `port` 参数保持为 -1 会增加系统引导所需的时间，并可能干扰其他设备。

仅支持倍速的 Matsushita CR-562 和 CR-563。

**4.3.6.** 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，键盘完全错乱。

较旧的 IBM 笔记本电脑使用非标准的键盘控制器，因此你必须告诉键盘驱动（atkbd0）进入一种在 ThinkPad 上可用的特殊模式。在 UserConfig 中将 atkbd0 的“Flags”改为 0x4，应该就能正常工作。（在 Input 菜单中查找“Keyboard”。）

**4.3.7.** 当我尝试引导安装软盘时，看到以下消息，似乎什么也没有发生。我也无法从键盘输入任何内容。

```sh
Keyboard: no
```

由于空间不足，引导块中不再提供对旧 XT/AT（84 键）键盘的完整支持。一些笔记本电脑可能也使用这种键盘。如果你仍在使用此类硬件，从 CD-ROM 或安装软盘引导时会看到上述消息。

一看到此消息，就敲空格键，你会看到提示：

```sh
>> FreeBSD/i386 BOOT
Default: x:xx(x,x)/boot/loader
boot:
```

然后输入 **`-Dh`**，一切应能正常进行。

**4.3.8.** 我有一台 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。

FreeBSD 目前不支持这些 CD-ROM 驱动器。这些驱动器的命令集与倍速的 CR-562 和 CR-563 驱动器不兼容。

单速的 CR-522 和 CR-523 驱动器可以通过它们使用 CD 托盘（caddy）来识别。

**4.3.9.** 我尝试从磁带驱动器安装，但屏幕上只显示类似这样的内容：

```sh
sa0(aha0:1:0) NOT READY csi 40,0,0,0
```

当前 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 有一个限制：在启动 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 时磁带*必须*在驱动器中，否则不会被检测到。请在整个过程中保持磁带在驱动器中再试一次。

**4.3.10.** 我已将 FreeBSD 安装到系统上，但从硬盘引导时挂起，消息为：

```sh
Changing root to /dev/da0a
```

此问题可能出现在装有 3com 3c509 以太网适配器的系统中。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 设备驱动似乎对同样使用地址 0x300 的其他设备的探测很敏感。通过断电重启（关闭再打开）来引导你的 FreeBSD 系统。在 `Boot:` 提示符处指定 `-c`。这将调用 UserConfig（参见上文的[第 4.1 节](https://www.freebsd.org/releases/4.6R/installation-i386.html#REPAIRING)）。使用 `disable` 命令禁用除 ep0 驱动外所有位于地址 0x300 的设备的探测。退出后，你的机器应能成功引导 FreeBSD。

**4.3.11.** 我的系统找不到 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 处进行内存映射，并将映射内存量设为 32K。

**4.3.12.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能够修复。为了至少能安装系统，请使用 `-c` 选项引导进入 UserConfig，但*不要*使用漂亮的图形模式，而应使用朴素的老式 CLI 模式。在提示符处输入：

```sh
eisa 12
quit
```

（除了“quit”，你也可以输入“visual”，并在图形模式下继续其余的配置会话。）虽然建议编译自定义内核，但 dset 现在也懂得保存此值。

有关此问题的解释以及如何继续，请参阅 FAQ 主题 3.16。请记住，如果你安装了 `doc` 发行版，可以在本地系统的 /usr/share/doc/FAQ 中找到 FAQ。

**4.3.13.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请引导安装引导软盘，当出现第一个菜单（选择是否进入内核 UserConfig 模式）时，选择命令行界面（“专家模式”）版本，并在其中输入：

```sh
flags npx0 1
```

然后正常继续引导。此设置会保存到你的内核中，因此只需执行一次。

**4.3.14.** 我有一块据说有问题的 CMD640 IDE 控制器。

是的，它确实有问题。除通过旧的 wdc 驱动外，FreeBSD 不支持此控制器。

**4.3.15.** 在 Compaq Aero 笔记本上，尝试从软盘安装时，我收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，它们不会在 Aero 笔记本的 CMOS RAM 中声明其软盘驱动器。因此，软盘驱动假定没有配置驱动器。进入 UserConfig 界面，将 fdc0 设备的 Flags 值设为 0x1。这会向驱动假装第一台软盘驱动器（作为 1.44 MB 驱动器）存在，而完全不去询问 CMOS。

**4.3.16.** 当我第一次从硬盘引导基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。

至少在某些此类主板上，BIOS 似乎存在一个 bug，导致 FreeBSD 引导加载程序认为它正在从软盘引导。只有在你没有使用 BootEasy 引导管理器时，这才是个问题。以“兼容”模式对磁盘进行分区，并在 FreeBSD 安装期间安装 BootEasy 以避开此 bug，或者升级 BIOS（详情请参见 Intel 网站）。

**4.3.17.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。

使用 EISA 配置工具将 DSA 配置为使用 AHA-1540 仿真。之后 FreeBSD 会将 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，irq 11、端口 340。在仿真模式下，系统将使用 DSA RAID 磁盘，但你不能使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.3.18.** 我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）

[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动目前有缺陷，与 PCnet-FAST 和 PCnet-FAST+ 配合时常常无法正常工作。你需要安装另一块以太网适配器。

**4.3.19.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样，IBM 也不明白（我们问过他们）。此卡是带有 IBM 标签的标准 Intel EtherExpress Pro/100，而这些卡通常工作得很好。你可能只会在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是安装另一块以太网适配器。

**4.3.20.** 在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。

Netfinity 3500 的板载以太网存在问题，我们目前尚未能查明。这可能与系统的 SMP 特性配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.3.21.** 当我安装到由 Mylex PCI RAID 控制器管理的驱动器上时，系统无法引导（例如出现 `read error` 消息）。

Mylex 驱动存在一个 bug，导致它忽略 BIOS 中的“8GB”几何结构模式设置。请改用 2GB 模式。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)再联系 <questions@FreeBSD.org>。

如有关于本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
