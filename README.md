# 🚀 F7005MV3 ZWRT Build

\<p align="center">   \*\*ZTE ZXHN F7005MV3 定制固件自动编译项目\*\* \</p>

\<p align="center">   \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)">     \<img src="[https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build&logo=githubactions](https://img.shields.io/github/actions/workflow/status/ycl2006/F7005MV3-ZWRT-Build/build-zwrt.yml?label=Build\&logo=githubactions)" />   \</a>   \<a href="[https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)">     \<img src="[https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Release&logo=github](https://img.shields.io/github/v/release/ycl2006/F7005MV3-ZWRT-Build?label=Release\&logo=github)" />   \</a> \</p>

## 📡 项目简介

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 定制，面向中兴 F7005MV3 光猫。

通过 GitHub Actions 自动检测上游更新、编译固件、生成校验文件并发布 Release。

## 🖥️ 设备信息

| 项目      | 配置                |
| ------- | ----------------- |
| 设备      | ZTE ZXHN F7005MV3 |
| 平台      | ZX279133          |
| Target  | zte               |
| Profile | zte_f7005mv3      |
| 上游分支    | next              |

## ✨ 主要功能

- 🎨 Vantage LuCI 主题
- 🔄 自动重启
- 🖥️ Web 终端 ttyd
- 🛡️ firewall4 防火墙
- 🌐 UPnP / WOL
- 📺 ZTE IPTV
- ⚡ Flowproxy
- 📊 iperf3 / tcpdump / htop
- 🧰 curl / nano / rsync

## ⚙️ 自动编译

- 每小时检查上游更新
- 支持手动触发编译
- CCACHE 编译缓存
- 软件包下载缓存
- 自动生成 SHA256 校验
- 自动上传 Artifact 和发布 Release
- 自动清理旧的 Actions 运行记录

## 📦 固件下载

[**前往 Releases 下载最新固件 →**](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)

每次发布包含：

- `*-squashfs-sysupgrade.bin`：系统升级固件
- `*-initramfs.itb`：临时启动镜像
- `sha256sums`：文件校验

## 🙏 致谢

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)
- [OpenWrt](https://github.com/openwrt/openwrt)

---

\<p align="center">
&#x20; \*\*F7005MV3 · ZWRT Build\*\*
&#x20; \<br>
&#x20; \<sub>Automated Build · Continuous Integration\</sub>
\</p>
