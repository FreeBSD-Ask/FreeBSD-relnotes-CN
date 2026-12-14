# FreeBSD 6.3-RELEASE i386 安装说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

本文简要介绍 FreeBSD/i386 6.3-RELEASE 的安装方法，特别着重于获取 FreeBSD 发行版。文中还给出了一些故障排查说明和常见问题解答。

## 1 安装 FreeBSD

本节记录安装新 FreeBSD 发行版的过程。这些说明特别着重于获取 FreeBSD 6.3-RELEASE 发行版以及开始安装过程。《FreeBSD 手册》的[“安装 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)一章提供了关于安装程序本身的更深入信息，包括带屏幕截图的引导式演练。

如果你要从 FreeBSD 的先前发行版升级，请参阅[第 3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#UPGRADING)了解升级说明。

### 1.1 准备工作

安装前最重要的一步，大概就是阅读 FreeBSD 随附的各种说明文档。与本次 FreeBSD 发行相关的文档路线图可在 `README.TXT` 中找到，该文件通常与本文件位于同一位置；其中大多数文档（例如发行说明和硬件兼容列表）也可在安装程序的 Documentation 菜单中访问。

请注意，如果你有互联网连接，FreeBSD [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本也可从 [FreeBSD 项目网站](http://www.FreeBSD.org/)获取。

这一组文档可能看起来令人生畏，但花在阅读它们上的时间很可能会成倍地节省回来。熟悉有哪些可用资源，在安装过程中遇到问题时也会有所帮助。

再周密的计划有时也会出错，因此如果遇到麻烦，请查看[第 4 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#TROUBLE)，其中包含有价值的故障排查信息。在安装之前，你还应阅读更新后的 `ERRATA.TXT` 副本，因为这会提醒你针对你所安装发行版在此期间报告的的任何问题。

> **重要**
>
> 尽管 FreeBSD 会尽力防止意外数据丢失，但如果操作失误，此安装过程仍然完全可能*抹掉你的整个磁盘*。除非你先充分备份了所有重要数据，否则请不要继续进入最终的 FreeBSD 安装菜单。

### 1.2 硬件要求

用于 i386 的 FreeBSD 需要 486 或更好的处理器以及至少 24 MB 内存。最小化安装至少需要 150MB 的可用硬盘空间。请参阅下文，了解收缩现有 DOS 分区以便安装 FreeBSD 的方法。

如果你不熟悉为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

取决于你选择如何安装 FreeBSD，你可能需要制作一组软盘（通常为四张）来开始安装过程。本节简要介绍如何从 CDROM 安装或从互联网制作这些软盘。请注意，在常见的从 CDROM 安装 FreeBSD 的情况下，如果机器支持可引导 CDROM，则本节所述的步骤并不需要，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 `floppies/` 目录复制 `boot.flp` 和 `kernX.flp` 镜像（用于 1.44MB 软盘）到实际软盘上。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或《FreeBSD 手册》[FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节中列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.FreeBSD.org/) 网页获取 `release/floppies/boot.flp` 以及所有 `release/floppies/kernX.flp` 文件。

取几张空白、刚格式化过的软盘，将 `boot.flp` 镜像复制到一张上，并将 `kernX.flp` 文件复制到其余软盘上。这些镜像*不是* DOS 文件。你不能像普通文件那样简单地将它们复制到 DOS 或 UFS 软盘上，而需要在 DOS 下使用 `fdimage.exe`（见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录）或 UNIX 中的 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令将它们“镜像”复制到软盘上。

例如，要在 DOS 下创建内核软盘镜像，可以这样操作：

```sh
C> fdimage boot.flp a:
```

这里假设你已将 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件也应同样处理。

如果你在 UNIX 机器上制作引导软盘，可能会发现以下命令：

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

都很好用，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是使用 CDROM。如果你有受支持的 CDROM 驱动器以及 FreeBSD 安装 CDROM，则有两种方式从中启动安装：

- 如果你的系统支持用于可引导 CDROM 介质的“CDBOOT”标准，并且已启用从 CD 引导，只需将 FreeBSD 安装 CD 放入 CDROM 驱动器并引导系统即可开始安装。
- 在每个 FreeBSD 发行版的 `floppies/` 目录中构建一组 FreeBSD 引导软盘。有关在不同操作系统下制作可引导软盘的更多信息，请阅读[第 1.3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FLOPPIES)。然后只需从第一张软盘引导，你应该很快就能进入 FreeBSD 安装程序。

如果你没有 CDROM（或你的计算机不支持从 CDROM 引导），而想简单地通过 PPP、SLIP 或专用连接从网络安装，则应使用[第 1.3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FLOPPIES)中的说明，从 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件构建一组 FreeBSD 引导软盘来开始安装。使用 `boot.flp` 磁盘重新启动计算机；在提示时按要求插入其他磁盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FTPNFS)，获取有关通过 FTP 或 NFS 安装的更多提示。

### 1.5 各种安装类型的详细信息

一旦进入初始安装界面，你应该就能按照各种菜单提示操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读 Documentation 子菜单中的一些文档，以及第一个菜单上的通用“Usage”说明。

> **注意**
>
> 如果卡在某个界面，请按 `F1` 键获取与该部分相关的在线文档。

如果你以前从未安装过 FreeBSD，或者即使安装过，“Standard”安装模式也是最推荐的，因为它确保你会依次访问所有重要的检查清单项目。如果你对 FreeBSD 安装过程非常熟悉，并且*确切*知道你想做什么，请使用“Express”或“Custom”安装选项。如果你要升级现有系统，请使用“Upgrade”选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从每种介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只想从本地 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台与你网络连通的系统上的 CDROM 驱动器中的 FreeBSD 发行 CD，也有几种可行的方法：

- 如果你能够直接从某台 FreeBSD 机器的 CDROM 驱动器通过 FTP 安装 FreeBSD，那相当简单：确保 FTP 服务器正在运行，然后（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）将以下行添加到密码文件中：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入 Options 菜单并将 Release Name 设为 `any`。然后在 ftp 站点菜单中选择“URL”，选择介质类型 `FTP`，并输入 `ftp://machine`。

  > **警告**
  >
  > 这可能允许本地网络（或互联网）上的任何人对此机器建立“匿名 FTP”连接，这可能并非你所希望。

- 如果你更愿意使用 NFS 将 CDROM 直接导出到要安装的机器，需先在（装有 CDROM 驱动器的机器上的）`/etc/exports` 文件中添加一个条目。下面的示例允许机器 `ziggy.foo.com` 在安装期间通过 NFS 直接挂载 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定如何操作，那么 NFS 安装可能不是最佳选择，除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并进行适当配置。假设这部分顺利进行，在安装目标机器时，你应能输入 `cdrom-host:/cdrom` 作为 NFS 安装的路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果由于硬件不受支持，或只是因为你喜欢用困难的方式做事，而必须从软盘安装，则首先需要准备一些安装用软盘。

首先，按照[第 1.3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#LAYOUT)，并特别注意“Distribution Format”一节，因为它说明了哪些文件需要放入软盘，哪些可以安全跳过。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行）目录中的所有文件。如果你在 DOS 下准备这些软盘，则*必须*使用 MS-DOS 的 `FORMAT` 命令格式化这些软盘。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘常常是“出厂预格式化”的。虽然方便，但过去用户报告的许多问题都源于使用了未正确格式化的介质。为保险起见，请自己重新格式化。

如果你是从另一台 FreeBSD 机器制作软盘，格式化仍然是个不错的主意，不过你不需要在每张软盘上放置 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上放置 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

将软盘格式化为 DOS 或 UFS 后，需要将文件复制到上面。发行文件的大小经过设计，使一张软盘可容纳单个文件。每个发行集应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要**
>
> `bin.inf` 文件也需要放在 `bin` 集的第一张软盘上，因为安装程序会读取它，以确定在获取和拼接发行集时需要查找多少个附加分片。将发行集放入软盘时，`distname.inf` 文件*必须*占用每个发行集的第一张软盘。

当进入安装程序的 Media 界面时，选择“Floppy”，其余部分会给出提示。

#### 1.5.3 从 DOS 分区安装

要准备从 MS-DOS 分区安装，只需将发行文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，要使用从 CDROM 复制的文件从 DOS 进行 FreeBSD 的最小化安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

这里假设你的 CD 挂载在 `E:`。

对于你想从 DOS 安装的每个发行集（并且有足够可用空间），将其安装到 `C:\FREEBSD` 下的一个目录中——`BIN` 发行集只是最低要求。

复制完这些目录后，你就可以像平常一样从软盘启动安装，并在需要时选择“DOS”作为介质类型。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件已简单地 tar 到磁带上，因此在获取你感兴趣的发行集的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们写入磁带，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

进行安装时，还应确保在某个临时目录（你可以选择）中留出足够空间，以容纳所创建磁带的*全部*内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预期需要与磁带上写入内容同样多的临时存储空间。

> **注意**
>
> 进行安装时，磁带*必须*在从引导软盘引导*之前*放入驱动器。否则安装程序的“探测”可能找不到它。

现在按照[第 1.3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FLOPPIES)所述制作引导软盘，然后继续安装。

#### 1.5.5 使用 FTP 或 NFS 通过网络安装

按照第一节所述制作好引导软盘后，你可以通过三种连接类型之一加载剩余的安装内容：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要使用调制解调器拨出，或在连接前与链路进行交互，则应改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程的早期你就会需要它们。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果你的 ISP 支持，它可能可以直接从 ISP 处获得这些信息。

你还需要知道如何使用你所使用品牌调制解调器的各种“AT 命令”拨出，因为 PPP 拨号器只提供一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率远高于串口通常能达到的速率（最高 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不需要使用“真实”的 IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（例如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，还必须在 TCP/IP 设置界面的“extra options for ifconfig”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见的以太网卡；受支持网卡的表格作为 FreeBSD 硬件说明的一部分提供（见引导软盘上 Documentation 菜单中的 `HARDWARE.TXT`，或 CDROM 的顶层目录）。如果你使用的是受支持的 PCMCIA 以太网卡，还请确保在笔记本电脑开机*之前*将其插入。遗憾的是，FreeBSD 目前不支持在安装期间“热插入”PCMCIA 卡。

你还需要知道自己在网络上的 IP 地址、子网的 `netmask` 值以及机器名。你的系统管理员可以告诉你哪些值适合你的特定网络设置。如果你要通过名称而不是 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，则为你提供商的 IP 地址）以便与之通信。如果你想通过 HTTP 代理使用 FTP 安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在你尝试这种安装方式之前，真的应该*先*咨询你的系统管理员。在运行中的网络上随意选择 IP 地址或子网掩码几乎肯定行不通，而且很可能招来系统管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以继续通过 NFS 或 FTP 进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需将你想要的 FreeBSD 发行文件复制到某台服务器上，然后将 NFS 介质选择指向它。

如果此服务器仅支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要在 Options 菜单中设置此选项，然后才能继续安装。

如果你使用的以太网卡质量较差、传输速率非常慢，可能还需要切换相应的 Options 标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如如果你的 FreeBSD 发行目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 `/usr/archive/stuff/FreeBSD`，而不仅仅是 `/usr` 或 `/usr/archive/stuff`。

在 FreeBSD 的 `/etc/exports` 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到 `Permission Denied` 消息，则很可能是没有正确启用此选项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含相当新版本 FreeBSD 的镜像站点进行。安装期间，FTP 站点菜单中提供了几乎适合世界任何地方的完整合理选项菜单。

如果你要从该菜单中未列出的其他 FTP 站点安装，或者名称服务器配置出现问题，也可以在该菜单中选择“URL”来指定自己的 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也可以使用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器向客户端发起连接。这无法穿过大多数防火墙，但通常最适合不支持被动模式的较旧 FTP 服务器。如果你的连接在被动模式下挂起，请尝试此模式。
- FTP 被动：此模式设置 FTP“被动”模式，防止服务器向客户端打开连接。此选项最适合需要通过不允许在随机端口地址上建立入站连接的防火墙的用户。
- 通过 HTTP 代理的 FTP：此选项指示 FreeBSD 使用 HTTP 连接代理以完成所有 FTP 操作。代理会转换请求并将其发送到 FTP 服务器。这允许用户穿过完全不允许 FTP 但提供 HTTP 代理的防火墙。除 FTP 服务器外，还必须指定代理的主机名。

  在极少数情况下，如果你有并非通过 HTTP 的 FTP 代理，可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，`port` 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想仅使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到你要安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（没错，就是这样！），然后在键盘拔下的状态下，根据你拥有的安装介质类型，尝试从软盘或安装 CDROM 引导。
3. 如果串口控制台没有任何输出，请重新插上键盘。如果你从 CDROM 引导，请在听到蜂鸣声后立即转到第 5 步。
4. 如果从软盘引导，当磁盘访问停止时，插入第一张 `kernX.flp` 磁盘并按 `Enter`。当此磁盘访问结束后，插入下一张 `kernX.flp` 磁盘并按 `Enter`，重复此过程直到所有 `kernX.flp` 磁盘都已插入。当磁盘活动结束后，重新插入 `boot.flp` 软盘并按 `Enter`。
5. 听到蜂鸣声后，按数字键 `6`，然后输入

   ```sh
   boot -h
   ```

   现在你应该肯定能在串口上看到所有内容。如果仍然不行，请检查串行电缆以及终端模拟程序或实际终端设备的设置。它应设置为 9600 波特、8 位、无奇偶校验。

### 1.6 i386 架构用户问答

- [1.6.1. 救命！没有空间了！我需要先删除所有内容吗？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q1.6.1.)
- [1.6.2. 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q1.6.2.)
- [1.6.3. 我可以挂载 DOS 扩展分区吗？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q1.6.3.)
- [1.6.4. 我可以在 FreeBSD 下运行 DOS 二进制程序吗？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q1.6.4.)
- [1.6.5. 我可以在 FreeBSD 下运行 Microsoft® Windows® 应用程序吗？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q1.6.5.)
- [1.6.6. 我可以在 FreeBSD 下运行其他操作系统吗？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q1.6.6.)

**1.6.1.** 救命！没有空间了！我需要先删除所有内容吗？

如果你的机器已经在运行 DOS，并且几乎没有或完全没有可用于安装 FreeBSD 的空闲空间，有几种调整现有分区大小的替代方案，以便安装 FreeBSD。

FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD FTP 站点提供的 **FIPS** 工具可以调整现有 FAT 分区的大小。它允许你将现有 DOS 分区拆分为两部分，保留原分区，并允许你安装到第二块空闲部分。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入所需的其他信息。之后，你可以重新启动并在新分区上安装 FreeBSD。另请注意，FIPS 会将第二个分区创建为第一个分区的“克隆”，因此你实际上会看到原先只有一个 DOS 主分区的地方现在有两个。不要惊慌！你可以直接删除多余的 DOS 主分区（通过检查其大小确保删的是正确的那一个）。

对于带有 NTFS 分区的系统，需要不同的工具，例如 **ntfsresize** 或商业版 **Partition Magic**。**ntfsresize** 以及用于调整分区大小的图形界面 **GParted** 可在许多 Live CD Linux 发行版上获得，例如 [SystemRescueCD](http://www.sysresccd.org/)。

曾报告过调整 Microsoft Vista 分区大小时出现问题。建议在进行此类操作时手边备有 Vista 安装 CDROM。与所有此类磁盘维护任务一样，也强烈建议准备一套最新的备份。

**1.6.2.** 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分将显示为一个大文件（即 stacked/dblspaced 文件！）。*不要删除那个文件*，否则你很可能会追悔莫及！

如果你确有需要，最好创建另一个未压缩的 DOS 扩展分区，并将其用于 DOS 与 FreeBSD 之间的通信。

**1.6.3.** 我可以挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射到其他“slice”之后，例如你的 `D:` 盘可能是 `/dev/da0s5`，`E:` 盘可能是 `/dev/da0s6`，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请相应地将 `da` 替换为 `ad`。除此之外，挂载扩展分区的方式与挂载任何其他 DOS 盘完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4.** 我可以在 FreeBSD 下运行 DOS 二进制程序吗？

在许多情况下，BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续开发工作已经足够，尽管它仍有一些粗糙之处。FreeBSD Ports Collection 中有 **emulators/doscmd** Port/软件包。如果你有兴趣参与这项工作，请发送邮件至 [FreeBSD-emulation 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-emulation)，并表明你有兴趣加入这项持续进行的工作！

FreeBSD Ports Collection 中的 **emulators/pcemu** Port/软件包可模拟 8088 以及足够的 BIOS 服务来运行 DOS 文本模式应用程序。它需要 X Window System（XFree86）才能运行。

**1.6.5.** 我可以在 FreeBSD 下运行 Microsoft® Windows® 应用程序吗？

FreeBSD Ports Collection 中有若干 Port/软件包可以支持使用许多 Windows 应用程序。**emulators/wine** Port/软件包在 FreeBSD 之上提供兼容层，使许多 Windows 应用程序可以在 X Windows（XFree86）中运行。

**1.6.6.** 我可以在 FreeBSD 下运行其他操作系统吗？

同样，FreeBSD Ports Collection 中有若干 Port/软件包可模拟“虚拟机”，允许其他操作系统在 FreeBSD 之上运行。**emulators/bochs** Port/软件包允许 Microsoft Windows、Linux 甚至其他 FreeBSD 副本在 FreeBSD 桌面上的窗口中运行。**emulators/vmware2** 和 **emulators/vmware3** Port/软件包允许商业 VMware 虚拟机软件在 FreeBSD 上运行。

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

这些相同的文件包含在多盘套件的第一张 CDROM 中，但它们在磁盘上的布局略有不同。在大多数架构上，安装 CDROM 除发行文件外还包含一个“Live 文件系统”。Live 文件系统在修复或排查现有 FreeBSD 安装问题时很有用（其用法见[第 4 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#TROUBLE)）。

`floppies` 目录对无法从 CDROM 介质引导（但能通过其他方式读取 CDROM）的用户特别有用。很容易从 `floppies` 目录生成一组 1.44MB 引导软盘（操作方法见[第 1.3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FLOPPIES)），并使用它们从 CDROM、FTP 或 NFS 启动安装。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，还应通读本文件（安装说明）。

如果你正在尝试其他类型的安装，或者只是对发行版的组织方式感到好奇，下面更详细地描述了其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，例如 PDF 或 PostScript。
2. `docbook.css` 是某些 Web 浏览器用于格式化 HTML 文档的层叠样式表（CSS）文件。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行组件，并拆分为较小的文件以便打包到软盘上（如有必要）。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧发行版兼容的发行集，以单个 gzip 压缩的 tar 文件形式分发——它们可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。
5. `floppies/` 子目录包含软盘安装镜像；有关使用它们的更多信息，请参阅[第 1.3 节](https://www.freebsd.org/releases/6.3R/installation-i386.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 软件包和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   # sysinstall configPackages
   ```

   也可以通过将 `packages`/ 中的各个文件名提供给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports Collection 可以像任何其他发行集一样安装，解压后约需 190MB。有关 Ports 集合的更多信息，可从 [http://www.FreeBSD.org/ports/](http://www.FreeBSD.org/ports/) 获取；如果你安装了 `doc` 发行集，也可从本地的 `/usr/share/doc/handbook` 获取。
7. 最后，`tools` 目录包含用于发现磁盘几何结构、安装引导管理器等的各种 DOS 工具。它完全是可选的，仅为用户方便而提供。

典型的发行目录（例如 `info` 发行集）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名（用于怀疑数据损坏时），仅供参考。它不被实际安装过程使用，也不需要随其余发行文件一起复制。`info.a*` 文件是拆分后的 gzip 压缩 tar 文件，其内容可通过以下方式查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，它们会被安装过程自动拼接并解压。

`info.inf` 文件也是必需的，因为安装程序会读取它，以确定在获取和拼接发行集时需要查找多少个分片。将发行集放入软盘时，`.inf` 文件*必须*占用每个发行集的第一张软盘！

`info.mtree` 文件是另一个非必需文件，供用户参考。它包含*解压后*发行文件的 MD5 签名，稍后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序一起使用，以根据文件可能发生的任何修改来验证安装权限和校验和。与 `base` 发行集一起使用时，这是检测系统是否遭受特洛伊木马攻击的绝佳方法。

最后，`install.sh` 文件供那些希望在安装完成后再安装发行集的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行集，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

这些说明描述从较旧版本 FreeBSD 进行二进制升级的过程。

> **警告**
>
> 尽管 FreeBSD 升级过程会尽力防止意外数据丢失，但此安装过程仍然完全可能*抹掉你的整个磁盘*！除非你已充分备份所有重要数据文件，否则请不要接受最终的确认请求。

> **重要**
>
> 这些说明假设你使用的是随你打算升级到的 FreeBSD 版本提供的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎肯定会导致问题，并且已知会使系统处于不可用状态。这方面最常见的错误是使用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到较新版本的 FreeBSD。这*不*推荐。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 6.3-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们的存在可能造成干扰，但二进制升级不会将其删除。一个明显的例子是旧的 `/usr/include/g++` 目录会导致 C++ 程序编译错误（或完全无法编译）。

> 这些升级说明供从相对较新的 FreeBSD 6.3-STABLE 快照升级的用户使用。

### 3.1 简介

升级过程会将用户选择的发行集替换为对应于新 FreeBSD 发行版的发行集。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

考虑升级的管理员应在开始升级前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概述

发行集的升级通过将新版本的组件解压覆盖到先前版本之上来完成。属于旧发行集的文件不会被删除。

系统配置通过保留和恢复以下文件的先前版本来保持：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件对应于新版本的版本会被移至 `/etc/upgrade/`。系统管理员可以查阅这些新版本并按需合并组件。请注意，其中许多文件相互依赖，最好的合并方式是将当前文件中所有站点特定数据复制到新文件中。

在升级过程中，系统会提示管理员选择一个位置，用于保存来自 `/etc/` 的所有文件。如果对其他文件做了本地修改，之后也可以从该位置取回。

### 3.2 过程

本节详细介绍升级过程。特别关注与常规安装有显著差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程会尽力防止意外错误，但仍可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入 disklabel 编辑器时，会列出指定磁盘的文件系统设备。在开始升级之前，管理员应记下设备名称及对应的挂载点。这些挂载点应在此处输入。*不要*为任何文件系统设置“newfs 标志”，因为这会导致数据丢失。

#### 3.2.3 选择发行集

选择发行集时，没有必须选择哪些的限制。一般规则是：升级应选择 `base` 发行集；如果已经安装了手册页，则应选择 `man` 发行集。如果管理员希望添加额外功能，也可以选择原先未安装的其他发行集。

#### 3.2.4 安装之后

安装过程完成后，系统会提示管理员检查新的配置文件。此时应进行检查，以确保系统配置有效。尤其应检查 `/etc/rc.conf` 和 `/etc/fstab` 文件。

### 3.3 从源代码升级

对更灵活、更复杂的升级方法感兴趣的用户，应参阅《FreeBSD 手册》中的 [The Cutting Edge](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)。此过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这与用于跟踪 -STABLE 或 -CURRENT 开发分支的过程大致相同。

`/usr/src/UPDATING` 包含有关从源代码更新 FreeBSD 系统的重要信息。它列出了 FreeBSD 更改可能影响升级的各种问题。

## 4 故障排查

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序的顶层菜单中提供“fixit”选项。它提供一个包含 FreeBSD 基本系统中常用程序的 shell；此环境可用于修复或排查现有 FreeBSD 安装的问题。要使用 fixit 模式，你还需要 `fixit.flp` 软盘（以与引导软盘相同的方式生成）或“Live 文件系统”CDROM。在多盘 FreeBSD 发行版中，Live 文件系统镜像通常位于安装盘上。请注意，使用 fixit 选项需要一定的 UNIX 系统管理经验。

一般来说，有两种进入 fixit 模式的方式。能够从 FreeBSD 安装 CDROM 引导的用户应这样做，然后从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单选择“fixit”项。接着在 fixit 菜单中选择“CDROM/DVD”选项。

无法从 CDROM 引导但能从软盘引导的用户需要多几个步骤。除了安装所需的 `boot.flp` 和 `kernX.flp` 磁盘外，还要像其他软盘一样制作 `fixit.flp` 软盘。按照从软盘引导安装程序的说明操作，直到进入 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单。此时，从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单选择“fixit”项。然后在 fixit 菜单中选择“Floppy”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘的 fixit 环境相似，但并不相同。两者都提供一个 shell，其中包含各种可用于检查、修复和查看文件系统及其内容的命令。CDROM 版 fixit 通过 Live 文件系统提供 FreeBSD 基本系统中所有可用的命令和程序。相比之下，由于空间限制，软盘 fixit 环境只能提供命令的子集。

在软盘版 fixit 中，一些独立工具位于 `/stand` 或 `/mnt2/stand`。在 CDROM 版 fixit 中，这些相同的程序位于 `/stand` 或 `/mnt2/rescue`（以及 Live 文件系统的其余程序，它们位于 `/mnt` 下）。

### 4.2 i386 架构用户的常见安装问题

- [4.2.1. 我的系统在引导时探测硬件时挂起，或者安装期间行为异常，或者没有探测软驱。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.1.)
- [4.2.3. 我的旧式 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不行了。发生了什么？](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.3.)
- [4.2.4. 安装 FreeBSD 后我第一次从硬盘引导，内核加载并探测硬件，但停在了类似下面的消息：](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.4.)
- [4.2.5. 安装 FreeBSD 后我第一次从硬盘引导，但引导管理器每次都在引导菜单只打印 `F?`，引导无法继续。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.5.)
- [4.2.6. mcd(4) 驱动一直以为它找到了设备，这导致我的 Intel EtherExpress 卡无法工作。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.6.)
- [4.2.7. 系统找到了我的 ed(4) 网卡，但我一直收到设备超时错误。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.7.)
- [4.2.8. 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，但键盘完全错乱。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.8.)
- [4.2.9. 我的系统找不到我的 Intel EtherExpress 16 卡。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.9.)
- [4.2.10. 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.10.)
- [4.2.11. 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，发现系统现在在进入安装之前就挂起了。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.11.)
- [4.2.12. 我有这块据说有问题的 CMD640 IDE 控制器。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.12.)
- [4.2.13. 在 Compaq Aero 笔记本电脑上，当我尝试从软盘安装时，收到消息“No floppy devices found! Please check ...”。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.13.)
- [4.2.14. 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.14.)
- [4.2.15. 我有一块 IBM EtherJet PCI 卡，fxp(4) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接到网络。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.15.)
- [4.2.16. 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.16.)
- [4.2.17. 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如显示 `read error` 消息）。](https://www.freebsd.org/releases/6.3R/installation-i386.html#Q4.2.17.)

**4.2.1.** 我的系统在引导时探测硬件时挂起，或者安装期间行为异常，或者没有探测软驱。

如果引导时检测到系统 ACPI 服务，FreeBSD 5.0 及更高版本会在 i386、amd64 和 ia64 平台上广泛利用它来帮助系统配置。不幸的是，ACPI 驱动以及系统主板和 BIOS 中仍然存在一些错误。可以在第三阶段引导加载程序中设置“hint.acpi.0.disabled”提示来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

每次系统引导时这都会被重置，因此有必要将 `hint.acpi.0.disabled="1"` 添加到 `/boot/loader.conf` 文件中。有关引导加载程序的更多信息，请参阅《FreeBSD 手册》。

**4.2.3.** 我的旧式 ISA 设备在以前的 FreeBSD 版本中能被识别，现在却不行了。发生了什么？

某些设备驱动（如 matcd）因缺乏维护或其他原因而随时间被移除。其他驱动仍然存在，但因其侵入性的硬件探测例程而被禁用。以下 ISA 设备驱动属于此类，可在第三阶段引导加载程序中重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。要这样做，请在加载程序 10 秒倒计时期间停止它，并在提示符下输入：

```sh
unset hint.foo.0.disabled
```

其中 `foo` 是要重新启用的驱动名称。可以通过编辑 `/boot/device.hints` 文件并删除相应的“disabled”条目来永久设置。

**4.2.4.** 安装 FreeBSD 后我第一次从硬盘引导，内核加载并探测硬件，但停在了类似下面的消息：

```sh
changing root device to ad1s1a panic: cannot mount root
```

出了什么问题？我能做什么？

引导帮助中显示的 `bios_drive:interface(unit,partition)kernel_name` 是什么东西？

这是一个长期存在的问题：引导盘不是系统中的第一块磁盘。BIOS 使用与 FreeBSD 不同的编号方案，而要弄清哪些编号对应哪些并不容易。

当引导盘不是系统中的第一块磁盘时，FreeBSD 可能需要一些帮助才能找到它。这里有两种常见情况，在这两种情况下，你都需要告诉 FreeBSD 根文件系统的位置。你需要指定 BIOS 磁盘号、磁盘类型以及该类型对应的 FreeBSD 磁盘号。

第一种情况是：你有两块 IDE 磁盘，各自配置为相应 IDE 总线上的主盘，并希望从第二块磁盘引导 FreeBSD。BIOS 将它们视为磁盘 0 和磁盘 1，而 FreeBSD 将它们视为 `ad0` 和 `ad2`。

FreeBSD 位于 BIOS 磁盘 1 上，类型为 `ad`，FreeBSD 磁盘号为 2，因此你会输入：

```sh
1:ad(2,a)kernel
```

请注意，如果你在主总线上有一个从盘，则上述内容并不必要（而且实际上是错误的）。

第二种情况涉及在系统有一块或多块 IDE 磁盘时从 SCSI 磁盘引导。此时 FreeBSD 磁盘号小于 BIOS 磁盘号。如果你有两块 IDE 磁盘以及那块 SCSI 磁盘，则 SCSI 磁盘是 BIOS 磁盘 2，类型为 `da`，FreeBSD 磁盘号为 0，因此你会输入：

```sh
2:da(0,a)kernel
```

这是告诉 FreeBSD 你想从 BIOS 磁盘 2（即系统中的第一块 SCSI 磁盘）引导。如果你只有一块 IDE 磁盘，则应改用“1:”。

一旦确定了要使用的正确值，你就可以像在 `/boot.config` 文件中输入那样，使用标准文本编辑器将命令原样写入。除非另有指示，FreeBSD 会将该文件的内容作为对 `boot:` 提示的默认响应。

**4.2.5.** 安装 FreeBSD 后我第一次从硬盘引导，但引导管理器每次都在引导菜单只打印 `F?`，引导无法继续。

安装 FreeBSD 时，分区编辑器中的硬盘几何结构设置不正确。请返回分区编辑器，指定硬盘的实际几何结构。你必须使用正确的几何结构从头重新安装 FreeBSD。

如果你完全无法确定机器的正确几何结构，这里有个提示：在磁盘开头安装一个小的 DOS 分区，然后在其后安装 FreeBSD。安装程序会看到 DOS 分区并尝试从中推断正确的几何结构，这通常有效。

以下提示不再推荐，但保留在此供参考：

> 如果你要设置一台真正专用的 FreeBSD 服务器或工作站，不在意（未来）与 DOS、Linux 或其他操作系统的兼容性，你也可以选择使用整个磁盘（在分区编辑器中选择 `A`），选择由 FreeBSD 从第一个扇区到最后一个扇区占用整个磁盘的非标准选项。这将完全不用考虑几何结构问题，但除非你永远不会在同一磁盘上运行 FreeBSD 以外的任何东西，否则会有些局限。

**4.2.6.** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动一直以为它找到了设备，这导致我的 Intel EtherExpress 卡无法工作。

在第三阶段引导加载程序中设置提示“hint.mcd.0.disabled="1"”和“hint.mcd.1.disabled="1"”，以禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，你只应保留将要使用的设备在内核中启用。

**4.2.7.** 系统找到了我的 [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 网卡，但我一直收到设备超时错误。

你的卡使用的 IRQ 可能与 `/boot/device.hints` 文件中指定的不同。ed 驱动默认不使用“软”配置（在 DOS 中使用 EZSETUP 输入的值），但如果你在接口的 hints 中指定 `-1`，它将使用软件配置。

可以将卡上的跳线移到硬配置设置（必要时更改内核设置），或者通过设置提示“hint.ed.0.irq="-1"”将 IRQ 指定为 `-1`。这会告诉内核使用软配置。

另一种可能是你的卡位于 IRQ 9，该中断与 IRQ 2 共享，常常是问题的根源（尤其是当你有一块使用 IRQ 2 的 VGA 卡时！）。如果可能，不要使用 IRQ 2 或 9。

**4.2.8.** 我在 IBM ThinkPad (tm) 笔记本电脑上引导了安装软盘，但键盘完全错乱。

较旧的 IBM 笔记本电脑使用非标准键盘控制器，因此你必须告诉键盘驱动（atkbd0）进入一种适用于 ThinkPad 的特殊模式。设置提示“hint.atkbd.0.flags="4"”，它应该就能正常工作。

**4.2.9.** 我的系统找不到我的 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 0xD0000 处内存映射，并将映射内存量设为 32K。

**4.2.10.** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能修复。为了至少能安装系统，请在第三阶段加载程序中设置提示“hw.eisa_slots="12"”。

**4.2.11.** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，发现系统现在在进入安装之前就挂起了。

由于某些原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请设置提示“hint.npx.0.flags="1"”。

**4.2.12.** 我有这块据说有问题的 CMD640 IDE 控制器。

FreeBSD 不支持此控制器。

**4.2.13.** 在 Compaq Aero 笔记本电脑上，当我尝试从软盘安装时，收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同，它们不会在 Aero 笔记本电脑的 CMOS RAM 中声明其软盘驱动器。因此，软盘驱动假定没有配置驱动器。设置提示“hint.fdc.0.flags="1"”。这会向驱动假装第一个软盘驱动器存在（作为 1.44 MB 驱动器），而完全不询问 CMOS。

**4.2.14.** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

使用 EISA 配置工具将 DSA 配置为使用 AHA-1540 模拟。之后 FreeBSD 会将 DSA 检测为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在模拟模式下，系统将使用 DSA RAID 磁盘，但你无法使用 DSA 特有的功能，例如监视 RAID 健康状况。

**4.2.15.** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确检测到它，但卡上的指示灯不亮，也无法连接到网络。

我们不明白为什么会这样，IBM 也不明白（我们问过他们）。这块卡是带有 IBM 标签的标准 Intel EtherExpress Pro/100，而这些卡通常工作正常。你可能只会在某些 IBM Netfinity 服务器上看到这些症状。唯一的解决办法是换用其他以太网适配器。

**4.2.16.** 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。

Netfinity 3500 的板载以太网存在问题，我们目前尚未查明。这可能与该系统的 SMP 功能配置不当有关。你必须安装另一块以太网适配器，并避免在任何时候尝试配置板载适配器。

**4.2.17.** 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如显示 `read error` 消息）。

Mylex 驱动中存在一个错误，导致它忽略 BIOS 中的“8GB”几何结构模式设置。请改用 2GB 模式。

本文档及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

有关本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
