# Irreadest

**Irreadest** 是基于开源跨平台电子书阅读器 [Readest](https://github.com/readest/readest)（AGPL-3.0 协议，Next.js + Tauri v2 架构）的个人自用编译分支，面向 Windows、Linux 与 Android 三端，开箱解锁第三方云存储同步并支持与官方 Readest 共存。

## 与上游 Readest 的主要差异

| 项目 | 上游 Readest | Irreadest（本分支） |
| :--- | :--- | :--- |
| 第三方云存储同步（WebDAV / S3 / Google Drive / OneDrive） | 需要付费订阅或买断 | 编译期通过 `NEXT_PUBLIC_SELF_HOSTED=true` 解锁 |
| 官方自动更新 | 开启（指向官方 Release） | 关闭，避免自编译版本被官方更新覆盖 |
| 与官方 Readest 共存 | 同包名无法共存 | 使用独立名称 `Irreadest` 与包名 `com.bilingify.irreadest`，三端均可与官方版共存 |
| 构建与发布方式 | 官方 CI（含 R2 / Sentry / Apple 公证） | 精简版 GitHub Actions（`.github/workflows/self-build.yml`），产物直接归档到 Actions Artifacts |

## 修改清单（同步上游时核对用）

本分支仅对以下 4 个上游文件做了最小化修改，并新增 1 个编译工作流：

1. `apps/readest-app/src-tauri/tauri.conf.json`
   - `productName` 改为 `"Irreadest"`，`identifier` 改为 `"com.bilingify.irreadest"`。
   - `bundle.createUpdaterArtifacts` 改为 `false`，`plugins.updater.endpoints` 清空为 `[]`。
   - 保留 `mainBinaryName: "readest"` 与 `**/Readest/**/*` 路径权限不变。
2. `apps/readest-app/src-tauri/src/lib.rs`
   - `SINGLE_INSTANCE_DBUS_ID` 改为 `"com.bilingify.irreadest"`，避免 Linux 下与官方版双开冲突。
3. `apps/readest-app/.env.tauri`
   - `DBUS_ID` 改为 `com.bilingify.irreadest`。
4. `apps/readest-app/src-tauri/gen/android/app/build.gradle.kts`
   - 仅将 `applicationId` 改为 `"com.bilingify.irreadest"`，保留 `namespace = "com.bilingify.readest"` 以兼容 Rust 墨水屏 JNI 接口与 `MainActivity`。
5. `.github/workflows/self-build.yml`（新增）
   - 负责 Windows（NSIS）、Linux（`.deb` / `.AppImage`，CEF 运行时）与 Android（`aarch64` APK）三端云端自动编译。
   - 构建时自动生成 `apps/readest-app/.env.local` 并写入 `NEXT_PUBLIC_SELF_HOSTED=true`。

## 使用 GitHub Actions 构建

### 1. 配置 Android 固定签名密钥（推荐）

如果不配置以下 Secrets，工作流会自动生成临时密钥签名（可正常安装，但以后更新时无法直接覆盖安装，需先卸载旧版）。在仓库的 **Settings → Secrets and variables → Actions** 中添加：

- `ANDROID_KEY_BASE64`：本地 `.jks` 签名文件的单行 Base64 编码
- `ANDROID_KEY_ALIAS`：密钥别名（如 `irreadest`）
- `ANDROID_KEY_PASSWORD`：密钥库密码（生成时保持 storepass 与 keypass 一致）

### 2. 触发编译与下载产物

1. 进入仓库顶部的 **Actions** 页面，在左侧选择 **Self-Build Irreadest**。
2. 点击右侧 **Run workflow** 手动触发。
3. 等待构建完成后，在当次运行页面底部的 **Artifacts** 中下载对应平台安装包：
   - Windows：`irreadest-windows`（`.exe` 安装包）
   - Linux：`irreadest-linux`（`.deb` 与 `.AppImage`）
   - Android：`irreadest-android`（`app-universal-release.apk`）

## 多端同步说明

- **WebDAV / S3**：在三端打开 **设置 → 云同步**，关闭 Readest Cloud，填入同一个服务器地址与目录即可同步书库、阅读进度与批注。
- **Google Drive / OneDrive**：若同一台设备上同时安装了官方 Readest 与 Irreadest，OAuth 授权回调时系统可能会弹出应用选择器，选择 **Irreadest** 即可。

## 跟进上游更新

建议在 [readest/readest Releases](https://github.com/readest/readest/releases) 发布新正式版后再同步：

1. 在仓库主页点击 **Sync fork → Update branch** 合并上游更新。
2. 若出现合并冲突，通常集中在 `tauri.conf.json` 或 `build.gradle.kts`，按上方“修改清单”保留本分支改动即可。
3. 重新触发 **Self-Build Irreadest** 工作流编译并覆盖安装。

## 开源协议与致谢

本项目基于 [readest/readest](https://github.com/readest/readest) 修改，继续遵循原项目的 **GNU Affero General Public License v3.0 (AGPL-3.0)** 协议，完整协议文本见根目录 [LICENSE](https://www.google.com/search?q=LICENSE)。所有核心阅读引擎与功能版权归 Readest 原作者及社区贡献者所有。
