# FreeBSD 2.0-RELEASE 安装指南

欢迎使用 FreeBSD 2.0，这是面向 Intel（或兼容）PC 的完整 4.4 BSD Lite 操作系统。

软盘上附有若干文档，还有几个在线帮助屏幕，能在你安装系统的过程中提供极大帮助。尽管如此，早期的用户测试表明，其中使用的一些术语对 UN*X 新手来说可能难以理解，因此我们准备了这份分步指南，讲解一次典型的安装过程。你也许会发现，把它打印出来，在安装过程中放在手边会很方便；或者至少仔细通读一遍，这样你遇到的一些提示和问题就不会完全出乎意料。

在做任何事之前，请先用 **floppies/** 目录中的两个镜像文件制作两张 1.44MB 软盘：boot.flp 和 cpio.flp。如果你是在 DOS 下阅读本文，一步就能完成；如果由于某种奇怪的原因不成功，则分 3 步：

1. 如果你是在输入 `go` 之后阅读此文件的，只需按 ESC 暂时退出，然后选择 `makeflp` 批处理文件来制作这两张软盘。这会调用 DOS 格式化程序格式化软盘，然后尝试把两个磁盘镜像写入其中。如果这样做不成功，请执行第 2 至 4 步：

2. 使用 DOS 的 `format` 命令格式化 2 张新软盘。许多问题都是因为人们使用陈旧、有缺陷的软盘而造成的，只要使用全新的（或至少可信的）介质，往往就能省去许多烦恼。

3. 插入第一张软盘并输入：

   ```sh
   tools\dos-tool\rawrite floppies\boot.flp a:
   ```

4. 插入第二张软盘并输入：

   ```sh
   tools\dos-tool\rawrite floppies\cpio.flp a:
   ```

现在你就可以从启动软盘引导并开始安装了。

安装从下面这个屏幕开始：

```sh
  +-------------------------- Welcome to FreeBSD! ---------------------------+
  | Use ALT-F2 and ALT-F1 to toggle between debugging                        |
  | information screen (ALT-F2) or this dialog screen (ALT-F1)               |
  |                                                                          |
  | Please select one of the following options:                              |
  | +----------------------------------------------------------------------+ |
  | | 1. README               READ THIS FIRST.                             | |
  | | 2. Release Notes        Read the 2.0 Release Notes (recommended).    | |
  | | 3. Troubleshooting      Read this in case of trouble.                | |
  | | 4. Partitions and MBRs  Verbose description of how these work.       | |
  | | 5. COPYRIGHT            Read FreeBSD Copyright Information.          | |
  | | 6. Install              Proceed with full installation.              | |
  | | 7. Fixit                Repair existing installation (`fixit' mode). | |
  | | 8. Quit                 Don't do anything, just reboot.              | |
  | +----------------------------------------------------------------------+ |
  +--------------------------------------------------------------------------+
  |                          <  OK  >      <Cancel>                          |
  +--------------------------------------------------------------------------+
```

你可以用上下箭头键在各选项之间移动高亮，当某一行高亮时按回车即可选中。你也可以直接输入想要的选项编号（1 - 7）再按回车。建议你至少阅读一下 README，发行说明也很有帮助。这看起来要读的东西很多，但如果你是 FreeBSD 新手，这些说明对理解这个系统极有价值，强烈推荐阅读。

阅读完文档后，选择 Install（5）进入下一个屏幕。

接下来是磁盘编辑器屏幕，看起来如下：

```sh
------------------------------------------------------------------------------
FreeBSD 2.0-RELEASE Installation -- Diskspace editor

Disks         Total   FreeBSD                    |You should now assign some
                                                 |space to root, swap, and
 0: sd0     2006 MB      0 MB                    |(optionally) /usr partitions
 1: sd1      496 MB      0 MB                    |Root (/) should be a minimum
                                                 |of 18MB with a 30MB /usr
Filesystems  Type        Size  Action Mountpoint |or 50MB without a /usr.
                                                 |Swap space should be a
                                                 |minimum of 12MB or RAM * 2
                                                 |Be sure to also (A)ssign a
                                                 |mount point to each one or
                                                 |it will NOT be enabled.
                                                 |
                                                 |We suggest that you invoke
                                                 |(F)disk, (W)rite the bootcode
                                                 |then (D)isklabel your disk.
                                                 |If installing on a drive
                                                 |other than 0, also read the
                                                 |TROUBLESHOOTING doc first
Commands available:
(H)elp  (T)utorial  (F)disk  (D)isklabel  (P)roceed  (Q)uit

Enter Command>

------------------------------------------------------------------------------
```

如你所见，这个系统有两块驱动器，sd0 和 sd1。在 IDE 系统上，它们会显示为“wd0”和“wd1”（如果是单驱动器系统，则只有 sd0 或 wd0）。可以看到，两者都还没有分配给 FreeBSD 任何空间（在 FreeBSD 一列下都显示 0MB），因此我们按照屏幕右侧的说明，输入 `f` 调用 (F)disk 编辑器：

```sh
Enter Command> F
```

现在我们被提示要 (F)disk 哪块驱动器，于是我们为第一块驱动器输入 0：

```sh
Enter number of disk to Fdisk> 0
```

这就把我们带到了 FDISK 编辑器屏幕，如下所示：

```sh
------------------------------------------------------------------------------
FreeBSD 2.0-RELEASE Installation -- Diskspace editor -- FDISK

Disk: sd0   Geometry:  2006 Cyl * 32 Hd * 64 Sect = 2006Mb = 4108600 Sect

1 Boot?="No"    Type="Primary" 'big' DOS (> 32MB)
  Phys=(c0/h1/s1..c299/h63/s32)   Sector=(32..614399)
  Size="300" MB, 299 Cylinders + 31 Tracks + 32 Sectors

2 Unused


3 Unused


4 Unused


Commands available:
(H)elp   (T)utorial   (D)elete   (E)dit   (R)eread   (W)rite MBR   (Q)uit
(U)se entire disk for FreeBSD   (G)eometry   Write MBR (B)ootcode
Enter Command>

------------------------------------------------------------------------------
```

可以看到，驱动器 0 上有一个 300MB 的 DOS 分区（在 FreeBSD 的行话里也叫“slice”，以区别于 FreeBSD 分区）（如果你看到的数字比这些小得多，不必担心——我这块盘可是有 2.1GB 呢！:-)）。假设我们还想把剩下的空间也分给 FreeBSD，为此我们要 (E)dit 一个现有的 slice。可以看到 2、3、4 都是未使用的，那就选第一个未使用的，即 2（如果我们想用 FreeBSD 替换某个已有操作系统的 slice，就选它的编号）。我们先输入 `E` 来编辑一个 slice 条目：

```sh
Enter Command> E
```

然后系统提示要编辑哪个 slice。我们输入 2：

```sh
Edit which Slice> 2
```

接着系统询问新 slice 的大小，默认值是磁盘上剩余的全部空间。假设我们不想把磁盘上的空间全部分配掉，而是想预留 400MB 给将来某个其他操作系统。剩余可用空间总量是 1706MB，这就是给我们选定的默认值，于是我们用退格删掉它，输入 1306：

```sh
Size of slice in MB> 1306
```

然后系统询问 slice 的类型。类型告诉 PC 这个 slice 是什么样的分区。例如，DOS 主分区是类型 6。FreeBSD slice 的类型是 0xa5（十六进制）。如果我们此时想为 Linux 或 OS/2 之类的其他操作系统预留空间，并且知道它们的 slice 类型（顺便说一下，Linux 是 0x82，OS/2 是 0x0A），也可以在这个编辑器里完成；但现在我们只关心 FreeBSD，所以接受默认值。

```sh
Type of slice (0xa5="FreeBSD")> 0xa5
```

下一个提示问我们是否要让这个 slice 默认可引导，我们正想如此，于是接受默认值：

```sh
Bootflag (0x80 for YES)> 0x80
```

此时我们回到主屏幕，它现在显示了 slice 2 的新条目：

```sh
------------------------------------------------------------------------------
FreeBSD 2.0-RELEASE Installation -- Diskspace editor -- FDISK

Disk: sd0   Geometry:  2006 Cyl * 32 Hd * 64 Sect = 2006Mb = 4108600 Sect

1 Boot?="No"    Type="Primary" 'big' DOS (> 32MB)
  Phys=(c0/h1/s1..c299/h63/s32)   Sector=(32..614399)
  Size="300" MB, 299 Cylinders + 31 Tracks + 32 Sectors

2 Boot?="Yes"   Type="FreeBSD"/NetBSD/386BSD
  Phys=(c300/h0/s1..c1023/h31/s0)   Sector=(614400..3289087)
  Size="1306" MB, 1306 Cylinders

3 Unused



4 Unused



Commands available:
(H)elp   (T)utorial   (D)elete   (E)dit   (R)eread   (W)rite MBR   (Q)uit
(U)se entire disk for FreeBSD   (G)eometry   Write MBR (B)ootcode
Enter Command>

------------------------------------------------------------------------------
```

此时我们对第一块驱动器上的 slice 感到满意了，于是输入 `w` 把新信息写入。它还会提示确认我们*真的*要这么做，于是我们用退格删掉默认的 `N`，输入 `y` 并按回车。此时，我们还可以决定是否安装“启动管理器”。启动管理器是个小工具，每次你重启或打开 PC 时都会提示你选择要启动的操作系统，是在 FreeBSD 与 Linux、DOS 之类的其他操作系统之间共用一台电脑的非常方便的办法。我们决定要这个功能，于是输入 `b`，把特殊的 MBR (B)ootcode 写入磁盘。这不会破坏磁盘上的其他操作系统，因为它是写到一个特殊区域的。现在我们输入 `q`，即 (Q)uit，退出此屏幕。

这又把我们带回主提示符。如果还想在其他驱动器上分配 slice，我们也可以再次输入 `f` 重新调用 (F)disk 编辑器，并在提示时给出不同的驱动器号，但现在假设我们只有一块磁盘，想继续往下走。输入 `d` 现在会进入 (D)isklabel 屏幕，它和 FDISK 编辑器一样，会提示要往哪块驱动器写 disklabel。我们为第一块驱动器输入 `0` 并按回车。这就把我们带到 DISKLABEL 编辑器屏幕，看起来如下：

```sh
------------------------------------------------------------------------------
FreeBSD 2.0-RELEASE Installation -- Diskspace editor -- DISKLABEL

Part  Start       End    Blocks     MB  Type    Action  Mountpoint
a         0         0         0      0  unused
b         0         0         0      0  unused
c   1433600   4108287   2674688   1306  unused          <Entire FreeBSD slice>
d         0   4108599   4108600   2006  unused          <Entire Disk>
e         0         0         0      0  unused
f         0         0         0      0  unused
g         0         0         0      0  unused
h        32    614399    614368    300  MSDOS






Total size:       2674688 blocks   1306Mb
Space allocated:        0 blocks      0Mb

Commands available:
(H)elp  (T)utorial  (E)dit  (A)ssign  (D)elete  (R)eread  (W)rite  (Q)uit
(P)reserve  (S)lice
Enter Command>

------------------------------------------------------------------------------
```

BSD 分区 a 到 h 是 FreeBSD 把一个物理 slice 划分成多个文件系统的方式。每个 FreeBSD 系统至少应分配一个根文件系统和一个交换分区。根文件系统称为“/”，按惯例一般放在分区 `a` 上。交换分区总是放在 `b` 上，而 `c` 和 `d` 分区是特殊的，分别指向整个 FreeBSD slice 和整块磁盘。`c` 和 `d` 不能也不应分配给实际的文件系统。

我们还看到分区 h 恰好指向那个 DOS slice，我们也可以把它挂到文件系统层次结构中的某个位置，从而方便地在 FreeBSD 和 DOS 之间共享文件。稍后再细说。

典型的文件系统布局可能如下：

```sh
/   20MB
swap    32MB
/usr    120MB
```

/（即根文件系统）包含系统文件和一些临时空间。它的大小至少应有 18MB，多一点也无妨。交换空间属于“再多也不嫌多”的那类东西，不过如果你的系统负载不重，有没有大量交换空间大概也无所谓。关于交换空间的经验法则是：至少要有 12MB，总体计算应当是内存量乘以二。也就是说，如果你有 16MB 内存，那么 32MB 交换空间就不错。

如果你有几块驱动器，也可以每块上分一些交换空间，把负载分散开来。在我自己的系统上，主内存 32MB，两块驱动器各有 64MB 交换空间，总共 128MB。这就给了我 4 倍内存的程序交换能力，让我能跑一些相当大的程序！尤其是 Emacs 和 X Window System，可真能吃交换空间。

不管怎样，我们暂且假设仍在配置理想的系统，并用内存 × 2 的公式分配 64MB 交换空间。如果你只有 8MB 内存，那就分配 16MB 交换空间。

第二个重要的文件系统是 /usr，它包含更多的系统程序以及所有随附的用户程序。/usr 至少应有 80MB，以容纳所有重要的程序；不过如果你打算要一个很大的 /usr/local，或者要装入 X Window System（又称 XFree86 3.1）发行版，那要么为它们单独创建文件系统，要么把 /usr 弄得大得多。

也完全可以干脆不做 /usr，只做一个大的根（/）文件系统。由于 /usr 位于 /“之下”，只要 / 足够大、能同时容纳两者的内容，缺少 /usr 不会有任何问题。无论如何，这是用户的决定，而且更多是由惯例驱动的。就本安装指南而言，我们假设 /usr 为 200MB，其中 100MB 分配给本地程序，挂载到 /usr/local，其余留给用户主目录，挂载到 /usr/users。别被这些数字吓到！你完全可以让系统用更小的空间装下，不过既然我们是在划分一块理想的 2GB 梦想磁盘，那就不妨做得到位些！;-)

回到 DISKLABEL 屏幕的相关部分，我们记得它看起来是这样的：

```sh
Part  Start       End    Blocks     MB  Type    Action  Mountpoint
a         0         0         0      0  unused
b         0         0         0      0  unused
c   1433600   4108287   2674688   1306  unused          <Entire FreeBSD slice>
d         0   4108599   4108600   2006  unused          <Entire Disk>
e         0         0         0      0  unused
f         0         0         0      0  unused
g         0         0         0      0  unused
h        32    614399    614368    300  MSDOS
```

于是我们先在分区 `a` 上为根分区分配一些空间，输入 `e`，即 (E)dit partition。它问我们要改哪个分区的大小，我们输入 `a`：

```sh
Change size of which partition> a
```

然后它询问空间大小，我们为舒适的根文件系统选 20MB：

```sh
Size of partition in MB> 20
```

现在屏幕变成：

```sh
Part  Start       End    Blocks     MB  Type    Action  Mountpoint
a   1433600   1474559     40960     20  4.2BSD
...
```

系统显示了分区的起止位置，并标明它是 4.2BSD 文件系统，这是对的（实际上它真是 4.4 BSD 文件系统，但两者足够相似，可以共用同一种标签）。

我们对交换分区照做一遍：再次输入 `e`，修改 `b` 分区，把大小填为 64，以分配 64MB 交换空间。

最后，记住 `c` 和 `d` 是特殊的、不是给我们用的，我们把 `e` 的大小改为 200，留给将来的 /usr；`f` 改为 100，留给 /usr/local；`g` 设为磁盘剩余空间，留给 /usr/users。做完之后，disklabel 屏幕的上半部分应如下：

```sh
Part  Start       End    Blocks     MB  Type    Action  Mountpoint
a   1433600   1474559     40960     20  4.2BSD
b   1474560   1605631    131072     64  swap
c   1433600   4108287   2674688   1306  unused          <Entire FreeBSD slice>
d         0   4108599   4108600   2006  unused          <Entire Disk>
e   1605632   2015231    409600    200  4.2BSD
f   2015232   2220031    204800    100  4.2BSD
g   2220032   4108287   1888256    922  4.2BSD
h        32    614399    614368    300  MSDOS
```

我们没动 `h`，因为我们实际上就是想与 DOS 分区共享文件。此时，我们要输入 `w`，即 (W)rite，把新的大小信息写入磁盘。

你大概也注意到了，我们一直在说的“/”、“/usr”以及其他文件系统名称，在上面这个列表里哪儿都不见踪影。它们在哪儿呢？这就到了下一个阶段：(A)ssign，把新分区分配给实际的文件系统挂载点。在 FreeBSD 中，文件系统在你把它“挂载”到某处之前，实际上并不出现在任何地方——这是旧时代的惯例，那时磁盘还是可以整个取下的盘包，由系统操作员亲手装到洗衣机大小的磁盘驱动器转轴上！如你所见，如今也没多大变化！:-)

那么，我们从最上面开始，把第一个分区分配给根文件系统（/）：输入 `a`，即 (A)ssign，然后再输入 `a`，表示分区 a：

```sh
Assign which partition> a
```

当它询问挂载点名称时，我们输入 /：

```sh
Directory mountpoint> /
```

显示内容也相应地更新，展示新的状态：

```sh
Part  Start       End    Blocks     MB  Type    Action  Mountpoint
a   1433600   1474559     40960     20  4.2BSD  newfs   /
..
```

Action 字段现在显示“newfs”，意思是这个分区将被重新创建。对根文件系统来说，这是默认值且无法更改；但其他分区可以选择性地“保留”（Preserved），方法是输入 `p`，即 (P)reserve。我们想这么做的场合很少，但比如说，如果我们实际上是在安装一块来自旧 FreeBSD 机器的磁盘，想把它挂载进新系统而*不*擦除，就可以这么办。现在，假设这是一次全新安装，我们希望所有文件系统都从零创建。于是我们依次把其余文件系统分配给各自的 /usr、/usr/local 和 /usr/users 挂载点。我们还为 `b` 分区做了分配，它不需要挂载点（我们在 (A)ssign 它时也不会被问及），但需要我们告诉它我们准备把它用作交换空间。

做完之后，屏幕上半部分应该大致如下：

```sh
Part  Start       End    Blocks     MB  Type    Action  Mountpoint
a   1433600   1474559     40960     20  4.2BSD  newfs   /
b   1474560   1605631    131072     64  swap    swap    swap
c   1433600   4108287   2674688   1306  unused          <Entire FreeBSD slice>
d         0   4108599   4108600   2006  unused          <Entire Disk>
e   1605632   2015231    409600    200  4.2BSD  newfs   /usr
f   2015232   2220031    204800    100  4.2BSD  newfs   /usr/local
g   2220032   4108287   1888256    922  4.2BSD  newfs   /usr/users
h        32    614399    614368    300  MSDOS
```

作为最后的加分项，我们把 DOS 分区分配给挂载点 /dos。我们像处理其他分区那样用 (A)ssign 来做，同时注意到系统足够聪明，能看出它不是 FreeBSD 分区，我们并不想对它执行 newfs，只想单纯挂载：

```sh
h        32    614399    614368    300  MSDOS   mount   /dos
```

至此，系统全部就绪，可以开始安装了！

我们输入 `q` 回到主菜单，然后输入 `p`，即 (P)roceed，进入安装的下一阶段。

现在系统给了我们最后一次反悔的机会，如果确定就按回车，否则按 <Tab> 选中“No”再按回车，重新考虑一下设置再继续。

剩下的安装过程基本不言自明。文件系统最初创建并填充完毕后，系统会提示你从硬盘重启。照做，并在被要求时插入 cpio 软盘。

当最初那一连串欢迎和信息提示平息下来后，你会来到一个询问要装入一个或多个发行版的屏幕。至少要选择“bindist”来装入基本系统。如果你不是从 CDROM 介质装入，请按安装过程中相应的路径操作。

如果你是从 CDROM 装入，请选择 CDROM 作为介质类型，并选择你所拥有的 CDROM 类型（SCSI 或 Mitsumi）。当它询问安装子目录时，如果你用的是 Walnut Creek CDROM 的 2.0 CD，直接按回车即可。bindist 解包之后，你还可以选择装入其他可选软件包，前提是有足够空间。不妨时不时用“?diskfree”菜单项留意一下剩余空间。完成后，系统还会问你几个基本问题，然后就大功告成！你硬盘上已经有 FreeBSD 了。

如果你以后需要给另一块驱动器分区或安装其他软件包，可以输入 /sbin/sysinstall 重新调用 sysinstall 程序。这时会出现同样熟悉的提示。

祝你好运！

```sh
                    Jordan Hubbard
                    for Walnut Creek CDROM
                    and the FreeBSD Project.
```

[发行版首页](https://www.freebsd.org/releases/)
