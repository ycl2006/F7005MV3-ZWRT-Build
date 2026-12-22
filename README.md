# F7005MV3 ZWRT 自动编译

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的中兴 ZXHN F7005MV3 定制固件自动编译项目。

本项目使用 GitHub Actions 自动检测上游更新、编译固件、生成校验文件并发布 GitHub Release，方便持续获取最新版本的定制固件。

## 设备信息

| 项目 | 信息 |
|---|---|
| 设备型号 | ZTE ZXHN F7005MV3 |
| SoC 平台 | ZX279133 |
| Target | zte |
| Subtarget | zx279133 |
| Device Profile | zte_f7005mv3 |
| 固件基础 | ZWRT |
| 上游仓库 | [fxfall/ZWRT](https://github.com/fxfall/ZWRT) |
| 上游分支 | next |

## 固件功能

### LuCI 主题与管理

- Vantage LuCI 主题
- 自动重启管理
- ttyd Web 终端

### 网络功能

- firewall4 防火墙
- UPnP 端口映射
- Wake-on-LAN 网络唤醒
- ZTE IPTV
- Flowproxy

### 系统工具

- iperf3 网络测速
- tcpdump 网络抓包
- htop 系统资源监控
- curl
- nano
- rsync

### 编译配置

- CCACHE 编译缓存
- BPF 宿主机工具链支持
- 自动移除不需要的构建依赖
- 基于上游设备配置进行定制

> 软件包编译进固件不代表对应服务已经启用。UPnP、WOL、ttyd 等功能需要根据实际需求在系统中手动配置。

## 自动编译

GitHub Actions 工作流：

`.github/workflows/build-zwrt.yml`

自动编译机制：

1. 定时检查 ZWRT 上游 `next` 分支。
2. 检查上游 Commit 是否发生变化。
3. 检测到更新后自动启动编译。
4. 手动触发时可以强制编译。
5. 使用 GitHub Actions Cache 保存编译缓存和下载缓存。
6. 编译完成后检查固件文件。
7. 生成 SHA256 校验文件。
8. 上传 Actions Artifact。
9. 自动发布 GitHub Release。
10. 清理旧的 Actions 工作流运行记录。

### 编译缓存

项目使用两种缓存：

| 缓存 | 用途 |
|---|---|
| `.ccache` | 复用 C/C++ 编译结果 |
| `zwrt/dl` | 缓存软件包下载文件 |

首次编译需要建立缓存，后续编译可以复用已有缓存，减少重复下载和编译时间。

## 固件下载

编译成功后，可以在仓库的以下位置获取固件：

- **Releases**：下载正式发布的固件。
- **Actions**：下载对应工作流运行产生的构建 Artifact。

每次发布包含以下文件：

| 文件 | 说明 |
|---|---|
| `zwrt-zte-zx279133-zte_f7005mv3-squashfs-sysupgrade.bin` | 系统升级固件 |
| `zwrt-zte-zx279133-zte_f7005mv3-initramfs.itb` | Initramfs 临时启动镜像 |
| `sha256sums` | SHA256 文件校验值 |

## 手动编译

进入 GitHub 仓库：

1. 打开 **Actions**。
2. 选择 `F7005MV3 ZWRT Build`。
3. 点击 **Run workflow**。
4. 选择分支并启动工作流。
5. 等待编译完成。
6. 在 Releases 中下载固件。

## 刷机说明

**刷机前请确认设备型号、固件版本及升级方式。**

- 确认设备为 ZTE ZXHN F7005MV3。
- 刷机前备份重要配置。
- 确认固件文件完整，并检查 SHA256。
- 不要将 Initramfs 镜像当作普通系统升级固件使用。
- 不要在其他型号设备上直接使用本项目固件。
- 刷机过程中不要断电。

本项目以保留设备原有硬件适配为原则，不主动替换未经验证的 PON、NPU 和底层驱动配置。

## 目录结构

```text
F7005MV3-ZWRT-Build/
├── .github/
│   └── workflows/
│       └── build-zwrt.yml
├── configs/
│   └── f7005mv3.config
├── files/
│   └── ...
├── README.md
└── .zwrt-last-successful-commit
```

## 免责声明

本项目仅供学习、研究和个人使用。

固件基于第三方开源项目构建，相关软件版权及许可协议归原作者所有。

刷机存在风险，请自行备份数据并确认操作正确。因刷机、配置修改或固件使用造成的设备损坏、数据丢失等问题，由使用者自行承担。

## 致谢

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- [Nattsu39/ZWRT-builder](https://github.com/Nattsu39/ZWRT-builder)
- OpenWrt 项目及相关开源软件开发者

---

**F7005MV3 ZWRT Build**

自动检测 · 自动编译 · 自动发布
