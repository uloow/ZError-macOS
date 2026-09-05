# ZError macOS Build

> OCS 网课助手 AI 题库 - macOS 原生版本

## 📥 下载

点击 **Releases** 下载最新的 DMG 安装包：
- `ZError_2.2.8_aarch64.dmg` — Apple Silicon (M1/M2/M3/M4) 专用

> ⚠️ 说明：上游官方 macOS 版本目前「暂时下架，签名公证完成后重新开放」。本仓库的 2.2.8 dmg 是从上游 `dev-improvements` 分支的 2.2.8 发版源码重新编译的**未签名构建**，功能与 Windows 端 2.2.8 一致。首次运行需右键点击应用选择「打开」。

## ℹ️ 关于

这是 [ZError](https://github.com/Miaozeqiu/ZError) 的 macOS 编译版本。

### 主要功能

- OCS 网课助手 AI 题库
- 支持本地模型（Ollama）
- 支持多模型切换
- 题库管理、导入导出
- PDF/Word/Excel 题目解析
- **新增 Agent**：可对话讲解，也能识别本地文件并把题目写入题库
- **支持 CSV、Excel、Word、PDF、文本导入**；题库文件夹可一键整理
- **对话可附带图片和文件**，视觉模型可直接看图识题
- 远程模型的 API 协议改到平台上统一配置

### 系统要求

- macOS 10.13 或更高版本
- Apple Silicon (M1/M2/M3/M4) 芯片

### 安装方法

1. 下载 `ZError_2.2.8_aarch64.dmg`
2. 双击打开 DMG 文件
3. 将 ZError 拖入应用程序文件夹
4. 首次运行时，右键点击应用选择「打开」

> 应用内已集成更新器，安装后会自动检测并更新后续 macOS 版本（待上游重新开放 Mac 渠道后生效）。

## 🔗 相关链接

- **原仓库**: [Miaozeqiu/ZError](https://github.com/Miaozeqiu/ZError)
- **问题反馈**: [Issue](https://github.com/Miaozeqiu/ZError/issues)

## 📝 更新日志

### v2.2.8 (2026-09-05，基于上游 2.2.8 源码编译)
相对 2.2.7 主要更新：
- 新增 Agent：可对话讲解，也能识别本地文件并把题目写入题库
- 支持 CSV、Excel、Word、PDF、文本导入；题库文件夹可一键整理
- 对话可附带图片和文件，视觉模型可直接看图识题
- 远程模型的 API 协议改到平台上统一配置
- 其他体验优化

> 注：本版为从上游 2.2.8 源码重新编译的未签名构建（上游官方 Mac 版暂未发布）。

### v2.2.5 (2026-06-20)
- 首次发布 macOS dmg 版本
- 支持原生 macOS 界面风格
- 深色/浅色模式自动适配

---

*本仓库仅供 macOS 用户下载使用，Windows/Linux 版本请访问原仓库。*
