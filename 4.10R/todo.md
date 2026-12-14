# FreeBSD 4.10-RELEASE 待办事项

## 未决问题

这是需要为 FreeBSD 4.10 解决的未决问题列表。如果你对此列表有任何更新，请发送电子邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

由于其中许多未决问题涉及从 -CURRENT 合并 bus_dma 驱动变更，[busdma](https://www.freebsd.org/projects/busdma/) 项目页面也很有用。

### 4.10-RC3 必须解决的问题

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 4.10-RELEASE 必须解决的问题

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 4.10-RELEASE 期望的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 4.10 必须解决的文档事项

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 4.10 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| [twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 稳定性问题 | 需要测试 | -- | 当大量快速连续的小文件插入新目录树时，[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动存在稳定性问题。针对该问题的补丁集已在 4.10-RC3 之前提交。 |
| vmspace 泄漏 | 需要测试 | -- | 在 `vmspace_exec()` 中将 `vm_exitingcnt` 复制到新的 vmspace，可能使其值变得非常高，永不降到 0 并被释放。这可能导致系统崩溃。针对该问题的补丁已在 4.10-RC3 之前提交。 |
| [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 在 sysinstall 中失败 | 需要测试 | -- | 当检测到没有 SCSI 控制器的系统中的 [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 设备时，4.10-RC2 中的 sysinstall 无法识别所连接的磁盘。此问题似乎涉及 CAM 设备重新扫描与内核模块加载之间的不一致。针对该问题的补丁已在 4.10-RC3 之前提交。 |
