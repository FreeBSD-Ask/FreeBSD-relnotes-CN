# FreeBSD 6.0-RELEASE 发行公告

- **日期：** 2005 年 11 月 4 日 08:40:04 -0700
- **发件人：** Scott Long <scottl@FreeBSD.org>
- **收件人：** <freebsd-announce@FreeBSD.org>
- **主题：** [FreeBSD-Announce] FreeBSD 6.0 Released

我非常荣幸地宣布 FreeBSD 6.0-RELEASE 现已发布。此版本是交付过去几年在 FreeBSD 5.x 系列中持续开发的高性能与企业级特性的下一步。自 5.4 以来的多项变更包括：

- 操作系统文件系统和直接磁盘访问层的显著性能改进。文件系统现在支持多线程，可充分利用多 CPU 系统。
- 扩展了对无线网络适配器的支持，并新增对 WPA 无线安全协议的支持。
- 对 PowerPC 平台的实验性支持。

有关新功能和已知问题的完整列表，请参见发行说明和勘误列表，地址如下：

- [http://www.FreeBSD.org/releases/6.0R/relnotes.html](http://www.FreeBSD.org/releases/6.0R/relnotes.html)
- [http://www.FreeBSD.org/releases/6.0R/errata.html](http://www.FreeBSD.org/releases/6.0R/errata.html)

有关 FreeBSD 发布工程活动的更多信息，请参见：

[http://www.FreeBSD.org/releng](http://www.FreeBSD.org/releng)

## 可用性

FreeBSD 6.0-RELEASE 支持 i386、pc98、alpha、sparc64、amd64、powerpc 和 ia64 架构，可使用可引导介质直接通过网络安装，或复制到本地 NFS/FTP 服务器。所有架构的发行版现已提供。

请继续通过从我们的支持供应商处购买介质来支持 FreeBSD 项目。以下公司将提供基于 FreeBSD 6.0 的产品：

- FreeBSD Mall, Inc. [http://www.freebsdmall.com/](http://www.freebsdmall.com/)
- Daemonnews, Inc. [http://www.bsdmall.com/freebsd1.html](http://www.bsdmall.com/freebsd1.html)

如果你无力购买介质形式的 FreeBSD、不愿等待，或只是想将其用于推广目的，那么请务必下载 ISO 映像。我们无法保证所有镜像站点都提供较大的 ISO 映像，但至少以下站点会提供。发行版映像的 MD5 和 SHA256 校验和附在本消息末尾。

## BitTorrent

FreeBSD 项目鼓励使用 BitTorrent 分发发行版 ISO 映像。用于下载这些映像的 torrent 文件集合位于：

[ftp://ftp.freebsd.org/pub/FreeBSD/torrents/6.0-RELEASE](ftp://ftp.freebsd.org/pub/FreeBSD/torrents/6.0-RELEASE)

## FTP

截至本公告发布时，以下 FTP 站点提供 FreeBSD 6.0-RELEASE：

- [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp4.FreeBSD.org/pub/FreeBSD/](ftp://ftp4.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp5.FreeBSD.org/pub/FreeBSD/](ftp://ftp5.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp6.FreeBSD.org/pub/FreeBSD/](ftp://ftp6.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp7.FreeBSD.org/pub/FreeBSD/](ftp://ftp7.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp10.FreeBSD.org/pub/FreeBSD/](ftp://ftp10.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.au.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.au.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/](ftp://ftp.cz.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/](ftp://ftp.fr.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.jp.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.jp.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp1.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.ru.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/](ftp://ftp2.tw.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp3.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp3.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp10.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp10.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp11.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp11.us.FreeBSD.org/pub/FreeBSD/)
- [ftp://ftp15.us.FreeBSD.org/pub/FreeBSD/](ftp://ftp15.us.FreeBSD.org/pub/FreeBSD/)

FreeBSD 还可通过以下国家镜像站点的匿名 FTP 获取：阿根廷、澳大利亚、巴西、保加利亚、加拿大、中国、捷克共和国、丹麦、爱沙尼亚、芬兰、法国、德国、香港、匈牙利、冰岛、爱尔兰、日本、韩国、立陶宛、Amylonia、荷兰、新西兰、波兰、葡萄牙、罗马尼亚、俄罗斯、沙特阿拉伯、南非、斯洛伐克共和国、斯洛文尼亚、西班牙、瑞典、台湾、泰国、乌克兰和英国。

在尝试中央 FTP 站点之前，请先访问以下地址检查你所在区域的镜像：

`ftp://ftp.<yourdomain>.FreeBSD.org/pub/FreeBSD`

其他镜像站点将标记为 ftp2、ftp3 等。

有关 FreeBSD 镜像站点的更多信息可在以下地址找到：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)

有关安装 FreeBSD 的说明，请参见 FreeBSD 手册中的安装章节。它为新用户提供完整的安装演练，可在以下网址在线获取：

[http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/install.html)

## 致谢

许多公司捐赠了设备、网络访问或工时，为 FreeBSD 6.0 的发布工程活动提供资金支持，包括 FreeBSD 基金会、FreeBSD Systems、Hewlett-Packard、Yahoo!、Sentex Communications 和 SPARTA。

6.0-RELEASE 的发布工程团队包括：

| 姓名 | 职责 |
| :--- | :--- |
| Scott Long <[scottl@FreeBSD.org](mailto:scottl@FreeBSD.org)> | 发布工程，i386 和 AMD64 发行构建 |
| Ken Smith <[kensmith@FreeBSD.org](mailto:kensmith@FreeBSD.org)> | Sparc64 发行构建，镜像站点协调 |
| Robert Watson <[rwatson@FreeBSD.org](mailto:rwatson@FreeBSD.org)> | 发布工程，安全 |
| Doug White <[dwhite@FreeBSD.org](mailto:dwhite@FreeBSD.org)> | 发布工程 |
| Murray Stokely <[murray@FreeBSD.org](mailto:murray@FreeBSD.org)> | 发布工程 |
| Marcel Moolenaar <[marcel@FreeBSD.org](mailto:marcel@FreeBSD.org)> | ia64 发行构建 |
| Takahashi Yoshihiro <[nyan@FreeBSD.org](mailto:nyan@FreeBSD.org)> | pc98 发行构建 |
| Wilko Bulte <[wilko@FreeBSD.org](mailto:wilko@FreeBSD.org)> | Alpha 发行构建 |
| Peter Grehan <[grehan@FreeBSD.org](mailto:grehan@FreeBSD.org)> | PowerPC 发行构建 |
| Kris Kennaway <[kris@FreeBSD.org](mailto:kris@FreeBSD.org)> | 软件包构建 |
| Joe Marcus Clarke <[marcus@FreeBSD.org](mailto:marcus@FreeBSD.org)> | 软件包构建 |
| Colin Percival <[cperciva@FreeBSD.org](mailto:cperciva@FreeBSD.org)> | 安全官 |

## CD 映像校验和

### Alpha：

```sh
MD5 (6.0-RELEASE-alpha-bootonly.iso) = 98499535a511e85ae5afe4542b6fd7f3
MD5 (6.0-RELEASE-alpha-disc1.iso) = c8f316202b221035086a08709bc011a6
SHA256 (6.0-RELEASE-alpha-bootonly.iso) = 2fcc391dc123baaeaba34f4f925a22223f209d63260d9283d6ba77227bb23dbd
SHA256 (6.0-RELEASE-alpha-disc1.iso) = c71d06359a0dc0c6efb3aa9b40c80df62e359716454aaaf672556638b81b498a
```

### amd64：

```sh
MD5 (6.0-RELEASE-amd64-bootonly.iso) = 4328c66c900ef6e6ddc1daf9dd8b731f
MD5 (6.0-RELEASE-amd64-disc1.iso) = a4e427adaa2bfef868e2bc62d57fbf8d
MD5 (6.0-RELEASE-amd64-disc2.iso) = 2f46d344681c1a82b146b3ed1df68e61
SHA256 (6.0-RELEASE-amd64-bootonly.iso) = afa6eb02845185d1968cce02e752614394f8b9c09fc519ae1b61356c583d6df0
SHA256 (6.0-RELEASE-amd64-disc1.iso) = 449b08c98acc73508219e2a19de0787334fd9237123346b2c7949c3009540170
SHA256 (6.0-RELEASE-amd64-disc2.iso) = 25c3e3da1f2e0a0ecb8a23dd78f35f969cc17eba6072db6a41edab3ecfc2e2d4
```

### i386：

```sh
MD5 (6.0-RELEASE-i386-bootonly.iso) = d71afd22be9ea7fe28e026575cbbb878
MD5 (6.0-RELEASE-i386-disc1.iso) = cfe3c1a2b4991edd6a294ca9b422b9d5
MD5 (6.0-RELEASE-i386-disc2.iso) = 1003806d98cd60ba4b672f4ca546ced3
SHA256 (6.0-RELEASE-i386-bootonly.iso) = 97ee1c1ffc2774c1c2cdc63ed8820fd3aedf7f0b5bb6273b87e40a05e00b2d1f
SHA256 (6.0-RELEASE-i386-disc1.iso) = 0ad601dae704e941beb7d4617bf96b04055849a24835275c716f518eee7a12f1
SHA256 (6.0-RELEASE-i386-disc2.iso) = 1a82de4ff6733ee782da8df80cf66cf47266eefdb9f76cd19bf08063539c1aa0
```

### ia64：

```sh
MD5 (6.0-RELEASE-ia64-bootonly.iso) = 3246ae501dac0067d4085e216fcf376a
MD5 (6.0-RELEASE-ia64-disc1.iso) = e2fbb0e3b19a26e0b2e72bb8c13a57e9
MD5 (6.0-RELEASE-ia64-disc2.iso) = 2f5bbe94ec1438ecaa0b08915500d605
MD5 (6.0-RELEASE-ia64-livefs.iso) = cb227ea0e1db6873dbcb56249bf45418
SHA256 (6.0-RELEASE-ia64-bootonly.iso) = 9e6d502f32b5dc2cfc3d2af69d1512eb0476e6320851b3ecb5918977780c3cda
SHA256 (6.0-RELEASE-ia64-disc1.iso) = fd9aaee8417a1701ebc72db6cd86d15f23738e743149f8a8cb9f6547ab5f336d
SHA256 (6.0-RELEASE-ia64-disc2.iso) = 65618e4547ef7f5238a4987622d34e3f05200b4d6d9c0affbca8931b317197d1
SHA256 (6.0-RELEASE-ia64-livefs.iso) = 3e2e689318f05e9946ad24f443019256e73459bb2000be6b9aaf96c7ec1eaae8
```

### pc98：

```sh
MD5 (6.0-RELEASE-pc98-disc1.iso) = 5ec7737af58ed3a2618523721dc17cec
```

### powerpc：

```sh
MD5 (6.0-RELEASE-powerpc-bootonly.iso) = 09219f4db3d3b94528413901757d2e49
MD5 (6.0-RELEASE-powerpc-disc1.iso) = 2ad675f7e4010c51f173e6c636b18b76
SHA256 (6.0-RELEASE-powerpc-bootonly.iso) = 530db1240a5fc4ae4e91b589630ad74c04eab9113b752c0d101f8dc9d14236ba
SHA256 (6.0-RELEASE-powerpc-disc1.iso) = a7242065cca689d95c0c3611b1d8fdc38bb1c8b5207bc985289c46bcf75e7e00
```

### sparc64：

```sh
MD5 (6.0-RELEASE-sparc64-bootonly.iso) = cf6423fe3c344827fc4a0fb179e0e375
MD5 (6.0-RELEASE-sparc64-disc1.iso) = 5ef7031b720f18bad2e216fb373c8da7
MD5 (6.0-RELEASE-sparc64-disc2.iso) = 31045ae89c097003fe06f77d0ee97227
SHA256 (6.0-RELEASE-sparc64-bootonly.iso) = 17f1849d89bc98107bddc2b86c5b18f33dbc33351e388ea7003efadda6c575b4
SHA256 (6.0-RELEASE-sparc64-disc1.iso) = a212e35e8d016908ec9bc431c66c393ca7e43823aeb7b3333266420ef1b7380c
SHA256 (6.0-RELEASE-sparc64-disc2.iso) = 66ed27a2cb202b4249e00bad73609bfc4ffea4fcae8f941a30eb4b90bc0e43a9
```
