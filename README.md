# 🚀 F7005MV3 ZWRT Build

\<p align="center">   \<b>中兴 ZXHN F7005MV3 定制固件\</b>\<br>   \<sub>自动检测 · 自动编译 · 自动发布\</sub> \</p>

\<p align="center">   \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)">     \<img src="[https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build&logo=githubactions](https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build\&logo=githubactions)" alt="Build">   \</a>   \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)">     \<img src="[https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Release&logo=github](https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Release\&logo=github)" alt="Release">   \</a>   \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build](https://github.com/ycl2006/F7005MV3-ZWRT-Build)">     \<img src="[https://img.shields.io/github/last-commit/ycl2006/F7005MV3-ZWRT-Build?label=Last%20Update](https://img.shields.io/github/last-commit/ycl2006/F7005MV3-ZWRT-Build?label=Last%20Update)" alt="Last Update">   \</a> \</p>

---

## 📡 About

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 定制，为 ZTE ZXHN F7005MV3 打造的自动化固件编译项目。

采用 GitHub Actions 实现上游更新检测、自动编译、缓存复用及固件发布。

## 🖥️ Device

| 项目          | 配置                |
| :---------- | :---------------- |
| **设备型号**    | ZTE ZXHN F7005MV3 |
| **芯片平台**    | ZX279133          |
| **Target**  | `zte`             |
| **Profile** | `zte_f7005mv3`    |
| **上游分支**    | `next`            |

## ✨ Features

| 分类     | 功能                  |
| :----- | :------------------ |
| 🎨 界面  | Vantage LuCI Theme  |
| 🔄 管理  | Auto Reboot、ttyd    |
| 🛡️ 网络 | firewall4、UPnP、WOL  |
| 📺 扩展  | ZTE IPTV、Flowproxy  |
| 📊 工具  | iperf3、tcpdump、htop |
| 🧰 基础  | curl、nano、rsync     |

## ⚙️ Build

- ⏱️ 每小时自动检查上游更新
- 🔧 支持手动触发编译
- 🚀 CCACHE 编译缓存
- 📦 软件包下载缓存
- 🔐 自动生成 SHA256 校验
- 📤 自动上传 Artifact
- 🏷️ 自动发布 GitHub Release
- 🧹 自动清理旧的 Actions 运行记录

## 📥 Download

\<p align="center">   \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)">     \<img src="[https://img.shields.io/badge/⬇\_DOWNLOAD-LATEST_RELEASE-2563EB?style=for-the-badge](https://img.shields.io/badge/⬇_DOWNLOAD-LATEST_RELEASE-2563EB?style=for-the-badge)" alt="Download">   \</a> \</p>

每次正式发布包含：

| 文件                          | 说明               |
| :-------------------------- | :--------------- |
| `*-squashfs-sysupgrade.bin` | 系统升级固件           |
| `*-initramfs.itb`           | Initramfs 临时启动镜像 |
| `sha256sums`                | SHA256 校验文件      |

## 🙏 Credits

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)
- [OpenWrt](https://github.com/openwrt/openwrt)

---

\<p align="center">
&#x20; \<b>F7005MV3 · ZWRT Build\</b>\<br>
&#x20; \<sub>Powered by GitHub Actions\</sub>
\</p>
