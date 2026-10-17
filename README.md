# ZError macOS Build

> OCS 网课助手 AI 题库 - macOS 原生版本（含本地修复）

当前版本：**2.2.8 · 子构建 r1**（`v2.2.8-r1`）

## 📥 下载

点击 **Releases** 下载最新的 DMG 安装包：

- `ZError_2.2.8_aarch64_r1.dmg` — Apple Silicon (M1/M2/M3/M4) 专用

> ⚠️ 上游官方 macOS 版本目前「暂时下架，签名公证完成后重新开放」。本仓库的构建基于上游
> `dev-improvements` 分支 2.2.8 发版源码（commit `40ee27b`），是**未签名构建**。
> 首次运行需右键点击应用选择「打开」。

## 🔧 本版（r1）修了什么

这一版不是简单重编译，而是在上游 2.2.8 源码上打了 6 处补丁，全部是 macOS 实际使用中踩到的坑：

| # | 问题 | 修复 |
| --- | --- | --- |
| 1 | 图片题正确率极低，模型像在「盲猜」 | 抓题图片的 reqwest 客户端加 `.no_proxy()`。系统代理会把超星 CDN 的图片请求拦成 403/567，图片根本没下载成功 |
| 2 | 每次启动弹「更新失败」 | vendor `tauri-plugin-updater` 并加 `.no_proxy()`。`webapi.zaizhexue.top`（EdgeOne）走代理返回 HTTP 567 拦截页，插件据此报 `Could not fetch a valid release JSON` |
| 3 | 答题偶发 `Timeout waiting for model response` | 模型 API 等 9 处请求改为直连。reqwest 默认读系统代理，代理节点抖动会拖死流式响应 |
| 4 | 更新检查失败就弹窗打断 | 自动检查失败只写日志，手动检查才提示 |
| 5 | `vue-tsc` 编译失败（上游 HEAD 有断裂引用） | 补 `screenshotBrowserView` / `clickFrameText` 两个缺失导出 |
| 6 | OCS 提示「当前题库配置暂不支持图片、公式等题目处理」 | 「复制配置」模板升级为 v2：`method: post` + 声明图片题字段。旧模板是 `get` 且不含图片字段，被 OCS 的兼容性检测判为不支持 |

详细原理、代码位置与验证方式见 [PATCHES.md](./PATCHES.md)。

## 🛠 从源码构建

```bash
npm ci                                        # 必须用 npm ci，不要用 bun install（bun.lock 已过期）
./node_modules/.bin/tauri build -b app        # 只出 .app，DMG 单独封装
```

封装 DMG：

```bash
mkdir -p /tmp/staging
cp -R src-tauri/target/release/bundle/macos/ZError.app /tmp/staging/
ln -s /Applications /tmp/staging/Applications
hdiutil create -volname "ZError" -srcfolder /tmp/staging -ov -format UDZO ZError_2.2.8_aarch64_r1.dmg
```

> Tauri 自带的 `bundle_dmg.sh` 需要驱动 Finder，无头/沙箱环境会失败，所以用 `hdiutil` 手工封装。

## ℹ️ 关于

这是 [ZError](https://github.com/Miaozeqiu/ZError) 的 macOS 编译版本。

### 主要功能

- OCS 网课助手 AI 题库
- 支持本地模型（Ollama）
- 支持多模型切换
- 题库管理、导入导出
- PDF/Word/Excel 题目解析
- **Agent**：可对话讲解，也能识别本地文件并把题目写入题库
- **支持 CSV、Excel、Word、PDF、文本导入**；题库文件夹可一键整理
- **对话可附带图片和文件**，视觉模型可直接看图识题
- 远程模型的 API 协议改到平台上统一配置

### 系统要求

- macOS 10.13 或更高版本
- Apple Silicon (M1/M2/M3/M4) 芯片

### 安装方法

1. 下载 `ZError_2.2.8_aarch64_r1.dmg`
2. 双击打开 DMG 文件
3. 将 ZError 拖入应用程序文件夹
4. 首次运行时，右键点击应用选择「打开」

> 应用内已集成更新器，安装后会自动检测并更新后续 macOS 版本（待上游重新开放 Mac 渠道后生效）。

## ⚠️ 已知限制

- 配置（`config.json`、`model_config.json`）写在 `.app` 包内的 `Contents/MacOS/`，
  **重装/升级会丢配置和 API Key**，升级前请先备份。这是上游设计，本次未改。
- 上游 `update.json` 的 `darwin-aarch64` 仍指向 2.2.7 的包，自动更新在本仓库的构建上不适用，请手动下载。
- 未签名、未公证，首次打开需右键 →「打开」。

## 🔗 相关链接

- **原仓库**: [Miaozeqiu/ZError](https://github.com/Miaozeqiu/ZError)
- **问题反馈**: [Issue](https://github.com/Miaozeqiu/ZError/issues)

## 📝 更新日志

### v2.2.8-r1 (2026-10-17，基于上游 2.2.8 源码 + 本地补丁)

- 修复图片题抓取被系统代理拦截（正确率问题的根因）
- 修复更新检查被 EdgeOne 拦截导致每次启动弹窗
- 修复模型请求经系统代理偶发超时
- 修复 OCS「题库配置暂不支持图片、公式」提示
- 修复上游 HEAD 编译失败

### v2.2.8 (2026-09-05，基于上游 2.2.8 源码编译)

- 新增 Agent：可对话讲解，也能识别本地文件并把题目写入题库
- 支持 CSV、Excel、Word、PDF、文本导入；题库文件夹可一键整理
- 对话可附带图片和文件，视觉模型可直接看图识题
- 远程模型的 API 协议改到平台上统一配置

### v2.2.5 (2026-06-20)

- 首次发布 macOS dmg 版本
- 支持原生 macOS 界面风格
- 深色/浅色模式自动适配

---

*本仓库仅供 macOS 用户下载使用，Windows/Linux 版本请访问原仓库。*
