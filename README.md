# Lilt 语感 · Android 更新发布

这个公开仓库用于 **Lilt 语感（Lilt）Android App** 的应用内更新分发。

## 最新版本

- **v1.2.1**（versionCode 5，2026-12-24）
- **主更新清单（国内可直连）**：<https://cdn.jsdelivr.net/gh/LeoLuoCV/lilt-releases@main/version.json>
- **主下载地址（jsDelivr）**：<https://cdn.jsdelivr.net/gh/LeoLuoCV/lilt-releases@main/Lilt.apk>
- 下载最新 APK（GitHub Release）：<https://github.com/LeoLuoCV/lilt-releases/releases/latest/download/Lilt.apk>
- 备用更新清单（GitHub Release）：<https://github.com/LeoLuoCV/lilt-releases/releases/latest/download/version.json>

本次 APK：**7,013,838 字节**，SHA-256 `90f8605c06444366890a4a9891ea0b3d882954254d1a355e0c10edef14d5afc6`。

## v1.2.1 更新内容

- **朗读更自然：新音色 + 按段连贯合成 + 试听**
  - 新增 4 个 Edge 新一代多语言音色（Emma M / Andrew M / Ava M / Brian M），新用户默认 Emma M。
  - 声音设置新增逐个音色「试听」，点 ▶ 直接听示例句。
  - 连续朗读改为按自然段/短块整段合成：句间语调自然衔接，不再逐句重新起音；高亮按 Edge 句边界逐句精准推进，Player 显示「段落连读」。
  - 合成语气略微放缓（-5%）；单句精听、点词、跟读、生词本、进度均保留；段落合成失败/离线自动回退逐句朗读与系统语音。
- 同步包含 v1.2.0 的每日推荐：7 个兴趣方向（科技、生活、美食、旅行、心理、自然、名著）、4 档难度、每天 5 / 7 / 10 篇；168 篇紧跟时事的原创分级短文 + 28 篇公版名著；偏好、进度与设置保存在本机。

## 应用内更新怎么工作

1. App 启动约 2 秒后会自动请求 jsDelivr 主清单；失败时回退 GitHub Release 清单。也可以在 **我的 → 检查更新** 手动检查。
2. 如果 `versionCode` 大于已安装版本，会弹出新版本说明。
3. 点“立即更新”后下载 APK；App 会核对清单中的 SHA-256，再打开 Android 系统安装器。
4. 首次需要允许「Lilt 语感」安装未知应用；之后每次由系统安装界面确认。
5. 更新使用固定发布签名覆盖安装，文章、生词本、学习记录与设置都会保留（v1.1.0 / v1.1.1 / v1.2.0 → v1.2.1 可直接升级）。
6. 更早的 v1.0.0 调试签名版：请先卸载一次再安装。

> 中国大陆网络通常无法直接访问 github.com，因此 App 主用 jsDelivr CDN（它从本仓库 main 分支根目录读取 `version.json` 与 `Lilt.apk`）；发布新版本后需刷新 jsDelivr 缓存。更新失败不会影响已有功能。

## 说明

- 本仓库只保存更新清单、APK 与发布说明，不包含应用源码。
- 仓库 main 分支根目录的 `version.json` 与 `Lilt.apk` 是 jsDelivr 的同步源；GitHub Release 保存同一份文件的归档与备用地址。
- 每日推荐为 App 内置的 2026 年 11–12 月时事内容包，不是实时新闻流；后续内容随版本更新。除名著外，短文是 Lilt 根据公开报道重新撰写的英语学习材料，标注来源与日期；名著为公版作品的分级改写。
- 更新不会静默安装，始终由用户在 Android 系统安装界面确认。
