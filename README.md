# Cage for fnOS

[English](README.en.md) · [下载](https://github.com/lin1740/fnos_Claude-Cage/releases) · [反馈](https://github.com/lin1740/fnos_Claude-Cage/issues)

Cage 将 [Claude Cage](https://github.com/Lee-xeo/Claude-Cage) 的隔离工作区接入飞牛 fnOS。在应用中心打开后，可使用浏览器、终端和项目目录。

## 目录

- [功能特性](#功能特性)
- [安装要求](#安装要求)
- [安装方法](#安装方法)
- [访问与使用](#访问与使用)
- [升级与卸载](#升级与卸载)
- [故障排查](#故障排查)

## 功能特性

- 同一个签名 FPK 支持 x86_64 和 ARM64。
- 支持自动创建专属 Debian 虚拟机，也可连接已有 Linux 虚拟机。
- 通过飞牛统一网关访问，可选独立 HTTPS 入口。
- 支持通过飞牛文件选择器授权项目目录。

## 安装要求

| 项目 | 要求 |
| --- | --- |
| fnOS | 1.2.0401 或更高 |
| 架构 | x86_64 或 ARM64 |
| 依赖 | 飞牛虚拟机应用 |
| 建议资源 | 2 核、3 GiB 内存，并为虚拟机磁盘预留空间 |

## 安装方法

1. 在 [Releases](https://github.com/lin1740/fnos_Claude-Cage/releases) 下载签名 FPK。
2. 在飞牛应用中心选择「手动安装」，上传 FPK。
3. 选择数据卷、虚拟机资源和连接方式。托管模式会下载 Debian 镜像并准备组件，耗时取决于网络和设备性能。

## 访问与使用

从应用中心打开 Cage。需要使用 NAS 上的目录时，在 Cage 中选择项目文件夹，并在飞牛授权对话框确认。独立 HTTPS 入口需在设置中显式启用。

## 升级与卸载

升级前备份重要项目。卸载时可以保留专属虚拟机供重装后使用，也可明确选择同时删除虚拟机磁盘和配置。

## 故障排查

- **首次打开耗时长**：检查安装向导和虚拟机启动状态。
- **浏览器长时间没有画面**：记录点击时间、NAS 架构和出现的提示，查看应用日志 `/var/apps/ClaudeCage/var/cage.log`。
- **文件夹授权失败**：从飞牛应用中心打开 Cage，再检查应用的文件访问权限。

提交问题时请移除日志中的口令、令牌和私有地址。

## 上游与许可

上游为 [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage)。许可见 [LICENSE](LICENSE)。

