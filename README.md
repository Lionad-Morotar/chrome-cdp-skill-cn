# chrome-cdp

让你的 AI 智能体看到并与你的**实时 Chrome 会话**进行交互 —— 你已经打开的标签页、已登录的账户、当前页面状态。无需浏览器自动化框架，无需单独的浏览器实例，无需重新登录。

开箱即用，支持任何 Chrome 安装。只需一个开关即可启用，无需安装其他内容。

## 为什么这很重要

大多数浏览器自动化工具都会启动一个全新的、隔离的浏览器。而这个工具连接到你已经在运行的 Chrome，因此你的智能体可以：

- 读取你已登录的页面（Gmail、GitHub、内部工具等）
- 与你正在使用的标签页交互
- 查看工作流中页面的实际状态，而不是干净的重新加载

## 安装

### 作为 pi skill

```bash
pi install git:github.com/pasky/chrome-cdp-skill@v1.0.1
```

### 用于其他智能体（Amp、Claude Code、Cursor 等）

将 `skills/chrome-cdp/` 目录克隆或复制到你的智能体加载 skill 或上下文的任何位置。唯一的运行时依赖是 **Node.js 22+** —— 无需 npm install。

### 在 Chrome 中启用远程调试

导航到 `chrome://inspect/#remote-debugging` 并切换开关。就这么简单。

CLI 会自动检测 macOS 和 Linux 上的 Chrome、Chromium、Brave、Edge 和 Vivaldi。如果你的浏览器将 `DevToolsActivePort` 存储在非标准位置，请将 `CDP_PORT_FILE` 环境变量设置为完整路径。

## 使用方法

```bash
scripts/cdp.mjs list                              # 列出打开的标签页
scripts/cdp.mjs shot   <target>                   # 截图 → 运行时目录
scripts/cdp.mjs snap   <target>                   # 无障碍树（紧凑、语义化）
scripts/cdp.mjs html   <target> [".selector"]     # 完整 HTML 或限定到 CSS 选择器
scripts/cdp.mjs eval   <target> "expression"      # 在页面上下文中评估 JS
scripts/cdp.mjs nav    <target> https://...       # 导航并等待加载
scripts/cdp.mjs net    <target>                   # 网络资源计时
scripts/cdp.mjs click  <target> "selector"        # 按 CSS 选择器点击元素
scripts/cdp.mjs clickxy <target> <x> <y>          # 在 CSS 像素坐标处点击
scripts/cdp.mjs type   <target> "text"            # 在聚焦元素处输入（可在跨域 iframe 中工作）
scripts/cdp.mjs loadall <target> "selector"       # 点击“加载更多”直到消失
scripts/cdp.mjs evalraw <target> <method> [json]  # 原始 CDP 命令透传
scripts/cdp.mjs open   [url]                      # 打开新标签页（触发允许提示）
scripts/cdp.mjs stop   [target]                   # 停止守护进程
```

`<target>` 是 `list` 显示的 targetId 的唯一前缀。

## 为什么不使用 chrome-devtools-mcp？

[chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) 会在每个命令上重新连接，因此 Chrome 的“允许调试”模态框可能会反复出现，并且在打开许多标签页时目标枚举会超时。`chrome-cdp` 为每个标签页保持一个持久的守护进程 —— 模态框只弹出一次，并且可以可靠地处理 100+ 个标签页。

## 工作原理

直接连接到 Chrome 的远程调试 WebSocket —— 无需 Puppeteer，无需中介。首次访问标签页时，会生成一个轻量级的后台守护进程来保持会话打开。Chrome 的“允许调试”模态框每个标签页只出现一次；后续命令会静默重用守护进程。守护进程在 20 分钟不活动后自动退出。

这种方法也是它能够可靠地处理 100+ 个打开标签页的原因，而基于 Puppeteer 的工具在目标枚举期间经常超时。
