# FreeBSD 发行说明

本项目所有内容均经校对与审阅。本翻译项目遵循 [BSD 2-Clause 许可证](LICENSE)。

## 译者说明

本项目是 FreeBSD 官方发行说明、发行公告、安装说明、硬件兼容列表、自述文件、勘误、签名校验文件与发布计划的中文译本，覆盖 1.0 至 15.2 的全部已发布版本（15.2 于 2026 年 12 月 15 日发布）。

- 译文以 `freebsd-doc` 仓库 `website/content/en/releases/` 下的 AsciiDoc 原文为唯一权威源，按发行版逐句重译并校对。
- 中文目录与文件名与英文原版 slug 完全一致（如 `relnotes.md`、`announce.md`、`hardware-amd64.md`），便于与 <https://www.freebsd.org/releases/> 逐页对照。
- 原文中的链接、版本号、命令、代码、用户名与带圈数字保持原样；术语与格式规范见仓库根目录的 `AGENTS.md`。
- 译文仅供参考，遇到歧义以英文原版为准。发现错误或希望参与翻译，欢迎提交 Issue 或 PR。

> **技巧**
>
> 那些关注实时开发状态或使用 CURRENT 的用户应该关注 [freebsd-src/UPDATING](https://github.com/freebsd/freebsd-src/blob/main/UPDATING) 及 [freebsd-src/RELNOTES](https://github.com/freebsd/freebsd-src/blob/main/RELNOTES)。
>
> 否则仅建议你使用在生命周期内最新的 RELEASE 版本。

软件包构建状态见 <https://ci.freebsd.org/tinderbox/>。

参考链接：

- 全书目录：[mu-lu.md](mu-lu.md)
- 发行说明原文：<https://www.freebsd.org/releases/>
- 版本发布计划：<https://www.freebsd.org/releng/>

| 日期 | 事件 | 信息 |
| ---- | ---- | ---- |
| 2027 年 3 月 | FreeBSD 14.6 | 目标计划 |
| 2027 年 6 月 | FreeBSD 15.3 | |
| 2027 年 12 月 | FreeBSD 16.0 | |
| 2028 年 3 月 | FreeBSD 15.4 | |
| 2028 年 6 月 | FreeBSD 16.1 | |
| 2028 年 9 月 | FreeBSD 15.5 | |
| 2028 年 12 月 | FreeBSD 16.2 | |

——[发布工程信息](https://www.freebsd.org/releng/)

## 安全支持与生命周期

| 分支 | 发行版本 | 发布日期 | 预计结束 |
| ---- | -------- | -------- | -------- |
| stable/15 | 不适用 | 不适用 | 2029 年 12 月 31 日 |
| releng/15.2 | 15.2-RELEASE | 2026 年 12 月 15 日 | 2027 年 9 月 30 日 |
| releng/15.1 | 15.1-RELEASE | 2026 年 6 月 16 日 | 2027 年 3 月 31 日 |
| releng/15.0 | 15.0-RELEASE | 2025 年 12 月 2 日 | 2026 年 9 月 30 日 |
| stable/14 | 不适用 | 不适用 | 2028 年 11 月 30 日 |
| releng/14.5 | 14.5-RELEASE | 2026 年 9 月 8 日 | 2027 年 6 月 30 日 |
| releng/14.4 | 14.4-RELEASE | 2026 年 3 月 10 日 | 2026 年 12 月 31 日 |

——[FreeBSD 安全信息](https://www.freebsd.org/security/#sup)

## 平台支持

| 平台名称 | 目标架构 | 14.x [支持等级](https://docs.freebsd.org/en/articles/committers-guide/#archs) | 15.x [支持等级](https://docs.freebsd.org/en/articles/committers-guide/#archs) | 16.x [支持等级](https://docs.freebsd.org/en/articles/committers-guide/#archs) |
| :------: | :------: | :---------------------------------------------------------------------------: | :---------------------------------------------------------------------------: | :---------------------------------------------------------------------------: |
| 64 位 x86 | [amd64](https://www.freebsd.org/platforms/amd64) | 一级 | 一级 | 一级 |
| 32 位 x86 | [i386](https://www.freebsd.org/platforms/i386) | 二级 | 不支持 | 不支持 |
| 64 位 ARMv8 | [aarch64](https://www.freebsd.org/platforms/arm) | 一级 | 一级 | 一级 |
| 32 位 ARMv6 | [armv6](https://www.freebsd.org/platforms/arm) | 三级 | 不支持 | 不支持 |
| 32 位 ARMv7 | [armv7](https://www.freebsd.org/platforms/arm) | 二级 | 二级 | 二级 |
| 32 位 PowerPC | [powerpc](https://www.freebsd.org/platforms/ppc) | 二级 | 不支持 | 不支持 |
| 带 SPE 的 32 位 PowerPC | [powerpcspe](https://www.freebsd.org/platforms/ppc) | 二级 | 不支持 | 不支持 |
| 64 位 PowerPC 大端序 | [powerpc64](https://www.freebsd.org/platforms/ppc) | 二级 | 二级 | 二级 |
| 64 位 PowerPC 小端序 | [powerpc64le](https://www.freebsd.org/platforms/ppc) | 二级 | 二级 | 二级 |
| 64 位 RISC-V | [riscv64](https://wiki.freebsd.org/riscv) | 二级 | 二级 | 二级 |

| 平台名称 | 目标架构 | 最后支持的 RELEASE 版本 |
| :------: | :------: | :---------------------: |
| Alpha | alpha | [6.4](https://www.freebsd.org/releases/#rel6-4) |
| 32 位小端 ARM v4/v5 | arm | [12.4](https://www.freebsd.org/releases/#rel12-4) |
| 32 位大端 ARM | armeb | [11.4](https://www.freebsd.org/releases/#rel11-4) |
| Intel IA-64 | ia64 | [10.4](https://www.freebsd.org/releases/#rel10-4) |
| 32 位 MIPS 软浮点 | mips, mipsel | [13.5](https://www.freebsd.org/releases/#rel13-5) |
| 32 位 MIPS 硬浮点 | mipshf, mipselhf | [13.5](https://www.freebsd.org/releases/#rel13-5) |
| 32 位 MIPS n32 | mipsn32 | [13.5](https://www.freebsd.org/releases/#rel13-5) |
| 64 位 MIPS 软浮点 | mips64, mips64el | [13.5](https://www.freebsd.org/releases/#rel13-5) |
| 64 位 MIPS 硬浮点 | mips64hf, mips64elhf | [13.5](https://www.freebsd.org/releases/#rel13-5) |
| PC98 | pc98 | [11.4](https://www.freebsd.org/releases/#rel11-4) |
| 64 位 RISC-V 软浮点 | riscv64sf | [13.5](https://www.freebsd.org/releases/#rel13-5) |
| 64 位 SPARCv9 | sparc64 | [12.4](https://www.freebsd.org/releases/#rel12-4) |

——[Supported Platforms](https://www.freebsd.org/platforms/)

各支持等级（一级、二级、三级与不支持）的定义，以及项目和开发者承担的义务，见[提交者指南](https://docs.freebsd.org/en/articles/committers-guide/#archs)。

## 许可证

```text
Copyright 1994-2026 The FreeBSD Project.

Redistribution and use in source (AsciiDoc) and 'compiled' forms (HTML, PDF,
EPUB and so forth) with or without modification, are permitted provided that
the following conditions are met:

1. Redistributions of source code (AsciiDoc) must retain the above copyright
   notice, this list of conditions and the following disclaimer as the first
   lines of this file unmodified.

2. Redistributions in compiled form (converted to PDF, EPUB and other formats)
   must reproduce the above copyright notice, this list of conditions and the
   following disclaimer in the documentation and/or other materials provided
   with the distribution.

THIS DOCUMENTATION IS PROVIDED BY THE FREEBSD DOCUMENTATION PROJECT "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE FREEBSD DOCUMENTATION PROJECT BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
DOCUMENTATION, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
