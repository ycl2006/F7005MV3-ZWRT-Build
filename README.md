# F7005MV3 ZWRT Build

<p align="center">
  <strong>中兴 ZXHN F7005MV3 定制固件自动构建项目</strong>
  <br>
  基于 ZWRT · PON / NPU 支持 · NPU-SQM · OAF 应用识别规则
</p>

<p align="center">
  <a href="https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions/workflows/build-zwrt.yml">
    <img src="https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions/workflows/build-zwrt.yml/badge.svg" alt="Build Status">
  </a>
  <a href="https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions/workflows/poll-upstream.yml">
    <img src="https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions/workflows/poll-upstream.yml/badge.svg" alt="Poll ZWRT Upstream">
  </a>
</p>

## 项目简介

本项目基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 上游 `next` 分支，为中兴 ZXHN F7005MV3 定制固件，并使用 GitHub Actions 实现自动化检测、配置、编译和发布。

在保留上游设备适配及 PON / NPU 相关功能的基础上，集成 Vantage LuCI 主题、自动重启服务、常用工具、APK 软件源配置，并提供适用于 F7005 ZTE NPU-SQM v5 的自定义 OAF 应用识别规则。

项目目标：保持上游功能，减少重复配置，实现固件自动更新与持续构建。

## 主要特性

| 功能 | 说明 |
|---|---|
| ZWRT 上游同步 | 跟踪 `next` 分支 |
| 自动构建 | 定时检查上游更新，有新提交时自动编译 |
| 手动构建 | 支持 GitHub Actions 手动触发 |
| PON / NPU | 基于上游设备适配，保留相关功能 |
| Vantage 主题 | 使用 Vantage LuCI 界面主题 |
| 自动重启 | 集成 cron 服务自动重启 |
| 固件更新 | 集成 LuCI 固件更新组件 |
| OAF 规则 | 提供 F7005 NPU-SQM v5 自定义应用识别规则，需手动导入 |
| APK 软件源 | 预置软件源配置及签名公钥 |
| 常用工具 | 集成网络诊断及系统管理工具 |
| 自动发布 | 编译完成后上传 Artifact 并创建 GitHub Release |

## 硬件平台

| 项目 | 配置 |
|---|---|
| 设备型号 | ZTE ZXHN F7005MV3 |
| SoC 平台 | ZTE ZX279133 |
| 固件基础 | ZWRT |
| 上游分支 | `next` |
| Target | `zte/zx279133` |
| Profile | `zte_f7005mv3` |

## 集成软件

### LuCI 组件

- Vantage LuCI 主题
- 固件更新组件
- ttyd
- UPnP
- WOL
- ZTE IPTV
- Flowproxy

### 常用工具

- iperf3
- tcpdump
- htop
- curl
- nano

具体软件包以对应版本的固件编译配置为准。

## OAF 自定义应用识别规则

本项目提供面向 **F7005 ZTE NPU-SQM v5** 的自定义 OAF 应用识别规则。

规则来源：

- 项目：OpenAppFilter
- 规则版本：`feature3.0_cn_20260410-free`
- 版本标识：`v26.4.10`
- 文件格式：`custom_oaf.cfg`

规则经过 F7005 分类适配、队列映射及重复 ID 处理，保留原始应用识别特征，并映射至 F7005 对应的规则分类。

### 规则覆盖范围

| 分类 | 识别内容 | 队列映射 |
|---|---|---|
| 社交通讯 | 微信、微博、支付宝、钉钉、飞书、陌陌等 | `@q4` |
| 游戏对战 | 王者荣耀、原神、英雄联盟手游、我的世界、第五人格等 | `@game` |
| 影音流媒 | 抖音、哔哩哔哩、斗鱼、虎牙、爱奇艺、优酷等 | `@q3` |
| 网页资讯 | 百度、谷歌、淘宝、京东、知乎、GitHub 等 | `@q5` |
| 音乐服务 | 网易云音乐、QQ音乐、酷狗、酷我、喜马拉雅等 | `@q3` |
| 办公协作 | 招聘平台、银行及相关服务 | `@q5` |
| 高速下载 | App Store、FTP、云盘、Windows 更新等 | `@bulk` |
| 系统控制 | Samba、FTP、SSH 等 | `@q5` |

### 规则处理

1. 保留来源规则中的应用识别特征。
2. 将来源分类映射至 F7005 支持的分类。
3. 对重复规则 ID 进行处理，省略冲突项，由 F7005 自动分配 `50000+`。
4. 根据规则用途设置相应队列映射。

### 使用方法

**OAF 规则需要用户自行导入，不会随固件刷入而自动加载或启用。**

1. 从本项目获取 `custom_oaf.cfg` 文件。
2. 登录 F7005 管理界面，进入对应的 OAF / NPU-SQM 规则管理功能。
3. 按设备支持的方式手动导入 `custom_oaf.cfg`。
4. 检查规则分类及队列映射，确认设备兼容后再启用。

**注意事项：**

- `custom_oaf.cfg` 是文本规则文件，不是二进制 `oaf.db`。
- `@q3`、`@q4`、`@q5`、`@game`、`@bulk` 为规则队列映射，启用前应确认设备端支持情况。
- 规则识别效果受协议特征、应用版本及规则引擎兼容性影响。
- 本项目提供适配后的规则文件，不保证所有应用均能准确识别。

## 自动编译机制

本项目使用 GitHub Actions 实现自动化构建。

### 构建流程

1. 定时检查 ZWRT 上游 `next` 分支。
2. 对比上一次成功构建的 Commit。
3. 检测到上游更新后拉取对应源码。
4. 应用设备配置、自定义软件包及相关文件。
5. 更新并安装软件源。
6. 生成固件编译配置。
7. 下载依赖并执行编译。
8. 检查构建结果并收集固件。
9. 上传 GitHub Actions Artifact。
10. 创建 GitHub Release 并发布固件。

### 构建方式

- **自动构建：** 定时检查上游，有更新时自动触发编译。
- **手动构建：** 在 GitHub Actions 页面通过 `Run workflow` 手动启动。

项目使用编译缓存，减少重复构建所需时间，并自动清理较早的构建记录和发布版本。

## 固件下载

<https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases>

编译成功后，固件会自动发布至 GitHub Releases。

| 文件 | 用途 |
|---|---|
| `sysupgrade-*.bin` | 已运行固件的系统升级 |
| `initramfs.itb` | 临时启动及相关维护用途 |

也可以进入仓库的 Actions 页面，下载对应构建任务生成的 Artifact。

下载和刷写前，请确认设备型号、固件版本及升级方式。

## 自行编译

1. Fork 本项目。
2. 根据需要修改 `configs/f7005mv3.config`。
3. 检查自定义文件及 OAF 规则配置。
4. 进入 GitHub Actions 页面。
5. 选择 `F7005MV3 ZWRT Build`。
6. 点击 `Run workflow` 启动构建。
7. 编译完成后，从 Artifact 或 Releases 获取固件。

## 注意事项

- 本项目仅针对 ZTE ZXHN F7005MV3，不适用于其他型号设备。
- 刷写固件存在风险，操作前请备份重要配置及设备相关信息。
- 不建议在未确认硬件适配和升级方式的情况下跨设备刷写。
- OAF 规则需要单独下载并手动导入，不会自动生效。
- 自定义规则应结合设备实际支持情况进行验证。
- 上游源码、软件包及依赖可能发生变化，实际构建结果以对应 Release 为准。

## 致谢

本项目的开发与完善离不开以下开源项目及贡献者的支持，在此表示感谢：

- **[ZWRT](https://github.com/fxfall/ZWRT)**：提供固件基础、设备适配及相关功能支持。
- **[OpenAppFilter](https://github.com/destan19/OpenAppFilter)**：提供应用识别规则来源。本项目基于 `feature3.0_cn_20260410-free (v26.4.10)` 规则进行适配，并转换为 F7005 ZTE NPU-SQM v5 使用的 `custom_oaf.cfg` 格式。
- **[Vantage LuCI Theme](https://github.com/anothaDev/luci-theme-vantage)**：提供 LuCI 界面主题。
- **[luci-app-autoreboot](https://github.com/f8q8/luci-app-autoreboot)**：提供 LuCI 自动重启插件。
- **[Nattsu39 / ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)**：提供 APK 软件源相关参考。本项目预置对应的软件源配置及签名公钥。

感谢所有开源项目的开发者、维护者及社区贡献者。

本项目仅对相关源码、配置及规则进行适配和集成，原项目版权及许可协议仍归其原作者所有。相关内容请遵循各自项目的开源许可协议。

## 项目地址

- [项目仓库](https://github.com/ycl2006/F7005MV3-ZWRT-Build)
- [GitHub Actions](https://github.com/ycl2006/F7005MV3-ZWRT-Build/actions)
- [固件 Releases](https://github.com/ycl2006/F7005MV3-ZWRT-Build/releases)
- [ZWRT 上游源码](https://github.com/fxfall/ZWRT)

---

<p align="center">
  <strong>F7005MV3 ZWRT Build</strong>
  <br>
  <sub>Custom Firmware · Automated Build · PON / NPU · NPU-SQM · OAF Rules</sub>
</p>
