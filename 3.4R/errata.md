# FreeBSD 3.4-RELEASE 勘误

在安装此版本的 FreeBSD 之前，如果你别的文档都不看，至少务必*阅读本发行版的勘误*，以免撞上已被发现并修复的问题。这个 `ERRATA.TXT` 文件按定义显然已经过时，但网上还有其他副本会保持更新，应作为你所用发行版的“当前勘误”来查询。勘误的这些其他副本位于：

1. <http://www.FreeBSD.org/releases/>

2. `ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/<your-release>/ERRATA.TXT`（以及任何对此位置保持最新镜像的站点）。

对此文件的任何更改也会自动通过电子邮件发送至：

`freebsd-stable@FreeBSD.org`

有关所有 CERT 安全公告，请参见：

<ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/>

以获取最新的安全事件信息。

## 安全公告

3.4 当前有效的安全公告：

FreeBSD-SA-00:01.make

## 系统更新信息

按发布时的状态，3.4 中的“Custom”安装选项是坏的，像 Configure 这样的菜单项无法使用。

修复：“Novice”和“Express”两条安装路径仍然可用，而且同样有效（如果不是更简洁的话）。或者，你也可以从“Index”菜单（Installation、Custom）连同 Configuration 选项一起调用自定义安装。你也可以直接从以下 URL 下载修复后的 `mfsroot.flp` 软盘镜像（如果需要 2.88MB 的启动介质，则下载 `boot.flp`）：

<ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/i386/3.4-RELEASE/floppies/updates/>

3.4 的 ISO 安装镜像同样更新过，包含了所有这些勘误项的修复。

802.1Q VLAN 支持编译错误：包含 `pseudo-device vlan #` 的内核配置无法编译。

修复：把 **sys/net/if_vlan.c** 的副本更新为 3-stable 分支的版本（该版本修正了此问题），或者对 3.4-RELEASE 中分发的 **sys/net/if_vlan.c** 应用以下补丁：

```diff
RCS file: /home/ncvs/src/sys/net/if_vlan.c,v
retrieving revision 1.4.2.2
retrieving revision 1.4.2.3
diff -C2 -r1.4.2.2 -r1.4.2.3
*** if_vlan.c   1999/12/13 02:02:23 1.4.2.2
--- if_vlan.c   1999/12/25 03:28:51 1.4.2.3
***************
*** 515,519 ****
            ifv->ifv_p = 0;
            if_down(ifp);
!           ifv->if_flags &= ~(IFF_UP|IFF_RUNNING);
            break;
        }
--- 515,519 ----
            ifv->ifv_p = 0;
            if_down(ifp);
!           ifp->if_flags &= ~(IFF_UP|IFF_RUNNING);
            break;
        }
```

[发行版首页](https://www.freebsd.org/releases/)
