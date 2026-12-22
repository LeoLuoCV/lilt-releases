# Lilt 语感 · Android 更新发布

这个公开仓库用于 **Lilt 语感（Lilt）Android App** 的应用内更新分发。

## 最新版本

- **v1.1.1**（versionCode 3）
- **主更新清单（国内可直连）**：<https://cdn.jsdelivr.net/gh/LeoLuoCV/lilt-releases@main/version.json>
- **主下载地址（jsDelivr）**：<https://cdn.jsdelivr.net/gh/LeoLuoCV/lilt-releases@main/Lilt.apk>
- 下载最新 APK（GitHub Release）：<https://github.com/LeoLuoCV/lilt-releases/releases/latest/download/Lilt.apk>
- 备用更新清单（GitHub Release）：<https://github.com/LeoLuoCV/lilt-releases/releases/latest/download/version.json>

## 应用内更新怎么工作

1. App 启动约 2 秒后会自动请求 jsDelivr 主清单；失败时回退 GitHub Release 清单。也可以在 **我的 → 检查更新** 手动检查。
2. 如果 `versionCode` 大于已安装版本，会弹出新版本说明。
3. 点“立即更新”后下载 APK；App 会核对清单中的 SHA-256，再打开 Android 系统安装器。
4. 首次需要允许「Lilt 语感」安装未知应用；之后每次由系统安装界面确认。
5. 更新使用固定发布签名覆盖安装，文章、生词本、学习记录与设置都会保留。

> 中国大陆网络通常无法直接访问 github.com，因此 App 主用 jsDelivr CDN（它从本仓库 main 分支根目录读取 `version.json` 与 `Lilt.apk`）；发布新版本后需刷新 jsDelivr 缓存。更新失败不会影响已有功能。

## 说明

- 本仓库只保存更新清单、APK 与发布说明，不包含应用源码。
- 仓库 main 分支根目录的 `version.json` 与 `Lilt.apk` 是 jsDelivr 的同步源；GitHub Release 保存同一份文件的归档与备用地址。
- 旧版 v1.0.0 为调试签名，首次请先卸载再安装 v1.1.x；之后的版本都使用同一把固定发布签名。
- 更新不会静默安装，始终由用户在 Android 系统安装界面确认。
- Lilt 语感是一款个人学习用的英文精读与口语跟读 App：导入英文原文、标准朗读、点词精读与跟读练习。
