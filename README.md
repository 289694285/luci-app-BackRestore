# luci-app-BackRestore · OpenWrt 一键备份与恢复

（OpenWrt One-click Backup & Restore）把整个 `/overlay`（**全部已安装软件包 + 全部配置**）打包为一个 `.tar.gz` 归档，随时可下载保存或一键恢复重启。适用于 ImmortalWrt / OpenWrt x86_64。


## 界面预览

![一键备份与恢复 LuCI 界面](screenshot-obr.png)

## 项目来源

- 上游项目：**[wukongdaily/OpenBackRestore](https://github.com/wukongdaily/OpenBackRestore/)**
- 本仓库发布的是在其基础上适配 ImmortalWrt x86_64 / apk 包管理、补充中文提示与 f2fs 恢复保护后的**定制重打包版本**（`luci-app-obr`），上游以 shell + LuCI JS 实现同名的「一键备份与恢复」功能。

## 功能

- **备份**：一键打包 overlay 为归档，文件名自动带主机名与时间戳，可直接浏览器下载
- **恢复**：上传之前下载的 `.tar.gz`，一键恢复全部配置与软件包并自动重启
- 恢复过程实时显示进度（解压 → 恢复 overlay → 重启），常见失败原因（空间不足、归档损坏等）有明确中文提示
- 备份文件含 `overlay_backup.tar.gz` 用于校验合法性

## 安装

```sh
apk add --allow-untrusted ./luci-app-obr-<版本>.apk
```

## 使用方法

LuCI 菜单 → **系统 → 一键备份与恢复**：

1. **备份**：点「创建备份」→ 等待打包完成 → 点「下载备份」保存到电脑
2. **恢复**：
   - 第 ① 步：选择之前下载的 `.tar.gz` 备份文件并上传
   - 第 ② 步：点「恢复并重启」，等待自动完成（路由器会重启，重启后用备份里的密码/LAN IP 重新连接）

## ⚠️ 恢复注意事项（重要）

- 恢复会**覆盖当前全部配置与已安装软件包**，包括 LAN IP、root 密码、SSH 密钥与软件源，**不可撤销**
- 跨设备恢复可能导致恢复后无法访问路由器（LAN IP 变了/密码变了），请提前知悉备份内容
- f2fs 恢复需要接近「备份解压后大小」的 `/overlay` 空闲空间；空间不足时先重启路由器回收空间再试
- 排查日志：`/tmp/obr/backup.log`、`/tmp/obr/restore.log`

## 版本

- **1.0-r12**：当前发布版（apk-tools v3 容器格式）
