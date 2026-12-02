# 摸鱼鱼鱼 — 项目协作说明

给接手这个项目的 AI 助手（Cursor / Claude Code / WorkBuddy 等）看的说明。改代码前先读完这份。

## 项目是什么

Electron 桌面置顶小窗浏览器，中文产品名「摸鱼鱼鱼」。`Alt+Q` 一键隐藏，可当迷你浏览器、文档阅读器、漫画阅读器用。当前版本 1.0.1。

## 技术栈

- Electron 33.4.11 + electron-builder 25（NSIS 安装包）
- 原生 JavaScript，无前端框架、无构建步骤
- 唯一运行时依赖：`mammoth`（docx → HTML）
- 目标平台：Windows 10/11 x64

## 文件结构与职责

| 文件 | 职责 |
| --- | --- |
| `main.js` | 主进程：窗口/托盘/全局热键/IPC/设置持久化/本机 HTTP 联动服务 |
| `index.html` | 全部 UI 与阅读器逻辑（单文件，约 56KB，含内联脚本） |
| `preload.js` | 渲染进程 bridge API |
| `webview-preload.js` | 注入网页：中键拖动、细滚动条、链接拦截、文件拖放 |
| `lib/comic.js` | 漫画解析：zip 中央目录、store/deflate 解压、自然排序 |
| `lib/mammoth.browser.min.js` | docx 转 HTML（浏览器端） |
| `build/icon.ico`、`icon.png` | 图标 |
| `docs/screenshot.png` | README 截图 |

## 关键约定（别踩）

1. **用户数据目录固定**：`%APPDATA%\摸鱼鱼鱼`（由 `productName` 决定，不是安装目录名）。窗口设置在 `layout.json`，收藏/历史/主题在 localStorage。**改代码绝不能动这个路径或存储结构**，否则用户升级后配置全丢。
2. **`productName` 含中文**，但安装目录名会回退成 `name`（`moyu-window`）；release 资产文件名必须用 ASCII，否则 gh CLI 会把它截断成 `-.-1.0.0.exe`。
3. **测试模式**：`MOYU_TEST=1` 使用独立临时 userData、不建托盘、不注册 `Alt+Q`。可用 `MOYU_PROFILE=<名>` 固定目录为 `%TEMP%/moyu-test-profile-<名>`，用于预写 `layout.json` 控制窗口尺寸。
4. **悬停显隐**用 300ms 轮询 `screen.getCursorScreenPoint()`，连续 7 tick 不在窗口内才隐藏；用 `showInactive()` 显示以避开抢焦点。改这段要小心回归。
5. **单实例锁** + 托盘必须先 `destroy()` 旧实例再重建（否则出现一排幽灵图标）。

## 常用命令（Windows + Git Bash）

```bash
PROJ="C:/Users/Administrator/WorkBuddy/2026-11-04-08-57-02/moyu-window"

# 语法校验（index.html 的内联脚本要单独抽出来 node --check）
node --check "$PROJ/main.js"

# 开发运行（测试模式，干净数据）
cd "$PROJ" && MOYU_TEST=1 MOYU_PORT=47899 npm start

# 打包（产物：dist/摸鱼鱼鱼-安装包-<version>.exe）
cd "$PROJ" && env -u ELECTRON_RUN_AS_NODE ./node_modules/.bin/electron-builder --win
```

## 环境坑（血泪经验）

- Git Bash 里 `cd` 有时不持久，命令尽量用绝对路径或 `cd "$PROJ" && ...` 串起来。
- 环境变量里的 `ELECTRON_RUN_AS_NODE` 会让 electron 以 node 模式启动，打包/运行前用 `env -u ELECTRON_RUN_AS_NODE`。
- GNU tar 会把 `C:\...` 误判为远程主机，解压前 `export TAR_OPTIONS="--force-local"`。
- **网络代理**：环境变量 `http_proxy` 指向的 `127.0.0.1:13683` 已失效；可用代理是 `127.0.0.1:10808`。git 用 `git -c http.proxy=http://127.0.0.1:10808 push`，gh/curl 用 `HTTPS_PROXY=http://127.0.0.1:10808` 前缀。
- gh CLI 位置：`C:/Users/Administrator/.local/bin/gh.exe`，已登录账号 `ni4fox`。
- 修改后交付前必做：语法校验 → 测试模式冒烟 → 打包 → （如用户要求）推 GitHub release。

## 协作建议（多 agent 同时改）

这个项目所有 UI 集中在 `index.html`，主进程集中在 `main.js`，多人/多 agent 同时改容易冲突。约定：

- 一个 agent 一次只负责一个文件域：UI/阅读器 → `index.html`；窗口/IPC/托盘 → `main.js`；漫画 → `lib/comic.js`。
- 改动走 git 分支，改完由人合并，不要把多个 agent 的输出直接堆在工作区。
- 每次交付前跑语法校验与打包冒烟，确认无回归。
