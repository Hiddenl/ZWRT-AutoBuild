<div align="center">

# ZWRT Daily AutoBuild

**基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 上游 `next` 分支的每日全机型自动构建仓库**

[[https://img.shields.io/github/actions/workflow/status/Hiddenl/ZWRT-AutoBuild/build-zwrt.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=Daily%20Build]](../../actions/workflows/build-zwrt.yml)
[[https://img.shields.io/github/v/release/Hiddenl/ZWRT-AutoBuild?style=flat-square&logo=github&label=Release&color=2ea44f]](../../releases/latest)
[[https://img.shields.io/badge/Upstream-fxfall%2FZWRT%20(next]-0969da?style=flat-square&logo=openwrt&logoColor=white)](https://github.com/fxfall/ZWRT)
[[https://img.shields.io/badge/Schedule-Daily%2002%3A00%20CST-8957e5?style=flat-square&logo=clockify&logoColor=white]](#构建机制)

[下载最新固件](../../releases/latest) · [查看构建日志](../../actions) · [自定义扩展](#自定义扩展) · [上游文档](https://github.com/fxfall/ZWRT)

</div>

## ✨ 特性

- **实时追更上游**：每次构建直接拉取 `fxfall/ZWRT` 最新 `next` 分支源码，无需手动同步 Fork。
- **全机型一次覆盖**：启用多配置独立根文件系统构建，自动同步上游新增的路由与光猫机型。
- **自动校验归档**：每日构建产物按 `zwrt-YYYYMMDD-<sha>` 自动发布至 Releases，附带 `sha256sums` 与 `profiles.json`。
- **支持无侵入扩展**：预留 `patches/` 与 `configs/` 挂载目录，可随时叠加私有补丁或额外插件。

## 🕒 构建机制

| 项目 | 说明 |
| :--- | :--- |
| **定时触发** | 每天北京时间 **02:00**（UTC `18:00`）自动运行 |
| **手动触发** | 支持在 Actions 页面手动指定上游分支、目标架构与 `ccache` 开关 |
| **构建模式** | `MULTI_PROFILE` + `ALL_PROFILES` + `PER_DEVICE_ROOTFS` |
| **产物归档** | 自动发布至 [GitHub Releases](../../releases)，并标记最新正式版 |

## 📦 覆盖架构

| Workflow Job | Target / Subtarget | 涵盖芯片与机型 |
| :--- | :--- | :--- |
| **`zte-zx279133`** | `zte/zx279133` | **ZX279133**（双核 A53）与 **ZX279132**（四核 A53）全系路由及 PON 光猫 |
| **`zx279131-generic`** | `zx279131/generic` | **ZX279131** 平台光猫（如 `ruijie_t60g` 等） |

> [!NOTE]
> `ZTE ZXSLC SR7420` 的 `sysupgrade.bin` 依赖外部原厂引导文件（`sr7420-uboot.bin`、`sr7420-header.bin`）。本仓库不分发私有二进制，因此 Release 中不包含该机型的升级包。

## 🚀 下载与刷机

1. 打开 [Releases](../../releases/latest) 页面，按设备型号下载对应固件。
2. 下载同目录下的 `*-sha256sums`，核对固件哈希值确认文件完整。
3. 首次刷机、分区布局、BootWeb 引导及救砖说明请查阅上游 [fxfall/ZWRT 文档](https://github.com/fxfall/ZWRT)。

> [!WARNING]
> 刷机存在变砖风险。首次刷入前请务必完整备份原厂分区（尤其是无线校准、PON 校准与配置分区），因刷机产生的任何后果需自行承担。

## 🧩 自定义扩展

<details>
<summary>点击展开：如何在不修改工作流的前提下追加补丁或插件</summary>

只需在仓库根目录新建对应目录并提交文件，下次构建时会自动生效：

```text
.
├── patches/
│   └── 001-my-custom.patch          # 构建前自动 git apply 到上游 ZWRT 源码
└── configs/
    ├── common.config                # 追加到全部架构的 .config
    ├── zte-zx279133.config          # 仅追加到 ZX279133 / ZX279132 架构
    └── zx279131-generic.config      # 仅追加到 ZX279131 架构
🙏 致谢
• fxfall/ZWRT — 中兴平台开源驱动、NPU 硬件卸载与机型适配
• ImmortalWrt / OpenWrt — 底层路由器操作系统框架
