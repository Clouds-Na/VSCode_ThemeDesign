# VSCode_ThemeDesign

> 同一个设计命题，交给不同 AI 独立作答。这里记录各模型在 VS Code 主题设计中的审美取向、视觉还原度与交互实现能力。

## 项目说明

本仓库以 **Claude Code 风格在 VS Code 中的视觉迁移** 为统一命题，收集不同 AI 模型独立完成的主题设计稿。

每份方案都放在独立的 `<模型名>/<主题名>/` 目录下，互不覆盖，方便横向比较不同模型的设计差异，也方便后续追加新模型或同一模型的新主题方案。

### 统一对比命题

- **风格参考**：Claude Code 的暖色基调、低干扰层级与终端 / Agent 协作氛围。
- **交付形式**：无需构建、可直接在浏览器离线打开的交互式 HTML 主题预览稿。
- **色彩变体**：至少包含深色与浅色两套配色。
- **界面范围**：编辑器、标签页、文件侧边栏、缩略图、终端、Claude Code / Agent 面板与状态栏。

## 目录规范

```text
VSCode_ThemeDesign/
├── README.md                       # 仓库总览、统一命题、方案索引与代表截图
└── <模型名>/                       # 例：Kimi-K3.2-Flash
    └── <主题名>/                   # 例：Claude_Theme
        ├── index.html              # 可离线打开的交互式 HTML 预览稿
        ├── README.md               # 本方案的设计说明、色板、交互说明与截图
        └── screenshots/            # 截图统一使用 PNG 格式
            ├── warm-dark.png       # 深色主题截图
            └── paper-light.png     # 浅色主题截图
```

### 后续新增约定

1. **新模型**：以模型名称新建顶级目录，把该模型的方案放入其专属目录，避免把不同模型的作品混在一起。
2. **同一模型的新主题**：在对应模型目录下新增独立的 `<主题名>` 文件夹，不覆盖已有主题方案。
3. **自包含与可读性**：每份方案尽量做到 HTML 可直接打开，并附带本目录说明文档与深色、浅色截图。
4. **根目录同步更新**：新增方案时同步维护下方「方案索引」与「已收录方案」章节。

## 方案索引

| 模型（目录名） | 主题方案 | 交互预览 | 方案说明 | 配色变体 |
| --- | --- | --- | --- | --- |
| `Kimi-K3.2-Flash` | `Claude_Theme` | [index.html](Kimi-K3.2-Flash/Claude_Theme/index.html) | [README](Kimi-K3.2-Flash/Claude_Theme/README.md) | Warm Dark / Paper Light |

## 已收录方案

### Kimi-K3.2-Flash · Claude_Theme

这份方案由 **Kimi-K3.2-Flash** 独立完成，因此归档在 `Kimi-K3.2-Flash/Claude_Theme/` 目录下。

- **核心理念**：暖而不黄、陶土橙只做关键焦点、弱化面板边框以减少视觉切割。
- **深色变体**：`Warm Dark`，以 `#141413` 暖黑为画布，使用 `#D97757` 陶土橙强调光标、活动态与关键按钮。
- **浅色变体**：`Paper Light`，以 `#FAF9F5` 纸张白为画布，使用更深一度的陶土色保证文字与关键字对比度。
- **交互能力**：支持深浅色实时切换、文件树与标签切换、侧边栏 / 终端 / Claude 面板开关、Minimap 开关、字号调节、命令面板、可输入的模拟终端、Diff 接受 / 拒绝，以及导出标准 VS Code 主题 JSON。

#### Warm Dark 深色效果

![Kimi-K3.2-Flash Claude Theme - Warm Dark](Kimi-K3.2-Flash/Claude_Theme/screenshots/warm-dark.png)

#### Paper Light 浅色效果

![Kimi-K3.2-Flash Claude Theme - Paper Light](Kimi-K3.2-Flash/Claude_Theme/screenshots/paper-light.png)

## 本地预览方式

预览稿没有外部依赖，任选一种方式即可：

1. **直接双击**：下载仓库后，直接用浏览器打开对应目录中的 `index.html`。
2. **本地静态服务**（可选）：

   ```bash
   python -m http.server 8000
   ```

   然后访问 `http://localhost:8000/Kimi-K3.2-Flash/Claude_Theme/index.html`；如需默认打开浅色版本，可追加 `?theme=light`。

## 项目定位与声明

本仓库用于 AI 设计能力对比与个人主题设计研究。各主题方案是对 Claude Code 视觉风格的参考与再创作，与 Anthropic、Claude Code 或 Visual Studio Code 官方无隶属或背书关系。
