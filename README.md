# 🚀 F7005MV3 ZWRT Build

**中兴 ZXHN F7005MV3 自动化固件编译项目** · 基于 ZWRT · GitHub Actions

[![Build](https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build&logo=githubactions&logoColor=white)](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)
[![Release](https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Release&logo=github)](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)
[![Last Commit](https://img.shields.io/github/last-commit/ycl2006/F7005MV3-ZWRT-Build)](https://github.com/ycl2006/F7005MV3-ZWRT-Build/commits/main)

## 📡 项目简介

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)，针对 **ZTE ZXHN F7005MV3** 定制的自动化固件编译项目。通过 GitHub Actions 实现上游更新检测、自动编译、缓存复用、固件校验及 Release 发布。

| 设备信息 | 配置 |
|:---|:---|
| 设备型号 | ZTE ZXHN F7005MV3 |
| 芯片平台 | ZX279133 |
| Target / Subtarget | `zte / zx279133` |
| Device Profile | `zte_f7005mv3` |
| 固件基础 | ZWRT（`next` 分支） |
| 架构 | AArch64 |

## ✨ 固件功能

| 分类 | 集成组件 |
|:---|:---|
| 🎨 界面 | Vantage Theme、Auto Reboot、ttyd |
| 🌐 网络 | firewall4、UPnP、WOL、ZTE IPTV、Flowproxy |
| 🛠️ 工具 | iperf3、tcpdump、htop、curl、nano、rsync |

> 集成软件包不代表服务已启用。UPnP、WOL、ttyd 等功能刷机后按需手动配置。

## ⚡ 自动编译

- 每小时两次检查 [ZWRT 上游](https://github.com/fxfall/ZWRT) `next` 分支。
- 检测到新 Commit 后自动编译；无更新则跳过。
- 支持 GitHub Actions 手动触发。
- 编译成功后自动校验固件、生成 SHA256 并发布 Release。



### 🚄 编译缓存

| 缓存目录 | 用途 |
|:---|:---|
| `.ccache` | 复用 C/C++ 编译结果 |
| `zwrt/dl` | 缓存软件包下载文件 |

首次编译建立缓存，后续编译尽可能复用，减少重复下载和编译时间。

## 📦 固件下载

**[⬇️ GitHub Releases · 最新固件](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)**

| 文件 | 用途 |
|:---|:---|
| `*-squashfs-sysupgrade.bin` | 系统升级固件 |
| `*-initramfs.itb` | Initramfs 临时启动镜像 |
| `sha256sums` | SHA256 完整性校验 |

## 🧰 手动编译

进入仓库 **Actions** → `F7005MV3 ZWRT Build` → `Run workflow` → 选择分支并启动。编译完成后在 Releases 或 Actions Artifacts 中获取固件。

## 📁 项目结构

```text
F7005MV3-ZWRT-Build/
├── .github/workflows/build-zwrt.yml
├── configs/f7005mv3.config
├── files/
├── README.md
└── .zwrt-last-successful-commit
```

## 🔒 使用须知

- 固件仅针对 ZTE ZXHN F7005MV3，请勿用于其他型号。
- 刷机前建议备份配置，并使用 SHA256 校验固件。
- `initramfs.itb` 不应作为普通系统升级镜像使用。
- 项目尽量保留上游设备适配，不主动替换未经验证的 PON、NPU 及底层驱动配置。

## 🙏 鸣谢

[fxfall/ZWRT](https://github.com/fxfall/ZWRT) · [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder) · [OpenWrt](https://github.com/openwrt/openwrt)

---

**F7005MV3 · ZWRT Build** | Automated Build · Continuous Integration · Firmware Release

<sub>本项目仅供学习、研究及个人使用。刷机存在风险，请提前备份数据，相关操作及后果由使用者自行承担。</sub>
