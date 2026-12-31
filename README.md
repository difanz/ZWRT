<img src="https://avatars.githubusercontent.com/u/53193414?s=200&v=4" alt="ImmortalWrt logo" width="120" height="120" align="right">

# ZWRT

**简体中文** | [English](README.en.md)

ZWRT 是一套第三方路由器固件，用于中兴 ZX279133、ZX279132、ZX279131 和 ZX279128 芯片的路由器与光猫。它基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 25.12，内核为 Linux 7.3.10。

项目仍在测试阶段。刷机前请先在[机型表](#支持机型与适配状态)里查自己的型号，再看[刷机安全须知](docs/flashing/README.md)。

[功能](#功能) · [测试进度](#测试进度) · [支持机型](#支持机型与适配状态) · [编译](#编译) · [文档](#文档) · [反馈与贡献](#反馈与贡献) · [致谢](#致谢) · [许可证](#许可证)

## 功能

- **硬件转发**：ZX279133 和 ZX279132 芯片内有网络处理器，上网流量由它转发，CPU 占用很低。支持 IPv4、IPv6、NAT、VLAN、PPPoE 和二层桥接。对应的开关是 OpenWrt 防火墙设置里的“硬件流量卸载”。硬件处理不了的连接会自动交给 CPU 转发。
- **光纤接入**：驱动支持 GPON、XG-PON、XGS-PON、1G-EPON 和 10G-EPON，实际可用的制式取决于机型。可以在网页上填写 LOID、SN 或 MAC 进行注册，查看光功率和温度。光模块的校准参数从本机的出厂分区读取。
- **FTTR 主网关**：FTTR 是用光纤连接各个房间的组网方式。部分机型可以通过光纤连接房间里的从光猫，并在网页上管理它们。
- **Wi-Fi 6 和 Wi-Fi 7**：使用开源驱动 `mt76` 和 `ath12k`。在 MT7916 等使用 `mt76` 的机型上，无线流量也可以由硬件转发；使用 `ath12k` 的机型目前由 CPU 转发。
- **硬件加密**：ZX279133 和 ZX279132 的加密引擎支持 AES、SM4、DES 等算法，可用于 IPsec 和 TLS。
- **限速和智能队列管理（SQM）**：由网络处理器完成，智能队列管理默认关闭。

ZX279131 和 ZX279128 是较早的芯片，使用各自独立的驱动，功能比上面列出的少。Z500（ZX279128）支持有线硬件转发，ZX279131 机型目前由 CPU 转发。

硬件转发由开源驱动 `kmod-nnp` 和网络处理器固件 `nnp-firmware` 共同完成。这份固件由本项目编写，只提供编译好的文件，不提供源码，使用条件见[许可证](#许可证)。

预装和可选的软件包见[软件包说明](docs/build-and-packages/packages-matrix.md)。

## 测试进度

主要测试机是中兴 G7615AV5（ZX279133，512 MiB 内存）。下面是项目自己的实验室结果，供参考：

| 项目 | 结果 |
| :--- | :--- |
| 有线 IPv4 | 上行 941 Mbps，下行 941 Mbps，CPU 软中断占用不到 1% |
| 有线 IPv6 | 上行 928 Mbps，下行 928 Mbps，CPU 软中断占用不到 1% |
| GPON 加 PPPoE | 上行 709 Mbps，下行 723 Mbps，受限于测试用的 PPPoE 服务器 |
| Wi-Fi（MT7916） | 约 884 Mbps，CPU 软中断占用约 3% |
| 硬件限速，设为 200 Mbps | 上行 182 Mbps，下行 181 Mbps |
| FTTR 从光猫 | 由硬件转发，测试中没有丢包 |

已知限制：

- 所有机型的**电话口都不能用**。
- ZX279132 机型还没有在当前版本上做完整的压力测试。
- 从部分 2.5G 口收到的 DS-Lite（IPv4 over IPv6）下行流量由 CPU 转发。
- PPPoE 重新拨号后，旧连接的硬件转发记录可能没有清除干净。
- NAT64，以及同时开启应用识别和代理时的大量连接，还没有专门测试。

## 支持机型与适配状态

| 状态 | 含义 |
| :--- | :--- |
| 已验证 | 可以刷入闪存长期使用，主要功能有真机测试记录 |
| 部分可用 | 可以刷入闪存，但有重要功能不能用或没有测试 |
| 测试中 | 可以生成刷机包，但真机测试还不完整，欢迎反馈 |
| 仅内存版 | 只能通过串口和 TFTP 加载到内存中试用，断电后回到出厂系统 |

状态只针对机型本身的主要功能，不包括 FTTR。

> [!WARNING]
> 大多数光猫第一次刷机需要拆机连接 3.3V TTL 串口。不要连接 `VCC` 引脚，不要擦写出厂校准分区。开始前请先阅读[刷机安全须知](docs/flashing/README.md)。

看表之前：

- 同一型号可能有多个硬件版本，可以用 vid 区分。vid 是出厂系统中的产品编号，在出厂系统的命令行执行 `cat /proc/capability/boardtype` 可以看到。
- “多制式光口”表示光模块支持多种 GPON 和 EPON 制式。“10G PON”表示支持 10G 光纤接入，具体制式还没有逐一确认。
- “改引导变量”是指第一次安装时，要在 U-Boot 中修改启动参数，具体命令见教程。
- 带 Wi-Fi 的机型大多还有一个不含无线软件包的编译选项，名称以 `-nowifi` 结尾。
- ZX279132 机型的 FTTR 需要一份 FPGA 文件。仓库不提供这份文件，需要用 `zte-fttr-fw-extract` 从自己设备的出厂固件中提取。这部分支持刚刚加入，仍在测试。

### 1. 路由器（没有光纤口）

| 机型 | 编译选项 | 芯片、内存和闪存 | 接口 | 状态和说明 | 安装 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 中兴 SR1010 | `zte_zxslc-sr1010` | ZX279133，512 MiB 内存，128 MiB 闪存 | 5×2.5G，1×USB | **已验证**。保留出厂时的双系统，可以切换回出厂固件。编译刷机包需要从本机提取引导文件。 | [教程](docs/flashing/ttl-flash-sr1010.md) |
| 中兴 SR1010（大空间布局） | `zte_zxslc-sr1010-max` | ZX279133，512 MiB 内存，128 MiB 闪存 | 5×2.5G，1×USB | **已验证**。与上一行是同一硬件。两个系统分区合并为一个，可用空间更大，但不能再切换回出厂系统。 | [教程](docs/flashing/ttl-flash-sr1010.md) |
| 中兴 问天 BE7200 MAX（SR7420） | `zte_zxslc-sr7420` | ZX279133，1 GiB 内存，256 MiB 闪存 | 1×10G SFP+，4×2.5G，1×USB，Wi-Fi 7（2×QCN6224） | **部分可用**。10G 光口和 Wi-Fi 7 已实测，2.5G 口的最高速度还没有测。编译刷机包需要从本机提取引导文件。 | [教程](docs/flashing/ttl-flash-sr7420.md)、[硬件说明](docs/flashing/sr7420.md) |
| 中兴 ZXHN Z500（电信版） | `zte_zxhn-z500` | ZX279128S，128 MiB 内存，128 MiB 闪存 | 3×1G，Wi-Fi 5（MT7613BE 和 MT7603E） | **部分可用**。有线转发、Wi-Fi 和刷机已实测。 | [教程](docs/flashing/ttl-flash-zxhn-z500.md) |

### 2. 有线光猫（没有 Wi-Fi）

| 机型 | 编译选项 | 芯片、内存和闪存 | 接口 | 状态和说明 | 安装 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 星网锐捷 SG350H（兼容 SG351、SG350 v1.1） | `star_sg350h` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G，2×USB | **已验证**。不用改引导变量。 | [教程](docs/flashing/ttl-flash-sg350h.md) |
| 中移铁通 HX5-9saLite（F627 V6.0） | `cmdc_hx5-9salite` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G，2×USB | **已验证**。不用改引导变量。 | [教程](docs/flashing/ttl-flash-hx5-9salite.md) |
| 创维 SK-D840N（移动版，vid 5） | `skyworth_sk-d840n` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB | **已验证**。不用改引导变量。 | [教程](docs/flashing/ttl-flash-sk-d840n.md) |
| 创维 SK-D840L（电信版，vid 5） | `skyworth_sk-d840l` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G，2×USB | **已验证**。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-sk-d840l.md) |
| 中兴 F7005MV3（移动版） | `zte_f7005mv3` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G，2×USB | **已验证**。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-f7005mv3.md) |
| 中兴 F7005TV3（电信版，vid 4） | `zte_f7005tv3` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G | **已验证**。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-f7005tv3.md) |
| 星网锐捷 SG651H | `star_sg651h` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 3×1G，1×USB | **已验证**。首次安装要改引导变量。 | [通用说明](docs/flashing/README.md) |
| 创维 SK-D841N（移动版，带电话口） | `skyworth_sk-d841n` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB | **已验证**。刷机和光纤拨号已实测。不用改引导变量。 | [通用说明](docs/flashing/README.md) |
| 中兴 F7015TV3（电信版，vid 1） | `zte_f7015tv3` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 3×1G | **部分可用**。网口和光口已实测，部分指示灯还没有核对。内核分区位置与其他机型不同，安装前请看教程。 | [教程](docs/flashing/ttl-flash-f7015tv3.md) |
| 中兴 F7015MV3（移动版，vid 2） | `zte_f7015mv3` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB | **测试中**。还没有真机测试记录。首次安装要改引导变量。 | [通用说明](docs/flashing/README.md) |
| 中兴 F7015UV3b（联通版，vid 80） | `zte_f7015uv3b` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB | **测试中**。已有用户在真机上使用，但测试记录不完整，指示灯没有核对。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-f7015uv3b.md) |

### 3. 带 Wi-Fi 的光猫和 FTTR 主网关

| 机型 | 编译选项 | 芯片、内存和闪存 | 接口 | 状态和说明 | 安装 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 中兴 G7615AV5（vid 104） | `zte_g7615av5` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **已验证**。项目的主要测试机。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-g7615av5.md) |
| 中兴 G7716V6 | `zte_g7716v6` | ZX279133，1 GiB 内存，256 MiB 闪存 | 10G PON，1×2.5G + 3×1G，2×USB，Wi-Fi 7（QCN9224），FTTR 光口 | **已验证**。光纤、Wi-Fi 和 FTTR 已实测。Wi-Fi 流量由 CPU 转发。 | [通用说明](docs/flashing/README.md) |
| 中国移动 FXM6000 | `cmcc_fxm6000` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **已验证**。不用改引导变量。 | [教程](docs/flashing/ttl-flash-fxm6000.md) |
| 中兴 F7615MV3（移动版，vid 29） | `zte_f7615mv3` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **已验证**。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-f7615mv3.md) |
| 中兴 F7615MV30（移动版，vid 83） | `zte_f7615mv30` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **已验证**。首次安装要改引导变量。 | [通用说明](docs/flashing/README.md) |
| 创维 SK-D847N（移动版，vid 2） | `skyworth_sk-d847n` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **已验证**。不用改引导变量。 | [教程](docs/flashing/ttl-flash-sk-d847n.md) |
| 创维 SK-D849N（移动版，vid 2） | `skyworth_sk-d849n-cm` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **已验证**。不用改引导变量。 | [教程](docs/flashing/ttl-flash-sk-d849n-cm.md) |
| 中兴 G100P-17N3（256 MiB 闪存，vid 10） | `zte_g100p-17n3-256m` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 4×1G，2×USB，Wi-Fi 7（MT7993），FTTR 光口 | **已验证**。不能与 512 MiB 闪存版混用固件。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-g100p-17n3-256m.md) |
| 中兴 G7615A（vid 139） | `zte_g7615a` | ZX279132，512 MiB 内存，256 MiB 闪存 | XG-PON、GPON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **已验证**。需要先安装 Syzygy U-Boot。 | [教程](docs/flashing/ttl-flash-g7615.md) |
| 中兴 G301（vid 163） | `zte_g301` | ZX279132，1 GiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 3×1G，1×USB，Wi-Fi 6（MT7916） | **已验证**。XG-PON 拨号、Wi-Fi 和刷机已实测，需要先安装 [`zwrt-uboot`](https://github.com/1948067484/zwrt-uboot)。默认不含 FTTR 软件包。 | [通用说明](docs/flashing/README.md) |
| 中兴 G7615TV2（电信版，vid 162） | `zte_g7615tv2` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，1×USB，Wi-Fi 6（MT7916），FTTR 光口 | **已验证**。刷机、10G-EPON 拨号、2.5G 口、Wi-Fi 和 FTTR 已实测。首次安装要改引导变量。 | [参考 G7615V2 教程](docs/flashing/ttl-flash-g7615v2.md) |
| 中兴 F7615UV3b（联通版，vid 63） | `zte_f7615uv3b` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **已验证**。光纤、网口和 Wi-Fi 已实测。FTTR 光口还不支持。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-f7615uv3b.md) |
| 中兴 G7615（联通版 vid 57、117，电信版 vid 105、141） | `zte_g7615` | ZX279132，512 MiB 内存，256 MiB 闪存 | 10G PON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **已验证**。刷机、光纤拨号和有线上网已实测。需要先安装 Syzygy U-Boot。联通 vid 117 版的光口不支持 GPON。 | [教程](docs/flashing/ttl-flash-g7615.md) |
| 中兴 G100（vid 75） | `zte_g100` | ZX279132，1 GiB 内存，512 MiB 闪存 | XG-PON、GPON，4×1G，1×10G SFP+，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **已验证**。刷机和冷启动已实测，需要先安装 [`zwrt-uboot`](https://github.com/1948067484/zwrt-uboot)。FTTR 需要从本机出厂固件提取 FPGA 文件，从光猫能注册但还不能完成配置，见 [#776](https://github.com/fxfall/ZWRT/issues/776)。 | [通用说明](docs/flashing/README.md) |
| 中移铁通 HX5-FM1Pro（vid 155，Syzygy 分区） | `cmdc_hx5-fm1pro` | ZX279132，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **部分可用**。**当前版本 Wi-Fi 不能用**，见 [#730](https://github.com/fxfall/ZWRT/issues/730)。光纤、网口和刷机已实测。需要先安装 Syzygy U-Boot，不能与下一行混用固件。 | [教程](docs/flashing/ttl-flash-g7615.md) |
| 中兴 HX5-FM1Pro（移动版，vid 155） | `zte_hx5_fm1pro` | ZX279132，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **部分可用**。与上一行硬件相同，分区不同，Wi-Fi 可能有同样的问题。光纤上网已实测。设备自带的引导程序会校验签名，需要配合 BootWeb 或其他引导程序。 | [通用说明](docs/flashing/README.md) |
| 中兴 G7715V5（移动版） | `zte_g7715v5` | ZX279133，512 MiB 内存，256 MiB 闪存 | 10G PON，1×2.5G + 3×1G，2×USB，Wi-Fi 7（QCN9224），FTTR 光口 | **部分可用**。光纤、网口和 USB 已实测。**Wi-Fi 和 FTTR 目前不能用**。 | [教程](docs/flashing/ttl-flash-g7715v5.md) |
| 中移铁通 DCMG150 | `cmdc_dcmg150` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、GPON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **部分可用**。刷机和冷启动已实测，光纤注册和 FTTR 还没有。请先看教程中的“已知问题”。 | [教程](docs/flashing/ttl-flash-dcmg150.md) |
| 中兴 G7615V2（vid 77） | `zte_g7615v2` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **部分可用**。光纤和 FTTR 已实测，但部分批次的光模块（例如移动版的 TSO40402）还不能用，见 [#675](https://github.com/fxfall/ZWRT/issues/675)。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-g7615v2.md) |
| 中兴 G1615（移动版，vid 57） | `zte_g1615-cmcc` | ZX279133，512 MiB 内存，256 MiB 闪存 | GPON，1×2.5G + 1×1G，Wi-Fi 6（MT7916） | **测试中**。刷机和 GPON 注册已实测。首次安装要改引导变量。 | [通用说明](docs/flashing/README.md) |
| 创维 SK-D849L（移动版，vid 0） | `skyworth_sk-d849l` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，4×1G，2×USB，Wi-Fi 6（MT7916） | **测试中**。网口、Wi-Fi 和 USB 已实测，光纤还没有。不用改引导变量。 | [教程](docs/flashing/ttl-flash-sk-d849l.md) |
| 中兴 F7615TV3（电信版，vid 142） | `zte_f7615tv3` | ZX279133，512 MiB 内存，256 MiB 闪存 | 多制式光口，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **测试中**。光纤拨号和 Wi-Fi 已实测。这个型号有两种出厂分区布局，当前固件只对应 `parameter tags` 为 2 MiB 的一种；4 MiB 的机器请先看 [#734](https://github.com/fxfall/ZWRT/issues/734)。 | [通用说明](docs/flashing/README.md) |
| 中兴 G7606V6（联通版，vid 187） | `zte_g7606v6` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON、10G-EPON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **测试中**。FTTR 已实测，10G-EPON 光模块校准的修复还没有复测。不支持 GPON。首次安装要改引导变量。 | [通用说明](docs/flashing/README.md) |
| 创维 SK-D849N（联通版，vid 2） | `skyworth_sk-d849n-cu` | ZX279133，512 MiB 内存，256 MiB 闪存 | 10G PON，1×2.5G + 3×1G，2×USB | **测试中**。网口和指示灯已实测。部分批次带 MT7916 无线卡，需要自己选上无线软件包。首次安装要改引导变量。 | [教程](docs/flashing/ttl-flash-sk-d849n-cu.md) |
| 中兴 G7611V2（vid 81） | `zte_g7611v2` | ZX279133，512 MiB 内存，256 MiB 闪存 | 10G PON，4×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **仅内存版**。已在真机上运行，刷入闪存还没有验证。 | [通用说明](docs/flashing/README.md) |
| 星网锐捷 SG659HZ（联通版） | `star_sg659hz` | ZX279133，512 MiB 内存，256 MiB 闪存 | XG-PON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916） | **仅内存版**。有线上网已实测，Wi-Fi 还有问题，见 [#835](https://github.com/fxfall/ZWRT/issues/835)。 | [通用说明](docs/flashing/README.md) |
| 中兴 G100S-17N3、G100P-17N3（512 MiB 闪存） | `zte_g100s-17n3` | ZX279133，512 MiB 内存，512 MiB 闪存 | XG-PON，1×2.5G + 4×1G，2×USB，Wi-Fi 7（MT7993），FTTR 光口 | **仅内存版**。不能用于 256 MiB 闪存版的 G100P。 | [通用说明](docs/flashing/README.md) |
| 中兴 G100L-17N5（vid 3） | `zte_g100l-17n5` | ZX279133，1 GiB 内存，256 MiB 闪存 | 10G PON，1×2.5G + 3×1G，2×USB，Wi-Fi 7（MT7993），FTTR 光口 | **仅内存版**。内存版已在真机上启动。全部闪存分区为只读。 | [通用说明](docs/flashing/README.md) |
| 中兴 G100L（联通版，vid 77） | `zte_g100l-cu` | ZX279133，512 MiB 内存，256 MiB 闪存 | 10G PON，1×2.5G + 3×1G，2×USB，Wi-Fi 6（MT7916），FTTR 光口 | **仅内存版**。根据出厂系统中读取的硬件信息适配，指示灯和按键没有核对。 | [通用说明](docs/flashing/README.md) |

### 4. ZX279131 光猫

| 机型 | 编译选项 | 芯片、内存和闪存 | 接口 | 状态和说明 | 安装 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 锐捷 T60G | `ruijie_t60g` | ZX279131，512 MiB 内存，256 MiB 闪存 | XG-PON，4×1G | **部分可用**。XG-PON 注册和刷机已实测，流量由 CPU 转发。系统从内存运行，`/etc` 下的配置保存在闪存。 | [通用说明](docs/flashing/README.md) |
| 中兴 F4610U | `zte_f4610u` | ZX279131，512 MiB 内存，256 MiB 闪存 | 10G-EPON，4×1G，2×USB，Wi-Fi 6（MT7916D） | **仅内存版**。已在真机上启动，10G-EPON 还不能上网。 | [通用说明](docs/flashing/README.md) |
| 中兴 F7610U | `zte_f7610u` | ZX279131，512 MiB 内存，256 MiB 闪存 | 10G PON，4×1G，2×USB，Wi-Fi 6（MT7916D） | **仅内存版**。还没有真机测试记录。 | [通用说明](docs/flashing/README.md) |
| 中兴 F7610M0 | `zte_f7610m0` | ZX279131，512 MiB 内存，256 MiB 闪存 | 10G PON，4×1G，2×USB，Wi-Fi 6（MT7916D） | **仅内存版**。还没有真机测试记录。 | [通用说明](docs/flashing/README.md) |

## 编译

先按[编译指南](docs/build-and-packages/build-guide.md)安装依赖，然后执行：

```bash
./scripts/feeds update -a
./scripts/feeds install -a

make menuconfig    # 选择机型

make download -j$(nproc)
make -j$(nproc)
```

编译好的固件在 `bin/targets/` 目录下。文件名含 `initramfs` 的是内存版，用于试用和救援；含 `sysupgrade` 的是刷机包。

SR1010（保留双系统的版本）和 SR7420 的刷机包需要从自己的设备中提取引导文件，步骤见 [SR1010 教程](docs/flashing/ttl-flash-sr1010.md)和 [SR7420 说明](docs/flashing/sr7420.md)。缺少这些文件时不会生成刷机包。

## 文档

- [刷机安全须知和各机型教程](docs/flashing/README.md)
- [编译指南](docs/build-and-packages/build-guide.md)
- [软件包说明](docs/build-and-packages/packages-matrix.md)
- [自检和排障](docs/diagnostics/selftest-and-troubleshooting.md)
- [新机型适配和 PR 规范](docs/development/new-device-and-pr-guide.md)

## 反馈与贡献

提交 Issue 前，请先通过 SSH 运行下面的命令，把输出的文字贴进 Issue，不要只发截图：

```bash
cat /etc/os-release && uname -a
zwrt-ppu-selftest --all
zwrt-ppu-selftest --all --json
/usr/sbin/nnp_direct_ft_selftest.sh 2>/dev/null
cat /sys/kernel/debug/nnp/status /sys/kernel/debug/nnp/tables /sys/kernel/debug/nnp/ft_stats /sys/kernel/debug/nnp/ext_hooks 2>/dev/null
dmesg | grep -Ei 'zx27913|nnp|npu|ppu|pon|woe|wed|warn|bug|oops|panic' | tail -n 80
```

> [!IMPORTANT]
> 发布前请遮住光猫 SN、LOID、密码、PPPoE 账号、公网 IP 和 MAC 地址后三段。不要上传未处理的 `parameter tags` 分区或整片闪存备份。

欢迎提交新机型、修复和改进。新机型通常只需要一个 `.dts` 和一个 `.mk` 文件；出厂的引导和校准分区必须设为只读，没有在真机上验证过写闪存的机型只能生成内存版。其他要求见 [PR 规范](docs/development/new-device-and-pr-guide.md)。

## 致谢

- [OpenWrt](https://openwrt.org/) 和 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- Linux 内核的网络和无线驱动开发者，特别是 `mac80211`、`mt76` 和 `ath12k`
- [coolsnowwolf（Lean）](https://github.com/coolsnowwolf)在开发过程中的指导
- [@0x5826](https://github.com/0x5826) 的 [openwrt-packages-extras](https://github.com/0x5826/openwrt-packages-extras)，[`luci-app-flowproxy`](package/fxfall/luci-app-flowproxy/README.md) 的设计来源于此
- [Netfilter / nftables](https://netfilter.org/)、`iproute2`、`iputils`、`cURL`，以及各公开 GeoIP、Chnroute、AdBlock 规则的维护者
- prpl Foundation 的 `prplMesh`，以及 Andrei Ovcharenko 的 OpenWrt 打包工作
- `msd_lite`、`rtp2httpd`、OpenAppFilter
- `luci-theme-design`、AeroWRT（`luci-theme-aerowrt`）、`luci-theme-argon`
- Syzygy U-Boot，为 ZX279132 机型提供引导程序
- 早期研究这些芯片的引脚、分区和光模块校准并公开资料的开发者

代码和机型适配的贡献者（排名不分先后）：

`vhu231`、`39moe`、`1948067484`、`cc201008`、`Heroicus`、`zhoufla`、`epyc66`、`gcshr`、`nKsyn`、`Nattsu39`、`ASDguy9527`、`deepsleepv4`、`fan0312`、`oyy321`、`danbao`、`Kikoch`、`Opnwall`、`sanwupro`、`sy1989`、`xiaoxiaozhou-zcx`、`YangHaoNing-CN`、`Aabandon`、`Adams`、`aybru`、`ccqwertyui`、`cheneylaw`、`DickDock`、`DreamLighter`、`fang`、`Morrowind`、`MousenIvan`、`OCEagle`、`oneshu`、`sKyissKy`、`wyd19841002-create`、`xe5700`、`yousalovehanser`、`YuZu`（`柚子`）、`Zlion-Y`。

也感谢所有参与真机测试和反馈问题的用户。

## 许可证

- **代码**：内核驱动、补丁、设备树、工具和 LuCI 插件采用 [GPL-2.0-only](COPYING)。仓库里的第三方软件包使用各自的许可证。
- **网络处理器固件**：`package/firmware/zte/files/nnp/` 下的 `nnp.bin` 和 `nnp-eth.bin` 由本项目编写，不含设备厂商的代码，单独适用 [ZWRT NNP 固件许可](package/firmware/zte/LICENSE.nnp-firmware)。可以随 ZWRT 免费用于非商业用途并原样分发；禁止商业使用、修改和反编译。
- **设备厂商的文件**：本仓库不提供中兴等设备厂商的固件和引导程序。需要这些文件时，请只从自己合法拥有的设备中提取，并仅用于个人、合法的非商业用途。

ZWRT 与中兴通讯及任何运营商、设备厂商没有关联，也未获得其授权或认可。文中的产品名和商标归各自权利人所有。刷机风险自负，并请遵守当地法律和运营商的入网规定。
