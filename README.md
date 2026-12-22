# 🚀 F7005MV3 ZWRT Build

### ZTE ZXHN F7005MV3 定制固件自动编译项目

![Build](https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build&logo=githubactions)
![Release](https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Release&logo=github)
![Last Commit](https://img.shields.io/github/last-commit/ycl2006/F7005MV3-ZWRT-Build)

---

## 📡 项目简介

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 定制，专为中兴 F7005MV3 打造。

通过 GitHub Actions 实现上游更新检测、自动编译、缓存复用和固件发布。

## 🖥️ 设备信息

| 项目 | 配置 |
|:---|:---|
| 设备型号 | ZTE ZXHN F7005MV3 |
| 芯片平台 | ZX279133 |
| Target | `zte` |
| Profile | `zte_f7005mv3` |
| 上游分支 | `next` |

## ✨ 功能特色

| 分类 | 功能 |
|:---|:---|
| 🎨 界面 | Vantage LuCI Theme |
| 🔄 管理 | Auto Reboot、ttyd |
| 🛡️ 网络 | firewall4、UPnP、WOL |
| 📺 扩展 | ZTE IPTV、Flowproxy |
| 📊 工具 | iperf3、tcpdump、htop |
| 🧰 基础 | curl、nano、rsync |

## ⚙️ 自动编译

- ⏱️ 每小时检测上游更新
- 🔧 支持手动触发编译
- 🚀 CCACHE 编译缓存
- 📦 软件包下载缓存
- 🔐 自动生成 SHA256 校验
- 📤 自动上传构建文件
- 🏷️ 自动发布 GitHub Release
- 🧹 清理旧的 Actions 运行记录

## 📥 固件下载

**[⬇️ 下载最新固件 →](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)**

| 文件 | 说明 |
|:---|:---|
| `*-squashfs-sysupgrade.bin` | 系统升级固件 |
| `*-initramfs.itb` | 临时启动镜像 |
| `sha256sums` | SHA256 校验文件 |

## 🙏 致谢

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)
- [OpenWrt](https://github.com/openwrt/openwrt)

---

**F7005MV3 · ZWRT Build**

*Automated Build · Continuous Integration*
