<img src="https://avatars.githubusercontent.com/u/53193414?s=200&v=4" alt="ImmortalWrt logo" width="120" height="120" align="right">

# ZWRT

[简体中文](README.md) | **English**

ZWRT is third-party firmware for routers and PON gateways built on ZTE's ZX279133, ZX279132, ZX279131 and ZX279128 chips. It is based on [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 25.12 with Linux 7.3.10.

The project is still in testing. Before you flash anything, find your model in the [device tables](#supported-devices) and read the [flashing safety rules](docs/flashing/README.en.md).

[Features](#features) · [Test status](#test-status) · [Supported devices](#supported-devices) · [Building](#building) · [Documentation](#documentation) · [Bugs and contributions](#bugs-and-contributions) · [Credits](#credits) · [License](#license)

## Features

- **Hardware forwarding**: the ZX279133 and ZX279132 contain a network processor that forwards internet traffic with little CPU load. It handles IPv4, IPv6, NAT, VLAN, PPPoE and layer 2 bridging. It is switched on and off with the "hardware flow offloading" option in OpenWrt's firewall settings. Connections the hardware cannot handle are forwarded by the CPU.
- **Fibre access**: the driver supports GPON, XG-PON, XGS-PON, 1G-EPON and 10G-EPON. Which of these you can use depends on the device. The web interface covers registration by LOID, SN or MAC and shows optical power and temperature. Calibration data for the optical module is read from the device's own factory partitions.
- **FTTR main gateway**: FTTR (fibre to the room) connects the rooms of a home over fibre. Some devices can serve slave ONUs in other rooms, which you manage in the web interface.
- **Wi-Fi 6 and Wi-Fi 7**: provided by the open-source `mt76` and `ath12k` drivers. On devices that use `mt76`, such as those with the MT7916, Wi-Fi traffic can be forwarded in hardware as well. On `ath12k` devices the CPU forwards it for now.
- **Hardware encryption**: the crypto engine of the ZX279133 and ZX279132 supports AES, SM4, DES and other algorithms and can be used for IPsec and TLS.
- **Rate limiting and smart queue management (SQM)**: done by the network processor. Smart queue management is off by default.

The ZX279131 and ZX279128 are older chips with their own separate drivers and fewer features than listed above. The Z500 (ZX279128) forwards wired traffic in hardware. On ZX279131 devices the CPU forwards it for now.

Hardware forwarding needs the open-source driver `kmod-nnp` and the network processor firmware `nnp-firmware`. This firmware was written by the project and is available only as compiled files, without source code. See [License](#license) for the terms.

For the installed and optional packages, see the [package list](docs/build-and-packages/packages-matrix.en.md).

## Test status

The main test device is the ZTE G7615AV5 (ZX279133, 512 MiB RAM). These are the project's own lab results, for reference:

| Test | Result |
| :--- | :--- |
| Wired IPv4 | 941 Mbps up, 941 Mbps down, under 1% CPU time in soft interrupts |
| Wired IPv6 | 928 Mbps up, 928 Mbps down, under 1% CPU time in soft interrupts |
| GPON with PPPoE | 709 Mbps up, 723 Mbps down, limited by the PPPoE server used in the test |
| Wi-Fi (MT7916) | about 884 Mbps, about 3% CPU time in soft interrupts |
| Hardware rate limit set to 200 Mbps | 182 Mbps up, 181 Mbps down |
| FTTR slave ONU | forwarded in hardware, no packet loss in the test |

Known limitations:

- **Telephone ports do not work** on any device.
- ZX279132 devices have not had a full stress test on the current version.
- DS-Lite (IPv4 over IPv6) downstream traffic received on some 2.5G ports is forwarded by the CPU.
- After PPPoE reconnects, hardware forwarding entries of the old connection may be left behind.
- NAT64 has not been tested separately, nor have large numbers of connections with application detection and a proxy both enabled.

## Supported devices

| Status | Meaning |
| :--- | :--- |
| Verified | Can be installed to flash for daily use; the main functions have hardware test records |
| Partly working | Can be installed to flash, but an important function does not work or has not been tested |
| In testing | A flashable image can be built, but hardware testing is incomplete; reports are welcome |
| RAM image only | Can only be loaded into RAM over a serial console and TFTP; the factory system returns after a power cycle |

The status covers the main functions of the device itself, not FTTR.

> [!WARNING]
> Most PON gateways must be opened and connected to a 3.3V TTL serial adapter for the first installation. Do not connect the `VCC` pin, and never erase or write the factory calibration partitions. Read the [flashing safety rules](docs/flashing/README.en.md) before you start.

Before you use the tables:

- One model may exist in several hardware versions, told apart by their vid. The vid is the product number in the factory system. Run `cat /proc/capability/boardtype` on the factory system's command line to see it.
- "Multi-mode PON" means that the optical module supports several GPON and EPON modes. "10G PON" means that 10G fibre access is supported, but the individual modes have not all been confirmed.
- "Boot variables" are startup settings that you change in U-Boot during the first installation. The guides list the commands.
- Most devices with Wi-Fi also have a build profile without the Wi-Fi packages. Its name ends in `-nowifi`.
- FTTR on ZX279132 devices needs an FPGA file. The repository does not provide it; extract it from your own device's factory firmware with `zte-fttr-fw-extract`. This support is new and still being tested.

### 1. Routers (no fibre port)

| Device | Build profile | Chip, RAM and flash | Interfaces | Status and notes | Installation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ZTE SR1010 | `zte_zxslc-sr1010` | ZX279133, 512 MiB RAM, 128 MiB flash | 5×2.5G, 1×USB | **Verified**. Keeps the factory dual-system layout, so you can switch back to factory firmware. Building a flashable image needs boot files extracted from your own device. | [Guide](docs/flashing/ttl-flash-sr1010.md) (Chinese) |
| ZTE SR1010 (large storage layout) | `zte_zxslc-sr1010-max` | ZX279133, 512 MiB RAM, 128 MiB flash | 5×2.5G, 1×USB | **Verified**. Same hardware as the row above. The two system partitions are merged for more space, and there is no factory system left to switch back to. | [Guide](docs/flashing/ttl-flash-sr1010.md) (Chinese) |
| ZTE BE7200 MAX (SR7420) | `zte_zxslc-sr7420` | ZX279133, 1 GiB RAM, 256 MiB flash | 1×10G SFP+, 4×2.5G, 1×USB, Wi-Fi 7 (2×QCN6224) | **Partly working**. The 10G port and Wi-Fi 7 have been tested; top speed of the 2.5G ports has not. Building a flashable image needs boot files extracted from your own device. | [Guide](docs/flashing/ttl-flash-sr7420.md), [hardware notes](docs/flashing/sr7420.md) (Chinese) |
| ZTE ZXHN Z500 (China Telecom) | `zte_zxhn-z500` | ZX279128S, 128 MiB RAM, 128 MiB flash | 3×1G, Wi-Fi 5 (MT7613BE and MT7603E) | **Partly working**. Wired forwarding, Wi-Fi and flashing have been tested. | [Guide](docs/flashing/ttl-flash-zxhn-z500.md) (Chinese) |

### 2. Wired PON gateways (no Wi-Fi)

| Device | Build profile | Chip, RAM and flash | Interfaces | Status and notes | Installation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| STAR SG350H (also SG351, SG350 v1.1) | `star_sg350h` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G, 2×USB | **Verified**. No boot variable changes. | [Guide](docs/flashing/ttl-flash-sg350h.md) (Chinese) |
| CMDC HX5-9saLite (F627 V6.0) | `cmdc_hx5-9salite` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G, 2×USB | **Verified**. No boot variable changes. | [Guide](docs/flashing/ttl-flash-hx5-9salite.md) (Chinese) |
| Skyworth SK-D840N (China Mobile, vid 5) | `skyworth_sk-d840n` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB | **Verified**. No boot variable changes. | [Guide](docs/flashing/ttl-flash-sk-d840n.md) (Chinese) |
| Skyworth SK-D840L (China Telecom, vid 5) | `skyworth_sk-d840l` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G, 2×USB | **Verified**. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-sk-d840l.md) (Chinese) |
| ZTE F7005MV3 (China Mobile) | `zte_f7005mv3` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G, 2×USB | **Verified**. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-f7005mv3.md) (Chinese) |
| ZTE F7005TV3 (China Telecom, vid 4) | `zte_f7005tv3` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G | **Verified**. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-f7005tv3.md) (Chinese) |
| STAR SG651H | `star_sg651h` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 3×1G, 1×USB | **Verified**. Boot variables must be changed on first install. | [General notes](docs/flashing/README.en.md) |
| Skyworth SK-D841N (China Mobile, with phone port) | `skyworth_sk-d841n` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB | **Verified**. Flashing and fibre with PPPoE have been tested. No boot variable changes. | [General notes](docs/flashing/README.en.md) |
| ZTE F7015TV3 (China Telecom, vid 1) | `zte_f7015tv3` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 3×1G | **Partly working**. Ethernet and fibre have been tested; some LEDs have not been checked. The kernel partition is at a different place than on other models, so read the guide first. | [Guide](docs/flashing/ttl-flash-f7015tv3.md) (Chinese) |
| ZTE F7015MV3 (China Mobile, vid 2) | `zte_f7015mv3` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB | **In testing**. No hardware test record yet. Boot variables must be changed on first install. | [General notes](docs/flashing/README.en.md) |
| ZTE F7015UV3b (China Unicom, vid 80) | `zte_f7015uv3b` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB | **In testing**. In use on real hardware, but test records are incomplete and the LEDs have not been checked. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-f7015uv3b.md) (Chinese) |

### 3. PON gateways with Wi-Fi and FTTR main gateways

| Device | Build profile | Chip, RAM and flash | Interfaces | Status and notes | Installation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ZTE G7615AV5 (vid 104) | `zte_g7615av5` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Verified**. The main test device. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-g7615av5.md) (Chinese) |
| ZTE G7716V6 | `zte_g7716v6` | ZX279133, 1 GiB RAM, 256 MiB flash | 10G PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 7 (QCN9224), FTTR port | **Verified**. Fibre, Wi-Fi and FTTR have been tested. Wi-Fi traffic is forwarded by the CPU. | [General notes](docs/flashing/README.en.md) |
| China Mobile FXM6000 | `cmcc_fxm6000` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Verified**. No boot variable changes. | [Guide](docs/flashing/ttl-flash-fxm6000.md) (Chinese) |
| ZTE F7615MV3 (China Mobile, vid 29) | `zte_f7615mv3` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **Verified**. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-f7615mv3.md) (Chinese) |
| ZTE F7615MV30 (China Mobile, vid 83) | `zte_f7615mv30` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **Verified**. Boot variables must be changed on first install. | [General notes](docs/flashing/README.en.md) |
| Skyworth SK-D847N (China Mobile, vid 2) | `skyworth_sk-d847n` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **Verified**. No boot variable changes. | [Guide](docs/flashing/ttl-flash-sk-d847n.md) (Chinese) |
| Skyworth SK-D849N (China Mobile, vid 2) | `skyworth_sk-d849n-cm` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **Verified**. No boot variable changes. | [Guide](docs/flashing/ttl-flash-sk-d849n-cm.md) (Chinese) |
| ZTE G100P-17N3 (256 MiB flash, vid 10) | `zte_g100p-17n3-256m` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 4×1G, 2×USB, Wi-Fi 7 (MT7993), FTTR port | **Verified**. Do not use images for the 512 MiB flash version. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-g100p-17n3-256m.md) (Chinese) |
| ZTE G7615A (vid 139) | `zte_g7615a` | ZX279132, 512 MiB RAM, 256 MiB flash | XG-PON, GPON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Verified**. Needs Syzygy U-Boot installed first. | [Guide](docs/flashing/ttl-flash-g7615.md) (Chinese) |
| ZTE G301 (vid 163) | `zte_g301` | ZX279132, 1 GiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 3×1G, 1×USB, Wi-Fi 6 (MT7916) | **Verified**. XG-PON with PPPoE, Wi-Fi and flashing have been tested; [`zwrt-uboot`](https://github.com/1948067484/zwrt-uboot) must be installed first. FTTR packages are not included by default. | [General notes](docs/flashing/README.en.md) |
| ZTE G7615TV2 (China Telecom, vid 162) | `zte_g7615tv2` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 1×USB, Wi-Fi 6 (MT7916), FTTR port | **Verified**. Flashing, 10G-EPON with PPPoE, the 2.5G port, Wi-Fi and FTTR have been tested. Boot variables must be changed on first install. | [See the G7615V2 guide](docs/flashing/ttl-flash-g7615v2.md) (Chinese) |
| ZTE F7615UV3b (China Unicom, vid 63) | `zte_f7615uv3b` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **Verified**. Fibre, Ethernet and Wi-Fi have been tested. The FTTR port is not supported yet. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-f7615uv3b.md) (Chinese) |
| ZTE G7615 (China Unicom vid 57 and 117, China Telecom vid 105 and 141) | `zte_g7615` | ZX279132, 512 MiB RAM, 256 MiB flash | 10G PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Verified**. Flashing, fibre with PPPoE and wired access have been tested. Needs Syzygy U-Boot installed first. The China Unicom vid 117 version has no GPON support. | [Guide](docs/flashing/ttl-flash-g7615.md) (Chinese) |
| ZTE G100 (vid 75) | `zte_g100` | ZX279132, 1 GiB RAM, 512 MiB flash | XG-PON, GPON, 4×1G, 1×10G SFP+, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Verified**. Flashing and cold boot have been tested; [`zwrt-uboot`](https://github.com/1948067484/zwrt-uboot) must be installed first. FTTR needs an FPGA file extracted from your own factory firmware; slave ONUs register but cannot be configured yet, see [#776](https://github.com/fxfall/ZWRT/issues/776). | [General notes](docs/flashing/README.en.md) |
| CMDC HX5-FM1Pro (vid 155, Syzygy layout) | `cmdc_hx5-fm1pro` | ZX279132, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Partly working**. **Wi-Fi does not work in the current version**, see [#730](https://github.com/fxfall/ZWRT/issues/730). Fibre, Ethernet and flashing have been tested. Needs Syzygy U-Boot installed first. Do not mix images with the next row. | [Guide](docs/flashing/ttl-flash-g7615.md) (Chinese) |
| ZTE HX5-FM1Pro (China Mobile, vid 155) | `zte_hx5_fm1pro` | ZX279132, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Partly working**. Same hardware as the row above with a different flash layout; Wi-Fi may have the same problem. Internet over fibre has been tested. The factory bootloader checks signatures, so BootWeb or another bootloader is needed. | [General notes](docs/flashing/README.en.md) |
| ZTE G7715V5 (China Mobile) | `zte_g7715v5` | ZX279133, 512 MiB RAM, 256 MiB flash | 10G PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 7 (QCN9224), FTTR port | **Partly working**. Fibre, Ethernet and USB have been tested. **Wi-Fi and FTTR do not work yet**. | [Guide](docs/flashing/ttl-flash-g7715v5.md) (Chinese) |
| CMDC DCMG150 | `cmdc_dcmg150` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, GPON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Partly working**. Flashing and cold boot have been tested; fibre registration and FTTR have not. See the known issues in the guide. | [Guide](docs/flashing/ttl-flash-dcmg150.md) (Chinese) |
| ZTE G7615V2 (vid 77) | `zte_g7615v2` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **Partly working**. Fibre and FTTR have been tested, but some optical modules, such as the TSO40402 in China Mobile units, do not work yet, see [#675](https://github.com/fxfall/ZWRT/issues/675). Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-g7615v2.md) (Chinese) |
| ZTE G1615 (China Mobile, vid 57) | `zte_g1615-cmcc` | ZX279133, 512 MiB RAM, 256 MiB flash | GPON, 1×2.5G + 1×1G, Wi-Fi 6 (MT7916) | **In testing**. Flashing and GPON registration have been tested. Boot variables must be changed on first install. | [General notes](docs/flashing/README.en.md) |
| Skyworth SK-D849L (China Mobile, vid 0) | `skyworth_sk-d849l` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 4×1G, 2×USB, Wi-Fi 6 (MT7916) | **In testing**. Ethernet, Wi-Fi and USB have been tested; fibre has not. No boot variable changes. | [Guide](docs/flashing/ttl-flash-sk-d849l.md) (Chinese) |
| ZTE F7615TV3 (China Telecom, vid 142) | `zte_f7615tv3` | ZX279133, 512 MiB RAM, 256 MiB flash | Multi-mode PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **In testing**. Fibre with PPPoE and Wi-Fi have been tested. This model has two factory flash layouts and the current image matches only the one with a 2 MiB `parameter tags` partition. If yours is 4 MiB, read [#734](https://github.com/fxfall/ZWRT/issues/734) first. | [General notes](docs/flashing/README.en.md) |
| ZTE G7606V6 (China Unicom, vid 187) | `zte_g7606v6` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 10G-EPON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **In testing**. FTTR has been tested; a fix for 10G-EPON optical calibration has not been retested. No GPON support. Boot variables must be changed on first install. | [General notes](docs/flashing/README.en.md) |
| Skyworth SK-D849N (China Unicom, vid 2) | `skyworth_sk-d849n-cu` | ZX279133, 512 MiB RAM, 256 MiB flash | 10G PON, 1×2.5G + 3×1G, 2×USB | **In testing**. Ethernet and LEDs have been checked. Some units have an MT7916 Wi-Fi card; select the Wi-Fi packages yourself. Boot variables must be changed on first install. | [Guide](docs/flashing/ttl-flash-sk-d849n-cu.md) (Chinese) |
| ZTE G7611V2 (vid 81) | `zte_g7611v2` | ZX279133, 512 MiB RAM, 256 MiB flash | 10G PON, 4×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **RAM image only**. Runs on real hardware; flash installation has not been verified. | [General notes](docs/flashing/README.en.md) |
| STAR SG659HZ (China Unicom) | `star_sg659hz` | ZX279133, 512 MiB RAM, 256 MiB flash | XG-PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916) | **RAM image only**. Wired access has been tested; Wi-Fi still has problems, see [#835](https://github.com/fxfall/ZWRT/issues/835). | [General notes](docs/flashing/README.en.md) |
| ZTE G100S-17N3, G100P-17N3 (512 MiB flash) | `zte_g100s-17n3` | ZX279133, 512 MiB RAM, 512 MiB flash | XG-PON, 1×2.5G + 4×1G, 2×USB, Wi-Fi 7 (MT7993), FTTR port | **RAM image only**. Not for the G100P with 256 MiB flash. | [General notes](docs/flashing/README.en.md) |
| ZTE G100L-17N5 (vid 3) | `zte_g100l-17n5` | ZX279133, 1 GiB RAM, 256 MiB flash | 10G PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 7 (MT7993), FTTR port | **RAM image only**. The RAM image has booted on hardware. All flash partitions are read-only. | [General notes](docs/flashing/README.en.md) |
| ZTE G100L (China Unicom, vid 77) | `zte_g100l-cu` | ZX279133, 512 MiB RAM, 256 MiB flash | 10G PON, 1×2.5G + 3×1G, 2×USB, Wi-Fi 6 (MT7916), FTTR port | **RAM image only**. Ported from data read on the factory system; LEDs and buttons have not been checked. | [General notes](docs/flashing/README.en.md) |

### 4. ZX279131 PON gateways

| Device | Build profile | Chip, RAM and flash | Interfaces | Status and notes | Installation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Ruijie T60G | `ruijie_t60g` | ZX279131, 512 MiB RAM, 256 MiB flash | XG-PON, 4×1G | **Partly working**. XG-PON registration and flashing have been tested. Traffic is forwarded by the CPU. The system runs from RAM and settings in `/etc` are kept in flash. | [General notes](docs/flashing/README.en.md) |
| ZTE F4610U | `zte_f4610u` | ZX279131, 512 MiB RAM, 256 MiB flash | 10G-EPON, 4×1G, 2×USB, Wi-Fi 6 (MT7916D) | **RAM image only**. Boots on real hardware; 10G-EPON does not carry traffic yet. | [General notes](docs/flashing/README.en.md) |
| ZTE F7610U | `zte_f7610u` | ZX279131, 512 MiB RAM, 256 MiB flash | 10G PON, 4×1G, 2×USB, Wi-Fi 6 (MT7916D) | **RAM image only**. No hardware test record yet. | [General notes](docs/flashing/README.en.md) |
| ZTE F7610M0 | `zte_f7610m0` | ZX279131, 512 MiB RAM, 256 MiB flash | 10G PON, 4×1G, 2×USB, Wi-Fi 6 (MT7916D) | **RAM image only**. No hardware test record yet. | [General notes](docs/flashing/README.en.md) |

## Building

Install the dependencies listed in the [build guide](docs/build-and-packages/build-guide.en.md), then run:

```bash
./scripts/feeds update -a
./scripts/feeds install -a

make menuconfig    # select your device

make download -j$(nproc)
make -j$(nproc)
```

The images are written to `bin/targets/`. Files with `initramfs` in the name are RAM images for trying out and recovery. Files with `sysupgrade` in the name are flashable images.

Flashable images for the SR1010 (the version that keeps both systems) and the SR7420 need boot files extracted from your own device; see the [SR1010 guide](docs/flashing/ttl-flash-sr1010.md) and the [SR7420 notes](docs/flashing/sr7420.md) (both in Chinese). Without these files no flashable image is built.

## Documentation

- [Flashing safety rules and per-device guides](docs/flashing/README.en.md)
- [Build guide](docs/build-and-packages/build-guide.en.md)
- [Package list](docs/build-and-packages/packages-matrix.en.md)
- [Self-test and troubleshooting](docs/diagnostics/selftest-and-troubleshooting.en.md)
- [Porting a device and PR rules](docs/development/new-device-and-pr-guide.en.md)

## Bugs and contributions

Before opening an issue, run these commands over SSH and paste the text output, not only screenshots:

```bash
cat /etc/os-release && uname -a
zwrt-ppu-selftest --all
zwrt-ppu-selftest --all --json
/usr/sbin/nnp_direct_ft_selftest.sh 2>/dev/null
cat /sys/kernel/debug/nnp/status /sys/kernel/debug/nnp/tables /sys/kernel/debug/nnp/ft_stats /sys/kernel/debug/nnp/ext_hooks 2>/dev/null
dmesg | grep -Ei 'zx27913|nnp|npu|ppu|pon|woe|wed|warn|bug|oops|panic' | tail -n 80
```

> [!IMPORTANT]
> Mask the ONU serial number, LOID, passwords, PPPoE account, public IP addresses and the last three bytes of MAC addresses before posting. Do not upload unredacted `parameter tags` partitions or full flash dumps.

New devices, fixes and improvements are welcome. A new device usually needs only a `.dts` and a `.mk` file. Factory boot and calibration partitions must be read-only, and devices whose flash installation has not been tested on real hardware must build the RAM image only. See the [PR rules](docs/development/new-device-and-pr-guide.en.md) for the rest.

## Credits

- [OpenWrt](https://openwrt.org/) and [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- The Linux networking and wireless driver developers, especially those of `mac80211`, `mt76` and `ath12k`
- [coolsnowwolf (Lean)](https://github.com/coolsnowwolf), for guidance during development
- [@0x5826](https://github.com/0x5826) for [openwrt-packages-extras](https://github.com/0x5826/openwrt-packages-extras), on which the design of [`luci-app-flowproxy`](package/fxfall/luci-app-flowproxy/README.md) is based
- [Netfilter / nftables](https://netfilter.org/), `iproute2`, `iputils`, `cURL`, and the maintainers of the public GeoIP, Chnroute and AdBlock lists
- The prpl Foundation for `prplMesh`, and Andrei Ovcharenko for the OpenWrt packaging
- `msd_lite`, `rtp2httpd` and OpenAppFilter
- `luci-theme-design`, AeroWRT (`luci-theme-aerowrt`) and `luci-theme-argon`
- Syzygy U-Boot, the bootloader for ZX279132 models
- Everyone who researched the pinouts, partitions and optical calibration of these chips and published the results

Code and device support contributors, in no particular order:

`vhu231`, `39moe`, `1948067484`, `cc201008`, `Heroicus`, `zhoufla`, `epyc66`, `gcshr`, `nKsyn`, `Nattsu39`, `ASDguy9527`, `deepsleepv4`, `fan0312`, `oyy321`, `danbao`, `Kikoch`, `Opnwall`, `sanwupro`, `sy1989`, `xiaoxiaozhou-zcx`, `YangHaoNing-CN`, `Aabandon`, `Adams`, `aybru`, `ccqwertyui`, `cheneylaw`, `DickDock`, `DreamLighter`, `fang`, `Morrowind`, `MousenIvan`, `OCEagle`, `oneshu`, `sKyissKy`, `wyd19841002-create`, `xe5700`, `yousalovehanser`, `YuZu` (`柚子`), and `Zlion-Y`.

Thanks also to everyone who tested on real hardware and reported problems.

## License

- **Code**: kernel drivers, patches, device trees, tools and LuCI applications are [GPL-2.0-only](COPYING). Third-party packages in this repository keep their own licenses.
- **Network processor firmware**: `nnp.bin` and `nnp-eth.bin` in `package/firmware/zte/files/nnp/` were written by this project, contain no vendor code, and have a separate [ZWRT NNP firmware license](package/firmware/zte/LICENSE.nnp-firmware). Free non-commercial use and unmodified redistribution with ZWRT are allowed. Commercial use, modification and decompilation are not.
- **Vendor files**: this repository contains no firmware or bootloaders from ZTE or other device vendors. If you need such files, extract them only from hardware you legally own, for personal, lawful, non-commercial use.

ZWRT is not affiliated with, authorised or endorsed by ZTE Corporation or any carrier or hardware vendor. Product names and trademarks belong to their owners. You flash at your own risk and are responsible for following local law and your carrier's access rules.
