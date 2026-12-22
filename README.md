# F7005MV3 ZWRT Build

<p align="center">
  <strong>为中兴 ZXHN F7005MV3 定制的 ZWRT 固件自动化构建项目</strong>
</p>

<p align="center">
  基于 ZWRT 上游 · 保留原生 PON / NPU 支持 · 集成自定义功能与 OAF 应用识别规则
</p>

<p align="center">
  <a href="https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions/workflows/build-zwrt.yml">
    <img src="https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions/workflows/build-zwrt.yml/badge.svg" alt="Build Status">
  </a>
</p>

## 项目简介

本项目基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 `next` 分支，为中兴 ZXHN F7005MV3 光猫定制固件，并通过 GitHub Actions 实现自动检测上游更新、配置、编译和发布。

在尽可能保持上游硬件适配及 PON / NPU 功能的基础上，集成 Vantage LuCI 主题、自动重启插件、常用工具及自定义 OAF 应用识别规则。

**项目目标：保持上游功能，减少重复配置，让固件构建和更新更加自动化。**

## 主要特性

| 功能 | 说明 |
|---|---|
| 上游同步 | 定时检查 ZWRT `next` 分支更新 |
| 自动编译 | 检测到上游更新后自动触发构建 |
| 手动编译 | 支持 GitHub Actions 手动触发 |
| Vantage 主题 | 使用 Vantage LuCI 主题 |
| 自动重启 | 集成 LuCI 自动重启插件 |
| 固件更新 | 集成 LuCI 固件更新组件 |
| OAF 规则 | 自行导入 F7005 NPU-SQM v5 自定义应用识别规则 |
| APK 软件源 | 预置软件源配置及公钥 |
| 常用工具 | 集成网络诊断及系统管理工具 |
| 自动发布 | 编译完成后上传 Artifact 并创建 GitHub Release |

## OAF 自定义应用识别规则

项目集成面向 **F7005 ZTE NPU-SQM v5** 的自定义 OAF 规则。

规则基于：

- 上游规则来源：`OpenAppFilter feature3.0_cn_20260410-free`
- 规则版本：`v26.4.10`
- 规则格式：`custom_oaf.cfg`
- 适用方向：F7005 ZTE NPU-SQM v5

### 规则分类

| 分类 | 识别内容 | 队列映射 |
|---|---|---|
| 社交通讯 | 微信、微博、支付宝、钉钉、飞书、陌陌等 | `@q4` |
| 游戏对战 | 王者荣耀、英雄联盟手游、原神、我的世界、第五人格等 | `@game` |
| 影音流媒 | 抖音、哔哩哔哩、斗鱼、虎牙、爱奇艺、优酷等 | `@q3` |
| 网页资讯 | 百度、谷歌、京东、淘宝、知乎、GitHub 等 | `@q5` |
| 音乐服务 | 网易云音乐、QQ音乐、酷狗、酷我、喜马拉雅等 | `@q3` |
| 办公协作 | 招聘平台、银行及相关办公服务 | `@q5` |
| 高速下载 | App Store、FTP、云盘、Windows 更新等 | `@bulk` |
| 系统控制 | Samba、FTP、SSH 等 | `@q5` |

### 规则处理说明

1. 保留原始应用识别特征，并将来源规则分类映射至 F7005 支持的分类。
2. 对存在冲突的规则 ID 进行处理，省略重复 ID，由 F7005 自动分配 `50000+`。
3. 根据规则用途设置对应队列映射。
4. 规则以文本 `custom_oaf.cfg` 形式提供，不是二进制 `oaf.db`。

**注意：** OAF 规则集的集成不等于规则已经加载或启用。实际使用前，请核对设备端的分类、队列映射及规则解析兼容性。规则识别效果也取决于协议特征、域名和应用版本变化。

## 固件配置

### 硬件平台

| 项目 | 配置 |
|---|---|
| 设备 | ZTE ZXHN F7005MV3 |
| SoC 平台 | ZTE ZX279133 |
| 固件基础 | ZWRT |
| 上游分支 | `next` |
| 目标架构 | `zte/zx279133` |
| 设备 Profile | `zte_f7005mv3` |

### 集成软件

**LuCI 组件**
- Vantage 主题
- 自动重启
- 固件更新
- ttyd
- UPnP
- WOL
- ZTE IPTV
- Flowproxy

**常用工具**
- iperf3
- tcpdump
- htop
- curl
- nano
- rsync

具体软件包以对应构建版本的固件配置为准。

## 自动编译机制

本项目使用 GitHub Actions 完成自动化构建。

**自动构建流程：**

1. 定时检查 ZWRT 上游 `next` 分支提交。
2. 对比上一次成功构建的上游 Commit。
3. 检测到更新后拉取对应源码。
4. 应用设备配置、自定义软件包及规则文件。
5. 更新并安装软件源。
6. 生成固件编译配置。
7. 下载依赖并执行编译。
8. 检查构建结果并收集固件。
9. 上传 GitHub Actions Artifact。
10. 创建 GitHub Release 并发布固件。

支持两种构建方式：

- **自动构建：** 定时检查上游，有更新时自动编译。
- **手动构建：** 在 Actions 页面通过 `Run workflow` 触发。

项目使用编译缓存，以减少重复构建所需的时间。

## 固件下载

<https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases>

每次成功发布后，可以在 Releases 页面下载对应版本。

| 文件 | 用途 |
|---|---|
| `sysupgrade-*.bin` | 已运行固件的系统升级 |
| `initramfs.itb` | 临时启动及相关维护用途 |

建议优先选择与当前设备和升级方式匹配的固件文件，并在刷写前核对版本及文件完整性。

也可以在 GitHub 仓库的 Actions 页面下载对应构建任务生成的 Artifact。

## 自行编译

1. Fork 本仓库。
2. 根据需要修改 `configs/f7005mv3.config`。
3. 检查自定义文件及 OAF 规则配置。
4. 进入仓库的 Actions 页面。
5. 选择 `F7005MV3 ZWRT Build`。
6. 点击 `Run workflow` 启动构建。

构建完成后，可在 Actions Artifact 或 Releases 中获取固件。

## 注意事项

- 本项目仅针对 ZTE ZXHN F7005MV3，不能直接用于其他型号设备。
- 刷写固件存在风险，操作前请备份重要配置及设备相关信息。
- 不建议在未确认硬件适配和升级方式的情况下跨设备刷写。
- 自定义 OAF 规则需要结合设备实际支持情况进行验证。
- OAF 规则识别结果可能受到应用升级、协议变化及加密方式影响。
- 软件包及上游源码可能随时间发生变化，实际编译结果以对应 Release 为准。

## 相关项目

- [ZWRT 上游源码](https://github.com/fxfall/ZWRT)
- [本项目 GitHub 仓库](https://github.com/ycl2006/F7005MV3-ZWRT-Build)
- [GitHub Actions 构建记录](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)
- [GitHub Releases 固件下载](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)

---
## 致谢

本项目的开发与完善离不开以下开源项目及贡献者的支持，在此表示感谢：

- **[ZWRT](https://github.com/fxfall/ZWRT)**：提供固件基础、设备适配及相关功能支持。
- **[OpenAppFilter](https://github.com/destan19/OpenAppFilter)**：提供应用识别规则来源。本项目基于 `feature3.0_cn_20260410-free (v26.4.10)` 规则进行适配，并转换为 F7005 ZTE NPU-SQM v5 使用的 `custom_oaf.cfg` 格式。
- **[Vantage LuCI Theme](https://github.com/anothaDev/luci-theme-vantage)**：提供 LuCI 界面主题。
- **[luci-app-autoreboot](https://github.com/f8q8/luci-app-autoreboot)**：提供 LuCI 自动重启插件。
- **[Nattsu39 / ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)**：提供 ZWRT 预编译 APK 软件包及软件源支持。本项目引用其 APK 软件源，并预置对应的软件源配置和签名公钥。
 
感谢所有开源项目的开发者、维护者及社区贡献者。

本项目仅对相关源码、配置及规则进行适配和集成，原项目的版权及许可协议仍归其原作者所有。相关内容请遵循各自项目的开源许可协议。
<p align="center">
  <strong>F7005MV3 ZWRT Build</strong><br>
  <sub>Custom Firmware · Automated Build · NPU-SQM · OAF Rules</sub>
</p>
