## [2026-05-06 23:54] | Task: 补充 Cursor 配置说明

### 🤖 Execution Context
* **Agent ID**: `codex-5.3`
* **Base Model**: `Codex 5.3`
* **Runtime**: `Cursor IDE`

### 📥 User Query
> README 里没有看到 Cursor 的配置内容，要求补充。

### 🛠 Changes Overview
**Scope:** (`README.zh-CN.md`, `docs/histories`)

**Key Actions:**
- **[文档补充]**: 在中文 README 的 Quick Start 区域新增“Cursor（手动配置）”小节，明确暂未提供 `install-cursor-mcp` 一键命令。
- **[配置指引]**: 明确 Cursor 接入时应使用与通用 MCP 配置一致的 `command` 与 `args`。

### 🧠 Design Intent (Why)
*补齐常见读者疑问，降低“是否支持 Cursor”与“如何配置”这类理解成本，避免把通用 MCP 配置误解为不适用于 Cursor。*

### 📁 Files Modified
- `README.zh-CN.md`
- `docs/histories/2026-05/20260506-2354-add-cursor-readme-note.md`
