# FreeBSD 2.2.6-RELEASE 发行说明（1998 年 3 月）

================================================================

发行说明

FreeBSD 2.2.6-RELEASE 版本

================================================================

## 自 2.2.5 以来的新变化

内核功能：

- 新增对 SMC EtherPower II 10/100 快速以太网卡的支持（即基于 SMC83c170 EPIC 芯片的 SMC9432TX）。
- 新增对 DPT SCSI RAID 控制器的支持（见 `LINT`）。
- 新增即插即用（PnP）支持，允许你（重新）配置 PnP 设备。PnP 部分还能检测到调制解调器并自动附加。
- 来自 Luigi Rizzo 的备选声音驱动（**/sys/i386/isa/snd**）；它目前还不支持 MIDI（如需 MIDI，请使用旧的声音驱动），但对 PnP 声卡的支持要好得多，配置也容易得多（只需一个设备）。更多信息请参见 **/sys/i386/conf/LINT**。
- 更好的 Linux 仿真（如 Linux 版 RealVideo 5.0 之类的应用程序现在可以正常工作）。
- 新增对 ATAPI 软盘驱动器（LS-120）的支持。
- `psm`、`mse` 和 `sysmouse` 驱动得到改进，提供更好的鼠标支持。[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 也作了修改，以支持各种带“滚轮”的鼠标。它还能自动识别支持 PnP COM 设备标准的鼠标，因此用户不再需要在命令行上指定鼠标协议类型。

用户空间功能：

- `popen()` 库调用现在使用并提供双向管道。
- 新增对并行 make 的支持（在 **/usr/src** 中使用 `-j n` 现在可用于 `world` 目标，对 SMP 机器尤其有用）。
- [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具得到增强。
- 新增对 `ldconfig -R`（删除）的支持。
- pthread 支持得到多项错误修复和增强。
- [calendar(1)](https://man.freebsd.org/cgi/man.cgi?query=calendar&sektion=1&format=html) 程序更新至较新状态。
- KerberosIV 更新至最新版本。
- 修复了 [curses(3)](https://man.freebsd.org/cgi/man.cgi?query=curses&sektion=3&format=html) 的多个错误。
- [libm(3)](https://man.freebsd.org/cgi/man.cgi?query=libm&sektion=3&format=html) 进行了多项 IEEE754 符合性修改。
- 对文档进行了大量清理和整体改进。
- NIS 代码有多项改进。

安全问题：

- 修复了 **/dev/io** 和 `mmap` 的安全漏洞。
- 增强了对“LAND 攻击”的防护。
- 检测到多处缓冲区溢出并新增了额外检查。
- 系统会检测 Pentium“F00F bug”并安装变通措施以防止系统挂起。
- 从 `-current` 合并了 `srandomdev()` 支持，相关工具也更新为使用它。

[发行版首页](https://www.freebsd.org/releases/)
