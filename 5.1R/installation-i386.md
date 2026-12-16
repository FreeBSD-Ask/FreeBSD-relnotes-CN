# FreeBSD 5.1-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

本文简要说明如何安装 FreeBSD/i386 5.1-RELEASE，特别强调获取 FreeBSD 发行版的过程。文中还给出了一些故障排除说明和常见问题解答。

## 1 安装 FreeBSD

本节记录安装新 FreeBSD 发行版的过程。这些说明特别强调获取 FreeBSD 5.1-RELEASE 发行版以及开始安装过程。FreeBSD 手册的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了有关安装程序本身的更深入信息，包括带截图的引导式操作步骤。

如果你要从 FreeBSD 的先前版本升级，有关升级说明，请参见[升级 FreeBSD](https://www.freebsd.org/releases/5.1R/installation-i386.html#UPGRADING)。

### 1.1 入门

安装前最重要的一步大概是阅读 FreeBSD 随附的各种说明文档。与本 FreeBSD 发行版相关的文档路线图可在 `README.TXT` 中找到，该文件通常与本文件位于同一位置；其中大多数文档（例如发行说明和硬件兼容列表）也可在安装程序的 Documentation 菜单中访问。

请注意，FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取（如果你有互联网连接）。

这组文档可能看起来令人生畏，但花时间阅读它们很可能为你节省多得多的时间。熟悉可用的资源也有助于在安装过程中遇到问题时应对。

计划再好有时也会出错，因此如果遇到麻烦，请查看[故障排除](https://www.freebsd.org/releases/5.1R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。你还应在安装前阅读更新过的 `ERRATA.TXT`，因为它会提醒你此发行版期间报告的任何问题。

> **重要：** 尽管 FreeBSD 会尽力防止意外数据丢失，但在本次安装中如果操作失误，仍然完全可能*抹掉你整个磁盘的数据*。除非你先充分备份了重要数据，否则请不要进入最终的 FreeBSD 安装菜单。

### 1.2 硬件要求

i386 版 FreeBSD 需要 386 或更好的处理器才能运行（抱歉，不支持 286 处理器），安装至少需要 5MB 内存，运行至少需要 4MB 内存。最小安装至少需要 100MB 的可用硬盘空间。有关收缩现有 DOS 分区以安装 FreeBSD 的方法，请参见下文。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；它包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择安装 FreeBSD 的方式，你可能需要创建一组软盘（通常是两张）来开始安装过程。本节简要说明如何从 CDROM 安装或从互联网创建这些软盘。请注意，在常见的情况下（在支持可引导 CDROM 的机器上从 CDROM 安装 FreeBSD），本节所述的步骤并不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 `floppies/` 目录复制 `kern.flp` 和 `mfsroot.flp` 镜像（用于 1.44MB 软盘）到实际软盘上。取决于你的硬件，你可能还需要制作第三张 `drivers.flp` 镜像以提供必要的设备驱动。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像、或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页获取 `release/floppies/kern.flp`、`release/floppies/mfsroot.flp` 和 `release/floppies/drivers.flp` 文件即可。

取两张空白、刚格式化过的软盘，将 `kern.flp` 镜像复制到一张，将 `mfsroot.flp` 复制到另一张。这些镜像*不是* DOS 文件。你不能像普通文件那样简单地把它们复制到 DOS 或 UFS 软盘上，而需要使用 DOS 下的 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令将它们“镜像”复制到软盘。

例如，要在 DOS 下创建内核软盘镜像，可以这样做：

```sh
C> fdimage kern.flp a:
```

假设你已将 `fdimage.exe` 和 `kern.flp` 复制到某个目录中。对于 `mfsroot.flp`，当然也做同样的操作。

如果你在 UNIX 机器上创建引导软盘，你可能会发现：

```sh
# dd if=floppies/kern.flp of=/dev/rfd0
```

或

```sh
# dd if=floppies/kern.flp of=/dev/floppy
```

都可以正常工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的名称）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装光盘，有 2 种方式从它开始安装：

- 如果你的系统支持可引导 CDROM 介质（通常是可在控制器设置菜单或某些系统的 PC BIOS 中选择启用的选项），并且你已启用它，FreeBSD 支持“El Torito”可引导 CD 标准。只需将安装 CD 放入 CDROM 驱动器并引导系统即可开始安装。
- 从每个 FreeBSD 发行版的 `floppies/` 目录构建一组 FreeBSD 引导软盘。你可以直接在 DOS 下使用 `makeflp.bat` 脚本，或阅读[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)了解在不同操作系统下创建可引导软盘的更多信息。然后只需从第一张软盘引导，很快你就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或你的计算机不支持从 CDROM 引导），而想简单地通过 PPP、SLIP 或专用连接从网络安装，则应按照[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)中的说明，从 `floppies/kern.flp` 和 `floppies/mfsroot.flp` 文件构建一组 FreeBSD 引导软盘来开始安装。使用 `kern.flp` 软盘重启计算机；出现提示时，插入 `mfsroot.flp` 软盘。然后请参阅[使用 FTP 或 NFS 通过网络安装](https://www.freebsd.org/releases/5.1R/installation-i386.html#FTPNFS)了解通过 FTP 或 NFS 安装的其他提示。

### 1.5 各种安装类型的详细说明

一旦以某种方式进入初始安装屏幕，你应该能够按照各种菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读 Documentation 子菜单中的一些文档，以及第一个菜单上的通用“用法”说明。

> **注意：** 如果在某个屏幕卡住，请按 **F1** 键获取与该特定部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“Standard”（标准）安装模式也是最推荐的，因为它确保你会依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道自己想做什么，可以使用“Express”（快速）或“Custom”（自定义）安装选项。如果你要升级现有系统，请使用“Upgrade”（升级）选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参见[从 CDROM 或互联网安装 FreeBSD](https://www.freebsd.org/releases/5.1R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台有网络连接的机器上的 FreeBSD 发行 CD，也有几种方法：

- 如果你能从某台 FreeBSD 机器的 CDROM 驱动器直接 FTP 安装 FreeBSD，那就很容易：只需使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令将以下行添加到密码文件：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入 Options 菜单并将 Release Name 设置为 `any`。然后你可以在 ftp 站点菜单中选择“URL”，选择媒体类型 `FTP`，并输入 `ftp://machine`。

  > **警告：** 这可能允许本地网络（或互联网）上的任何人对此机器进行“匿名 FTP”连接，这可能并不理想。

- 如果你更愿意用 NFS 将 CDROM 直接导出给要从中安装的机器，你需要先在（带有 CDROM 驱动器的机器上的）**/etc/exports** 文件中添加一个条目。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，带有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定如何操作，那么除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并适当配置，否则 NFS 安装可能不是最佳选择。假设这部分进展顺利，在目标机器上安装时，你应该能够在 NFS 安装的路径中输入 `cdrom-host:/cdrom`，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（无论是因为硬件不受支持，还是仅仅因为你喜欢用困难的方式做事），你必须先准备一些软盘用于安装。

首先，按照[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[发行格式](https://www.freebsd.org/releases/5.1R/installation-i386.html#LAYOUT)，因为它说明了需要复制到软盘上的文件以及可以安全跳过的文件。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你在 DOS 下准备这些软盘，那么这些软盘*必须*使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要：** 软盘经常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用格式不正确的介质。请自己重新格式化，以确保无误。

如果你从另一台 FreeBSD 机器创建软盘，格式化仍然是个好主意，不过你不需要在每张软盘上放置 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上创建 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0.1440
# disklabel -w -r fd0.1440 floppy3
# newfs -t 2 -u 18 -l 1 -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 后，你需要将文件复制到上面。发行文件被切成方便的大小块，5 个块正好能放进一张传统的 1.44MB 软盘。逐张处理软盘，尽可能多地把文件装进每张软盘，直到你想要的发行版都以这种方式打包完毕。每个发行版应放在软盘上自己的子目录中，例如 **a:\bin\bin.inf**、**a:\bin\bin.aa**、**a:\bin\bin.ab**、……

> **重要：** `bin.inf` 文件也需要放在 `bin` 集合的第一张软盘上，因为安装程序会读取它，以确定在获取和拼接发行版时需要查找多少个附加片段。将发行版放到软盘上时，`distname.inf` 文件*必须*占据每个发行版集合的第一张软盘。`README.TXT` 中也对此有所说明。

进入安装程序的媒体选择屏幕后，选择“Floppy”（软盘），然后按提示操作即可。

#### 1.5.3 从 DOS 分区安装

要准备从 MS-DOS 分区安装，你应简单地将发行版中的文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要从 DOS 使用从 CDROM 复制的文件进行 FreeBSD 的最小安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

假设 `E:` 是你挂载 CD 的位置。

你想从 DOS 安装多少个发行版（并且有足够空闲空间），就把每个发行版安装到 `C:\FREEBSD` 下的一个目录中——`BIN` 发行版只是最低要求。

复制完目录后，你可以像平常一样从软盘启动安装程序，并在需要时选择“DOS”作为媒体类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是简单地 tar 到磁带上，因此获取你感兴趣的发行版的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们放到磁带上，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/rsa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（会允许你选择）中留出足够空间，以容纳所创建磁带的*全部*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预计需要的临时存储空间与你写入磁带的内容一样多。

> **注意：** 进行安装时，磁带必须在从引导软盘引导*之前*就放入驱动器。否则安装程序的“探测”可能找不到它。

现在按照[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)所述创建引导软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按照[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)所述制作引导软盘后，你可以通过三种连接类型之一在网络上传送安装程序的其余部分：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前与链路进行其他对话，我建议改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为你在安装过程中很早就会用到。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，它可能可以直接从 ISP 那里获取此信息。

你还需要知道如何针对你所用品牌的调制解调器使用各种“AT 命令”拨出，因为 PPP 拨号器只提供非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你可能也可以考虑通过“laplink”式并口线缆安装。并口的数据速率远高于串口通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并口线缆时，通常不必使用“真正的”IP 地址，一般只需为链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要：** 如果你使用 Linux 机器而非 FreeBSD 机器作为 PLIP 对端，你还必须在 TCP/IP 设置屏幕的“ifconfig 额外选项”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持许多常见的以太网卡；支持的网卡表包含在 FreeBSD 硬件兼容列表中（参见引导软盘 Documentation 菜单或 CDROM 根目录下的 `HARDWARE.TXT`）。如果你使用受支持的 PCMCIA 以太网卡，请务必在笔记本电脑开机*之前*将其插好。不幸的是，FreeBSD 目前不支持安装期间 PCMCIA 卡的“热插入”。

你还需要知道自己在网络上的 IP 地址、子网的 `netmask` 值以及机器名。你的系统管理员可以告诉你哪些值适合你的特定网络设置。如果你要通过名称而非 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，那就是提供商的 IP 地址）来与其通信。如果你想通过 HTTP 代理（见下文）使用 FTP 安装，还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试此类安装*之前*，你真的应该先与系统管理员沟通。在活动网络上使用随机选择的 IP 地址或子网掩码几乎肯定无法工作，而且很可能会招致系统管理员的一番训斥。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当简单：只需把你想要的 FreeBSD 发行文件复制到某台服务器上，然后将 NFS 媒体选择指向它即可。

如果此服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你需要在 Options 菜单中设置此选项，然后才能继续安装。

如果你使用的以太网卡质量较差、传输速率非常慢，你可能还需要切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果服务器返回 `Permission Denied` 消息，很可能是因为你没有正确启用此功能。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中提供了几乎适用于世界任何地点的合理选择的完整菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或在正确配置名称服务器时遇到困难，你也可以通过在该菜单中选择“URL”选项来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容即可工作：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，即由服务器向客户端发起连接。这在大多数防火墙环境下无法工作，但通常最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下挂起，请尝试此模式。
- FTP 被动模式：这会设置 FTP 的“被动”模式，防止服务器向客户端发起连接。对于要穿过不允许在随机端口地址上建立入站连接的防火墙的用户，此选项最佳。
- 通过 HTTP 代理进行 FTP：此选项指示 FreeBSD 使用 HTTP 连接到代理来完成所有 FTP 操作。代理会转换请求并将其发送到 FTP 服务器。这允许用户穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除 FTP 服务器外，你还必须指定代理的主机名。

  在极少数情况下，如果你有一个不经过 HTTP 的 FTP 代理，可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，*port* 是代理 FTP 服务器的端口号。

#### 1.5.6 串行控制台用户提示

如果你想仅使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（没错，就是这样！），然后在键盘拔下的情况下尝试从软盘或安装 CDROM 引导，具体取决于你拥有的安装介质类型。
3. 如果串行控制台上没有任何输出，请重新插上键盘并等待一些蜂鸣声。如果你是从 CDROM 引导，听到蜂鸣声后立即转到[第 5 步](https://www.freebsd.org/releases/5.1R/installation-i386.html#HITSPACE)。
4. 对于软盘引导，第一声蜂鸣意味着取出 `kern.flp` 软盘并插入 `mfsroot.flp` 软盘，之后按 **Enter** 并等待另一声蜂鸣。
5. 按空格键，然后输入

   ```sh
   boot -h
   ```

   现在你肯定应该能在串口上看到所有内容了。如果仍然不行，请检查串行线缆以及终端模拟程序或实际终端设备的设置。它应设置为 9600 波特、8 位、无校验。

### 1.6 i386 架构用户的问答部分

- [1.6.1. 救命！我没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q1.6.1.)
- [1.6.2. 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q1.6.2.)
- [1.6.3. 我可以挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q1.6.3.)
- [1.6.4. 我可以在 FreeBSD 下运行 DOS 二进制文件吗？](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q1.6.4.)

**1.6.1.** 救命！我没有空间了！我需要先删除所有内容吗？

如果你的机器已经在运行 DOS，并且几乎没有可用于 FreeBSD 安装的空闲空间，事情并非无可挽回！你可能会发现 FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD FTP 站点上提供的 **FIPS** 实用程序相当有用。

**FIPS** 允许你将现有 DOS 分区一分为二，保留原分区并允许你安装到第二块空闲部分。首先使用 DOS 6.xx 的 `DEFRAG` 实用程序或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你提供其余所需信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，所以你会发现原先只有一个 DOS 主分区的地方现在有两个。不要惊慌！你只需删除多余的 DOS 主分区即可（通过检查大小确保删的是正确的那一个）。

**FIPS** 目前不能用于 NTFS 风格的分区。要拆分此类分区，你需要商业产品，例如 **Partition Magic**。抱歉，如果你有一个占据整个磁盘的 Windows 分区而又不想从头重装，那就只能这样了。

**1.6.2.** 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的实用程序，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分将显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你很可能会后悔莫及！

如果你有此需要，最好再创建一个未压缩的 DOS 扩展分区，用它进行 DOS 与 FreeBSD 之间的通信。

**1.6.3.** 我可以挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射在其他“slice”的末尾，例如你的 `D:` 盘可能是 **/dev/da0s5**，`E:` 盘是 **/dev/da0s6**，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `ad` 替换为 `da`。除此之外，挂载扩展分区的方式与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我可以在 FreeBSD 下运行 DOS 二进制文件吗？

与 BSDI 合作进行的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 实用程序在许多情况下已经够用，尽管它仍有一些粗糙之处。如果你有兴趣参与这项工作，请发送邮件至 [FreeBSD-emulation 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)并表明你有兴趣加入这项持续进行的工作！

FreeBSD Ports 集合中的 [emulators/pcemu](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Ports/软件包可模拟 8088 以及足够的 BIOS 服务来运行 DOS 文本模式应用程序。它需要 X Window 系统（XFree86）才能运行。

## 2 发行格式

一个典型的 FreeBSD 发行目录大致如下（具体细节可能因版本、架构和其他因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

如果你想从此发行目录进行 CDROM、FTP 或 NFS 安装，只需从 floppies 目录制作 1.44MB 引导软盘（制作方法参见[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)），引导它们并按照说明操作。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应阅读本文档（安装说明）的全部内容。

如果你要进行其他类型的安装，或只是好奇发行版是如何组织的，下面更详细地描述其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如，本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何网页浏览器都能阅读的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是一个层叠样式表（CSS）文件，某些网页浏览器用它来格式化 HTML 文档。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并被拆分成较小的文件以便（在必要时）打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件分发——它们可以在发行时安装，也可以在之后运行其 `install.sh` 脚本来安装。
5. `floppies/` 子目录包含软盘安装镜像；使用它们的更多信息可在[软盘镜像说明](https://www.freebsd.org/releases/5.1R/installation-i386.html#FLOPPIES)中找到。
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   # /stand/sysinstall configPackages
   ```

   也可以通过将 `packages/` 中的各个文件名提供给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports 集合可以像任何其他发行版一样安装，解压后约需 100MB。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取，如果你已安装 `doc` 发行版，也可从本地的 **/usr/share/doc/handbook** 获取。
7. 最后，`tools` 目录包含各种 DOS 工具，用于发现磁盘几何结构、安装引导管理程序等。它完全是可选的，仅为方便用户而提供。

一个典型的发行目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名（在怀疑数据损坏时使用），仅供参考。实际安装过程不使用它，也无需与其余发行文件一起复制。`info.a*` 文件是拆分后的 gzip 压缩 tar 文件，其内容可通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，它们会由安装程序自动拼接并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行版时要查找多少个片段。将发行版放到软盘上时，`.inf` 文件*必须*占据每个发行版集合的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解压后*发行文件的 MD5 签名，之后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，以对照文件的任何可能修改来验证安装权限和校验和。与 `base` 发行版一起使用时，这是检测系统特洛伊木马攻击的绝佳方法。

最后，`install.sh` 文件供那些想在安装之后安装发行版的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行版，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述了从较旧版本的 FreeBSD 进行二进制升级的过程。

> **警告：** 尽管 FreeBSD 升级过程会尽力防止意外数据丢失，但在本次安装中仍然完全可能*抹掉你整个磁盘的数据*！除非你已充分备份任何重要数据文件，否则请不要接受最终的确认请求。

> **重要：** 这些说明假设你使用的是与要升级到的 FreeBSD 版本一同提供的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 版本。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是使用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到较新的 FreeBSD 版本。这*不*推荐。

> **警告：** 此时不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 5.1-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们的存在可能造成干扰，但二进制升级不会将其删除。一个值得注意的例子是旧的 **/usr/include/g++** 目录会导致 C++ 程序编译错误（或根本无法编译）。
>
> 这些升级说明供从相对较新的 FreeBSD 5-CURRENT 快照升级的用户使用。

### 3.1 引言

升级过程会用新 FreeBSD 发行版对应的发行版替换用户所选的发行版。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

建议考虑升级的管理员在开始升级前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概述

发行版的升级是通过将新版本的组件解压覆盖到先前版本上来进行的。旧发行版中的文件不会被删除。

系统配置通过保留并恢复以下文件的先前版本来保持：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

与新版本对应的这些文件版本会被移到 **/etc/upgrade/**。系统管理员可以浏览这些新版本并按需合并组件。请注意，其中许多文件相互依赖，最佳的合并方式是将当前文件中的所有站点特定数据复制到新文件中。

升级过程中，系统管理员会被提示选择一个位置，用于保存 **/etc/** 中的所有文件。如果对其他文件做了本地修改，之后可以从该位置取回。

### 3.2 步骤

本节详细说明升级过程。特别关注与常规安装有实质差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程会尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称及对应的挂载点。应在此处输入这些挂载点。*不要*为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行版

选择发行版时，对必须选择哪些没有限制。一般规则是，更新时应选择 `base` 发行版，如果已安装了手册页，还应选择 `man` 发行版。如果管理员希望增加额外功能，也可以选择原本未安装的其他发行版。

#### 3.2.4 安装之后

安装过程完成后，系统管理员会被提示检查新的配置文件。此时应进行检查，确保系统配置有效。特别是应检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

那些对更灵活、更高级的升级方法感兴趣的人应参阅 FreeBSD 手册中的[使用最新技术](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这大致与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程相同。

**/usr/src/UPDATING** 包含有关从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 中可能影响升级的各种变更所导致的问题。

## 4 故障排除

### 4.1 修复现有 FreeBSD 安装

FreeBSD 在引导软盘的顶层菜单中提供了“Fixit”选项。要使用它，你还需要一张以与引导软盘相同方式生成的 `fixit.flp` 镜像软盘，或“live 文件系统”CDROM；通常是多盘 FreeBSD 发行版中的第二张 CDROM。

要调用 fixit，只需引导 `kern.flp` 软盘，选择“Fixit”项，并在提示时插入 fixit 软盘或 CDROM。随后你会进入一个 shell，其中（在 **/stand** 和 **/mnt2/stand** 目录中）有各种可用命令，用于检查、修复和查看文件系统及其内容。使用 fixit 选项需要一些 UNIX 管理经验。

### 4.2 i386 架构用户的常见安装问题

- [4.2.1. 我的系统在引导时探测硬件时挂起，或在安装期间表现异常，或软盘驱动器未被探测到。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.1.)
- [4.2.2. 我的传统 ISA 设备在先前版本的 FreeBSD 中能被识别，但现在不行了。发生了什么？](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.2.)
- [4.2.3. 安装 FreeBSD 后第一次从硬盘引导时，内核加载并探测了我的硬件，但停在如下消息处：](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.3.)
- [4.2.4. 安装 FreeBSD 后第一次从硬盘引导时，引导管理器提示符每次都在引导菜单处只打印 `F?`，引导无法继续。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.4.)
- [4.2.5. mcd(4) 驱动一直以为它找到了设备，这导致我的 Intel EtherExpress 卡无法工作。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.5.)
- [4.2.6. 系统找到了我的 ed(4) 网卡，但我一直收到设备超时错误。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.6.)
- [4.2.7. 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，键盘全乱了。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.7.)
- [4.2.8. 我的系统找不到我的 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.8.)
- [4.2.9. 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.9.)
- [4.2.10. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，发现现在系统在进入安装之前就挂起了。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.10.)
- [4.2.11. 我有一个据称有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.11.)
- [4.2.12. 在 Compaq Aero 笔记本上，尝试从软盘安装时出现“No floppy devices found! Please check ...”消息。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.12.)
- [4.2.13. 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.13.)
- [4.2.14. 我有一块 IBM EtherJet PCI 卡，fxp(4) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接网络。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.14.)
- [4.2.15. 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.15.)
- [4.2.16. 安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。](https://www.freebsd.org/releases/5.1R/installation-i386.html#Q4.2.16.)

**4.2.1.** 我的系统在引导时探测硬件时挂起，或在安装期间表现异常，或软盘驱动器未被探测到。

FreeBSD 5.0 及以上版本在 i386 平台上广泛使用系统 ACPI 服务，如果引导时检测到，就辅助进行系统配置。不幸的是，ACPI 驱动以及系统主板和 BIOS 中仍然存在一些缺陷。可以通过在第三阶段引导加载器中设置 `hint.acpi.0.disabled` 提示来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

每次系统引导时都会重置此设置，因此有必要将 `hint.acpi.0.disabled="1"` 添加到 **/boot/loader.conf** 文件中。有关引导加载器的更多信息可在 FreeBSD 手册中找到。

**4.2.2.** 我的传统 ISA 设备在先前版本的 FreeBSD 中能被识别，但现在不行了。发生了什么？

一些设备驱动（如 matcd）因缺乏维护或其他原因而随时间被移除。其他驱动仍然存在，但由于其侵入性的硬件探测例程而被禁用。以下 ISA 设备驱动属于这一类，可以从第三阶段引导加载器重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。要这样做，请在加载器 10 秒倒计时期间停止它，并在提示符处输入：

```sh
unset hint.foo.0.disabled
```

其中 `foo` 是要重新启用的驱动名称。可以通过编辑 **/boot/device.hints** 文件并删除相应的“disabled”条目来永久设置。

**4.2.3.** 安装 FreeBSD 后第一次从硬盘引导时，内核加载并探测了我的硬件，但停在如下消息处：

```sh
changing root device to ad1s1a panic: cannot mount root
```

怎么了？我该怎么办？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

在引导磁盘不是系统中第一个磁盘的情况下，存在一个长期存在的问题。BIOS 使用的编号方案与 FreeBSD 不同，要弄清楚哪个编号对应哪个并不容易。

在引导磁盘不是系统中第一个磁盘的情况下，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情况，两种情况都需要告诉 FreeBSD 根文件系统在哪里。你需要指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号。

第一种情况是你有两块 IDE 磁盘，各自配置为相应 IDE 总线上的主盘，并希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `ad`，FreeBSD 磁盘号为 2，因此你可以这样输入：

```sh
1:ad(2,a)kernel
```

请注意，如果你在主总线上有一个从盘，则上述做法没有必要（而且实际上是错误的）。

第二种情况涉及在系统有一块或多块 IDE 磁盘时从 SCSI 磁盘引导。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及 SCSI 磁盘，SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘号为 0，因此你可以这样输入：

```sh
2:da(0,a)kernel
```

这告诉 FreeBSD 你想从 BIOS 磁盘 2 引导，即系统中的第一块 SCSI 磁盘。如果你只有一块 IDE 磁盘，则应改用 `1:`。

一旦确定了要使用的正确值，你就可以用标准文本编辑器将该命令原样输入到 **/boot.config** 文件中。除非另有指示，FreeBSD 将使用此文件的内容作为 `boot:` 提示符的默认响应。

**4.2.4.** 安装 FreeBSD 后第一次从硬盘引导时，引导管理器提示符每次都在引导菜单处只打印 `F?`，引导无法继续。

安装 FreeBSD 时，你在分区编辑器中设置的硬盘几何结构不正确。请返回分区编辑器并指定硬盘的实际几何结构。你必须使用正确的几何结构从头重新安装 FreeBSD。

如果你完全无法确定机器的正确几何结构，这里有个提示：在磁盘开头安装一个小的 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到该 DOS 分区并尝试从中推断正确的几何结构，这通常有效。

以下提示不再推荐，但保留在此供参考：

> 如果你要设置一台真正专用的 FreeBSD 服务器或工作站，不在乎与 DOS、Linux 或其他操作系统的（未来）兼容性，你也可以选择使用整个磁盘（分区编辑器中的 `A`），选择非标准选项，让 FreeBSD 占用从第一个扇区到最后一个扇区的整个磁盘。这样就不必考虑几何结构问题，但除非你永远只在这块磁盘上运行 FreeBSD，否则会有所限制。

**4.2.5.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动一直以为它找到了设备，这导致我的 Intel EtherExpress 卡无法工作。

使用 UserConfig 实用程序（参见 `HARDWARE.TXT`）并禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，你应只在内核中启用将要使用的设备。

**4.2.6.** 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我一直收到设备超时错误。

你的卡可能处于与内核配置中指定的不同的 IRQ 上。ed 驱动默认不使用“软”配置（在 DOS 中使用 EZSETUP 输入的值），但如果你在内核配置文件的 IRQ 字段中指定 `?`，它将使用软件配置。

要么将卡上的跳线改为硬配置设置（必要时修改内核设置），要么在 UserConfig 中将 IRQ 指定为 `-1`，或在内核配置文件中指定为 `?`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9，它与 IRQ 2 共享，经常是问题的根源（特别是当你有使用 IRQ 2 的 VGA 卡时！）。如果可能的话，不应使用 IRQ 2 或 9。

**4.2.7.** 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，键盘全乱了。

较旧的 IBM 笔记本电脑使用非标准键盘控制器，因此你必须告诉键盘驱动（atkbd0）进入一种可在 ThinkPad 上工作的特殊模式。在 UserConfig 中将 atkbd0 的“Flags”改为 0x4，它应该就能正常工作。（请在 Input 菜单中查找“Keyboard”。）

**4.2.8.** 我的系统找不到我的 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 处进行内存映射，并将映射内存大小设置为 32K。

**4.2.9.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能修复。为了至少能安装系统，请使用 `-c` 选项引导进入 UserConfig，但*不要*使用漂亮的图形模式，而要使用朴素的旧 CLI 模式。在提示符处输入：

```sh
eisa 12
quit
```

（除了 `quit`，你也可以输入 `visual`，并在图形模式下继续其余配置会话。）虽然建议编译自定义内核，但现在 dset 也能理解并保存此值。

有关问题的解释以及如何继续，请参阅 FAQ 主题 3.16。请记住，如果你安装了 `doc` 发行版，可以在本地系统的 /usr/share/doc/FAQ 中找到 FAQ。

**4.2.10.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，发现现在系统在进入安装之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它，请引导安装引导软盘，当出现第一个菜单（选择是否进入内核 UserConfig 模式）时，选择命令行界面（“专家模式”）版本，并在其中输入：

```sh
flags npx0 1
```

然后正常继续引导。此设置会保存到内核中，因此只需执行一次。

**4.2.11.** 我有一个据称有问题的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

**4.2.12.** 在 Compaq Aero 笔记本上，尝试从软盘安装时出现“No floppy devices found! Please check ...”消息。

Compaq 总是与其他系统有些不同，他们不在 Aero 笔记本的 CMOS RAM 中宣告其软盘驱动器。因此，软盘驱动假定没有配置驱动器。请进入 UserConfig 屏幕，将 fdc0 设备的 Flags 值设置为 0x1。这会在完全不询问 CMOS 的情况下向驱动假装第一块软盘驱动器（作为 1.44MB 驱动器）存在。

**4.2.13.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

使用 EISA 配置实用程序将 DSA 配置为使用 AHA-1540 模拟。之后 FreeBSD 会将 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在模拟模式下，系统将使用 DSA RAID 磁盘，但你不能使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.2.14.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样。IBM 也不明白（我们问过他们）。这块卡实际上是带 IBM 标签的标准 Intel EtherExpress Pro/100，而这些卡通常工作正常。你可能只在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是安装一块不同的以太网适配器。

**4.2.15.** 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。

Netfinity 3500 的板载以太网存在问题，我们目前还无法查明。这可能与该系统的 SMP 功能配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.2.16.** 安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。

Mylex 驱动中存在一个缺陷，导致它忽略 BIOS 中的“8GB”几何结构模式设置。请改用 2GB 模式。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 5-CURRENT 用户都应订阅 [current@FreeBSD.org](mailto:current@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
