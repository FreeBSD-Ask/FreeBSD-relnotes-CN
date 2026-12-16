# FreeBSD 5.5-RELEASE i386 安装说明

原文链接：[FreeBSD/i386 5.5-RELEASE Installation Instructions](https://www.freebsd.org/releases/5.5R/installation-i386/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

```ini
$FreeBSD: releng/5.5/release/doc/en_US.ISO8859-1/installation/i386/article.sgml 185279 2008-11-25 02:19:13Z hrs $
```

> 本文简要说明如何安装 FreeBSD/i386 5.5-RELEASE，并着重介绍获取 FreeBSD 发行版的方法。同时提供了一些故障排除和常见问题解答。

## 1 安装 FreeBSD

本节介绍安装全新 FreeBSD 发行版的过程。这些说明着重于获取 FreeBSD 5.5-RELEASE 发行版以及开始安装过程。《FreeBSD 手册》中的[“安装 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/install.html)章节提供了关于安装程序本身的更深入信息，包括带截图的引导式操作演示。

如果你是从早期版本的 FreeBSD 升级，请参阅[第 3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#UPGRADING)获取升级说明。

### 1.1 准备工作

最重要的预安装步骤可能是阅读 FreeBSD 提供的各种说明文档。关于本次 FreeBSD 发行版的文档路线图可在 `README.TXT` 中找到，该文件通常与本文档位于同一位置；大多数文档（如发行说明和硬件兼容列表）也可在安装程序的“文档”菜单中访问。

如果你有互联网连接，还可以从 [FreeBSD 项目网站](http://www.freebsd.org/) 获取 FreeBSD [FAQ](http://www.freebsd.org/doc/en_US.ISO8859-1/books/faq/) 和[手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)的在线版本。

这套文档看起来可能令人生畏，但花时间阅读它们将以数倍的方式节省你的时间。熟悉可用的资源在安装过程中遇到问题时也会有所帮助。

即使最周密的计划有时也会出错，因此如果遇到问题，请参阅[第 4 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#TROUBLE)，其中包含有价值的故障排除信息。你还应该在安装前阅读最新的 `ERRATA.TXT` 副本，因为它会提醒你注意特定发行版在发布后报告的任何问题。

> **重要**
>
> 尽管 FreeBSD 会尽力防止意外丢失数据，但如果你操作失误，这次安装仍然完全可能**抹掉你的整个磁盘**。除非你先充分备份了所有重要数据，否则请不要进入最后的 FreeBSD 安装菜单。

### 1.2 硬件要求

i386 上的 FreeBSD 需要 486 或更好的处理器才能安装和运行（不过使用定制内核时 FreeBSD 也可以在 386 处理器上运行），并且至少需要 24 MB 内存。最小化安装至少需要 150MB 的空闲硬盘空间。缩减现有 DOS 分区以安装 FreeBSD 的方法见下文。

如果你不熟悉如何为 FreeBSD 配置硬件，请务必阅读 `HARDWARE.TXT` 文件；其中包含有关 FreeBSD 支持哪些硬件的重要信息。

### 1.3 软盘镜像说明

根据你选择安装 FreeBSD 的方式，你可能需要制作一组软盘（通常三张）来开始安装过程。本节简要说明如何从 CDROM 安装或通过互联网制作这些软盘。请注意，常见的从 CDROM 在支持可引导 CDROM 的机器上安装 FreeBSD 的情形，不需要本节所述的步骤，可以跳过。

对于大多数 CDROM 或网络安装，你只需从 `floppies/` 目录把 `boot.flp` 和 `kernX.flp` 镜像（用于 1.44MB 软盘）复制到实际软盘上。

通过网络获取这些镜像很容易。只需从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/)、《手册》的 [FTP 站点](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)一节列出的众多镜像之一，或 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.freebsd.org/) 网页获取 `release/floppies/boot.flp` 以及所有 `release/floppies/kernX.flp` 文件。

准备几张空白、刚格式化过的软盘，用镜像方式把 `boot.flp` 复制到其中一张，把 `kernX.flp` 文件复制到其余软盘。这些镜像**不是** DOS 文件。你不能像普通文件那样简单地复制到 DOS 或 UFS 软盘，而需要在 DOS 下用 `fdimage.exe`（见 CDROM 或 FreeBSD FTP 镜像上的 `tools` 目录），或在 UNIX 下用 [dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 命令，把它们以“镜像”方式复制到软盘。

例如，在 DOS 下制作内核软盘镜像，可以这样做：

```sh
C> fdimage boot.flp a:
```

这里假设你已把 `fdimage.exe` 和 `boot.flp` 复制到某个目录中。当然，对 `kernX.flp` 文件也应照做。

如果你在 UNIX 机器上制作引导软盘，可能会发现：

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

都可以正常工作，具体取决于你的硬件和操作系统环境（不同版本的 UNIX 对软盘驱动器有不同的命名）。

如果你没有 CDROM（或你的计算机不支持从 CDROM 引导），而想简单地通过 PPP、SLIP 或专线连接从网络安装，则应按[第 1.3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FLOPPIES)中的说明，用 `floppies/boot.flp` 和 `floppies/kernX.flp` 文件制作一套 FreeBSD 引导软盘来开始安装。用 `boot.flp` 软盘重启计算机；按提示插入其他软盘。然后请转到[第 1.5.5 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FTPNFS)获取通过 FTP 或 NFS 安装的更多提示。

### 1.4 从 CDROM 或互联网安装 FreeBSD

最简单的安装方式是使用 CDROM。如果你有受支持的 CDROM 驱动器和 FreeBSD 安装光盘，有两种方式从它开始安装：

- 如果你的系统支持可引导 CDROM 介质所遵循的“CDBOOT”标准，并且已启用从 CD 引导，只需将 FreeBSD 安装光盘放入 CDROM 驱动器并引导系统即可开始安装。
- 使用每个 FreeBSD 发行版中 `floppies/` 目录下的镜像制作一套 FreeBSD 引导软盘。有关在不同操作系统下制作可引导软盘的更多信息，请阅读[第 1.3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FLOPPIES)。然后只需从第一张软盘引导，很快你就会进入 FreeBSD 安装程序。

### 1.5 各种安装类型的详细说明

无论你以何种方式进入初始安装界面，接下来都应该能够按照菜单提示继续操作。如果你以前从未使用过 FreeBSD 安装程序，也建议你阅读“文档”子菜单中的一些文档，以及第一个菜单中的一般“用法”说明。

> **注意**
>
> 如果卡在某个界面，请按 `F1` 键获取与该部分相关的联机文档。

如果你以前从未安装过 FreeBSD（即使安装过也一样），“标准”（Standard）安装模式是最受推荐的，因为它确保你会依次访问所有重要的清单项目。如果你对 FreeBSD 安装过程已经相当熟悉，并且**确切**知道自己想做什么，可以使用“快速”（Express）或“自定义”（Custom）安装选项。如果你要升级现有系统，请使用“升级”（Upgrade）选项。

FreeBSD 安装程序支持直接使用软盘、DOS、磁带、CDROM、FTP、NFS 和 UFS 分区作为安装介质；下面列出了从各类介质安装的更多提示。

#### 1.5.1 从网络 CDROM 安装

如果你只是想从本地 CDROM 驱动器安装，请参阅[第 1.4 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#START-INSTALLATION)。如果你的系统没有 CDROM 驱动器，而想使用另一台与你网络连通的机器上的 FreeBSD 发行光盘，也有几种做法：

- 如果你能直接从某台 FreeBSD 机器的 CDROM 驱动器 FTP 安装 FreeBSD，那就很简单：确保 FTP 服务器正在运行，然后（使用 [vipw(8)](https://man.freebsd.org/cgi/man.cgi?query=vipw&sektion=8&format=html) 命令）只需在口令文件中加入以下行：

  ```sh
  ftp:*:99:99::0:0:FTP:/cdrom:/sbin/nologin
  ```

  在运行安装程序的机器上，进入“选项”菜单，将 Release Name 设为 `any`。然后在 ftp 站点菜单中选择“URL”，选择介质类型 `FTP`，并输入 `ftp://machine`（其中 *machine* 为那台机器的名称）。

  > **警告**
  >
  > 这可能允许本地网络（或互联网）上的任何人以“匿名 FTP”方式连接这台机器，而这也许并非你所希望的。

- 如果你更愿意直接用 NFS 将 CDROM 导出给要安装的机器，你需要先在（装有 CDROM 的机器上）`/etc/exports` 文件中加入一条记录。下面的示例允许机器 `ziggy.foo.com` 在安装期间直接通过 NFS 挂载该 CDROM：

  ```sh
  /cdrom          -ro             ziggy.foo.com
  ```

  当然，装有 CDROM 的机器还必须配置为 NFS 服务器；如果你不确定如何配置，那么除非你愿意阅读 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 并正确配置，否则 NFS 安装可能不是你的最佳选择。假设这一步进展顺利，在安装目标机器时，你可以为 NFS 安装输入 `cdrom-host:/cdrom` 作为路径，例如 `wiggy:/cdrom`。

#### 1.5.2 从软盘安装

如果你必须从软盘安装（可能是因为硬件不受支持，也可能只是喜欢折腾），首先需要准备一些软盘。

首先，按[第 1.3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FLOPPIES)所述制作引导软盘。

其次，仔细阅读[第 2 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#LAYOUT)，特别留意“发行版格式”一节，因为它说明了需要放到软盘上哪些文件，以及可以安全跳过哪些文件。

接下来，你至少需要足够多的 1.44MB 软盘来容纳 `bin`（二进制发行版）目录中的所有文件。如果你是在 DOS 下准备这些软盘，则**必须**使用 MS-DOS 的 `FORMAT` 命令格式化。如果你使用 Windows，请使用 Windows 文件管理器的格式化命令。

> **重要**
>
> 软盘常常是“出厂已格式化”的。这虽然方便，但过去用户报告的许多问题正是由格式不正确的介质造成的。为保险起见，请自己重新格式化一遍。

如果你是在另一台 FreeBSD 机器上制作软盘，格式化仍然是个好主意，尽管你不必在每张软盘上放一个 DOS 文件系统。你可以使用 [disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令在软盘上创建 UFS 文件系统，如下面的命令序列所示：

```sh
# fdformat -f 1440 fd0
# disklabel -w fd0 floppy3
# newfs -i 65536 /dev/fd0
```

把软盘格式化为 DOS 或 UFS 之后，你需要把文件复制上去。发行版文件经过切分，一张软盘正好容纳一个文件。每个发行版应放在软盘上各自的子目录中，例如：`a:\bin\bin.inf`、`a:\bin\bin.aa`、`a:\bin\bin.ab`……

> **重要**
>
> `bin.inf` 文件也必须放在 `bin` 集合的第一张软盘上，因为安装程序要读取它，以确定在获取和拼接发行版时需要查找多少个分片。把发行版放到软盘上时，`distname.inf` 文件**必须**位于每个发行版集合的第一张软盘上。

进入安装程序的介质选择界面后，选择“Floppy”，其余步骤会有提示。

#### 1.5.3 从 DOS 分区安装

要准备从 MS-DOS 分区安装，你只需把发行版文件复制到主 DOS 分区（`C:`）上名为 `FREEBSD` 的目录中。例如，使用从 CDROM 复制来的文件在 DOS 下进行最小化的 FreeBSD 安装，可以这样做：

```sh
C:\> MD C:\FREEBSD
C:\> XCOPY /S E:\BASE C:\FREEBSD\BASE
```

这里假设你的光盘挂载在 `E:`。

对于你希望从 DOS 安装（并且有足够空闲空间）的所有发行版，把它们分别安装到 `C:\FREEBSD` 下的一个目录中——`BIN` 发行版只是最低要求。

复制好这些目录后，照常从软盘启动安装程序，到了选择介质类型时选择“DOS”即可。

#### 1.5.4 从 QIC/SCSI 磁带安装

从磁带安装时，安装程序期望文件以 tar 格式直接写入磁带，因此在获取你所需发行版的所有文件后，只需使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 将它们写入磁带，命令大致如下：

```sh
# cd /where/you/have/your/dists
# tar cvf /dev/sa0 dist1 .. dist2
```

安装时，还应确保为某个临时目录（你可以选择）留出足够空间，以容纳所创建磁带的**全部**内容。由于磁带不支持随机访问，这种安装方式需要相当多的临时存储空间。你应预计所需的临时空间与你写入磁带的数据量相当。

> **注意**
>
> 进行安装时，磁带必须**在**从引导软盘引导**之前**就放入驱动器。否则安装程序的“探测”可能找不到它。

现在，按[第 1.3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FLOPPIES)所述制作引导软盘，然后继续安装。

#### 1.5.5 通过 FTP 或 NFS 从网络安装

按第一节所述制作好引导软盘后，你可以通过三种连接方式之一从网络加载其余安装内容：串口、并口或以太网。

##### 1.5.5.1 串口

SLIP 支持相当原始，主要限于硬连线链路，例如两台计算机之间的串行电缆。链路必须是硬连线的，因为 SLIP 安装目前不提供拨号功能。如果你需要用调制解调器拨出，或先与链路对话再连接，则应改用 PPP 工具。

如果你使用 PPP，请确保手边有互联网服务提供商的 IP 地址和 DNS 信息，因为在安装过程的早期就会用到。你可能还需要知道自己的 IP 地址，不过 PPP 支持动态地址协商，如果 ISP 支持，可以直接从 ISP 获取该信息。

你还需要知道如何使用各种“AT 命令”以通过你的调制解调器拨出，因为 PPP 拨号器只提供一个非常简单的终端模拟器。

##### 1.5.5.2 并口

如果有到另一台 FreeBSD 或 Linux 机器的硬连线连接，你也可以考虑通过“laplink”式并口电缆安装。并口的数据速率比串口通常能达到的高得多（可达 50k/秒），因此安装更快。以这种方式使用点对点并口电缆时，通常不需要使用“真实”的 IP 地址，一般只需在链路两端使用 RFC 1918 风格的地址（如 `10.0.0.1`、`10.0.0.2` 等）。

> **重要**
>
> 如果你使用 Linux 机器而不是 FreeBSD 机器作为 PLIP 对端，你还必须在 TCP/IP 设置界面的“ifconfig 额外选项”字段中指定 `link0`，以兼容 Linux 略有不同的 PLIP 协议。

##### 1.5.5.3 以太网

FreeBSD 支持大多数常见的以太网卡；受支持网卡的表格包含在 FreeBSD 硬件说明中（见引导软盘“文档”菜单中或 CDROM 根目录下的 `HARDWARE.TXT`）。如果你使用的是受支持的 PCMCIA 以太网卡，请务必在笔记本电脑开机**之前**插入。遗憾的是，FreeBSD 目前不支持在安装期间“热插拔”PCMCIA 卡。

你还需要知道自己在网络中的 IP 地址、子网的 `netmask` 值以及机器名。系统管理员可以告诉你哪些值适合你的特定网络设置。如果你打算用名称而不是 IP 地址引用其他主机，还需要一个名称服务器，可能还需要网关地址（如果你使用 PPP，就是提供商的 IP 地址）来与它通信。如果你想通过 HTTP 代理以 FTP 方式安装（见下文），还需要代理的地址。

如果你不知道这些问题的答案，那么在尝试此类安装**之前**，你真的应该先咨询系统管理员。在正在运行的网络上随便选择一个 IP 地址或子网掩码几乎注定失败，而且很可能招来管理员的一顿说教。

一旦某种网络连接正常工作，安装就可以通过 NFS 或 FTP 继续进行。

##### 1.5.5.4 NFS 安装提示

NFS 安装相当直接：只需把你想要的 FreeBSD 发行版文件复制到某台服务器上，然后在 NFS 介质选择中指向它。

如果该服务器只支持“特权端口”访问（这通常是 Sun 和 Linux 工作站的默认设置），你可能需要先在“选项”菜单中设置此项，安装才能继续。

如果你有一块质量不佳、传输速率很慢的以太网卡，也可以切换相应的“选项”标志。

为使 NFS 安装正常工作，服务器还必须支持“子目录挂载”，例如，如果你的 FreeBSD 发行版目录位于 `wiggy:/usr/archive/stuff/FreeBSD`，那么 `wiggy` 必须允许直接挂载 `/usr/archive/stuff/FreeBSD`，而不仅仅是 `/usr` 或 `/usr/archive/stuff`。

在 FreeBSD 的 `/etc/exports` 文件中，这由 `-alldirs` 选项控制。其他 NFS 服务器可能有不同的约定。如果你从服务器收到 `Permission Denied` 消息，很可能是因为没有正确启用此项。

##### 1.5.5.5 FTP 安装提示

FTP 安装可以从任何包含较新 FreeBSD 版本的镜像站点进行。安装期间，FTP 站点菜单中提供了适合世界上几乎所有地点的完整选项菜单。

如果你要从该菜单未列出的其他 FTP 站点安装，或者在正确配置名称服务器时遇到困难，也可以在该菜单中选择“URL”来自行指定 URL。URL 可以包含主机名或 IP 地址，因此在没有名称服务器的情况下，类似下面的内容也可以使用：

```sh
ftp://216.66.64.162/pub/FreeBSD/releases/i386/4.2-RELEASE
```

你可以使用三种 FTP 安装模式：

- FTP：此方法使用标准的“主动”传输模式，由服务器发起与客户端的连接。这种方式无法穿过大多数防火墙，但通常最适合不支持被动模式的旧 FTP 服务器。如果你的连接在被动模式下挂起，可以试试这个。
- FTP 被动模式：此模式设置 FTP 的“被动”模式，阻止服务器向客户端发起连接。对于需要通过不允许随机端口入站连接的防火墙的用户，这是最佳选择。
- 通过 HTTP 代理进行 FTP：此选项指示 FreeBSD 使用 HTTP 连接代理来执行所有 FTP 操作。代理会转换请求并将其发送给 FTP 服务器。这使用户能够穿过完全不允许 FTP、但提供 HTTP 代理的防火墙。除了 FTP 服务器之外，你还必须指定代理的主机名。

  在极少数情况下，如果你的 FTP 代理不经过 HTTP，可以将 URL 指定为类似：

  ```sh
  ftp://foo.bar.com:port/pub/FreeBSD
  ```

  在上面的 URL 中，*port* 是代理 FTP 服务器的端口号。

#### 1.5.6 串口控制台用户提示

如果你想仅使用串口在机器上安装 FreeBSD（例如你没有 VGA 卡或不想使用它），请按以下步骤操作：

1. 将某种 ANSI（vt100）兼容终端或终端模拟程序连接到正在安装 FreeBSD 的 PC 的 `COM1` 端口。
2. 拔下键盘（是的，没错！），然后在拔下键盘的状态下，根据你拥有的安装介质类型，尝试从软盘或安装光盘引导。
3. 如果串口控制台上没有任何输出，请重新插上键盘。如果你是从 CDROM 引导，在听到蜂鸣声后立即转到[第 5 步](https://www.freebsd.org/releases/5.5R/installation-i386.html#HITSPACE)。
4. 如果从软盘引导，当磁盘访问停止时，插入第一张 `kernX.flp` 磁盘并按 `Enter`。当该磁盘访问结束后，插入下一张 `kernX.flp` 磁盘并按 `Enter`，重复此操作直至所有 `kernX.flp` 磁盘都已插入。磁盘活动结束后，重新插入 `boot.flp` 软盘并按 `Enter`。
5. 听到蜂鸣声后，输入数字 `6`，然后输入

   ```sh
   boot -h
   ```

   此时你一定能在串口上看到所有内容。如果仍然不行，请检查串口线缆以及终端模拟程序或实际终端设备的设置。应设置为 9600 波特率、8 位、无奇偶校验。

### 1.6 i386 架构用户问答

**1.6.1** 救命！我没有空间！需要先删除所有内容吗？

如果你的机器已在运行 DOS，且几乎没有或完全没有可供 FreeBSD 安装的空闲空间，也不是没有希望！你可能会发现 FreeBSD CDROM 的 `tools/` 子目录或各 FreeBSD FTP 站点上提供的 **FIPS** 工具相当有用。

**FIPS** 允许你将现有的 DOS 分区一分为二，保留原分区，并让你安装到第二个空闲分片。首先使用 DOS 6.xx 的 `DEFRAG` 工具或 **Norton Disk Tools** 对 DOS 分区进行“碎片整理”，然后运行 FIPS。它会提示你输入所需的其他信息。之后，你可以重启并在新分区上安装 FreeBSD。另请注意，FIPS 会把第二个分区创建为第一个分区的“克隆”，因此你会看到原先的一个 DOS 主分区变成了两个。不要惊慌！你只需删除多余的 DOS 主分区即可（请通过查看大小确认删对了）。

**FIPS** 目前不支持 NTFS 风格的分区。要拆分此类分区，你需要 **Partition Magic** 之类的商业软件。抱歉，如果你的 Windows 分区占满了整个磁盘而又不想从头重装，就只能如此。

**FIPS** 不能在 DOS 扩展分区上工作。支持 Windows 95/98/ME 的 FAT32 主分区。

**1.6.2** 我可以在 FreeBSD 中使用压缩的 DOS 文件系统吗？

不可以。如果你使用 **Stacker**(tm) 或 **DoubleSpace**(tm) 之类的工具，FreeBSD 只能使用文件系统中未压缩的部分。文件系统的其余部分会显示为一个巨大的文件（即 stacked/dblspaced 文件！）。**不要删除那个文件**，否则你很可能会追悔莫及！

如果你希望 DOS 与 FreeBSD 之间能够通信，最好再创建一个未压缩的 DOS 扩展分区供其使用。

**1.6.3** 我可以挂载 DOS 扩展分区吗？

可以。DOS 扩展分区在 FreeBSD 中映射在其他“slice”之后，例如你的 `D:` 盘可能是 `/dev/da0s5`，`E:` 盘是 `/dev/da0s6`，依此类推。当然，此示例假设你的扩展分区位于 SCSI 磁盘 0 上。对于 IDE 磁盘，请将 `da` 相应替换为 `ad`。除此之外，挂载扩展分区与挂载任何其他 DOS 驱动器完全相同，例如：

```sh
# mount -t msdos /dev/da0s5 /dos_d
```

**1.6.4** 我可以在 FreeBSD 下运行 DOS 二进制程序吗？

在许多情况下，BSDI 的 [doscmd(1)](https://man.freebsd.org/cgi/man.cgi?query=doscmd&sektion=1&format=html) 工具的持续开发工作就足够了，尽管它仍有一些粗糙之处。`emulators/doscmd` Port/软件包可在 FreeBSD Ports 集合中找到。如果你有兴趣参与这项工作，请发送邮件至 [FreeBSD-emulation 邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-emulation) 并表示你愿意加入这一持续的努力！

FreeBSD Ports 集合中的 `emulators/pcemu` Port/软件包模拟 8088 以及足以运行 DOS 文本模式应用的 BIOS 服务。它需要 X Window 系统（XFree86）才能运行。

**1.6.5** 我可以在 FreeBSD 下运行 Microsoft® Windows® 应用程序吗？

FreeBSD Ports 集合中有几个 Port/软件包可以支持许多 Windows 应用。`emulators/wine` Port/软件包在 FreeBSD 之上提供兼容层，使许多 Windows 应用可以在 X Window（XFree86）中运行。

**1.6.6** 我可以在 FreeBSD 下运行其他操作系统吗？

同样，FreeBSD Ports 集合中有几个 Port/软件包可以模拟“虚拟机”，让其他操作系统运行在 FreeBSD 之上。`emulators/bochs` Port/软件包可以让 Microsoft Windows、Linux 甚至其他 FreeBSD 副本在 FreeBSD 桌面的窗口中运行。`emulators/vmware2` 和 `emulators/vmware3` Port/软件包则让商业 VMware 虚拟机软件能够在 FreeBSD 上运行。

## 2 发行版格式

典型的 FreeBSD 发行版目录大致如下（具体细节可能因版本、架构等因素而异）：

```sh
ERRATA.HTM      README.TXT      compat1x        dict            kernel
ERRATA.TXT      RELNOTES.HTM    compat20        doc             manpages
HARDWARE.HTM    RELNOTES.TXT    compat21        docbook.css     packages
HARDWARE.TXT    base            compat22        filename.txt    ports
INSTALL.HTM     boot            compat3x        floppies        proflibs
INSTALL.TXT     catpages        compat4x        games           src
README.HTM      cdrom.inf       crypto          info            tools
```

这些文件同样包含在多盘安装集的第一张 CDROM 中，只是在光盘上的布局略有不同。在大多数架构上，安装光盘除了发行版文件外，还包含一个“live 文件系统”。live 文件系统在修复或排查现有 FreeBSD 安装的问题时很有用（用法见[第 4 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#TROUBLE)）。

对于无法从 CDROM 介质引导（但能通过其他方式读取 CDROM）的用户，`floppies` 目录特别有用。从 `floppies` 目录生成一套 1.44MB 引导软盘很容易（操作方法见[第 1.3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FLOPPIES)），并可用它们从 CDROM、FTP 或 NFS 开始安装。安装期间所需的其余数据将根据你的选择自动获取。如果你以前从未安装过 FreeBSD，可能还想完整阅读本文档（安装说明）文件。

如果你打算进行其他类型的安装，或者只是好奇发行版是如何组织的，下面更详细地描述了其中一些项目：

1. `*.TXT` 和 `*.HTM` 文件包含文档（例如本文档同时包含在 `INSTALL.TXT` 和 `INSTALL.HTM` 中），应在开始安装前阅读。`*.TXT` 文件是纯文本，而 `*.HTM` 文件是几乎任何 Web 浏览器都能读取的 HTML 文件。某些发行版还可能包含其他格式的文档，如 PDF 或 PostScript。
2. `docbook.css` 是级联样式表（CSS）文件，供某些 Web 浏览器格式化 HTML 文档时使用。
3. `base`、`catpages`、`crypto`、`dict`、`doc`、`games`、`info`、`manpages`、`proflibs` 和 `src` 目录包含 FreeBSD 本身的主要发行版组件，为了便于打包到软盘上（如有必要），它们被切分成较小的文件。
4. `compat1x`、`compat20`、`compat21`、`compat22`、`compat3x` 和 `compat4x` 目录包含与旧版本兼容的发行版，以单个 gzip 压缩的 tar 文件分发——它们可以在发行时安装，也可以稍后运行其 `install.sh` 脚本安装。
5. `floppies/` 子目录包含软盘安装镜像；使用它们的更多信息见[第 1.3 节](https://www.freebsd.org/releases/5.5R/installation-i386.html#FLOPPIES)。
6. `packages` 和 `ports` 目录包含 FreeBSD 的软件包集合和 Ports 集合。可以通过运行以下命令从 packages 目录安装软件包：

   ```sh
   # /stand/sysinstall configPackages
   ```

   也可以将 `packages`/ 中的各个文件名传给 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令来安装软件包。

   Ports 集合可以像任何其他发行版一样安装，解压后约需 190MB 空间。有关 Ports 集合的更多信息，可以从 [http://www.FreeBSD.org/ports/](http://www.freebsd.org/ports/) 获取，如果你安装了 `doc` 发行版，也可以在本地的 `/usr/share/doc/handbook` 中获取。
7. 最后，`tools` 目录包含各种 DOS 工具，用于探测磁盘几何参数、安装引导管理器等。它完全是可选的，仅为方便用户而提供。

典型的发行版目录（例如 `info` 发行版）内部如下所示：

```sh
CHECKSUM.MD5    info.ab         info.ad         info.inf        install.sh
info.aa         info.ac         info.ae         info.mtree
```

`CHECKSUM.MD5` 文件包含每个文件的 MD5 签名，用于怀疑数据损坏时参考，仅供参考。实际安装过程不会使用它，也不需随其他发行版文件一起复制。`info.a*` 文件是切分后的 gzip 压缩 tar 文件，其内容可以通过以下命令查看：

```sh
# cat info.a* | tar tvzf -
```

安装期间，安装过程会自动拼接并解压它们。

`info.inf` 文件也是必需的，因为安装程序要读取它，以确定在获取和拼接发行版时需要查找多少个分片。把发行版放到软盘上时，`.inf` 文件**必须**位于每个发行版集合的第一张软盘上！

`info.mtree` 文件是另一个非必需文件，仅供用户参考。它包含**解包后**发行版文件的 MD5 签名，稍后可与 [mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 程序配合，对照文件可能发生的任何改动来验证安装权限和校验和。与 `base` 发行版配合使用时，这是检测系统是否遭受特洛伊木马攻击的绝佳方法。

最后，`install.sh` 文件供那些希望在安装完成后再安装发行版的用户使用。例如，要在系统安装完成后从 CDROM 安装 info 发行版，可以这样做：

```sh
# cd /cdrom/info
# sh install.sh
```

## 3 升级 FreeBSD

本节说明从旧版 FreeBSD 进行二进制升级的步骤。

> **警告**
>
> 尽管 FreeBSD 升级过程会尽力防止意外丢失数据，但这次安装仍然完全可能**抹掉你的整个磁盘**！除非你已经充分备份了所有重要数据文件，否则请不要接受最后的确认请求。

> **重要**
>
> 本说明假设你使用的是与要升级到的 FreeBSD 版本配套的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)。使用版本不匹配的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 几乎必然出问题，并且曾导致系统无法使用。这方面最常见的错误，是使用现有安装中的旧版 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 来升级到较新的 FreeBSD 版本。**不**建议这样做。

> **警告**
>
> 目前不支持从 FreeBSD 4-STABLE 二进制升级到 FreeBSD 5.5-RELEASE。FreeBSD 4-STABLE 中存在一些文件，它们可能造成干扰，但二进制升级不会将其删除。一个显著例子是旧的 `/usr/include/g++` 目录会导致 C++ 程序编译错误（甚至完全无法编译）。
>
> 这些升级说明供从较新的 FreeBSD 5.5-STABLE 快照升级的用户使用。

### 3.1 简介

升级过程会用新 FreeBSD 发行版对应的内容替换用户选择的发行版。它会保留标准系统配置数据，以及用户数据、已安装的软件包和其他软件。

我们建议打算升级的管理员在开始之前完整阅读本节。否则可能导致升级失败或数据丢失。

#### 3.1.1 升级概述

发行版的升级是通过在新版本组件之上解压旧版本的方式进行的。属于旧发行版的文件不会被删除。

系统配置通过保留并恢复以下文件的旧版本来保存：

`Xaccel.ini`、`XF86Config`、`adduser.conf`、`aliases`、`aliases.db`、`amd.map`、`crontab`、`csh.cshrc`、`csh.login`、`csh.logout`、`cvsupfile`、`dhclient.conf`、`disktab`、`dm.conf`、`dumpdates`、`exports`、`fbtab`、`fstab`、`ftpusers`、`gettytab`、`gnats`、`group`、`hosts`、`hosts.allow`、`hosts.equiv`、`hosts.lpd`、`inetd.conf`、`localtime`、`login.access`、`login.conf`、`mail`、`mail.rc`、`make.conf`、`manpath.config`、`master.passwd`、`motd`、`namedb`、`networks`、`newsyslog.conf`、`nsmb.conf`、`nsswitch.conf`、`pam.conf`、`passwd`、`periodic`、`ppp`、`printcap`、`profile`、`pwd.db`、`rc.conf`、`rc.conf.local`、`rc.firewall`、`rc.local`、`remote`、`resolv.conf`、`rmt`、`sendmail.cf`、`sendmail.cw`、`services`、`shells`、`skeykeys`、`spwd.db`、`ssh`、`syslog.conf`、`ttys`、`uucp`

这些文件的新版本对应内容会被移到 `/etc/upgrade/` 中。系统管理员可以浏览这些新版本并按需合并。请注意，其中许多文件相互依赖，最好的合并方法是把当前文件中的所有站点特定数据复制到新文件中。

在升级过程中，管理员会被要求指定一个位置，用于保存 `/etc/` 中的所有文件。如果其他文件曾做过本地修改，之后可以从该位置找回。

### 3.2 步骤

本节详细介绍升级过程，特别关注与常规安装有实质差异的项目。

#### 3.2.1 备份

升级前应备份用户数据和系统配置。尽管升级过程会尽力避免意外失误，但仍有可能部分或完全破坏数据和配置信息。

#### 3.2.2 挂载文件系统

进入磁盘标签编辑器时，会列出所选磁盘的文件系统设备。在开始升级之前，管理员应记下设备名及对应的挂载点，并在此处输入这些挂载点。**不要**为任何文件系统设置“newfs 标志”，否则会导致数据丢失。

#### 3.2.3 选择发行版

选择发行版时，没有必须选择哪些的限制。一般原则是，升级时应选择 `base` 发行版；如果已经安装了手册页，则还应选择 `man` 发行版。如果管理员希望增加额外功能，也可以选择原先未安装的其他发行版。

#### 3.2.4 安装之后

安装过程完成后，管理员会被要求检查新的配置文件。此时应进行核对，确保系统配置有效。特别要检查 `/etc/rc.conf` 和 `/etc/fstab` 文件。

### 3.3 从源代码升级

如果你希望采用更灵活、更精细的升级方式，可以参阅《FreeBSD 手册》中的[前沿（The Cutting Edge）](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html)一章。该过程涉及从源代码重新构建整个 FreeBSD。它需要可靠的网络连接、额外的磁盘空间和时间，但对网络和其他更复杂的安装有其优势。这大致与跟踪 -STABLE 或 -CURRENT 开发分支所用的过程相同。

`/usr/src/UPDATING` 包含有关从源代码更新 FreeBSD 系统的重要信息。它列出了因 FreeBSD 变更而产生、可能影响升级的各种问题。

## 4 疑难解答

### 4.1 修复现有的 FreeBSD 安装

FreeBSD 的 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装程序主菜单中提供“fixit”选项。它提供一个包含 FreeBSD 基本系统中常用程序的 shell；该环境对于修复或排查现有 FreeBSD 安装的问题很有用。要使用 fixit 模式，你还需要以制作引导软盘相同方式生成的 `fixit.flp` 软盘，或“live 文件系统”CDROM。在多盘 FreeBSD 发行版中，live 文件系统镜像通常位于安装盘上。请注意，使用 fixit 选项需要一定的 UNIX 系统管理经验。

通常有两种进入 fixit 模式的方式。能够从 FreeBSD 安装光盘引导的用户，应直接引导，然后在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中选择“fixit”项，接着在 fixit 菜单中选择“CDROM/DVD”选项。

无法从 CDROM 引导、但能从软盘引导的用户则需要多几个步骤。除了安装所需的 `boot.flp` 和 `kernX.flp` 磁盘外，还要以制作其他软盘的相同方式制作 `fixit.flp` 软盘。按照从软盘引导安装程序的说明操作，直至到达 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单。此时选择主菜单中的“fixit”项，然后在 fixit 菜单中选择“Floppy”选项，并在提示时插入 `fixit.flp` 软盘。

CDROM 和软盘的 fixit 环境相似但不完全相同。两者都提供一个 shell，其中包含多种可用于检查、修复和查看文件系统及其内容的命令。CDROM 版 fixit 通过 live 文件系统提供 FreeBSD 基本系统中的所有命令和程序。相比之下，由于空间限制，软盘版 fixit 环境只能提供一部分命令。

在软盘版 fixit 中，一些独立工具位于 `/stand` 或 `/mnt2/stand`。在 CDROM 版 fixit 中，同样的程序位于 `/stand` 或 `/mnt2/rescue`（以及 live 文件系统中的其余程序，它们位于 `/mnt` 下）。

### 4.2 i386 架构用户的常见安装问题

**4.2.1** 我的系统在引导时探测硬件时挂起，或者安装时行为异常，或者软盘驱动器没有被探测到。

FreeBSD 5.0 及以上版本在 i386、amd64 和 ia64 平台上，如果引导时检测到系统 ACPI 服务，会大量使用它来辅助系统配置。遗憾的是，ACPI 驱动以及系统主板和 BIOS 中仍然存在一些错误。可以通过在第三阶段引导加载程序中设置 `hint.acpi.0.disabled` 提示来禁用 ACPI：

```sh
set hint.acpi.0.disabled="1"
```

每次系统引导时该设置都会重置，因此需要把 `hint.acpi.0.disabled="1"` 添加到 `/boot/loader.conf` 文件中。有关引导加载程序的更多信息可在《FreeBSD 手册》中找到。

**4.2.3** 我的传统 ISA 设备在以前版本的 FreeBSD 中能被识别，现在却不行了。怎么回事？

某些设备驱动（如 matcd）因缺乏维护或其他原因已被移除。其他驱动仍然存在，但由于其侵入性的硬件探测例程而被禁用。以下 ISA 设备驱动属于这一类，可以在第三阶段引导加载程序中重新启用：aha、ahv、aic、bt、ed、cs、sn、ie、fe、le 和 lnc。为此，请在 10 秒倒计时期间停止加载程序，并在提示符下输入：

```sh
unset hint.foo.0.disabled
```

其中 foo 是要重新启用的驱动名称。

也可以通过编辑 `/boot/device.hints` 文件并删除相应的“disabled”条目来永久设置。

**4.2.6** [mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html) 驱动总是认为它发现了一个设备，导致我的 Intel EtherExpress 卡无法工作。

使用 UserConfig 工具（见 `HARDWARE.TXT`），禁用对 `mcd0` 和 `mcd1` 设备的探测。一般来说，你应只在内核中启用将要使用的设备。

**4.2.8** 我在 IBM ThinkPad (tm) 笔记本电脑上引导安装软盘，键盘全乱了。

较旧的 IBM 笔记本电脑使用非标准键盘控制器，因此你必须让键盘驱动（`atkbd0`）进入一种在 ThinkPad 上可用的特殊模式。在 UserConfig 中把 `atkbd0` 的“Flags”改为 `0x4`，应该就能正常工作。（在“输入”菜单中查找“键盘”。）

**4.2.9** 我的系统找不到 Intel EtherExpress 16 卡。

你必须使用 Intel 提供的 `softset.exe` 程序，将 Intel EtherExpress 16 卡设置为在地址 `0xD0000` 处内存映射，并把映射内存量设为 32K。

**4.2.10** 在 EISA HP Netserver 上安装时，我的板载 AIC-7xxx SCSI 控制器未被检测到。

这是一个已知问题，希望将来能修复。为了至少能安装系统，请使用 `-c` 选项引导进入 UserConfig，但不要使用漂亮的图形模式，而应使用老式的命令行（CLI）模式。在提示符下输入：

```sh
eisa 12
quit
```

（除了 `quit`，你也可以输入 `visual`，然后在图形模式下继续其余的配置过程。）虽然推荐编译定制内核，但 `dset` 现在也能理解并保存该值。

关于该问题的解释以及后续处理方法，请参阅 FAQ 第 5.3 节。请记住，如果你安装了 `doc` 发行版，可以在本地系统的 `/usr/share/doc/FAQ` 中找到 FAQ。

**4.2.11** 我有一台 Panasonic AL-N1 或 Rios Chandler Pentium 机器，现在系统在进入安装之前就挂起了。

由于某种原因，你的机器不喜欢新的 `i586_copyout` 和 `i586_copyin` 代码。要禁用它们，请引导安装软盘，在出现第一个菜单（是否进入内核 UserConfig 模式的选择）时，选择命令行界面（“专家模式”）版本，并在其中输入：

```sh
flags npx0 1
```

然后照常引导。该设置会保存到你的内核中，因此只需执行一次。

**4.2.13** 在 Compaq Aero 笔记本电脑上尝试从软盘安装时，我收到消息“No floppy devices found! Please check ...”。

Compaq 总是与其他系统有些不同：Aero 笔记本电脑不会在 CMOS RAM 中声明其软盘驱动器。因此软盘驱动会认为没有配置驱动器。请进入 UserConfig 屏幕，把 `fdc0` 设备的 Flags 值设为 `0x1`。这样就会向驱动假装存在第一个软盘驱动器（作为 1.44 MB 驱动器），而完全不询问 CMOS。

**4.2.14** 在 Dell Poweredge XE 上安装时，Dell 专有的 RAID 控制器 DSA（Dell SCSI Array）未被识别。

使用 EISA 配置工具把 DSA 配置为 AHA-1540 仿真模式。之后 FreeBSD 会把 DSA 识别为 Adaptec AHA-1540 SCSI 控制器，irq 为 11，端口为 340。在仿真模式下系统可以使用 DSA RAID 磁盘，但无法使用 DSA 特有的功能，例如查看 RAID 健康状况。

**4.2.15** 我有一块 IBM EtherJet PCI 卡，[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动能正确识别它，但卡上的指示灯不亮，也无法连接网络。

我们不明白为什么会这样，IBM 也不知道（我们问过他们）。这块卡其实是贴着 IBM 标签的标准 Intel EtherExpress Pro/100，这类卡通常工作正常。你可能只在某些 IBM Netfinity 服务器上看到这种症状。唯一的解决办法是换用其他以太网适配器。

**4.2.16** 在 IBM Netfinity 3500 上安装期间配置网络时，系统冻结。

Netfinity 3500 的板载以太网存在问题，我们目前无法确定原因。可能与系统的 SMP 特性配置不当有关。你必须安装另一块以太网适配器，并且避免在任何时候尝试配置板载适配器。

**4.2.17** 当我安装到由 Mylex PCI RAID 控制器管理的磁盘上时，系统无法引导（例如出现 `read error` 消息）。

Mylex 驱动中有一个错误，导致它忽略 BIOS 中的“8GB”几何模式设置。请改用 2GB 模式。

此文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
