> 🌐 Language: **English** | [中文](Plugins.zh-CN.md)

# Plugins

KinetAios has a built-in plugin system (SDK v2.2) that lets you extend the app with custom tools, slash commands, system prompts, hooks, and full-screen panel views — all from a local directory.

## How plugins work

Plugins live in `<userData>/plugins/<name>/`. Each plugin has a `plugin.json` manifest describing what it contributes. The loader scans this directory at startup and registers all enabled plugins.

- **Trust model**: same as VSCode extensions — full trust, no sandbox. Plugins run as local Node code.
- **Hot reload**: not supported. Restart the app after modifying a plugin. You can call `invalidatePluginCache()` to force a reload.
- **Engine scope**: each plugin declares which engines it supports (`engines` field, default `["direct"]`).
- **Keyword injection** (v2.2): if a plugin declares `keywords`, its `systemPrompt` is only injected when the user's message matches a keyword — saving ~60% token usage.

## plugin.json schema

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Does something cool",
  "author": "you",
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
  "panelTitle": "My Panel",
  "panelIcon": "panel-icon.svg"
}
```

### Fields

| Field | Required | Description |
|---|---|---|
| `name` | ✅ v1 | Unique plugin identifier |
| `version` | — | Semver |
| `description` | — | Human-readable summary |
| `category` | — | `office` / `dev` / `media` / `data` / `system` / `creative` / `education` / `misc` |
| `icon` | — | SVG path (relative) |
| `engines` | — | Which engines can use this plugin (default `["direct"]`) |
| `permissions` | — | Declared (not enforced at runtime) |
| `keywords` | — | v2.2 — keywords for on-demand systemPrompt injection |
| `tools` | — | `entryPath#exportName` — tool functions |
| `slashCommands` | — | Directory containing `*.md` files |
| `systemPrompt` | — | File path injected into AI context |
| `hooks` | — | `entryPath#onActivate` — called on plugin load |
| `panel` | — | v2.1 — HTML file for full-screen panel view |
| `panelTitle` / `panelIcon` | — | Panel metadata |

## Contribution points

| Contribution | What it does | Where it appears |
|---|---|---|
| **tools** | Custom tool functions callable by the Direct engine | Auto-injected into ReAct loop |
| **slashCommands** | Markdown templates triggered by `/` | Slash command menu |
| **systemPrompt** | System prompt text injected into AI context | Only when keywords match (if set) |
| **hooks** | `onActivate(api)` called when plugin loads | Background |
| **panel** | Full-screen HTML panel in an iframe | Sidebar ⋯ menu + tab |

## Built-in plugins

KinetAios ships with several built-in plugins (packed into the app via `extraResources`):

| Plugin | Category | Description |
|---|---|---|
| `office-suite` | office | 15 office tools + 5 slash commands |
| `cpp-learning` | education | C++ learning panel for kids |
| `math-practice` | education | Math practice panel |
| `low-altitude` | data | Low-altitude economy industry tools |
| `brainstorm` | creative | Excalidraw-based whiteboard panel |

## Plugin management

- **Enable/disable**: ⚙ → Plugins, or sidebar ⋯ menu → Plugins. Toggle per plugin.
- **Install**: drag a folder into the plugins directory, or use the install API.
- **Search**: filter by name/category in the plugin management panel.
- **Details**: click a plugin card to see tools, commands, permissions, prompts, and file paths.

## Development

See [[Development]] for the full plugin development SOP. Key files:

- `src/main/plugins.ts` — loader, manifest types, install/uninstall/toggle
- `src/preload/preload.ts` — `KinetAPI.pluginPanelsSnap()` etc.
- `plugins/` — built-in plugin sources (dev mode loads from here)

## Common issues

- **Plugin not showing**: check `category` is registered (must be one of the known categories).
- **Panel blank**: CSP blocks inline scripts — use iframe isolation (the panel loader handles this).
- **Tools not callable**: ensure `engines` includes `"direct"` and the export name matches.
