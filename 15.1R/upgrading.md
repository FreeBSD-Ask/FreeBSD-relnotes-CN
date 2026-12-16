# FreeBSD 15.1-RELEASE 升级说明

## 摘要

本说明详述将现有安装升级到 FreeBSD 15.1-RELEASE 的过程。

## 引言

本文档说明将现有的 14.4-RELEASE 或 15.0-RELEASE 安装升级到 15.1-RELEASE 的过程。运行更旧版本的系统必须先增量升级到其中之一，才能执行本次升级。

升级操作系统之前，请备份*所有*文件系统，阅读[最新勘误](errata.md)以了解已知问题和变通方案，并阅读[发行说明](relnotes.md)以了解主要变更和不兼容性。

二进制升级的过程取决于操作系统的管理方式。要确定这一点，请运行以下命令：

```sh
pkg which /usr/bin/uname
```

如果显示 `/usr/bin/uname was not found in the database`，请参阅下文的[通过发行版套件升级](#通过发行版套件升级)。

如果显示的是软件包名，例如 `FreeBSD-runtime-15.0`，请参阅下文的[通过 pkgbase 升级](#通过-pkgbase-升级)。

如果要通过源码升级，请参阅 [FreeBSD Handbook 中关于从源码更新 FreeBSD 的章节](https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld)。

## 通过发行版套件升级

通过发行版套件部署的系统使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 升级。运行 14.4-RELEASE 或 15.0-RELEASE 的系统可按如下步骤升级：

1. **应用所有待处理的补丁**

   升级之前，始终先获取并应用当前系统的所有待处理补丁：

   ```sh
   freebsd-update fetch
   freebsd-update install
   ```

2. **升级内核**

   获取并安装新内核：

   ```sh
   freebsd-update upgrade -r 15.1-RELEASE
   freebsd-update install
   ```

   在此过程中，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 可能会请求你协助合并配置文件。

3. **重启进入新内核**

   在安装新的用户态之前，先重启进入新内核：

   ```sh
   shutdown -r +10min "Rebooting for a kernel upgrade"
   ```

4. **升级用户态**

   重启之后，再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以安装新的用户态组件：

   ```sh
   freebsd-update install
   ```

   由于系统库发生变化，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 可能会提示你重新编译或重新安装所有第三方软件。请按提示操作。

   > **提示**
   >
   > 如果从 14.4-RELEASE 升级，且无法重新安装所有第三方软件，请安装 [misc/compat14x](https://www.freshports.org/misc/compat14x) 软件包。

5. **删除旧文件**

   再次运行 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以删除过时的基本系统文件：

   ```sh
   freebsd-update install
   ```

6. **升级引导加载程序**

   AArch64 系统始终使用 UEFI 引导加载程序。要确定在 AMD64 系统上应更新哪个引导加载程序，请运行以下命令：

   ```sh
   sysctl machdep.bootmethod
   ```

   然后继续参阅下文的[升级 UEFI 引导加载程序](#升级-uefi-引导加载程序)或[升级 BIOS 引导加载程序](#升级-bios-引导加载程序)。

## 通过 pkgbase 升级

使用 pkgbase 部署的系统通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 升级。运行 15.0-RELEASE 的系统可按如下步骤升级：

1. **为当前安装创建快照**

   如果从 ZFS 启动，请为正常运行的系统创建一个以当前日期命名的递归快照：

   ```sh
   bectl create -r pre-15.1
   ```

   如果升级需要回滚，引导加载程序会提供从该快照启动的菜单。

2. **升级已安装的系统**

   在升级到新版本之前，确保已安装的系统是最新的：

   ```sh
   pkg upgrade -r FreeBSD-base
   ```

3. **升级基本系统**

   ```sh
   pkg -oABI=FreeBSD:15:$(uname -p) -oOSVERSION=1501000 upgrade -r FreeBSD-base
   ```

   升级之后，请查看 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 打印的任何消息。某些软件包可能需要额外的配置步骤，例如运行 `service <name> setup`。请按提示操作。

4. **升级第三方内核模块**

   如果安装了第三方内核模块，它们也必须随基本系统一起升级：

   ```sh
   pkg upgrade -r FreeBSD-ports-kmods
   ```

   如果安装没有使用这些模块，[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 会给出相应的回复。

5. **检查失败的配置更新**

   如果 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 无法合并配置文件的更新，它会将新配置安装为 `.pkgnew` 文件。用以下命令检查这些文件：

   ```sh
   find /etc /usr/local/etc -name '*.pkgnew' -ls
   ```

   如果存在这类文件，请将它们与已部署的版本进行比较（例如 `diff /etc/rc.conf /etc/rc.conf.pkgnew`），并合并必要的更改。

6. **升级引导加载程序**

   AArch64 系统始终使用 UEFI 引导加载程序。要确定在 AMD64 系统上应更新哪个引导加载程序，请运行以下命令：

   ```sh
   sysctl machdep.bootmethod
   ```

   然后继续参阅下文的[升级 UEFI 引导加载程序](#升级-uefi-引导加载程序)或[升级 BIOS 引导加载程序](#升级-bios-引导加载程序)。

## 升级 UEFI 引导加载程序

7. **识别 ESP**

   执行以下命令，识别引导加载程序所在的 EFI 系统分区（ESP）：

   ```sh
   efibootmgr -v
   ```

   输出应类似如下：

   ```sh
    +Boot0000* FreeBSD HD(1,GPT,f859c46d-19ee-4e40-8975-3ad1ab00ac09,0x800,0x82000)/File(\EFI\freebsd\loader.efi)
                          nda0p1:/EFI/freebsd/loader.efi (null)
   ```

   活动的引导加载程序条目以加号（`+`）字符开头。请记下引导加载程序的位置，本例中为 `nda0p1` 上的 `EFI/freebsd/loader.efi`，不过不同系统会有所差异。

8. **挂载 ESP**

   如果 ESP 尚未挂载到 **/boot/efi**，请挂载 `efibootmgr` 输出中列出的分区：

   ```sh
   mount_msdosfs /dev/nda0p1 /boot/efi
   ```

9. **安装引导加载程序**

   在 AMD64 系统上，执行以下命令升级配置位置和默认位置中的引导加载程序：

   ```sh
   cp /boot/loader.efi /boot/efi/efi/freebsd/loader.efi
   cp /boot/loader.efi /boot/efi/efi/boot/bootx64.efi
   ```

   请注意，某些安装的大小写可能相反（例如 `EFI/BOOT/BOOTX64.EFI`），或者可能没有 `freebsd/loader.efi`。

   在 AArch64 系统上，请改为执行以下命令：

   ```sh
   cp /boot/loader.efi /boot/efi/efi/freebsd/loader.efi
   cp /boot/loader.efi /boot/efi/efi/boot/bootaa64.efi
   ```

   其他架构依此类推；如有需要，请参阅 [loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html)。

10. **完成**

    完成到 FreeBSD 15.1-RELEASE 的升级后，请重启：

    ```sh
    shutdown -r +10min "Rebooting for a system upgrade"
    ```

## 升级 BIOS 引导加载程序

对于通过 BIOS 或 UEFI CSM 启动并使用 GPT 分区方案的系统，除非升级了 ZFS 根池（不建议这样做），否则引导程序升级是可选的。只有当 `freebsd-boot` 分区至少为 180K（现在标准为 512K）时才可能升级。

7. **识别 freebsd-boot 分区**

   执行以下命令，识别 `freebsd-boot` 的设备名和分区索引：

   ```sh
   gpart show
   ```

   输出应类似如下：

   ```sh
    =>       34  246162605  ada0  GPT  (224G)
             34       1024     1  freebsd-boot  (512K)
   ```

   请记下 `freebsd-boot` 分区的名称（`ada`）和索引（`1`）。

8. **升级引导加载程序**

   在 BIOS 上使用 ZFS 时，运行以下命令升级 bootcode：

   ```sh
   gpart bootcode -b /boot/pmbr -p /boot/gptzfsboot -i 1 ada0
   ```

   其中 `1` 是 `freebsd-boot` 分区的索引。

   如果从存储阵列启动，请对池中的所有磁盘重复此步骤。

   在 BIOS 上使用 UFS 时，请改为执行以下命令：

   ```sh
   gpart bootcode -b /boot/pmbr -p /boot/gptboot -i 1 ada0
   ```

9. **完成**

   完成到 FreeBSD 15.1-RELEASE 的升级后，请重启：

   ```sh
   shutdown -r now
   ```
