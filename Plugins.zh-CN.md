> 🌐 Language: [English](Plugins) | **中文**

# 插件系统

KinetAios 内置插件系统(SDK v2.2),支持通过本地目录扩展自定义工具、斜杠命令、系统提示词、钩子和全屏面板视图。

## 插件机制

插件放在 `<userData>/plugins/<name>/` 目录下。每个插件有一个 `plugin.json` 清单文件描述其贡献点。加载器在启动时扫描该目录并注册所有已启用的插件。

- **信任模型**:同 VSCode 扩展——完全信任,无沙箱。插件以本地 Node 代码运行。
- **热重载**:不支持。改完插件需重启 app。可调用 `invalidatePluginCache()` 强制重载。
- **引擎范围**:每个插件声明支持的引擎(`engines` 字段,默认 `["direct"]`)。
- **关键词注入**(v2.2):如果插件声明了 `keywords`,其 `systemPrompt` 只在用户消息匹配关键词时才注入——节省约 60% token。

## plugin.json 格式

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "做个酷东西",
  "author": "你",
  "category": "office",
  "icon": "icon.svg",
  "engines": ["direct"],
  "permissions": ["shell", "web_fetch"],
  "keywords": ["spreadsheet", "csv"],
  "tools": "index.js#tools",
  "slashCommands": "./commands",
  "systemPrompt": "./prompt.md",
  "hooks": "index.js#onActivate",
  "panel": "./panel.html",
  "panelTitle": "我的面板",
  "panelIcon": "panel-icon.svg"
}
```

### 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | ✅ v1 | 唯一插件标识 |
| `version` | — | 语义化版本 |
| `description` | — | 人类可读描述 |
| `category` | — | `office` / `dev` / `media` / `data` / `system` / `creative` / `education` / `misc` |
| `icon` | — | SVG 路径(相对) |
| `engines` | — | 支持哪些引擎(默认 `["direct"]`) |
| `permissions` | — | 声明性质,不做运行时拦截 |
| `keywords` | — | v2.2 — 按需注入 systemPrompt 的关键词 |
| `tools` | — | `entryPath#exportName` — 工具函数 |
| `slashCommands` | — | 目录路径,内含 `*.md` 文件 |
| `systemPrompt` | — | 文件路径,注入 AI 上下文 |
| `hooks` | — | `entryPath#onActivate` — 插件加载时调用 |
| `panel` | — | v2.1 — 全屏面板 HTML 文件 |
| `panelTitle` / `panelIcon` | — | 面板元数据 |

## 贡献点

| 贡献点 | 作用 | 出现位置 |
|---|---|---|
| **tools** | 自定义工具函数,Direct 引擎可调用 | 自动注入 ReAct 循环 |
| **slashCommands** | Markdown 模板,`/` 触发 | 斜杠命令菜单 |
| **systemPrompt** | 系统提示词注入 AI 上下文 | 关键词匹配时才注入(如设了 keywords) |
| **hooks** | `onActivate(api)` 插件加载时调用 | 后台 |
| **panel** | 全屏 HTML 面板(iframe 隔离) | 侧栏 ⋯ 菜单 + tab |

## 内置插件

KinetAios 自带多个插件(通过 `extraResources` 打包进 app):

| 插件 | 分类 | 说明 |
|---|---|---|
| `office-suite` | office | 15 个办公工具 + 5 个斜杠命令 |
| `cpp-learning` | education | 小学生 C++ 学习面板 |
| `math-practice` | education | 小学生数学练习面板 |
| `low-altitude` | data | 低空经济行业工具 |
| `brainstorm` | creative | 基于 Excalidraw 的白板面板 |

## 插件管理

- **启用/禁用**:⚙ → 插件,或侧栏 ⋯ 菜单 → 插件。按插件开关。
- **安装**:把文件夹拖入插件目录,或用安装 API。
- **搜索**:在插件管理面板按名称/分类过滤。
- **详情**:点击插件卡片查看工具、命令、权限、提示词、文件路径。

## 开发

详见 [[Development]] 的完整插件开发 SOP。关键文件:

- `src/main/plugins.ts` — 加载器、清单类型、安装/卸载/开关
- `src/preload/preload.ts` — `KinetAPI.pluginPanelsSnap()` 等
- `plugins/` — 内置插件源码(开发模式从这里加载)

## 常见问题

- **插件不显示**:检查 `category` 是否已注册(必须是已知分类之一)。
- **面板空白**:CSP 阻止内联脚本——用 iframe 隔离(面板加载器已处理)。
- **工具不可调用**:确保 `engines` 包含 `"direct"` 且导出名匹配。
