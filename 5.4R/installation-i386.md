# FreeBSD 5.4-RELEASE i386 安装说明

- 原文链接：[FreeBSD/i386 5.4-RELEASE Installation Instructions](https://www.freebsd.org/releases/5.4R/installation-i386/)

**The FreeBSD Project**

版权所有 © 2000, 2001, 2002, 2003, 2004 The FreeBSD Documentation Project

本文简要说明如何安装 FreeBSD/i386 5.4-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节介绍安装全新 FreeBSD 发行版的过程。这些说明着重于获取 FreeBSD 5.4-RELEASE 发行版以及开始安装过程。FreeBSD 手册中的 [“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html) 章节提供了关于安装程序本身的更深入信息，包括带截图的引导式操作演示。

如果你是从早期版本的 FreeBSD 升级，请参阅 [第 3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#UPGRADING) 获取升级说明。

### 1.1 准备工作

最重要的预安装步骤可能是阅读 FreeBSD 提供的各种说明文档。关于本次 FreeBSD 发行版的文档路线图可在 `README.TXT` 中找到，该文件通常与本文档位于同一位置；大多数文档（如发行说明和硬件兼容列表）也可在安装程序的“文档”菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.FreeBSD.org/) 获取 FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和 [手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/) 的在线版本。

这套文档看起来可能令人生畏，但花时间阅读它们将以数倍回报。熟悉可用的资源在安装过程中遇到问题时也会有所帮助。

即使最周密的计划有时也会出错，因此如果遇到问题，请参阅 [第 4 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。你还应该在安装前阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意特定发行版在此期间报告的任何问题。

> **重要**
>
> 尽管 FreeBSD 尽力防止数据意外丢失，但如果操作失误，仍然极有可能 *清除整个磁盘*。在进入最终的 FreeBSD 安装菜单之前，请确保已充分备份所有重要数据。

### 1.2 硬件要求

FreeBSD/i386 需要 486 或更好的处理器才能安装和运行（不过 FreeBSD 可以在 386 处理器上运行自定义内核），并且至少需要 24 MB 内存。最小安装至少需要 150MB 的可用硬盘空间。要缩小现有的 DOS 分区以安装 FreeBSD，请参见下文。

如果你不熟悉为 FreeBSD 配置硬件，务必阅读 `HARDWARE.TXT` 文件；其中包含 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常是三张）来开始安装过程。本节简要介绍如何从 CDROM 安装或互联网创建这些软盘。请注意，在常见的从 CDROM 安装 FreeBSD 的情况下，如果机器支持可启动 CDROM，则本节所述的步骤并不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需将 `floppies/` 目录中的 `boot.flp` 和 `kernX.flp` 镜像复制到实际的软盘上（适用于 1.44MB 软盘）。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或手册的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html) 一节列出的众多镜像之一，或从 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页获取 `release/floppies/boot.flp` 以及所有 `release/floppies/kernX.flp` 文件。

准备几张空白的、刚格式化过的软盘，将 `boot.flp` 镜像复制到其中一张，将 `kernX.flp` 文件复制到其余软盘。这些镜像 *不是* DOS 文件。你不能把它们当作普通文件简单地复制到 DOS 或 UFS 软盘上，而需要在 DOS 下用 `fdimage.exe`（参见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令将它们“镜像”复制到软盘。

例如，要在 DOS 下创建内核软盘镜像，可以这样做：

```sh
C> fdimage boot.flp a:
```

这里假设你已将 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件也做同样的操作。

如果你在 UNIX 机器上制作启动软盘，根据硬件和操作系统环境的不同（不同版本的 UNIX 对软驱的命名不同），你可能会发现下列命令中的某一条很好用：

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

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是从 CDROM 安装。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装 CDROM，有两种方式可以从它启动安装：

- 如果你的系统支持可启动 CDROM 媒体的“CDBOOT”标准，并且已启用从 CD 启动，只需将 FreeBSD 安装 CD 放入 CDROM 驱动器并启动系统即可开始安装。
- 从每个 FreeBSD 发行版的 `floppies/` 目录构建一组 FreeBSD 启动软盘。阅读 [第 1.3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FLOPPIES) 了解在不同操作系统下创建可启动软盘的更多信息。然后从第一张软盘启动，很快就会进入 FreeBSD 安装程序。

如果你没有 CDROM（或计算机不支持从 CDROM 启动），只想通过 PPP、SLIP 或专用连接从网络安装，应按 [第 1.3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FLOPPIES) 中的说明，用 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件制作一组 FreeBSD 启动软盘来开始安装。使用 `boot.flp` 磁盘重启计算机；在提示时按需插入其他磁盘。然后请转到 [第 1.5.5 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FTPNFS) 获取通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的详细说明

一旦你以某种方式进入初始安装屏幕，应该能够按照各种菜单提示进行操作。如果你以前从未使用过 FreeBSD 安装程序，也建议阅读“文档”子菜单中的一些文档以及第一个菜单上的通用“Usage”说明。

> **注意**
>
> 如果在某个屏幕卡住，按 **F1** 键可获取该特定章节的在线文档。

如果你从未安装过 FreeBSD，或者即使安装过，建议使用“Standard”安装模式，因为它确保你会经过所有重要的检查清单项。如果你对 FreeBSD 安装过程非常熟悉并且 *确切* 知道要做什么，可使用“Express”或“Custom”安装选项。如果你要升级现有系统，使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装媒体；以下列出每种媒体类型的安装提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参阅 [第 1.4 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，想使用另一台你有网络连接的机器的 CDROM 驱动器中的 FreeBSD 发行版 CD，也有几种方式：

- 如果你可以直接从某台 FreeBSD 机器的 CDROM 驱动器通过 FTP 安装 FreeBSD，操作很简单：确保 FTP 服务器正在运行，然后使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令在密码文件中添加以下行：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装的机器上，进入 Options 菜单并将 Release Name 设置为 `any`。然后选择 `FTP` 作为 Media 类型，并在 ftp 站点菜单中选择“URL”后输入 `ftp://machine`。

  > **警告**
  >
  > 这可能允许本地网络（或互联网）上的任何人对此机器进行“匿名 FTP”连接，这可能不是所希望的。

- 如果你更愿意使用 NFS 直接将 CDROM 导出给你要安装的机器，需要先在 **/etc/exports** 文件中（在有 CDROM 驱动器的机器上）添加条目。以下示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，有 CDROM 的机器还必须配置为 NFS 服务器。如果你不确定如何操作，那么 NFS 安装可能不是最佳选择，除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并进行适当配置。假设这部分顺利完成，在目标机器安装时应该能够输入 `cdrom-host:/cdrom` 作为 NFS 安装路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果必须从软盘安装（无论是由于硬件不受支持还是因为你喜欢用困难的方式做事），必须先为安装准备一些软盘。

首先，按照 [第 1.3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FLOPPIES) 的说明制作启动软盘。

其次，仔细阅读 [第 2 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#LAYOUT) 并特别注意“Distribution Format”部分，因为它描述了哪些文件需要放到软盘上，哪些可以安全跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果在 DOS 下准备这些软盘，这些软盘 *必须* 使用 MS-DOS 命令 `FORMAT` 格式化。如果使用 Windows，使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘通常以“出厂预格式化”形式销售。虽然方便，但过去用户报告的许多问题都源于使用不当格式化的媒体。请自行重新格式化以确保无误。

如果从另一台 FreeBSD 机器创建软盘，格式化仍然是个好主意，尽管不需要在每个软盘上放置 DOS 文件系统。可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下列命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

为 DOS 或 UFS 格式化软盘后，需要将文件复制到它们上面。发行版文件的大小使得一张软盘可容纳一个文件。每个发行版应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要**
>
> `bin.inf` 文件还需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取和合并发行版时需要查找多少个附加分片。将发行版放到软盘上时，`distname.inf` 文件 *必须* 占用每个发行版集的第一张软盘。

到达安装的 Media 屏幕后，选择“Floppy”，其余步骤会提示你完成。

#### 1.5.3 从 DOS 分区安装

要从 MS-DOS 分区安装，只需将发行版文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要使用从 CDROM 复制的文件在 DOS 下进行 FreeBSD 的最小安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

这里假设 CD 挂载在 `E:` 上。

对于你希望从 DOS 安装的每个发行版（并且有足够空间），将其安装到 `C:\FREEBSD` 下的一个目录中——`BIN` 发行版只是最低要求。

复制完这些目录后，照常从软盘启动安装程序，并在需要时选择“DOS”作为媒体类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件只是简单地 tar 打包到磁带上，因此在获取你感兴趣的发行版的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们写入磁带，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（你可以自行选择）中留出足够空间，以容纳所创建磁带的 *全部* 内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应该预期所需的临时存储空间与磁带上写入的内容一样多。

> **注意**
>
> 进行安装时，磁带必须在从启动软盘启动 *之前* 放入驱动器。否则安装程序的“探测”可能无法找到它。

现在按照 [第 1.3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FLOPPIES) 的说明创建启动软盘，然后继续安装。

#### 1.5.5 通过 FTP 或 NFS 从网络安装

按照第一节所述制作启动软盘后，你可以通过三种连接类型之一加载其余安装内容：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。该链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或在连接前与链路进行其他交互，则应改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程的早期就需要它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，它也许能直接从 ISP 那里获取这一信息。

你还需要知道如何针对你所用品牌的调制解调器使用各种“AT 命令”拨出，因为 PPP 拨号器只提供了一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有一条到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率远高于串口通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不需要“真正的”IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置屏幕的“extra options for ifconfig”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见的以太网卡；受支持网卡的列表包含在 FreeBSD 硬件兼容列表中（见启动软盘上“文档”菜单或 CDROM 根目录下的 `HARDWARE.TXT`）。如果你使用的是受支持的 PCMCIA 以太网卡之一，还请务必在笔记本开机 *之前* 将其插入。遗憾的是，FreeBSD 目前在安装期间不支持 PCMCIA 卡的“热插拔”。

你还需要知道你在网络上的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的特定网络设置。如果你打算通过名称而不是 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，就是提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理以 FTP 方式安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试这种安装方式 *之前* 确实应该先咨询系统管理员。在活动网络上使用随意选择的 IP 地址或子网掩码几乎肯定不会成功，而且还可能招来系统管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将所需的 FreeBSD 发行版文件复制到某处的服务器上，然后在 NFS 媒体选择中指向它。

如果该服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要在 Options 菜单中设置此选项，安装才能继续。

如果你使用的以太网卡质量较差、传输速率非常慢，也可以切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”。例如，如果你的 FreeBSD 发行版目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 **/usr/archive/stuff/FreeBSD**，而不仅仅是 **/usr** 或 **/usr/archive/stuff**。

在 FreeBSD 的 **/etc/exports** 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能采用不同的约定。如果你从服务器收到 `Permission Denied` 消息，很可能是没有正确启用此功能。

##### 1.5.5.5 FTP 安装提示

可以从任何包含相当新的 FreeBSD 版本的镜像站点进行 FTP 安装。安装期间，FTP 站点菜单会提供一份适用于世界上几乎所有地点的完整合理选项列表。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者在配置名称服务器时遇到问题，也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也可以使用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这种方式无法穿过大多数防火墙，但通常最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下挂起，可以试试这一种。
- FTP Passive：此方式设置 FTP 的“被动”模式，防止服务器向客户端发起连接。对于需要通过不允许在随机端口地址上建立入站连接的防火墙的用户，此选项最佳。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 使用 HTTP 连接代理来完成所有 FTP 操作。代理会转换请求并将其发送到 FTP 服务器。这使用户能够穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除 FTP 服务器外，还必须指定代理的主机名。在极少数情况下，如果你的 FTP 代理不经过 HTTP，可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，*port* 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想只用串口在机器上安装 FreeBSD（例如你没有或不想使用 VGA 显卡），请按以下步骤操作：

1. 将某种兼容 ANSI（vt100）的终端或终端模拟程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（没错，就是这样！），然后在键盘拔下的情况下，根据你拥有的安装媒体类型，尝试从软盘或安装 CDROM 启动。
3. 如果串口控制台上没有任何输出，请重新插上键盘。如果从 CDROM 启动，听到蜂鸣声后立即转到 [第 5 步](https://www.freebsd.org/releases/5.4R/installation-i386.html#HITSPACE)。
4. 如果从软盘启动，当磁盘访问停止时，插入第一张 `kernX.flp` 磁盘并按 **Enter**。该磁盘访问完成后，插入下一张 `kernX.flp` 磁盘并按 **Enter**，重复此过程直到所有 `kernX.flp` 磁盘都已插入。磁盘活动结束后，重新插入 `boot.flp` 软盘并按 **Enter**。
5. 听到蜂鸣声后，按数字键 **6**，然后输入

   ```sh
   boot -h
   ```

   此时你应该肯定能在串口上看到所有内容。如果仍然不行，请检查串行线缆以及终端模拟程序或实际终端设备的设置。应设置为 9600 波特、8 位、无校验。

### 1.6 i386 架构用户问答

**1.6.1.** 救命！我没有空间了！我需要先删除所有内容吗？

如果你的机器已经运行 DOS，并且几乎没有可用空间供 FreeBSD 安装，那也不是没救了！你可能会发现 **FIPS** 工具相当有用，它位于 FreeBSD CDROM 的 `tools/` 子目录中，也可从各个 FreeBSD ftp 站点获取。

**FIPS** 允许你将现有的 DOS 分区一分为二，保留原分区，并允许你在第二个空闲分区上安装。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入其余所需信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你会看到原先只有一个 DOS 主分区的地方现在有两个。不要惊慌！你只需删除多余的 DOS 主分区（通过检查其大小确保删对了）。

**FIPS** 目前不支持 NTFS 风格的分区。要拆分此类分区，你需要 **Partition Magic** 之类的商业产品。抱歉，如果你的 Windows 分区占满整个磁盘而又不想从头重装，那就只能这样了。

**FIPS** 无法在 DOS 扩展分区上工作。支持 Windows 95/98/ME 的 FAT32 主分区。

**1.6.2.** 可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**™ 或 **DoubleSpace**™ 之类的工具，FreeBSD 只能使用文件系统中你保留未压缩的部分。文件系统的其余部分会显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除该文件*，否则你可能会后悔莫及！

如果你有此需求，更好的做法可能是再创建一个未压缩的 DOS 扩展分区，用于 DOS 与 FreeBSD 之间的通信。

**1.6.3.** 可以挂载我的 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射到其他“切片”的末尾，例如你的 `D:` 盘可能是 **/dev/da0s5**，`E:` 盘是 **/dev/da0s6**，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `da` 替换为 `ad`。除此之外，挂载扩展分区与挂载任何其他 DOS 盘完全一样，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 可以在 FreeBSD 下运行 DOS 二进制程序吗？

在许多情况下，BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续开发已足够使用，尽管它仍有一些粗糙之处。FreeBSD Ports Collection 中提供了 [`emulators/doscmd`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/doscmd/pkg-descr) Port/软件包。如果你有兴趣参与这项工作，请向 [FreeBSD 模拟邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation) 发送邮件，说明你有意加入这项持续进行的工作！

FreeBSD Ports Collection 中的 [`emulators/pcemu`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/pcemu/pkg-descr) Port/软件包可模拟 8088 以及足够的 BIOS 服务，用于运行 DOS 文本模式应用程序。它需要 X Window System（XFree86）才能运行。

**1.6.5.** 可以在 FreeBSD 下运行 Microsoft® Windows® 应用程序吗？

FreeBSD Ports Collection 中有多个 Port/软件包可以让许多 Windows 应用程序得以使用。[`emulators/wine`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/wine/pkg-descr) Port/软件包在 FreeBSD 之上提供了一层兼容层，使许多 Windows 应用程序能够在 X Windows（XFree86）中运行。

**1.6.6.** 可以在 FreeBSD 下运行其他操作系统吗？

同样，FreeBSD Ports Collection 中有多个 Port/软件包可以模拟“虚拟机”，让其他操作系统运行在 FreeBSD 之上。[`emulators/bochs`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/bochs/pkg-descr) Port/软件包允许在 FreeBSD 桌面的一个窗口中运行 Microsoft Windows、Linux，甚至另一份 FreeBSD。[`emulators/vmware2`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/vmware2/pkg-descr) 和 [`emulators/vmware3`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/vmware3/pkg-descr) Port/软件包则允许在 FreeBSD 上运行商业 VMware 虚拟机软件。

## 2 发行版格式

典型的 FreeBSD 发行版目录大致如下（具体细节可能因版本、架构和其他因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

这些相同的文件也包含在多盘套装的第一张 CDROM 中，但它们在磁盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行版文件外还包含一个“活动文件系统”（live filesystem）。在修复或排查现有 FreeBSD 安装时，活动文件系统很有用（使用方法见 [第 4 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#TROUBLE)）。

对于无法从 CDROM 媒体启动（但能通过其他方式读取 CDROM）的用户，`floppies` 目录尤其有用。从 `floppies` 目录生成一组 1.44MB 启动软盘（操作方法见 [第 1.3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FLOPPIES)）并用它们从 CDROM、FTP 或 NFS 开始安装很容易。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还建议完整阅读本文档（安装说明）。

如果你打算进行其他类型的安装，或只是对发行版的组织方式感到好奇，下面会更详细地说明其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，如 PDF 或 PostScript。
2. `docbook.css` 是级联样式表（CSS）文件，供某些 Web 浏览器格式化 HTML 文档时使用。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行版组件，并被拆分为较小的文件，以便（在需要时）轻松打包到软盘上。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件分发——可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。
5. `floppies/` 子目录包含软盘安装镜像；有关使用它们的更多信息，请参阅 [第 1.3 节](https://www.freebsd.org/releases/5.4R/installation-i386.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 的软件包集合与 Ports Collection。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   #/stand/sysinstall configPackages
   ```

   也可以将 `packages`/ 中的单个文件名提供给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports Collection 可以像任何其他发行版一样安装，解包后约需 190MB。有关 Ports Collection 的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取；如果你安装了 `doc` 发行版，也可在本地 **/usr/share/doc/handbook** 中查阅。
7. 最后，`tools` 目录包含各种 DOS 工具，用于探测磁盘几何参数、安装启动管理器等。它完全是可选的，只是为了方便用户而提供。

典型的发行版目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，供怀疑数据损坏时使用，仅供参考。实际安装过程不会使用它，也不需要与其他发行版文件一起复制。`info.a*` 文件是拆分后的 gzip 压缩 tar 文件，可以通过以下方式查看其内容：

```sh
# cat info.a* | tar tvzf -
```

安装期间，安装程序会自动将它们合并并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和合并发行版时需要查找多少个分片。将发行版放到软盘上时，`.inf` 文件 *必须* 占用每个发行版集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含 *解包后* 发行版文件的 MD5 签名，日后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，以校验安装权限和校验和，检查文件是否被修改。与 `base` 发行版一起使用时，这是检测系统是否遭受特洛伊木马攻击的绝佳方法。

最后，`install.sh` 文件供那些想在安装完成后安装发行版的用户使用。例如，在系统安装完成后从 CDROM 安装 info 发行版，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

本节说明如何从旧版本 FreeBSD 进行二进制升级。

> **警告**
>
> 尽管 FreeBSD 升级过程尽力防止数据意外丢失，但此安装仍然极有可能 *清除整个磁盘*！除非已充分备份所有重要数据文件，否则请不要接受最终的确认请求。

> **重要**
>
> 本说明假设你使用的是打算升级到的 FreeBSD 版本所附带的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是使用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到较新的 FreeBSD 版本。这 *不* 被推荐。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 5.4-RELEASE。FreeBSD 4-STABLE 中存在某些文件，它们的存在可能造成干扰，但二进制升级不会将其删除。一个显著的例子是旧的 **/usr/include/g++** 目录会导致 C++ 程序编译不正确（甚至完全无法编译）。
>
> 这些升级说明供从较新的 FreeBSD 5-STABLE 快照升级的用户使用。

### 3.1 简介

升级过程会用新 FreeBSD 版本对应的发行版替换用户所选的发行版。它会保留标准系统配置数据、用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概览

发行版的升级是通过将组件的新版本解压覆盖到旧版本之上来完成的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的旧版本来保持：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件与新版本对应的版本会被移到 **/etc/upgrade/**。系统管理员可以细看这些新版本并按需合并各部分。请注意，其中许多文件相互依赖，最好的合并方式是将当前文件中的所有站点特定数据复制到新文件中。

升级过程中，系统会提示管理员指定一个位置，用于保存 **/etc/** 中的所有文件。如果其他文件有过本地修改，之后可以从该位置找回。

### 3.2 步骤

本节详细介绍升级步骤，并特别关注与常规安装有显著差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程尽力防止意外失误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。开始升级前，管理员应记下设备名称及对应的挂载点。这些挂载点应在此处输入。*不要* 为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行版

选择发行版时，并没有必须选择哪些的限制。一般规则是：更新时应选择 `base` 发行版；如果已安装手册页，还应选择 `man` 发行版。如果管理员希望增加额外功能，也可以选择原先未安装的其他发行版。

#### 3.2.4 安装之后

安装过程完成后，系统会提示管理员检查新的配置文件。此时应进行检查，确保系统配置有效，尤其要检查 **/etc/rc.conf** 和 **/etc/fstab** 文件。

### 3.3 从源代码升级

如果你对更灵活、更精细的升级方式感兴趣，请参阅 FreeBSD 手册中的 [The Cutting Edge](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络环境和其他更复杂的安装有其优势。这与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程大致相同。

**/usr/src/UPDATING** 包含从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 变更可能影响升级的各种问题。

## 4 故障排除

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序的主菜单中提供“fixit”选项。它会提供一个包含 FreeBSD 基本系统中常用程序的 shell；此环境对于修复或排查现有 FreeBSD 安装很有用。要使用 fixit 模式，你还需要以制作启动软盘相同方式生成的 `fixit.flp` 软盘，或“活动文件系统” CDROM。在多盘 FreeBSD 发行版中，活动文件系统镜像通常位于安装盘上。请注意，使用 fixit 选项需要一定的 UNIX 系统管理经验。

通常有两种进入 fixit 模式的方式。能够从 FreeBSD 安装 CDROM 启动的用户，应从中启动，然后在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中选择“fixit”项。接着在 fixit 菜单中选择“CDROM/DVD”选项。

无法从 CDROM 启动但能从软盘启动的用户需要多几个步骤。除安装所需的 `boot.flp` 和 `kernX.flp` 磁盘外，还需以与其他软盘相同的方式创建 `fixit.flp` 软盘。按照从软盘启动安装程序的说明操作，直到到达 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单。此时在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中选择“fixit”项。然后在 fixit 菜单中选择“Floppy”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘的 fixit 环境相似，但并不完全相同。两者都提供一个 shell，其中有多种命令可用于检查、修复和查看文件系统及其内容。CDROM 版的 fixit 通过活动文件系统提供 FreeBSD 基本系统中的所有命令和程序。相比之下，软盘 fixit 环境由于空间限制只能提供一部分命令。

在软盘版 fixit 中，一些独立工具位于 **/stand** 或 **/mnt2/stand**。在 CDROM 版 fixit 中，这些相同的程序位于 **/stand** 或 **/mnt2/rescue**（活动文件系统中的其余程序则位于 **/mnt** 下）。

### 4.2 i386 架构用户的常见安装问题

**4.2.1.** 我的系统在启动探测硬件时挂起，或安装时行为异常，或软驱未被探测到。

FreeBSD 5.0 及更高版本在 i386 平台上大量使用系统 ACPI 服务，以便在启动时检测到它时协助系统配置。遗憾的是，ACPI 驱动程序以及系统主板和 BIOS 中仍存在一些缺陷。可以在第三阶段引导加载程序中设置“hint.acpi.0.disabled”提示变量来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

每次启动系统时该设置都会重置，因此需要将 `hint.acpi.0.disabled="1"` 添加到 **/boot/loader.conf** 文件中。有关引导加载程序的更多信息，请参阅 FreeBSD 手册。

**4.2.3.** 我的旧式 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不能了。发生了什么？

一些设备驱动程序（如 matcd）因缺乏维护者或其他原因已被移除。另一些仍然存在，但由于其侵入式的硬件探测例程而被禁用。以下 ISA 设备驱动程序属于这一类，可以从第三阶段引导加载程序重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。为此，请在加载程序的 10 秒倒计时期间将其停下，并在提示符下输入：

```sh
unset hint.foo.0.disabled
```

其中 *foo* 是要重新启用的驱动程序名称。也可以通过编辑 **/boot/device.hints** 文件并删除相应的“disabled”条目来永久设置。

**4.2.4.** 安装 FreeBSD 后第一次从硬盘启动，内核加载并探测硬件，但停在如下消息处：

```sh
changing root device to ad1s1a panic: cannot mount root
```

哪里出错了？我能做什么？

启动帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

当启动磁盘不是系统中的第一块磁盘时，存在一个由来已久的问题。BIOS 使用的编号方案与 FreeBSD 不同，而弄清楚哪个编号对应哪个并不容易。

当启动磁盘不是系统中的第一块磁盘时，FreeBSD 可能需要一些帮助才能找到它。这里有常见两种情况，在这两种情况下，你都需要告诉 FreeBSD 根文件系统的位置。具体做法是指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号。

第一种情况是你有两块 IDE 磁盘，分别配置为各自 IDE 总线上的主盘，而你希望从第二块磁盘启动 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `ad`，FreeBSD 磁盘号为 2，因此你应输入：

```sh
1:ad(2,a)kernel
```

请注意，如果主总线上有从盘，则上述内容不必要（而且实际上是错误的）。

第二种情况是系统中有一块或多块 IDE 磁盘时从 SCSI 磁盘启动。此时 FreeBSD 磁盘号低于 BIOS 磁盘号。如果你有两块 IDE 磁盘和一块 SCSI 磁盘，SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘号为 0，因此你应输入：

```sh
2:da(0,a)kernel
```

这告诉 FreeBSD 你想从 BIOS 磁盘 2 启动，即系统中的第一块 SCSI 磁盘。如果只有一块 IDE 磁盘，则应改用 `1:`。

确定正确的值后，可以用标准文本编辑器将命令按你原本会输入的样子写入 **/boot.config** 文件。除非另有指示，FreeBSD 会将此文件的内容作为 `boot:` 提示符的默认响应。

**4.2.5.** 安装 FreeBSD 后第一次从硬盘启动，但每次引导菜单时引导管理器提示符只打印 `F?`，无法继续。

安装 FreeBSD 时，分区编辑器中的硬盘几何参数设置不正确。请返回分区编辑器，指定硬盘的实际几何参数。你必须以正确的几何参数从头重新安装 FreeBSD。

如果你完全搞不清机器的正确几何参数，这里有个窍门：在磁盘开头安装一个小 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到该 DOS 分区并尝试从中推断正确的几何参数，这通常有效。

以下窍门已不再推荐，但保留在此供参考：

如果你在配置一台完全专用的 FreeBSD 服务器或工作站，不在乎（将来）与 DOS、Linux 或其他操作系统的兼容性，也可以选择使用整块磁盘（分区编辑器中的 `A`），并选择非标准选项，让 FreeBSD 从第一个扇区到最后一个扇区占用整块磁盘。这样就不必考虑几何参数，但也有些限制，除非你永远只在这块磁盘上运行 FreeBSD。

**4.2.6.** **mcd(4)** 驱动总是认为它找到了设备，导致我的 Intel EtherExpress 网卡无法工作。

使用 UserConfig 工具（参见 `HARDWARE.TXT`）并禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，内核中只应保留你将要使用的设备处于启用状态。

**4.2.7.** 系统找到了我的 **ed(4)** 网卡，但我总是收到设备超时错误。

你的网卡可能使用了与内核配置中指定的不同的 IRQ。ed 驱动默认不使用“软”配置（在 DOS 中用 EZSETUP 输入的值），但如果你在内核配置文件的 IRQ 字段中指定 `?`，它就会使用软件配置。

要么将网卡上的跳线改为硬配置设置（必要时修改内核设置），要么在 UserConfig 中将 IRQ 指定为 `-1`，或在内核配置文件中指定为 `?`。这会告诉内核使用软配置。

另一种可能是你的网卡位于 IRQ 9，它与 IRQ 2 共享，经常引发问题（尤其是当你的 VGA 显卡使用 IRQ 2 时！）。如果可能，应避免使用 IRQ 2 或 9。

**4.2.8.** 我在 IBM ThinkPad™ 笔记本上启动了安装软盘，键盘完全乱了。

较旧的 IBM 笔记本使用非标准键盘控制器，因此必须告诉键盘驱动（atkbd0）进入一种在 ThinkPad 上可用的特殊模式。在 UserConfig 中将 atkbd0 的“Flags”改为 0x4，应该就能正常工作。（在 Input 菜单中查找“Keyboard”。）

**4.2.9.** 我的系统找不到 Intel EtherExpress 16 网卡。

你必须将 Intel EtherExpress 16 网卡设置为在地址 0xD0000 处内存映射，并使用 Intel 提供的 `softset.exe` 程序将映射内存量设置为 32K。

**4.2.10.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能够修复。为了至少能把系统装上，请用 `-c` 选项启动进入 UserConfig，但 *不要* 使用漂亮的图形模式，而要用老式的纯 CLI 模式。在提示符下输入：

```sh
eisa 12
quit
```

（除了 `quit`，你也可以输入 `visual`，以图形模式继续其余配置过程。）虽然建议编译自定义内核，但现在 dset 也能保存此值。

有关该问题的解释以及如何继续，请参阅 FAQ 第 5.3 节。请记住，如果你安装了 `doc` 发行版，可以在本地系统的 **/usr/share/doc/FAQ** 中找到 FAQ。

**4.2.11.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，发现系统现在还没进入安装就挂起了。

你的机器出于某种原因不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请从安装启动软盘启动，在出现的第一个菜单（选择是否进入内核 UserConfig 模式）中选择命令行界面（“专家模式”）版本，并输入：

```sh
flags npx0 1
```

然后正常继续启动。此设置会保存到内核中，因此只需做一次。

**4.2.12.** 我有这块据说有问题的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

**4.2.13.** 在 Compaq Aero 笔记本上，尝试从软盘安装时收到消息“No floppy devices found! Please check...”。

Compaq 总是与其他系统有些不同，他们没有在 Aero 笔记本的 CMOS RAM 中宣告软驱的存在。因此，软盘驱动假定没有配置驱动器。进入 UserConfig 屏幕，将 fdc0 设备的 Flags 值设置为 0x1。这样就会完全绕过 CMOS，向驱动假装第一块软驱（作为 1.44 MB 驱动器）存在。

**4.2.14.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

使用 EISA 配置工具将 DSA 配置为使用 AHA-1540 仿真。之后 FreeBSD 会将 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下，系统会使用 DSA RAID 磁盘，但无法使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.2.15.** 我有一块 IBM EtherJet PCI 网卡，**fxp(4)** 驱动能正确检测到它，但网卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会发生这种情况。IBM 也不明白（我们问过他们）。这块卡实际上是标准的 Intel EtherExpress Pro/100，只是贴了 IBM 标签，这些卡通常工作正常。你可能只在某些 IBM Netfinity 服务器中看到这些症状。唯一的解决方案是安装不同的以太网适配器。

**4.2.16.** 在 IBM Netfinity 3500 上安装时配置网络，系统会冻结。

Netfinity 3500 的板载以太网存在问题，我们目前尚未查明原因。这可能与该系统的 SMP 功能配置不当有关。你将需要安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.2.17.** 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法启动（例如出现 `read error` 消息）。

Mylex 驱动中存在一个缺陷，导致它忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读 [文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
