# FreeBSD 4.10-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

本文简要说明如何安装 FreeBSD/i386 4.10-RELEASE，特别着重于获取 FreeBSD 发行版。还给出了一些故障排查说明和常见问题。

## 1 安装 FreeBSD

本节介绍安装新 FreeBSD 发行版的过程。这些说明特别着重于获取 FreeBSD 4.10-RELEASE 发行版以及开始安装程序的过程。[FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)的[“安装 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了有关安装程序本身的更深入信息，包括带截图的分步指南。

如果你要从先前的 FreeBSD 发行版升级，请参阅[第 3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#UPGRADING)了解升级说明。

### 1.1 入门

安装前最重要的一步，大概就是阅读 FreeBSD 随附的各种说明文档。与本 FreeBSD 发行版相关文档的路线图可在 `README.TXT` 中找到，该文件通常与此文件位于同一位置；其中大多数文档（如发行说明和硬件兼容列表）也可在安装程序的文档菜单中访问。

请注意，如果你有互联网连接，FreeBSD [FAQ](http://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/)和[手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可从 [FreeBSD 项目网站](http://www.freebsd.org/)获取。

这批文档可能看起来令人生畏，但花时间阅读它们，往往能省下数倍的时间。熟悉有哪些可用资源，在安装过程中遇到问题时也会很有帮助。

再周密的计划有时也会出错，因此如果遇到麻烦，请查看[第 4 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#TROUBLE)，其中包含有价值的故障排查信息。安装前还应阅读更新过的 `ERRATA.TXT`，因为它会提醒你此发行版在发布后临时报告的任何问题。

> **重要：** 尽管 FreeBSD 会尽力防止意外数据丢失，但如果你操作失误，此安装过程仍完全可能**抹掉整个磁盘**。除非你已充分备份重要数据，否则请不要进入 FreeBSD 安装的最终菜单。

### 1.2 硬件需求

i386 版 FreeBSD 需要 80386 或更好的处理器。[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序需要 16MB 内存；安装完成后，使用精简内核时 FreeBSD 本身可在 4-8MB 内存中运行。最小安装至少需要 100MB 可用硬盘空间；更现实的最低需求约为 250-350MB。有关缩小现有 DOS 分区以安装 FreeBSD 的方法，请参见下文。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常是两张）来开始安装过程。本节简要说明如何从 CDROM 安装或从互联网获取并制作这些软盘。请注意，在从 CDROM 安装 FreeBSD 的常见情形下，如果机器支持可引导 CDROM，则本节所述的步骤并不需要，可以跳过。

对于普通的 CDROM 或网络安装，你只需从 **floppies/** 目录将 `kern.flp` 和 `mfsroot.flp` 镜像（适用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 或手册的 [FTP 站点](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分列出的众多镜像之一，或 [http://www.freebsdmirrors.org/](http://www.freebsdmirrors.org/) 网页上获取 **release/floppies/kern.flp** 和 **release/floppies/mfsroot.flp** 文件。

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

效果不错，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软驱的命名各不相同）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有两种方式从它开始安装：

- 如果你的系统支持可引导 CDROM 介质（通常是可在控制器设置菜单中或某些系统的 PC BIOS 中选择启用的选项）且已启用，FreeBSD 支持“El Torrito”可引导 CD 标准。只需将安装 CD 放入 CDROM 驱动器并引导系统，即可开始安装。
- 从每个 FreeBSD 发行版的 **floppies/** 目录制作一组 FreeBSD 引导软盘。你可以直接在 DOS 下使用 `makeflp.bat` 脚本，或阅读[第 1.3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FLOPPIES)了解在不同操作系统下制作可引导软盘的更多信息。然后只需从第一张软盘引导，很快就能进入 FreeBSD 安装程序。

如果你没有 CDROM（或计算机不支持从 CDROM 引导），而想通过 PPP、SLIP 或专线连接直接从网络安装，则应从 **floppies/kern.flp** 和 **floppies/mfsroot.flp** 文件制作一组 FreeBSD 引导软盘来开始安装，方法参见[第 1.3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FLOPPIES)。使用 `kern.flp` 软盘重启计算机；在提示时插入 `mfsroot.flp` 软盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FTPNFS)，了解通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装方式的细节

无论你以何种方式进入初始安装屏幕，都应该能够按照菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读文档子菜单中的一些文档，以及第一个菜单上的通用“Usage”说明。

> **注意：** 如果在某个屏幕卡住，请按 **F1** 键查看与该部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使你安装过，“Standard”安装模式也是最推荐的，因为它能确保你依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程已经相当熟悉，并且*确切*知道自己想做什么，可以使用“Express”或“Custom”安装选项。如果你要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下文列出了从各类介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参见[第 1.4 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台与你网络连通的机器上的 CDROM 驱动器中的 FreeBSD 发行 CD，也有几种可行的方法：

- 如果你能从某台 FreeBSD 机器的 CDROM 驱动器直接进行 FTP 安装，那相当简单：只需将以下行添加到密码文件（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）：

  ```ini
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在执行安装的机器上，进入 Options 菜单，将 Release Name 设为 `any`。然后在 ftp 站点菜单中选择“URL”，将 Media 类型选为 `FTP`，并输入 `ftp://machine`。

  > **警告：** 这可能允许本地网络（或互联网）上的任何人以此机器进行“匿名 FTP”连接，而这可能并非你所希望的结果。

- 如果你更愿意使用 NFS 将 CDROM 直接导出给要安装的机器，需要先在（装有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载该 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定该怎么做，那么除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并适当配置，NFS 安装大概不是你最好的选择。假设这一部分进展顺利，安装目标机器时，你应能输入 **cdrom-host:/cdrom** 作为 NFS 安装的路径，例如 **wiggy:/cdrom**。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是由于硬件不受支持，还是只是想体验折腾的乐趣），都必须先准备一些软盘用于安装。

首先，按[第 1.3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，请阅读[第 2 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#LAYOUT)，并特别注意“发行格式”部分，因为它说明了哪些文件需要放到软盘上，哪些可以放心跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，则*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘常常是“出厂预格式化”的。这虽然方便，但过去用户报告的许多问题都源于使用了格式不正确的介质。为确保无误，请自己重新格式化。

如果你从另一台 FreeBSD 机器制作软盘，格式化仍然是个好主意，尽管不必在每张软盘上放 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上创建 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0.1440
# disklabel -w -r fd0.1440 floppy3
# newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 之后，你需要把文件复制上去。发行文件被切分成大小合适的块，5 个块正好能装进一张常规的 1.44MB 软盘。遍历所有软盘，在每张上尽可能多地装入文件，直到你想要的各发行版都按这种方式打包完毕。每个发行版应放入软盘上各自的子目录中，例如：**a:\bin\bin.inf**、**a:\bin\bin.aa**、**a:\bin\bin.ab**……

> **重要：** `bin.inf` 文件还需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取并拼接发行版时需要查找多少个附加分片。将发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集的第一张软盘。`README.TXT` 中对此也有说明。

进入安装的 Media 屏幕后，选择“Floppy”，随后会提示你完成其余步骤。

#### 1.5.3 从 DOS 分区安装

要准备从 MS-DOS 分区安装，你只需将发行文件复制到主 DOS 分区（**C:**）上名为 `FREEBSD` 的目录中。例如，要使用从 CDROM 复制的文件从 DOS 进行 FreeBSD 的最小安装，你可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BIN C:\FREEBSD\BIN
```

前提是你的 CD 挂载在 `E:`。

对于你希望从 DOS 安装的每个发行版（且你有足够空间），将其安装到 **C:\FREEBSD** 下的目录中——`BIN` 发行版只是最低要求。

复制完目录后，你可以像平常一样从软盘启动安装，并在需要时选择“DOS”作为介质类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件已简单地 tar 到磁带上，因此在获取你感兴趣的发行版的全部文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们写入磁带，命令类似：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/rsa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（你可以自行选择）中留出足够空间，以容纳所创建磁带的*完整*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预计所需的临时空间与磁带上写入的内容一样多。

> **注意：** 进行安装时，磁带必须在从引导软盘引导*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按[第 1.3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FLOPPIES)所述制作引导软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按第一节所述制作引导软盘后，你可以通过网络加载安装程序的其余部分，连接方式有三种：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当简陋，主要限于硬连线，例如连接两台计算机的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前与链路进行其他交互，我建议改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程早期就会用到。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，它可能可以直接从中获取这些信息。

你还需要知道如何使用针对你所使用调制解调器品牌的各类“AT 命令”来拨号，因为 PPP 拨号器只提供非常简单的终端仿真器。

##### 1.5.5.2 并口

如果有一条到另一台 FreeBSD 或 Linux 机器的硬连线可用，你也可以考虑使用“laplink”式并口电缆进行安装。并口的数据速率远高于串口通常能达到的速率（可达 50k/秒），因而安装更快。以这种方式使用点对点并口电缆时，通常不需要使用“真正的”IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（例如 **10.0.0.1**、**10.0.0.2** 等）。

> **重要：** 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还需要在 TCP/IP 设置屏幕的“extra options for ifconfig”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；受支持网卡的表格包含在 FreeBSD 硬件说明中（参见引导软盘文档菜单或 CDROM 顶层目录中的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡，请务必在笔记本电脑开机*之前*将其插入。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡的“热插拔”。

你还需要知道你在网络中的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的具体网络设置。如果你要通过名称而非 IP 地址引用其他主机，还需要名称服务器，可能还需要网关地址（如果你使用 PPP，那就是你提供商的 IP 地址）以便与之通信。如果你想通过 HTTP 代理使用 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试此类安装之前，你大概真的应该*先*和系统管理员沟通。在活动网络上使用随意选择的 IP 地址或子网掩码几乎肯定无法正常工作，而且很可能招致那位系统管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将要使用的 FreeBSD 发行文件复制到某台服务器上，然后在 NFS 介质选择中指向它。

如果该服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在 Options 菜单中设置此选项，安装才能继续。

如果你有一块质量较差、传输速率很慢的以太网卡，可能还需要切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 **wiggy:/usr/archive/stuff/FreeBSD**，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果服务器返回 `Permission Denied` 消息，很可能是因为你没有正确启用此选项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含较新 FreeBSD 版本的镜像站点进行。安装期间，FTP 站点菜单中会提供适合世界几乎任何地点的完整选项列表。

如果你从该菜单中未列出的其他 FTP 站点安装，或名称服务器配置遇到困难，也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，如下内容也可用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方式使用标准的“主动”传输模式，由服务器向客户端发起连接。这无法穿过大多数防火墙，但往往最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下挂起，请尝试此模式。
- FTP Passive：此模式设置 FTP 的“被动”模式，防止服务器向客户端发起连接。对于需要穿过不允许在随机端口上建立入站连接的防火墙的用户，此选项最佳。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 使用 HTTP 连接代理来进行所有 FTP 操作。代理会转换请求并将其发送给 FTP 服务器。这使用户能够穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在极少数情况下，如果你的 FTP 代理不经过 HTTP，可以将 URL 指定为：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想仅使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡，或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容的终端或终端仿真程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（没错，就是这样！），然后在键盘拔下的情况下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。
3. 如果你的串口控制台没有任何输出，请重新插上键盘并等待几声蜂鸣。如果你从 CDROM 引导，请在听到蜂鸣后立即转到[第 5 步](https://www.freebsd.org/releases/4.10R/installation-i386.html#HITSPACE)。
4. 对于软盘引导，第一声蜂鸣表示应取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，之后应按 **Enter** 键并等待另一声蜂鸣。
5. 按空格键，然后输入

   ```sh
   boot -h
   ```

   此时你肯定应该能在串口上看到所有输出。如果仍然不行，请检查串行线缆以及终端仿真程序或实际终端设备的设置。应设置为 9600 波特率、8 位、无校验。

### 1.6 i386 架构用户问答

- 1.6.1. [救命！我没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q1.6.1.)
- 1.6.2. [我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q1.6.2.)
- 1.6.3. [我可以挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q1.6.3.)
- 1.6.4. [我可以在 FreeBSD 下运行 DOS 二进制程序吗？](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q1.6.4.)

**1.6.1.** 救命！我没有空间了！我需要先删除所有内容吗？

如果你的机器已经运行 DOS，且几乎没有或完全没有可用空间供 FreeBSD 安装，那也并非无计可施！你可能会发现 FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD FTP 站点上提供的 **FIPS** 工具相当有用。

**FIPS** 允许你将现有 DOS 分区一分为二，保留原分区，并在第二个空闲部分上安装。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你提供所需的其余信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你会发现原先只有一个 DOS 主分区的地方现在有两个。不要惊慌！你只需删除多余的 DOS 主分区（通过检查大小确认删对了）。

**FIPS** 目前*不*适用于 NTFS 风格的分区。要拆分此类分区，你需要 **Partition Magic** 之类的商业软件。抱歉，如果你有一个 Windows 分区占据了整个磁盘，又不想从头重装，那就只能这样了。

**1.6.2.** 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分会显示为一个巨大的文件（即 stacked/dblspaced 文件！）。*不要删除该文件*，否则你大概会非常后悔！

如果你有此需求，更好的做法是另建一个未压缩的 DOS 扩展分区，用于 DOS 与 FreeBSD 之间的通信。

**1.6.3.** 我可以挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中会映射到其他“slice”之后，例如你的 `D:` 盘可能是 **/dev/da0s5**，`E:` 盘是 **/dev/da0s6**，依此类推。当然，此示例假设你的扩展分区位于 SCSI 0 号盘上。对于 IDE 盘，请相应地将 `ad` 替换为 `da`。除此之外，挂载扩展分区与挂载其他任何 DOS 盘完全一样，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我可以在 FreeBSD 下运行 DOS 二进制程序吗？

在许多情况下，持续开发的 BSDI [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具足以应付，尽管它仍有些粗糙之处。如果你有兴趣参与这项工作，请向 [FreeBSD-emulation 邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-emulation)发送邮件，说明你有意加入这项持续的努力！

FreeBSD Ports 集合中的 [emulators/pcemu](http://www.freebsd.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包模拟 8088 及足够的 BIOS 服务，可运行 DOS 文本模式应用程序。它需要 X Window 系统（XFree86）才能运行。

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

如果你想从此发行目录进行 CDROM、FTP 或 NFS 安装，只需从 `floppies` 目录制作 1.44MB 引导软盘（制作方法参见[第 1.3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FLOPPIES)），引导它们并按说明操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应阅读本文档（安装说明）的全部内容。

如果你要尝试其他类型的安装，或只是好奇发行版是如何组织的，下面会更详细地介绍其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎所有 Web 浏览器都能阅读的 HTML 文件。某些发行版还可能包含其他格式的文档，如 PDF 或 PostScript。
2. `docbook.css` 是某些 Web 浏览器用于格式化 HTML 文档的层叠样式表（CSS）文件。
3. `bin`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被切分为较小的文件，以便（在需要时）打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件分发——可在发行时或之后运行其 `install.sh` 脚本来安装。
5. **floppies/** 子目录包含软盘安装镜像；有关使用它们的更多信息，请参见[第 1.3 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包集合和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   # /stand/sysinstall configPackages
   ```

   也可以通过将 **packages/** 中的单个文件名提供给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports 集合可以像其他任何发行版一样安装，解包后约需 100MB。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.freebsd.org/ports/) 获取，或者如果你安装了 `doc` 发行版，也可从本地的 **/usr/share/doc/handbook** 获取。
7. 最后，`tools` 目录包含用于探测磁盘几何结构、安装引导管理器等的各种 DOS 工具。它完全是可选的，仅为方便用户而提供。

典型的发行目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，供怀疑数据损坏时使用，纯粹供参考。实际安装过程不会使用它，也无需随其余发行文件一起复制。`info.a*` 文件是切分过的 gzip 压缩 tar 文件，其内容可通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，安装程序会自动拼接并解包它们。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取并拼接发行版时需要查找多少个分片。将发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解包后*发行文件的 MD5 签名，之后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，以对照文件可能发生的任何修改来验证安装权限和校验和。用于 `bin` 发行版时，这是检测系统是否遭到木马攻击的绝佳方式。

最后，`install.sh` 文件供那些想在安装完成后再安装发行版的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行版，你可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从较旧版本 FreeBSD 进行二进制升级的过程。

> **警告：** 尽管 FreeBSD 升级过程会尽力防止意外数据丢失，但此安装过程仍完全可能**抹掉整个磁盘**！除非你已充分备份重要数据文件，否则请不要接受最终的确认请求。

> **重要：** 这些说明假定你使用的是随要升级到的 FreeBSD 版本一起提供的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是从现有安装中使用旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到更新版本的 FreeBSD。这*不*推荐。

### 3.1 引言

升级过程会用与新 FreeBSD 发行版对应的发行组件替换用户所选的发行组件。它会保留标准的系统配置数据以及用户数据、已安装的软件包和其他软件。

打算升级的管理员最好在开始升级前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过将新版本的组件解包覆盖到旧版本之上来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本而得以保留：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`host.conf`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`kerberosIV`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`modems`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件对应的新版本会被移到 **/etc/upgrade/**。系统管理员可以查看这些新版本并按需合并各部分。请注意，其中许多文件相互依赖，最好的合并方式是将当前文件中所有站点特定的数据复制到新文件中。

升级过程中，会提示管理员选择一个位置来保存 **/etc/** 中的所有文件。如果其他文件此前做过本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详述升级过程，特别关注与普通安装有显著差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程会尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。开始升级前，管理员应记下设备名称及对应的挂载点。应在此处输入这些挂载点。*不要*为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行组件

选择发行组件时，没有必须选择哪些的限制。一般规则是，更新时应选择 `bin` 发行版；如果已经安装了手册页，则选择 `man` 发行版。如果管理员希望增加其他功能，也可以选择最初安装之外的发行组件。

#### 3.2.4 安装之后

安装过程完成后，会提示管理员检查新的配置文件。此时应检查系统配置是否有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更精细的升级方式感兴趣，请参阅 FreeBSD 手册中的[前沿技术](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含有关从源代码更新 FreeBSD 系统的重要信息。它列出了由 FreeBSD 变更引发的、可能影响升级的各种问题。

## 4 故障排查

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在引导软盘主菜单中提供“Fixit”选项。要使用它，你还需要一张按制作引导软盘同样方式生成的 `fixit.flp` 镜像软盘，或“live 文件系统”CDROM；通常是多碟 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中（在 **/stand** 和 **/mnt2/stand** 目录下）有大量命令可用于检查、修复和查看文件系统及其内容。使用 fixit 选项需要一定的 UNIX 管理经验。

### 4.2 常见安装问题问答

- 4.2.1. [安装 FreeBSD 后第一次从硬盘引导，内核加载并探测硬件，但停在类似以下的消息处：](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.2.1.)
- 4.2.2. [安装 FreeBSD 后第一次从硬盘引导，但每次引导菜单只打印 `F?`，引导无法继续。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.2.2.)

**4.2.1.** 安装 FreeBSD 后第一次从硬盘引导，内核加载并探测硬件，但停在类似以下的消息处：

```sh
changing root device to wd1s1a panic: cannot mount root
```

出了什么问题？我能做什么？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么意思？

这是引导盘并非系统中第一块磁盘时长期存在的问题。BIOS 使用的编号方案与 FreeBSD 不同，确定两者如何对应并不容易。

当引导盘不是系统中第一块磁盘时，FreeBSD 可能需要一些帮助才能找到它。此处有两种常见情况，无论哪种，你都需要告诉 FreeBSD 根文件系统的位置。具体做法是指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号。

第一种情况是：你有两块 IDE 磁盘，各自配置为所在 IDE 总线上的主盘，并希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为 0 号和 1 号磁盘，而 FreeBSD 将它们视为 `wd0` 和 `wd2`。

FreeBSD 位于 BIOS 1 号磁盘上，类型为 `wd`，FreeBSD 磁盘号是 2，因此你应输入：

```sh
1:wd(2,a)kernel
```

注意，如果你在主总线上还有从盘，则上述内容并不必要（实际上也是错误的）。

第二种情况是：系统中有不止一块 IDE 磁盘时从 SCSI 磁盘引导。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及那块 SCSI 磁盘，则 SCSI 磁盘是 BIOS 2 号磁盘、类型为 `da`、FreeBSD 磁盘号为 0，因此你应输入：

```sh
2:da(0,a)kernel
```

以告诉 FreeBSD 你想从 BIOS 2 号磁盘引导，即系统中的第一块 SCSI 磁盘。如果你只有一块 IDE 磁盘，则应改用 `1:`。

确定正确的值后，你可以用标准文本编辑器将命令原样输入到 **/boot.config** 文件中。除非另有指示，FreeBSD 会将此文件的内容作为 `boot:` 提示的默认响应。

**4.2.2.** 安装 FreeBSD 后第一次从硬盘引导，但每次引导菜单只打印 `F?`，引导无法继续。

安装 FreeBSD 时，你在分区编辑器中设置错了硬盘几何参数。回到分区编辑器，指定硬盘实际的几何参数。你必须使用正确的几何参数从头重新安装 FreeBSD。

如果你完全弄不清机器的正确几何参数，这里有个提示：在磁盘开头安装一个小的 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何参数，这通常可行。

以下提示不再推荐，但保留在此供参考：

> 如果你要搭建一台真正专用的 FreeBSD 服务器或工作站，不关心与 DOS、Linux 或其他操作系统的（未来）兼容性，也可以选择使用整个磁盘（分区编辑器中的 `A`），选择 FreeBSD 从第一个扇区到最后一个扇区占据整个磁盘的非标准选项。这样就不必考虑任何几何参数，但除非你永远只在这块磁盘上运行 FreeBSD，否则会有些局限。

### 4.3 已知硬件问题问答

> **注意：** 请将本节的硬件提示发送给 Jordan K. Hubbard <[jkh@FreeBSD.org](mailto:jkh@FreeBSD.org)>。

- [4.3.1.](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.1.) [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是以为找到了设备，导致我的 Intel EtherExpress 网卡无法工作。
- 4.3.2. [FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本上后无法识别。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.2.)
- 4.3.3. [FreeBSD 能找到我的 PCMCIA 网卡，尽管它声称工作正常，但似乎没有数据包发出。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.3.)
- [4.3.4.](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.4.) 系统能找到我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我一直收到设备超时错误。
- 4.3.5. [我在 IBM ThinkPad (tm) 笔记本上引导安装软盘，键盘完全错乱。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.5.)
- 4.3.6. [当我尝试引导安装软盘时，看到以下消息，似乎什么也没发生。我也无法从键盘输入任何内容。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.6.)
- 4.3.7. [我有 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.7.)
- 4.3.8. [我尝试从磁带驱动器安装，但屏幕上只显示类似以下内容：](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.8.)
- 4.3.9. [我已将 FreeBSD 安装到系统上，但从硬盘引导时挂起，并显示消息：](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.9.)
- 4.3.10. [我的系统找不到 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.10.)
- 4.3.11. [在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.11.)
- 4.3.12. [我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.12.)
- 4.3.13. [我有一块据说有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.13.)
- 4.3.14. [在 Compaq Aero 笔记本上，尝试从软盘安装时，我收到消息“No floppy devices found! Please check ...”](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.14.)
- 4.3.15. [当我第一次从硬盘引导基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.15.)
- 4.3.16. [在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.16.)
- 4.3.17. [我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.17.)
- [4.3.18.](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.18.) 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。
- 4.3.19. [在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.19.)
- 4.3.20. [当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如显示 `read error` 消息）。](https://www.freebsd.org/releases/4.10R/installation-i386.html#Q4.3.20.)

**4.3.1.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是以为找到了设备，导致我的 Intel EtherExpress 网卡无法工作。

使用 UserConfig 工具（参见 `HARDWARE.TXT`）并禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，内核中只应启用你实际会使用的设备。

**4.3.2.** FreeBSD 声称支持 3Com PCMCIA 卡，但我的卡插到笔记本上后无法识别。

可能有几个问题。首先，FreeBSD 不支持多功能卡，因此如果你有以太网/调制解调器组合卡（如 3C562），它无法工作。3C589 卡的默认驱动与 FreeBSD 中所有其他驱动一样，依赖卡自身存储在 NVRAM 中的配置数据来工作。你必须正确配置 FreeBSD 的驱动，使其与 NVRAM 中存储的 IRQ、端口和 IOMEM 匹配。

不幸的是，唯一能读取这些数据的程序是 3COM 提供的 DOS 程序。该程序必须在完全干净的系统上运行（不能有其他驱动在运行），并且会抱怨找不到 CARD-Services，但仍会继续。这是读取 NVRAM 值所必需的。你需要知道 IRQ、端口和 IOMEM 值（后者被 3COM 称为 CIS tuple）。前两者可以在程序中设置，第三者无法设置，只能读取。拿到这些值后，在 UserConfig 中设置它们，你的卡就能被识别了。

**4.3.3.** FreeBSD 能找到我的 PCMCIA 网卡，尽管它声称工作正常，但似乎没有数据包发出。

许多 PCMCIA 卡可以使用 10-Base2（BNC）或 10-BaseT 连接器连接网络。驱动无法“自动选择”正确的连接器，因此你必须告诉它使用哪个。为了在两个连接器之间切换，必须设置链路标志。取决于卡的型号，`-link0 link1` 或 `-link0 -link1` 会选择正确的网络连接器。你可以在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中，通过网络设置屏幕的 `Extra options to ifconfig:` 字段设置这些标志。

**4.3.4.** 系统能找到我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我一直收到设备超时错误。

你的卡所用的 IRQ 可能与内核配置中指定的不同。ed 驱动默认不使用“软”配置（在 DOS 下通过 EZSETUP 输入的值），但如果你在内核配置文件的 IRQ 字段中指定 `?`，它就会使用软件配置。

你可以将卡上的跳线设为硬配置（必要时修改内核设置），也可以在 UserConfig 中将 IRQ 指定为 `-1`，或在内核配置文件中指定为 `?`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9，而该中断与 IRQ 2 共享，经常引发问题（尤其是当你有使用 IRQ 2 的 VGA 卡时！）。如果可能，请不要使用 IRQ 2 或 9。

**4.3.5.** 我在 IBM ThinkPad (tm) 笔记本上引导安装软盘，键盘完全错乱。

较旧的 IBM 笔记本使用非标准键盘控制器，因此你必须告诉键盘驱动（`atkbd0`）进入一种适用于 ThinkPad 的特殊模式。在 UserConfig 中将 `atkbd0` 的“Flags”改为 0x4，就应该能正常工作。（在 Input Menu 中查找“Keyboard”。）

**4.3.6.** 当我尝试引导安装软盘时，看到以下消息，似乎什么也没发生。我也无法从键盘输入任何内容。

```sh
Keyboard: no
```

由于空间不足，引导块中已不再提供对旧式 XT/AT（84 键）键盘的完整支持。某些笔记本电脑可能也使用这种键盘。如果你仍在使用此类硬件，从 CD-ROM 或安装软盘引导时会看到上述消息。

一看到此消息，就按空格键，随后会看到提示：

```sh
>> FreeBSD/i386 BOOT
Default: x:xx(x,x)/boot/loader 
boot:
```

然后输入 `-Dh`，一切应能正常继续。

**4.3.7.** 我有 Matsushita/Panasonic CR-522、Matsushita/Panasonic CR-523 或 TEAC CD55a 驱动器，但即使设置了正确的 I/O 端口也无法识别。

FreeBSD 目前不支持这些 CD-ROM 驱动器。这些驱动器的命令集与双速 CR-562 和 CR-563 驱动器不兼容。

单速的 CR-522 和 CR-523 驱动器可以通过使用 CD 托盘（caddy）来辨认。

**4.3.8.** 我尝试从磁带驱动器安装，但屏幕上只显示类似以下内容：

```sh
sa0(aha0:1:0) NOT READY csi 40,0,0,0
```

当前的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 有一个限制：磁带*必须*在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 启动时就在驱动器中，否则无法检测到。请在整个过程中都保持磁带在驱动器中再试一次。

**4.3.9.** 我已将 FreeBSD 安装到系统上，但从硬盘引导时挂起，并显示消息：

```sh
Changing root to /dev/da0a
```

这个问题可能出现在装有 3com 3c509 以太网适配器的系统中。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 设备驱动似乎对同样使用地址 0x300 的其他设备的探测很敏感。通过断电重启（关闭再打开）来引导你的 FreeBSD 系统。在 `Boot:` 提示符下指定 `-c`，这会调用 UserConfig（参见上面的[第 4.1 节](https://www.freebsd.org/releases/4.10R/installation-i386.html#REPAIRING)）。使用 `disable` 命令禁用除 `ep0` 驱动之外所有位于地址 0x300 的设备的探测。退出后，你的机器应能成功引导 FreeBSD。

**4.3.10.** 我的系统找不到 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 处进行内存映射，并将映射内存大小设为 32K。

**4.3.11.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是已知问题，希望将来能够修复。为了至少能完成系统安装，请使用 `-c` 选项引导进入 UserConfig，但*不要*使用漂亮的图形模式，而要使用朴素的命令行模式。在提示符下输入：

```sh
eisa 12
quit
```

（除了 `quit`，你也可以输入 `visual`，然后在图形模式下完成其余配置会话。）虽然推荐编译自定义内核，但 dset 现在也懂得保存此值。

有关此问题的解释以及如何继续，请参阅 FAQ 主题 3.16。请记住，如果你安装了 `doc` 发行版，可以在本地系统的 **/usr/share/doc/FAQ** 中找到 FAQ。

**4.3.12.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请引导安装软盘，在出现第一个菜单（选择是否进入内核 UserConfig 模式）时，选择命令行界面（“专家模式”）版本，并输入以下内容：

```sh
flags npx0 1
```

然后正常继续引导。此设置会保存到你的内核中，因此只需执行一次。

**4.3.13.** 我有一块据说有问题的 CMD640 IDE 控制器。

是的，它确实有问题。FreeBSD 只能通过传统的 `wdc` 驱动支持此控制器。

**4.3.14.** 在 Compaq Aero 笔记本上，尝试从软盘安装时，我收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，Aero 笔记本不会在 CMOS RAM 中声明其软驱。因此，软盘驱动会认为没有配置驱动器。进入 UserConfig 屏幕，将 `fdc0` 设备的 Flags 值设为 0x1。这会完全不经由 CMOS 查询，就让驱动认为存在第一个软驱（作为 1.44 MB 驱动器）。

**4.3.15.** 当我第一次从硬盘引导基于 Intel AL440LX（“Atlanta”）的系统时，它停在 `Read Error` 消息处。

至少某些此类主板的 BIOS 中似乎存在 bug，导致 FreeBSD 引导程序误以为是从软盘引导。只有在你未使用 BootEasy 引导管理器时才会出现此问题。在“兼容”模式下对磁盘进行分区，并在 FreeBSD 安装期间安装 BootEasy 以避免此 bug，或升级 BIOS（详情请参阅 Intel 网站）。

**4.3.16.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）无法识别。

使用 EISA 配置工具将 DSA 配置为 AHA-1540 仿真。之后 FreeBSD 会将 DSA 识别为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下，系统会使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如查看 RAID 健康状况。

**4.3.17.** 我的以太网适配器被识别为 AMD PCnet-FAST（或类似型号），但无法工作。（例如 IBM Netfinity 5xxx 或 7xxx 上的板载以太网）

[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动目前有缺陷，使用 PCnet-FAST 和 PCnet-FAST+ 时常常无法正常工作。你需要换用其他以太网适配器。

**4.3.18.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样，IBM 也不明白（我们问过他们）。这块卡其实就是贴了 IBM 标签的标准 Intel EtherExpress Pro/100，而这类卡通常工作正常。你可能只会在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换用其他以太网适配器。

**4.3.19.** 在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。

Netfinity 3500 的板载以太网存在问题，我们目前还无法查明原因。它可能与系统 SMP 功能配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.3.20.** 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如显示 `read error` 消息）。

Mylex 驱动中存在 bug，导致它忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
