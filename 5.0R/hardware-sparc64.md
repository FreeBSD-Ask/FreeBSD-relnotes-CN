# FreeBSD 5.0-RELEASE sparc64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#INTRO)
- [2 支持的系统](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#SUPPORT-SYS)
  - [2.1 概述](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN19)
  - [2.2 一般而言，在 sparc64 上运行 FreeBSD 需要什么？](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN30)
  - [2.3 系统特定信息](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN57)
    - [2.3.1 Ultra 1](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN61)
    - [2.3.2 Ultra 2](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN65)
    - [2.3.3 Ultra 5/10](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN82)
    - [2.3.4 Ultra 60](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN110)
    - [2.3.5 Blade 100](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN134)
  - [2.4 支持的硬件概述](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN173)
- [3 支持的设备](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#SUPPORT-DEV)
  - [3.1 PCI 硬件](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN202)
  - [3.2 SBus 硬件](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN240)
  - [3.3 ISA 硬件](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN250)
  - [3.4 EBus 硬件](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN260)
  - [3.5 不支持的硬件](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#AEN273)
- [4 致谢](https://www.freebsd.org/releases/5.0R/hardware-sparc64.html#ACKNOWLEDGEMENTS)

## 1 引言

本文档包含 UltraSPARC 硬件平台上 FreeBSD 5.0-RELEASE 的硬件兼容说明（也称为 FreeBSD/sparc64 5.0-RELEASE）。它列出了已知可在该平台上工作的设备，以及一些引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含 UltraSPARC 硬件平台特有的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的系统

欢迎提出补充、更正和建设性批评。尤其是关于各系统特殊之处的信息，更是欢迎。

### 2.1 概述

本文档试图为希望在基于 UltraSPARC 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息，不能替代系统手册。

信息结构如下：

- 在 sparc64 上运行 FreeBSD 的一般硬件要求。
- FreeBSD 支持的每个系统/主板的特定信息。
- FreeBSD 扩展板的信息，包括与通用支持硬件列表中不同之处。

### 2.2 一般而言，在 sparc64 上运行 FreeBSD 需要什么？

FreeBSD/sparc64 需要 UltraSPARC 系统。目前，较新的基于 PCI 的系统比旧的基于 SBus 的系统得到更好的支持。以下系统已知能以不同程度工作：

- Sun Ultra 1 工作站
- Sun Ultra 2 工作站
- Sun Ultra 5 工作站
- Sun Ultra 10 工作站
- Sun Ultra 30 工作站
- Sun Ultra 60 工作站
- Sun Blade 100 工作站
- Sun Netra t1 系列服务器
- Sun Enterprise 220R 服务器
- Sun Enterprise 250 服务器
- Sun Enterprise 420R 服务器

Ultra 80 和 Blade 1000 预计也能工作，可能只需少量修改。Ultra 2 和 60 工作站以及 Enterprise 220R、250 和 420R 服务器支持 SMP。

### 2.3 系统特定信息

下面概述 FreeBSD 所运行的 UltraSPARC 硬件。**/sys/sparc64/conf/GENERIC** 中的 GENERIC 内核配置文件可能包含有关受支持设备的更多信息。

#### 2.3.1 Ultra 1

UltraSPARC Ultra1 系列系统尚未使用 FreeBSD 进行彻底测试。这些系统支持得不太好，但可以在带有 `hme` 以太网接口的 Ultra-1e 上安装 FreeBSD。

#### 2.3.2 Ultra 2

UltraSPARC Ultra2 系列系统包括以下硬件：

- 1 或 2 个 UltraSPARC II CPU
- 内置以太网（兼容 `hme`）接口
- 4 个 SBus 插槽
- 1 个 UPA 插槽
- 串行和并行端口
- 16 位音频

#### 2.3.3 Ultra 5/10

UltraSPARC Ultra5/10 系列系统包括以下硬件：

- UltraSPARC IIi CPU
- 三条 PCI 总线
- 内置以太网（兼容 `hme`）接口
- 内置 PCI-IDE 控制器 *（尚未提交，仍在 Perforce 树中）*
- 用于鼠标和键盘的两个 PC-AT 风格 `com` 端口
- 软驱控制器
- 用于 ttya 和 ttyb 的 Siemens SAB82532 双通道串行端口
- 一个 CS4231 音频设备
- 一个 PC-AT 风格并行端口
- Sun `ffb` 帧缓冲（仅 Ultra10）
- EBus（Sun 用于慢速设备的专有总线）

#### 2.3.4 Ultra 60

Sun Ultra 60 工作站包括以下硬件：

- 1 或 2 个 UltraSPARC II CPU
- 4 个 PCI 插槽
- 2 个 UPA 插槽
- 基于 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 的 UltraSCSI 控制器
- 内置以太网（兼容 `hme`）接口
- 串行和并行端口
- 16 位音频
- EBus（Sun 用于慢速设备的专有总线）

#### 2.3.5 Blade 100

Sun Blade 100 工作站包括以下硬件：

- UltraSPARC IIe CPU
- 三条 PCI 总线
- 内置以太网（兼容 `gem`）接口
- 两个 USB 端口 *（不支持）*
- 两个 Firewire 端口 *（不支持）*
- 内置 PCI-IDE 控制器 *（尚未提交，仍在 Perforce 树中）*
- 用于鼠标和键盘的两个 PC-AT 风格 `com` 端口
- 软驱控制器
- [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 支持的用于 ttya 和 ttyb 的串行端口
- 一个 CS4231 音频设备
- 一个 PC-AT 风格并行端口
- 内置 PGX64（ATI）显卡
- EBus（Sun 用于慢速设备的专有总线）
- ISA 总线

### 2.4 支持的硬件概述

提醒一句：FreeBSD/sparc64 的装机量远不及 FreeBSD/Intel。这意味着，种类繁多的 PCI/ISA 扩展卡在 sparc64 上经过测试的机会远小于 Intel。这并不是说它们注定无法工作，只是遇到从未测试过的东西的可能性要大得多。`GENERIC` 只包含已知在 sparc64 上可工作的内容。

PCI 总线得到完全支持。SBus 支持有限，但据报道足以通过网络引导基于 SBus 的 Ultra 2 工作站。

1.44 Mbyte 软驱 *尚不* 受支持。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架得到支持。*（尚未提交，仍在 Perforce 树中）*

通过 CAM 层提供完整的 SCSI 支持。不过，目前只有 NCR/Symbios 卡可用。Adaptec 2940x（基于 AIC 7xxx 芯片）和 [isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 卡应该很快就会得到支持。请注意，SCSI 卡必须包含 Sun FCODE，才能在 OpenBoot 中用作引导设备。

如果你想通过以太网引导 sparc64，显然需要一张 OpenBoot 控制台能识别的以太网卡。

基于 `hme`、`gem` 和 `eri` 的网络设备。

大多数较新 Sun 工作站上的“PC 标准”串行端口均受支持。

## 3 支持的设备

`$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/sparc64/dev-sparc64.sgml,v 1.1.2.1 2003/01/14 18:12:51 roam Exp $`

本节介绍目前已知在 UltraSPARC 平台上受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。欢迎对本列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都应该有），此处会给出引用。

### 3.1 PCI 硬件

一般而言，只要有驱动，任何设备都可以在 sparc64 上工作。有些驱动可能直接可用，其他可能需要一些改动（因为这是 FreeBSD 支持的第一个大端架构）。

以下驱动已知可工作：

- `apb`（Sun PCI-PCI 桥）
- 通用 PCI-PCI 桥
- [ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html)（即将推出）。
- [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html)、`atadisk`、`atapicd`（但不包括 atapifd、atapist）
- `gem`（Sun GEM/ERI 以太网，Blade 100 板载）
- `hme`（Sun HME 以太网，Ultra 5、10 板载）
- [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html)
- [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html)

### 3.2 SBus 硬件

以下驱动具有 SBus 前端：

- `hme` 以太网
- `mk48txx`（`eeprom` 设备；日历时钟）

### 3.3 ISA 硬件

关于 PCI 驱动的那段话同样适用于 ISA 驱动，但有一个显著例外：尚不支持 ISA DMA。这些通常是板载设备；据作者所知，没有带 ISA 插槽的 UltraSPARC 机器。

以下驱动已知可工作：

- [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html)

### 3.4 EBus 硬件

EBus 是 Sun 硬件特有的，因此驱动需要添加支持才能与这些设备配合工作。它与 ISA 非常相似，因此 ISA 驱动通常很容易移植，前提是它们使用总线空间接口，而不是 `in[bwl]`/`out[bwl]` 及相关函数。尚不支持 DMA。

以下驱动已知可工作：

- [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html)
- `mk48txx`（`eeprom` 设备；日历时钟）

### 3.5 不支持的硬件

以下内置于 Sun UltraSPARC 机器的硬件目前不受支持：

- 图形/帧缓冲设备、键盘（文本模式下通过 `ofw_console` 设备间接支持的除外）
- Siemens sab82532 串行端口（Ultra 5/10；键盘/鼠标端口也是 RS232 端口，不过由 `sio` 驱动支持；正在开发 `se` 驱动）。
- 串行键盘（通过 `ofw_console` 设备间接支持的除外）
- Zilog z8530 串行端口（Ultra 1 和 Ultra 2 机器中的键盘/鼠标、ttya 和 ttyb）
- fas（大多数 Ultra 1 和 Ultra 2 机器内置的快速 SCSI 控制器）
- USB 端口（存在问题，不过应该很容易修复）
- 所有软驱/软驱控制器
- 智能卡读卡器（Blade 100 配有一个，但作者对其了解不多）
- FireWire/IEEE1394
- 声卡
- 并行端口

## 4 致谢

本文档部分基于 FreeBSD/Alpha 和 NetBSD/sparc64 的发行版文档。有关特定系统型号的信息来自 [Sun](http://www.sun.com)。

本文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
