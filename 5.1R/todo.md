# FreeBSD 5.1-RELEASE 待办事项

这是需要为 FreeBSD 5.1 解决的未决问题列表。如果你对此列表有任何更新，请发送邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

## 5.1-RELEASE 必须解决的问题

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----: | :--- |

## 5.1-RELEASE 期望的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----: | :--- |

## 5.1 必须解决的文档项目

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----: | :--- |

## 需要立即测试的领域

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----: | :--- |
| 全新导入 ACPI-CA | -- | -- | 已导入 20030228 厂商源码。欢迎进一步测试。 |
| i386 的 PAE 支持 | -- | -- | PAE 支持允许在 Pentium Pro 及以上系统上使用多达 64GB 的内存。虚拟地址仍限制为 32 位。 |
| Lucent 硬件上的 if_wi 问题 | -- | -- | 最近升级的 if_wi 驱动更针对 Prism 硬件而非 Lucent 硬件，导致使用 Lucent 硬件时系统死锁和性能不佳。据信这些问题已修复，但欢迎更多测试。 |
| UFS2 作为安装和 newfs 的默认值 | -- | Robert Watson | 对于 5.1-RELEASE，新建文件系统的默认文件系统类型是 UFS2 而非 UFS1。[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 已更新以使用此新默认值。确保更改后一切正常的测试（2003 年 4 月 20 日提交）至关重要。 |
| NSSwitch 支持 | -- | Jacques Vidrine | 使用 NSS 支持可插拔目录服务，包括对现有目录服务（本地数据库、NIS）的适配，以及对新服务（LDAP、Active Directory 等）的支持。此更改已提交，需要更广泛的测试。 |
| alpha 上的偶发恐慌 | -- | -- | Kris Kennaway 报告称他在 alpha 机器上见过几次独特的恐慌，但由于 `gdb -k` 在 alpha 上无法工作，我只能获得 DDB 回溯。没有人研究过它们。 |
