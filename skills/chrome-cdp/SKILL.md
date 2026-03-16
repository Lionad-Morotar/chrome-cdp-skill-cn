---
name: chrome-cdp
description: 与本地 Chrome 浏览器会话交互（仅在被要求检查、调试或与 Chrome 中打开的页面交互后，经用户明确批准）
---

# Chrome CDP

轻量级 Chrome DevTools Protocol CLI。通过 WebSocket 直接连接 —— 无需 Puppeteer，支持 100+ 个标签页，即时连接。

## 先决条件

- Chrome（或 Chromium、Brave、Edge、Vivaldi），并启用了远程调试：打开 `chrome://inspect/#remote-debugging` 并切换开关
- Node.js 22+（使用内置的 WebSocket）
- 如果你的浏览器的 `DevToolsActivePort` 在非标准位置，请将 `CDP_PORT_FILE` 设置为其完整路径

## 命令

所有命令都使用 `scripts/cdp.mjs`。`<target>` 是 `list` 中的**唯一** targetId 前缀；复制 `list` 输出中显示的完整前缀（例如 `6BE827FA`）。CLI 会拒绝模棱两可的前缀。

### 列出打开的页面

```bash
scripts/cdp.mjs list
```

### 截图

```bash
scripts/cdp.mjs shot <target> [file]    # 默认：运行时目录中的 screenshot-<target>.png
```

仅捕获**视口**。如果需要首屏以下的内容，请先用 `eval` 滚动。输出包括页面的 DPR 和坐标转换提示（请参阅下面的**坐标**）。

### 无障碍树快照

```bash
scripts/cdp.mjs snap <target>
```

### 评估 JavaScript

```bash
scripts/cdp.mjs eval <target> <expr>
```

> **注意：** 当 DOM 可能在多个 `eval` 调用之间发生变化时（例如，点击忽略后，卡片索引会移位），避免使用基于索引的选择（`querySelectorAll(...)[i]`）。在一个 `eval` 中收集所有数据或使用稳定的选择器。

### 其他命令

```bash
scripts/cdp.mjs html    <target> [selector]   # 完整页面或元素 HTML
scripts/cdp.mjs nav     <target> <url>         # 导航并等待加载
scripts/cdp.mjs net     <target>               # 资源计时条目
scripts/cdp.mjs click   <target> <selector>    # 按 CSS 选择器点击元素
scripts/cdp.mjs clickxy <target> <x> <y>       # 在 CSS 像素坐标处点击
scripts/cdp.mjs type    <target> <text>         # 在当前焦点处 Input.insertText；与 eval 不同，可在跨域 iframe 中工作
scripts/cdp.mjs loadall <target> <selector> [ms]  # 点击“加载更多”直到消失（点击之间默认 1500 毫秒）
scripts/cdp.mjs evalraw <target> <method> [json]  # 原始 CDP 命令透传
scripts/cdp.mjs open    [url]                  # 打开新标签页（每个都会触发允许提示）
scripts/cdp.mjs stop    [target]               # 停止守护进程
```

## 坐标

`shot` 以原生分辨率保存图像：图像像素 = CSS 像素 × DPR。CDP 输入事件（`clickxy` 等）使用 **CSS 像素**。

```
CSS 像素 = 截图图像像素 / DPR
```

`shot` 会打印当前页面的 DPR。典型的 Retina（DPR=2）：将截图坐标除以 2。

## 提示

- 对于页面结构，优先使用 `snap --compact` 而不是 `html`。
- 在跨域 iframe 中输入文本时使用 `type`（而不是 eval）—— 先用 `click`/`clickxy` 聚焦，然后 `type`。
- Chrome 会在首次访问时每个标签页显示一次“允许调试”模态框。后台守护进程会保持会话活动，因此后续命令无需进一步批准。守护进程在 20 分钟不活动后自动退出。
