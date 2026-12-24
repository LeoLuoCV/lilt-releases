# Lilt 语感 · Android 更新发布

这个公开仓库用于 **Lilt 语感（Lilt）Android App** 的应用内更新分发。

## 最新版本

- **v1.2.2**（versionCode 6，2026-12-24）
- **主更新清单（国内可直连）**：<https://cdn.jsdelivr.net/gh/LeoLuoCV/lilt-releases@main/version.json>
- **主下载地址（jsDelivr）**：<https://cdn.jsdelivr.net/gh/LeoLuoCV/lilt-releases@main/Lilt.apk>
- 下载最新 APK（GitHub Release）：<https://github.com/LeoLuoCV/lilt-releases/releases/latest/download/Lilt.apk>
- 备用更新清单（GitHub Release）：<https://github.com/LeoLuoCV/lilt-releases/releases/latest/download/version.json>

本次 APK：**7,176,056 字节**，SHA-256 `bc032f89b3c4674d213056d6b7fa036a6518e134a17f438bb5adece4b6a93caf`。

## v1.2.2 更新内容

- **打开就是今日推荐，顶部新增查词栏**：冷启动固定进入今日推荐（划掉重开也一样）；书架、文章、进度、生词本、偏好与设置全部保留；顶部输入一个英文单词即可查。
- **查完自动朗读一遍**：查到词后用当前声音/语速自动读一次；可点「再听一遍」。点形近词继续查时会换词再读。
- **牛津英文释义优先，中文折叠**：主释义来自 Oxford Advanced Learner's Dictionary（牛津高阶学习词典）公开词条：词性、英美音标、英文释义、英文例句、CEFR 等级与原词条链接。默认只显示英文；**点一下**才展开中文释义，同时展开形近词中文与辨析。
- **考研范围内的形近词 + 辨析**：164 组精选形近词辨析（412 个词，如 affect/effect、adapt/adopt、principal/principle、quiet/quite/quit、sensible/sensitive）；未覆盖的词在同⼀份 2025 考研英语（一）大纲词表内按拼写距离挑选并生成辨析。**所有形近词均不超出考研大纲**；点击形近词可继续查。
- **取不到牛津时不卡住**：明确标注的备用英文释义（WordNet / Free Dictionary，非牛津）+ 重试牛津；查不到词时给出温和提示且不自动朗读；中文折叠与形近词仍可用。
- 同步包含 v1.2.1 的朗读自然度改进（4 个新一代多语言音色、逐音色试听、按段连贯合成、段落连读状态）与 v1.2.0 的每日推荐（168 篇时事分级 + 28 篇公版名著）。

## 数据与许可说明

- 牛津英文释义按需读取自牛津官网公开词条页（只取所查词、附原文链接），版权归 Oxford University Press；适合个人学习使用，商用需向 OUP 取得授权。详见 App 内「牛津原词条」与仓库源码中的 `THIRD_PARTY_NOTICES.md`。
- 形近词词表来自 `exam-data/NETEMVocabulary`（2025 考研英语（一）大纲词汇，CC BY-NC-SA 4.0）；本项目为非商业个人学习用途。
- 每日推荐为 App 内置的 2026 年 11–12 月时事内容包，不是实时新闻流；后续随版本更新。

## 应用内更新怎么工作

1. App 启动约 2 秒后自动请求 jsDelivr 主清单；失败时回退 GitHub Release 清单。也可以在 **我的 → 检查更新** 手动检查。
2. 如果 `versionCode` 大于已安装版本，会弹出新版本说明。
3. 点“立即更新”后下载 APK；App 会核对清单中的 SHA-256，再打开 Android 系统安装器。
4. 首次需要允许「Lilt 语感」安装未知应用；之后每次由系统安装界面确认。
5. 更新使用固定发布签名覆盖安装，文章、生词本、学习记录与设置都会保留（v1.1.0 / v1.1.1 / v1.2.0 / v1.2.1 → v1.2.2 可直接升级）。
6. 更早的 v1.0.0 调试签名版：请先卸载一次再安装。

> 中国大陆网络通常无法直接访问 github.com，因此 App 主用 jsDelivr CDN（它从本仓库 main 分支根目录读取 `version.json` 与 `Lilt.apk`）；发布新版本后需刷新 jsDelivr 缓存。更新失败不会影响已有功能。

## 说明

- 本仓库只保存更新清单、APK 与发布说明，不包含应用源码。
- 仓库 main 分支根目录的 `version.json` 与 `Lilt.apk` 是 jsDelivr 的同步源；GitHub Release 保存同一份文件的归档与备用地址。
- 更新不会静默安装，始终由用户在 Android 系统安装界面确认。
