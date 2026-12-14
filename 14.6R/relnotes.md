# FreeBSD 14.6-RELEASE 发行说明

- 原文地址：[FreeBSD 14.6-RELEASE Release Notes](https://www.freebsd.org/releases/14.6R/relnotes/)

## 摘要

FreeBSD 14.6-RELEASE 的发行说明汇总了 14-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的适用安全公告，以及 FreeBSD 内核与用户空间的重大变更。本文还包含关于升级的简要说明。

## 引言

本文包含 FreeBSD 14.6-RELEASE 的发行说明。它描述了 FreeBSD 近期新增、变更或删除的功能。本文还提供一些从早期版本 FreeBSD 升级的说明。

本发行说明所适用的发行版代表了 14-STABLE 开发分支自该分支创建以来的最新节点。关于此分支上预构建的二进制发行版的信息，可参阅 <https://www.FreeBSD.org/releases/>。

本发行说明所适用的发行版代表了 14-STABLE 开发分支上介于 14.6-RELEASE 与未来的 14.6-RELEASE 之间的一个点。关于此分支上预构建的二进制发行版的信息，可参阅 <https://www.FreeBSD.org/releases/>。

FreeBSD 14.6-RELEASE 的此发行版是一份正式发行版。它可在 <https://www.FreeBSD.org/releases/> 或其任一镜像找到。关于获取本（或其他）发行版 FreeBSD 的更多信息，请参阅 FreeBSD 手册的 [获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 前查阅发行勘误。勘误文档会补充在发布周期后期或发行后发现的“最新”信息。通常，它包含已知缺陷、安全公告以及对文档的更正。FreeBSD 14.6-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档描述了自 14.6-RELEASE 以来 FreeBSD 最显著的新功能或变更。一般来说，此处描述的变更均为 14-STABLE 分支所独有，除非特别标注为 MERGED 功能。

典型的发行说明条目记录 14.6-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复，或贡献软件升级。它们还可能列出对主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出每次发行之间对 FreeBSD 所做的所有变更；本文档主要聚焦于安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

RELEASE 版本之间（以及各个安全分支的快照之间）的二进制升级由 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持。请参阅针对特定发行版的升级流程——[FreeBSD 14.6-RELEASE 升级信息](https://www.freebsd.org/releases/14.6R/installation/#upgrade-binary)，以及 FreeBSD 手册中关于[二进制升级流程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)的更多细节。

这将更新未修改的用户空间实用程序，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有 Internet 连接。

支持从先前版本基于源码的升级（即基于从源代码重新编译 FreeBSD 基本系统），按照 **/usr/src/UPDATING** 中的说明进行。

> **重要**
>
> 升级 FreeBSD 应仅在备份 **全部** 数据和配置文件后尝试。

## 安全与勘误

本节列出 14.6-RELEASE 以来的各项安全公告与勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| 无安全公告。 | | |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| 无勘误通知。 | | |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 用户空间配置变更

### 用户空间应用程序变更

### 贡献软件

### 弃用的应用程序

### 运行时库与 API

## 云支持

本节介绍云环境支持的变更。

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

## 设备与驱动

本节介绍自 14.6-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

### 弃用与移除的驱动

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅 [受 14.6-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/14.6R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)以获取受支持 CPU 架构的完整列表。

### 虚拟化支持

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### Man 页

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

## 关于未来 FreeBSD 发行版的一般说明
