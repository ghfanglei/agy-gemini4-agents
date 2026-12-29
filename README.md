# gemini-4-agents (Antigravity Plugin)

基于 Google Cloud《GEMINI 4 AGENTS》（Neon / Hydrogen / Carbon，2026-12-01）打包的 Antigravity 原生插件，包含：

- `rules/AGENTS.md`：全局常驻三角色协作规范与 Gemini 4 API 硬性约束
- `skills/gemini-4-agents-guide/SKILL.md`：按需加载的模型参数表、提示词模板、API 片段与 HTTP 400 避坑清单

## 1. 首次推送到 GitHub

在 GitHub 新建一个空仓库（例如 `https://github.com/<你的用户名>/agy-gemini4-agents.git`），然后在本目录执行：

```bash
git init -b main
git add .
git commit -m "init: Gemini 4 Agents plugin (Neon / Hydrogen / Carbon)"
git remote add origin https://github.com/<你的用户名>/agy-gemini4-agents.git
git push -u origin main
```

## 2. 在新客户端 / 新电脑上启用

### 方式 A：克隆到全局插件目录（推荐，所有项目生效）
- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/<你的用户名>/agy-gemini4-agents.git "$env:USERPROFILE\.gemini\config\plugins\gemini-4-agents"
  ```
- **macOS / Linux**:
  ```bash
  git clone https://github.com/<你的用户名>/agy-gemini4-agents.git ~/.gemini/config/plugins/gemini-4-agents
  ```

### 方式 B：更新规范
在新客户端对应的插件目录里直接执行：
```bash
git pull
```

### 方式 C：只对单个项目生效
也可以把本目录放到目标项目仓库的 `.agents/plugins/gemini-4-agents/` 下。

> **提示**：启用本插件后，建议移除 `~/.gemini/config/` 下手动放置的重复 `AGENTS.md` / `skills/gemini-4-agents-guide/`，避免规则和技能重复维护。
