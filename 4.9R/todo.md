# FreeBSD 4.9-RELEASE 待办事项

## 未决问题

以下是需要为 FreeBSD 4.9 解决的未决问题列表。如果你对此列表有任何更新，请发送电子邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

由于其中许多问题涉及从 -CURRENT 合并 bus_dma 驱动程序变更，[busdma](https://www.freebsd.org/projects/busdma/) 项目页面也很有用。

### 4.9-RC3 必须解决的问题

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| FireWire 加载失败 bug。 | 完成 | matusita@ | 在 `stable@` 上报告。在 4 月首次向 drivers.conf 提交 firewire 之后，它曾经正常工作过吗？如果没有，是否有理由不直接回退那次提交，并在安装期间不支持 firewire？ |

### 4.9-RELEASE 必须解决的问题

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| if_dc 测试/合并完成，可在 4.x 中配合 PAE 工作 | -- | luoqi | |
| busdma 基础设施合并 | -- | scottl | 尚不清楚是否还需要合并更多 bus_dma 基础设施变更？ |
| if_xl | 完成 | silby | |
| RAID 驱动程序测试/合并完成，可在 4.x 中配合 PAE 工作 | -- | scottl | |
| ACPI 作为可选组件并入 | 进行中 | John Baldwin | ACPI 将作为可选组件提供，默认关闭。 |

### 4.9-RELEASE 期望的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| USB 更新以配合 PAE 工作 | 进行中 | jmg, joe, luoqi | USB 目前在启用 PAE 时无法工作。 |
| `twe` 更新以支持 bus_dma/PAE | -- | ps | 3ware 的 `twe` 驱动程序需要更新，以便在 4.X 中配合 PAE 使用。 |
| `ciss` 更新以支持 bus_dma/PAE | -- | ps | `ciss` 驱动程序需要更新，以便在 4.X 中配合 PAE 使用。 |

### 4.9 必须解决的文档事项

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| ACPI | 完成 | Murray | 手册应更新，说明 ACPI 可在 4.9 系统上启用。 |
| PAE | 完成 | Murray | 手册应更新，解释 PAE 的基本功能。 |

### 4.9 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| PAE 测试 | -- | | 应在 PAE 系统上进行更多测试，以检验设备兼容性和性能。特别是，拥有 12 GB 或更多内存的活跃系统应经过彻底测试，以确保内核中的各种内存分配算法仍能正常扩展。曾有报告称用户在大内存机器上使用 -CURRENT 时耗尽了 KVA 空间。 |
