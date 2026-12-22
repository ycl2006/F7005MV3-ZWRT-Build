# 🚀 F7005MV3 ZWRT Build

\<p align="center">
&#x20; \<strong>为中兴 ZXHN F7005MV3 打造的自动化固件编译项目\</strong>
\</p>

\<p align="center">
&#x20; 基于 ZWRT · GitHub Actions · 自动检测 · 自动编译 · 自动发布
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)">
&#x20;   \<img src="[https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build&logo=githubactions&logoColor=white](https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build\&logo=githubactions\&logoColor=white)" alt="Build Status">
&#x20; \</a>
&#x20; \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)">
&#x20;   \<img src="[https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Latest%20Release&logo=github](https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Latest%20Release\&logo=github)" alt="Latest Release">
&#x20; \</a>
&#x20; \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build](https://github.com/ycl2006/F7005MV3-ZWRT-Build)">
&#x20;   \<img src="[https://img.shields.io/github/last-commit/ycl2006/F7005MV3-ZWRT-Build?label=Last%20Commit](https://img.shields.io/github/last-commit/ycl2006/F7005MV3-ZWRT-Build?label=Last%20Commit)" alt="Last Commit">
&#x20; \</a>
&#x20; \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build](https://github.com/ycl2006/F7005MV3-ZWRT-Build)">
&#x20;   \<img src="[https://img.shields.io/github/license/ycl2006/F7005MV3-ZWRT-Build?label=License](https://img.shields.io/github/license/ycl2006/F7005MV3-ZWRT-Build?label=License)" alt="License">
&#x20; \</a>
\</p>

---

## 📡 项目简介

本项目基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)，针对 **ZTE ZXHN F7005MV3** 进行定制化固件编译。

通过 GitHub Actions 实现上游更新检测、自动化编译、缓存复用、固件校验及 GitHub Release 发布。

目标是保持设备原有硬件适配能力，同时提供更实用的软件包和便捷的固件更新方式。

## 🖥️ 设备信息

| 项目             | 配置                |
| :------------- | :---------------- |
| 设备型号           | ZTE ZXHN F7005MV3 |
| 芯片平台           | ZX279133          |
| Target         | `zte`             |
| Subtarget      | `zx279133`        |
| Device Profile | `zte_f7005mv3`    |
| 固件基础           | ZWRT              |
| 上游分支           | `next`            |
| 编译架构           | AArch64           |

## ✨ 功能特性

### 🎨 系统界面

| 功能            | 说明           |
| :------------ | :----------- |
| Vantage Theme | 全新 LuCI 管理界面 |
| Auto Reboot   | 定时自动重启       |
| ttyd          | Web 在线终端     |

### 🌐 网络功能

| 功能        | 说明         |
| :-------- | :--------- |
| firewall4 | 新一代防火墙管理框架 |
| UPnP      | 自动端口映射     |
| WOL       | 网络唤醒       |
| ZTE IPTV  | IPTV 相关功能  |
| Flowproxy | 流量代理相关功能   |

### 🛠️ 系统工具

| 工具      | 用途      |
| :------ | :------ |
| iperf3  | 网络性能测试  |
| tcpdump | 网络数据包抓取 |
| htop    | 系统资源监控  |
| curl    | 网络请求工具  |
| nano    | 文本编辑器   |
| rsync   | 文件同步工具  |

> 注：软件包编译进固件不代表服务已经启用。需要手动配置的功能，刷机后可根据实际需求进行设置。

## ⚡ 自动编译系统

项目采用 GitHub Actions 自动化构建。

```mermaid
flowchart TD
    A["检查 ZWRT 上游更新"] --> B{"Commit 是否变化？"}
    B -->|没有变化| C["跳过编译"]
    B -->|发现更新| D["准备编译环境"]
    D --> E["恢复编译缓存"]
    E --> F["更新并安装软件源"]
    F --> G["加载设备配置"]
    G --> H["下载编译依赖"]
    H --> I["编译 F7005MV3 固件"]
    I --> J["检查固件文件"]
    J --> K["生成 SHA256"]
    K --> L["上传构建 Artifact"]
    L --> M["发布 GitHub Release"]
    M --> N["更新成功编译记录"]
```

### 自动检测

- 每小时定时检查上游更新。
- 检测 `fxfall/ZWRT` 的 `next` 分支。
- 发现新 Commit 后自动触发编译。
- 支持 GitHub Actions 手动触发。
- 避免没有上游更新时重复编译。

### 🚄 编译缓存

使用 GitHub Actions Cache 保存构建数据：

| 缓存目录      | 作用            |
| :-------- | :------------ |
| `.ccache` | 复用 C/C++ 编译结果 |
| `zwrt/dl` | 缓存下载的软件包源码    |

首次编译建立缓存，后续编译尽可能复用已有数据，减少重复下载和编译时间。

## 📦 固件下载

\<details>
\<summary>\<strong>点击查看固件文件说明\</strong>\</summary>

| 文件                          | 说明               |
| :-------------------------- | :--------------- |
| `*-squashfs-sysupgrade.bin` | 系统升级固件           |
| `*-initramfs.itb`           | Initramfs 临时启动镜像 |
| `sha256sums`                | SHA256 校验文件      |

\</details>

\<p align="center">
&#x20; \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)">
&#x20;   \<img src="[https://img.shields.io/badge/Download-Firmware-blue?style=for-the-badge&logo=github](https://img.shields.io/badge/Download-Firmware-blue?style=for-the-badge\&logo=github)" alt="Download Firmware">
&#x20; \</a>
&#x20; \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)">
&#x20;   \<img src="[https://img.shields.io/badge/View-Build%20History-green?style=for-the-badge&logo=githubactions](https://img.shields.io/badge/View-Build%20History-green?style=for-the-badge\&logo=githubactions)" alt="Build History">
&#x20; \</a>
\</p>

## 🧰 手动触发编译

1. 进入仓库的 **Actions** 页面。
2. 选择 `F7005MV3 ZWRT Build`。
3. 点击 `Run workflow`。
4. 选择分支并启动。
5. 等待构建完成。
6. 在 Releases 页面获取固件。

## 📁 项目结构

```text
F7005MV3-ZWRT-Build/
│
├── .github/
│   └── workflows/
│       └── build-zwrt.yml
│
├── configs/
│   └── f7005mv3.config
│
├── files/
│   └── ...
│
├── README.md
└── .zwrt-last-successful-commit
```

## 🔒 固件使用须知

- 本项目固件仅针对 ZTE ZXHN F7005MV3。
- 刷机前请确认设备型号和固件版本。
- 刷机前建议备份重要配置。
- 使用 SHA256 校验文件检查固件完整性。
- `initramfs.itb` 不应当作为普通系统升级镜像使用。
- 不要在其他设备型号上直接刷入本项目固件。

本项目以保留上游设备适配为原则，不主动替换未经验证的 PON、NPU 及底层驱动配置。

## 🙏 鸣谢

感谢以下项目及开发者的开源贡献：

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)
- [OpenWrt](https://github.com/openwrt/openwrt)

## ⚠️ 免责声明

本项目仅供学习、研究及个人使用。

固件基于第三方开源项目构建，相关版权及许可协议遵循原项目规定。

刷机存在风险，请提前备份数据。因刷机、配置修改或固件使用造成的设备损坏、数据丢失等问题，由使用者自行承担。

---

\<p align="center">   \<strong>F7005MV3 · ZWRT Build\</strong>   \<br>   \<sub>Automated Build · Continuous Integration · Firmware Release\</sub> \</p>
