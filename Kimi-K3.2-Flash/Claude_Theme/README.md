# Claude_Theme

[返回仓库总览](../../README.md)

| 项目 | 信息 |
| --- | --- |
| 设计模型 | **Kimi-K3.2-Flash** |
| 方案目录 | `Kimi-K3.2-Flash/Claude_Theme/` |
| 方案名称 | Claude Code Theme · Concept 01 |
| 配色变体 | `Warm Dark` / `Paper Light` |
| 交付形式 | 单文件交互式 HTML 主题预览稿（内嵌 CSS / SVG / JavaScript） |
| 风格参考 | Claude Code 终端与 Agent 界面、Anthropic 品牌暖色系 |

> 本目录归档的是 Kimi-K3.2-Flash 对同一风格命题的设计答案，方便后续与其他模型的 `Claude_Theme` 方案做同题对比。

## 效果预览

### Warm Dark 深色主题

![Warm Dark 预览](./screenshots/warm-dark.png)

### Paper Light 浅色主题

![Paper Light 预览](./screenshots/paper-light.png)

## 文件说明

```text
Claude_Theme/
├── index.html        # 完整可交互预览稿，直接用浏览器打开即可
├── README.md         # 当前说明文档
└── screenshots/
    ├── warm-dark.png # 1600 × 1000 深色实机渲染截图
    └── paper-light.png # 1600 × 1000 浅色实机渲染截图
```

## 设计思路

### 1. 暖而不黄

深色画布不使用偏棕偏黄的底色，而是以 `#141413` 这类中性微暖深灰作为基础；浅色画布采用 `#FAF9F5` 纸张白，减少纯白带来的刺眼感。

### 2. 陶土橙只做关键焦点

`#D97757` 主要用于光标、当前标签顶部细线、活动栏徽标、Agent 标识、聚焦边框与主按钮。大面积区域仍交给暖灰与米白，避免把「橙色主题」做成满屏橙色。

### 3. 低对比边框与清晰文字层级

面板与侧边栏边框收敛在 `#2B2A27`（深色）和 `#DDD9CF`（浅色）附近，弱化界面切割感；主要文字与次要文字保持明确的明度差，适合长时间阅读和 Agent 多轮协作。

### 4. 为 Claude Code 工作流优化

除了常规代码编辑器，预览稿还专门呈现了两类高频场景：

- **右侧 Claude Code Agent 面板**：包含中文对话、工具调用记录、文件 Diff 红绿对比与 `Accept` / `Reject` 操作。
- **底部集成终端**：还原 Claude CLI 的欢迎卡片、提示符、`⏵⏵ auto-accept edits on` 状态栏以及上下文占比提示。

## 核心色板

### 界面色

| 用途 | Warm Dark | Paper Light |
| --- | --- | --- |
| 编辑器背景 | `#141413` | `#FAF9F5` |
| 侧边栏背景 | `#191917` | `#F2F0E9` |
| 抬升表面 / 弹层 | `#1C1C1A` | `#F1EFE8` |
| 边框 | `#2B2A27` | `#DDD9CF` |
| 主文字 | `#E8E6DC` | `#242320` |
| 次要文字 | `#B0AEA5` | `#68665E` |
| 品牌强调色 | `#D97757` | `#D97757` |
| 强调文字色（保证对比度） | `#E58568` | `#B85234` |

### 语法色

| Token 类型 | Warm Dark | Paper Light |
| --- | --- | --- |
| 注释 | `#7B786F` | `#858176` |
| 关键字 / 控制流 | `#E58568` | `#BC5437` |
| 字符串 | `#A4BC89` | `#55753E` |
| 数字 / 常量 | `#D8AD68` | `#9C6826` |
| 函数 | `#87B4DC` | `#3D75A8` |
| 类型 / 类 | `#79B8B1` | `#2E7C77` |
| 装饰器 / 特殊符号 | `#B39DDB` | `#7D59A8` |

## 交互与快捷键

打开 [index.html](./index.html) 后可以体验：

- **主题切换**：点击顶部 `Warm Dark` / `Paper Light` 按钮，工作台、编辑器、终端、缩略图、下方色板与导出内容同步切换。
- **URL 直达浅色版**：在地址后添加 `?theme=light` 可无闪烁直接进入 Paper Light。
- **浏览文件**：点击资源管理器或编辑器标签打开 JSON、TypeScript、HTML、Markdown 示例；悬停包含色值的代码行可查看颜色提示卡片，点击色值可复制。
- **面板开关**：顶部按钮可独立控制侧边栏、底部终端、Claude 面板与 Minimap；窄屏下 Claude 面板会自动切换为右侧浮层。
- **Diff 审阅**：点击右侧 Claude 面板中的 `Accept` 或 `Reject` 查看状态反馈。
- **Claude 对话模拟**：在右侧输入框发送消息；提到「浅色 / light」「深色 / dark」「终端」时会自动触发对应界面动作。
- **终端命令**：聚焦底部终端输入行，可输入：
  - `theme light` / `light`：切换 Paper Light
  - `theme dark` / `dark`：切换 Warm Dark
  - `open readme` / `readme`：在编辑器中打开 README.md
  - `palette`：跳转到页面下方色板区域
  - `help`、`clear`
- **命令面板**：按 `Ctrl+K` / `Cmd+K` / `Ctrl+P`，或点击顶部命令搜索框，支持方向键与回车执行命令。
- **导出主题 JSON**：点击右上角「导出主题 JSON」可预览、复制或下载当前变体的标准 VS Code `color-theme` JSON（108 个界面颜色键、15 组 `tokenColors` 规则）。

## 关于导出与安装

当前交付物是**主题设计预览稿**，不是已经封装好的 VS Code 扩展安装包（`.vsix`）。

预览页导出的 JSON 使用标准 VS Code 主题结构，可直接作为后续扩展的 `themes/<name>-color-theme.json` 文件基础；若要正式安装进 VS Code，还需要配套的 `package.json`（`contributes.themes` 声明）进行打包。

## 声明

本方案为 Kimi-K3.2-Flash 生成的独立设计研究稿，参考了 Claude Code 与 Anthropic 的暖色视觉语言，并非 Anthropic 官方主题。
