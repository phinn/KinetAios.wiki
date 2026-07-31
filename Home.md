> 🌐 Language: **English** | [中文](Home.zh-CN.md)

# KinetAios Wiki

Welcome to the KinetAios wiki. This is the **feature manual** — for users who already installed the app and want to dig into how each feature works.

> For project intro (first-time visitors), see the [README](https://github.com/phinn/KinetAios) in the main repo. The wiki doesn't repeat the README — it expands each feature area: **how to use + how it works + common questions**.

## What this is

KinetAios is a local-first AI agent dashboard, cross-platform (Windows 11 + macOS). Run multiple sessions concurrently, stream answers, use shell/file/search/MCP tools, SQLite history + long-term memory (FTS5 + embedding-based semantic recall), global hotkey, per-session model profiles, plugin system, multimodal input (image/voice/screenshot).

Stack: **Electron + TypeScript**, **better-sqlite3 + FTS5 + embeddings**, **no frontend framework** (vanilla TS + HTML/CSS, bundled with esbuild).

**Current version: v1.6.0** (see [changelog](https://github.com/phinn/KinetAios/releases)).

## 30-second quickstart

```sh
cd KinetAiosWin
npm install      # postinstall rebuilds better-sqlite3 for Electron
npm run build
npm start
```

First launch → top-right **⚙** → fill in the **API Key** (+ Base URL / model; default GLM Zhipu) → once "Test connection" passes → send a task.

See [[Getting-Started]] for details.

## Feature matrix

| Feature | Entry | Wiki page |
|---|---|---|
| Three switchable engines (Direct / Claude Code / Codex) | Session header engine selector | [[Engines]] |
| Direct engine internals (ReAct loop, 12 tools) | — | [[Direct-Engine]] |
| 12 built-in tools + MCP client & server | Auto-injected | [[Tools-and-MCP]] |
| Plugin system (tools / slashCommands / panels / hooks) | ⋯ menu → Plugins | [[Plugins]] |
| Built-in MCP Server (multi-machine collaboration) | ⚙ → Advanced → MCP Server | [[MCP-Server]] |
| Multimodal (image / voice / screenshot) | Composer toolbar | [[Multimodal]] |
| Town View (game-style agent visualization) | ⋯ menu → Town | [[Town-View]] |
| Arena (multi-engine comparison dashboard) | ⋯ menu → Arena | [[Arena]] |
| Session branching / cross-engine pipeline | `/branch` | [[Session-Branching]] |
| Long-term memory (extraction + embedding recall) | 🧠 button | [[Long-Term-Memory]] |
| Skills / Commands / Agents | `/` or ⚡ | [[Skills]] |
| File browser + built-in browser + editor | 🌐 button / "Files" tab | [[Files-and-Preview]] |
| Git status / history / file diff / commit show | "Git" tab | [[Git-Integration]] |
| Project rules + project context | "Rules" tab / Workbench "Context" | [[Rules-and-Context]] |
| Workbench (project card overview) | 📂 button | [[Workbench]] |
| Settings (API / Behavior / Pricing / Interface / Memory / MCP) | ⚙ button | [[Settings]] |
| Global hotkey quick panel | `Ctrl/Cmd+Alt+Space` | [[Global-Hotkey]] |
| Four-language switch | ⚙ → Interface → Language | [[i18n]] |
| Architecture overview (main / preload / renderer) | — | [[Architecture]] |
| Dev & packaging (typecheck / build / dist / CI) | — | [[Development]] |
| Known issues & lessons learned | — | [[Issues-Summary]] |

## Themes

KinetAios ships with multiple themes: **Dark** (default), **Light**, **Aurora** (gradient), **Serene** (warm grey + rose gold), **Tahoe** (Liquid Glass, cool blue), **Sierra** (Liquid Glass, warm), **SEED** (Gundam SEED military HUD), **Craft** (Minecraft block pixel art). Switch via ⚙ → Interface → Theme.

## Conventions

- English is the primary language; Chinese (`.zh-CN.md`) is a switchable mirror.
- Code identifiers, CLI flags, file names stay in English in both versions.
- Cross-page links use `[[Page-Name]]` (GitHub wiki auto-renders; file name maps to `Page-Name.md`).
- Code references use `src/path/file.ts:line` — clickable in your local repo.
- `ponytail:` markers in code are deliberate MVP simplifications.

## Syncing this wiki to GitHub

The markdown sources live in the main repo's `wiki/` directory. To push them to GitHub wiki, see [[Wiki-Sync]].
