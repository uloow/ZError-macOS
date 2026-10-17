# 本地补丁说明（基于上游 dev-improvements @40ee27b，2.2.8）

本目录是 macOS 版 2.2.8 的可编译源码树，相对上游只做了下面几处最小改动，**版本号保持 2.2.8**。

## 1. 图片抓取绕过系统代理（根因修复）

`src-tauri/src/commands.rs` — `create_full_browser_request` / `create_simple_request` / `create_mobile_request`
三个客户端各加一行 `.no_proxy()`。

原因：reqwest 默认会读取系统代理。开着 Clash / Surge 这类代理时，超星图片
（`p.ananas.chaoxing.com`）和 localhost 的请求会被代理拦截，表现为

- 图片题：`以下图片本地下载失败，无法转为 base64` → 模型看不到图 → 纯文本瞎猜，正确率暴跌
- 本地图片服务：请求根本发不出去（代理拒绝 loopback）

直连实测 `200 image/jpg`，改完图片题恢复走视觉模型。

## 2. 更新检查绕过系统代理（根因修复）

`src-tauri/vendor/tauri-plugin-updater/src/updater.rs` — 检查和下载两处 `ClientBuilder`
加 `.no_proxy()`，并在 `src-tauri/Cargo.toml` 增加 `[patch.crates-io]` 指向本地副本。

原因：`https://webapi.zaizhexue.top/live/update.json`（腾讯 EdgeOne）走系统代理时返回
**HTTP 567 拦截页**，插件把非 2xx 当失败，抛出
`Could not fetch a valid release JSON from the remote`，前端每次启动弹「更新失败」。

直连同一个地址是 `200`，补丁后检查能正常返回「无新版本」。

## 3. 更新失败不再每次弹窗

`src/composables/useAppUpdate.ts` — 原生检查失败时：

- 自动检查：只打 `console.warn`，不再弹提示（原来 `tipVisible = true` 无条件执行，
  「一周后提醒」也压不住）
- 同时仍然尝试 legacy 通道，拿到新版本就正常提示
- 手动点「检查更新」时，才把错误显示出来

## 4. 补齐上游缺失导出（否则 vue-tsc 编译不过）

上游 HEAD 本身有断裂引用，`npm run build` 会失败：

- `src/services/browser/appBrowser.ts` 补 `screenshotBrowserView`（空实现，仅 DEV 调试桥用）
- `src/services/browser/eval.ts` 补 `clickFrameText`（返回 `{ok:false}`，让调用方走常规点击路径）

## 5. OCS 题库配置模板升级到 v2（消除「暂不支持图片、公式」提示）

`src/views/home/OCSConfigDialog.vue` — 内置模板从 `method: "get"` 改为 `post`，
并在 `data` 中新增图片题能力声明：

```json
"image_count": { "handler": "return (env) => (env.images || []).length" },
"v": 2
```

原因：OCS 的兼容性检测 `isAnswererWrapperSupportImageOptimize()`（`packages/scripts/src/utils/answerer-env.ts`）
要求**同时**满足「method 为 post」+「data 中引用了 `${images}`/`${suggestion_title}`/`${suggestion_options}`
或 handler 源码中出现 `env.images` 等」。旧模板两样都不满足，于是 OCS 每次答题都提示
「当前题库配置暂不支持图片、公式等题目处理」。

注意三点：

- `title` / `options` **保持 `${title}` / `${options}` 原样**，不能换成 `${suggestion_title}`——
  后者会把图片 URL 替换成 ` [图片N] ` 纯文本，ZError 端 `contains_url(title)` 判不出来，
  图片题会退化成纯文本盲猜。
- 不上传 base64（不写 `"images": "${images}"`）：一是 `resolvePlaceHolder` 用 `String.replace`
  会把数组 toString 成逗号拼接串，base64 直接报废；二是 ZError 按 URL 自己取图，传 base64
  只会让请求体和请求日志膨胀。
- ZError 早已有 `POST /query` 路由（`src-tauri/src/server.rs`），`QueryRequest` 未加
  `deny_unknown_fields`，多余字段被 serde 忽略，改 post **无需改动 Rust**。

## 6. 模型 API / 远程接口直连（修复「Timeout waiting for model response」）

新增 `src/utils/directFetch.ts`：给 `@tauri-apps/plugin-http` 的 fetch 传
`proxy: { all: { url: 'http://127.0.0.1:9', noProxy: '*' } }`。

原理：reqwest 一旦显式调用 `ClientBuilder::proxy()` 就会关闭自动系统代理探测
（`auto_sys_proxy = false`），再由 `noProxy: "*"` 对所有主机名绕过该代理 → 等效直连。
占位 URL 永远不会被真正使用。

已应用位置（全部是国内直连目标）：

| 文件 | 目标 |
| --- | --- |
| `services/questionServer/invoke.ts` | 答题模型 API（deepseek/百炼） |
| `services/questionServer/urlQuestion.ts` | 视觉模型 API（图片题） |
| `services/model/runner.ts` | 模型运行器（对话/Agent） |
| `services/model/config.ts` | 远程模型目录 |
| `views/settings/ModelSettings.vue` | 模型测试 |
| `views/settings/ModelSettings/ModelConfigDialog.vue` | 拉取模型列表 |
| `services/app/versionCheck.ts` | webapi.zaizhexue.top（代理下被 EdgeOne 拦 567） |
| `services/app/iconCache.ts` | 同上（平台图标） |
| `services/app/remoteHttp.ts` | app.zaizhexue.top 登录/上传 |

**注意 serde 字段名是 `noProxy`（camelCase）**，写成 `no_proxy` 会被静默忽略、
流量全部打进占位代理导致断网。`services/app/updateDownload.ts`（境外下载）有意不加，
保留系统代理。

## 7. 关闭更新签名产物

`src-tauri/tauri.conf.json` → `bundle.createUpdaterArtifacts: false`。

本机没有上游的 `TAURI_SIGNING_PRIVATE_KEY`，开着会打包失败。上游公钥（`plugins.updater.pubkey`）
保持原样，将来装官方签名版时仍可正常走官方更新通道。

## 构建

```bash
npm ci                              # 必须用 npm ci，见下方说明
./node_modules/.bin/tauri build -b app   # 只出 .app，DMG 单独用 hdiutil 封装
```

> 当前 CLI 版本没有 `--ignore-version-mismatches` 参数（那是旧版写法），
> 直接 build 即可；版本不符只打警告不阻断。`targets: "all"` 里的 dmg 会因为
> 调 Finder 脚本失败，所以用 `-b app` 跳过，再用 `hdiutil` 手工封装。

**不要用 `bun install`**：仓库里的 `bun.lock` 是过期的（只登记了 `@tauri-apps/api ^2`），
bun 会去装 `@tauri-apps/plugin-http` 2.8.3，而 Rust 侧 `tauri-plugin-http` 最高只有 2.5.4，
两者协议不匹配，运行时报：

```
invalid args `streamChannel` for command `fetch_read_body`
```

`package-lock.json` 里锁的 `plugin-http 2.5.2` 才是配套版本。

产物：
- `src-tauri/target/release/bundle/macos/ZError.app`
- `src-tauri/target/release/bundle/dmg/ZError_2.2.8_aarch64.dmg`

> DMG 由 `hdiutil` 手工封装（Tauri 自带的 `bundle_dmg.sh` 需要 Finder 脚本，沙箱环境下会失败）。

`.config-backup/` 里是你安装前的 `config.json` / `model_config.json` 副本——配置存在
`.app` 包内，重装会覆盖，需要时从这里拷回 `Contents/MacOS/`。

## 已知的上游遗留（本次未改）

- `update.json` 版本与 darwin 包错配：头部 `2.2.8`，`darwin-aarch64` 指向 `ZError_2.2.7_aarch64_r6.app.tar.gz`
- 配置写在 `.app` 包内（`get_exe_dir()` → `Contents/MacOS/config.json`、`model_config.json`），
  重装/更新会丢配置和密钥
- dev 分支落后 master 8 个提交（含 2.2.7 的窗口尺寸调优、关闭按钮修复）
