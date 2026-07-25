# BilibiliHotkeyManager

Bilibili 快捷键管理器 —— 一个浏览器扩展，对Bilibili自带播放器的每个快捷键进行单独启用管理，以防止误触和冲突。

![Demo](demo.png)

## 功能

B 站播放器默认把一大批单字母键绑定到了点赞、投币、收藏等操作上，很容易误触或者和其他扩展的快捷键冲突。本扩展在页面最早期接管键盘事件，把你不想要的快捷键拦下来，其余照常放行。

- 逐个开关：12 组快捷键各自独立控制，随开随停，无需刷新页面
- 不影响输入：在评论框、搜索框、弹幕输入框中打字时自动放行
- 不误伤其他扩展：不会打断同一层级上其他扩展的监听器
- 支持视频页与直播页

### 可管理的按键

| 按键 | B 站默认行为 |
| --- | --- |
| G | 关注 UP 主 |
| Q | 点赞 |
| W | 投币 |
| E | 收藏 |
| R | 一键三连 |
| F | 全屏 |
| D | 弹幕开关 |
| M | 静音 |
| ← → | 快退 / 快进 |
| ↑ ↓ | 音量增减 |
| 滚轮 | 全屏时调节音量 |
| [ ] | 上一集 / 下一集 |

带 Ctrl、Alt、Cmd 的组合键一律不拦截，且浏览器原生快捷键不受影响。

### 兼容性

仅支持 Chromium 内核浏览器（Chrome、Edge 等）。Firefox 与 Safari 的扩展 API 存在差异，暂未适配。

## 安装

扩展尚未上架商店，需要以开发者模式手动加载。

1. 获取代码：`git clone https://github.com/L0kayata/BilibiliHotkeyManager.git`，或点击绿色 **Code** 按钮选择 **Download ZIP** 后解压
2. 打开浏览器的扩展管理页（Chrome 为 `chrome://extensions`，Edge 为 `edge://extensions`）
3. 打开扩展管理页右上角的「开发者模式」
4. 点击「加载已解压的扩展程序」，选择 `BilibiliHotkeyManager` 目录

安装完成后，工具栏会出现扩展图标。更新代码后回到扩展管理页点一次刷新即可生效。

## 使用

点击工具栏图标打开设置面板：

- 开关置于**红色（打开）**表示该快捷键被**拦截**，置于绿色（关闭）表示保持 B 站原有行为
- 「全部禁用」把所有快捷键一次性拦截，「全部启用」把它们全部恢复
- 修改会立刻推送到当前打开的 B 站标签页；其他已打开的标签页在下次刷新后生效

## 更新记录

### v1.3.0 — 2026-07-25
- 修复在新版评论框中打字被误拦截的问题。通过 `composedPath()` 穿透 Shadow DOM 识别真实的输入目标，并补充深层 `activeElement` 兜底

### v1.2.0 — 2025-09-30
- 支持直播播放器：增加 `keyup` 阶段拦截，覆盖直播页响应抬键的快捷键
- 修复因使用 `stopImmediatePropagation()` 导致其他扩展快捷键失效的问题，改回 `stopPropagation()`

### v1.1.0 — 2025-09-18
- 新增滚轮音量拦截，仅在全屏 / 网页全屏下生效
- 通过 `MutationObserver` 监听播放器 `data-screen` 属性，按需挂载与卸载滚轮监听器

### v1.0.0 — 2025-08-30
- 首个可用版本：G / Q / W / E / R / F / D / M、方向键、`[]` 共 11 组快捷键的独立开关
- 设置面板、图标、批量启用与禁用

## 项目结构

纯前端扩展，没有构建步骤、没有第三方依赖，源码即产物。

```
BilibiliHotkeyManager/
├── manifest.json    扩展清单（Manifest V3），声明权限、内容脚本注入规则与弹窗入口
├── content.js       内容脚本，注入到 *.bilibili.com，负责全部拦截逻辑
├── popup.html       设置面板结构，每个开关用 data-key 标识对应配置项
├── popup.css        设置面板样式
├── popup.js         设置面板逻辑：读写配置、向内容脚本广播变更
├── icons/           16 / 48 / 128 三种尺寸的扩展图标
├── demo.png         README 使用的界面截图
└── LICENSE          GPL-3.0
```

### 运行机制

**配置存储**：唯一的配置对象是 `chrome.storage.sync` 中的 `blockedKeys`，形如 `{ g: false, arrows: true, wheel: false, ... }`，值为 `true` 表示拦截。`content.js` 与 `popup.js` 各自持有一份同名的默认值，新增按键时两处都要改。

**配置下发**：`popup.js` 写入 storage 后，通过 `chrome.tabs.sendMessage` 向当前活动的 B 站标签页发送 `UPDATE_BLOCKED_KEYS` 消息，内容脚本收到后直接替换内存中的 `blockedKeys`，因此改动立即生效、无需刷新。

**键盘拦截**：内容脚本以 `run_at: document_start` 注入，在**捕获阶段**监听 `keydown`、`keypress`、`keyup`，抢在 B 站脚本之前判断。三个事件都要拦是因为视频播放器响应 `keydown`，而直播播放器部分按键响应 `keyup`，只拦前者会漏掉直播页。

命中拦截时调用 `stopPropagation()` 而**不是** `stopImmediatePropagation()`。后者会连带阻断绑定在 document 上的其他扩展的监听器，曾经导致其他扩展的快捷键一并失灵（见 v1.2.0 后的修复）。

**输入框放行**：`isEventFromEditable()` 先用 `event.composedPath()` 遍历事件的完整传播路径，逐个判断是否为 `input` / `textarea` / `select` / `contenteditable` / `role="textbox"`。这一步是必需的：新版评论框 `bili-comment-box` 嵌套在多层 open Shadow DOM 内，事件冒泡到 document 时 `event.target` 会被重定向成最外层的宿主元素，直接读 `target` 只能看到一个自定义标签。若 `composedPath` 不可用或路径中没有编辑区（输入法候选框、@ 提及弹窗等情况），再用 `getDeepActiveElement()` 逐层穿透 shadow root 取真实焦点元素作为兜底。

**滚轮拦截**：滚轮只在全屏状态下调音量，非全屏时是正常的页面滚动，所以监听器不能常驻。`MutationObserver` 监视 `.bpx-player-container` 的 `data-screen` 属性，值为 `web`（网页全屏）或 `full`（全屏）时才挂上 `wheel` 监听器，退出全屏时立即摘掉。播放器容器可能晚于脚本出现，`findPlayerContainer()` 会每秒重试直到找到。

### 添加一个新按键

以新增 `S` 键为例，四处改动：

1. `content.js` 的 `loadBlockedKeys()` 默认对象中加入 `'s': false`
2. `popup.js` 的 `DEFAULT_KEYS` 中加入同样的一行
3. `popup.html` 中复制一个 `.control-item` 区块，把 `id` 改为 `key-s`、`data-key` 改为 `s`，填写按键名与功能说明
4. 若是需要合并处理的一组键（如方向键），在 `content.js` 的 `shouldBlockKey()` 中按 `arrows` / `volume` / `brackets` 的写法追加一个分支，把多个 `event.key` 映射到同一个配置项

单个字母键无需改 `shouldBlockKey()`，它会自动按 key 名匹配配置项。

## 编码规范

- **语言**：原生 ES2017+ JavaScript，使用 `async/await`，不引入框架、打包器或任何依赖
- **缩进**：4 个空格；语句结尾保留分号
- **命名**：函数与变量用小驼峰（`shouldBlockKey`、`playerContainer`），常量用全大写下划线（`DEFAULT_KEYS`）
- **注释**：统一使用中文。每个函数上方一行说明用途；对于「为什么这么写」的非显然决策（如为何用 `composedPath`、为何不用 `stopImmediatePropagation`），写明原因而不只是描述行为
- **日志**：所有 `console` 输出以 `BilibiliHotkeyManager: ` 开头，便于在页面控制台中筛选
- **错误处理**：所有 `chrome.storage` 调用包在 `try/catch` 中，失败时 `console.error` 并回退到默认配置，不向用户抛错
- **DOM 选择器**：涉及 B 站页面结构的选择器（如 `.bpx-player-container`、`data-screen`）集中在少数函数内，便于 B 站改版后定位修改
- **提交信息**：`feat:` / `fix:` 前缀加英文简述。功能性提交同时递增 `manifest.json` 中的 `version`（新功能升次版本号，纯修复升修订号）

## 权限与隐私

扩展只申请两项权限：

- `storage`：保存你的开关配置
- `activeTab`：向当前 B 站标签页推送配置变更

内容脚本仅注入 `https://*.bilibili.com/*`，不发起任何网络请求，不收集、不上传任何数据。配置由浏览器自身的扩展存储 API 保管，不经过本项目的任何服务器。

## 已知限制

- 仅覆盖 B 站自身播放器的快捷键，不影响浏览器原生快捷键与其他扩展
- 滚轮拦截依赖播放器容器的 `data-screen` 属性，若 B 站改版可能需要更新选择器
- 内容脚本注入后才开始拦截，页面加载最初的极短时间内按键可能仍会透传
- 配置不跨设备同步。代码用的是 `chrome.storage.sync`，但该 API 按扩展 ID 区分数据，而未打包扩展的 ID 由加载目录的路径推导得出，各设备通常不一致，因此每台设备需各自设置一次

## 贡献

欢迎提交 Issue 和 Pull Request。提交前请确认：

- 已在视频页与直播页各自实测拦截效果
- 已确认评论框、搜索框内输入不受影响
- 遵循上文的编码规范，并按规则更新 `manifest.json` 的版本号

## 许可证

[GPL-3.0](LICENSE)
