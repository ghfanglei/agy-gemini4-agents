---
name: gemini-4-agents-guide
description: >-
  Use this skill when building, configuring, or running multi-step agent workflows
  following Google Cloud's Gemini 4 Agents guide (Neon planner/verifier, Hydrogen
  parallel worker, Carbon deep long-horizon worker) or when writing code against
  the Gemini 4 Interactions API / google-genai SDK.
---

# Gemini 4 Agents 指南（Neon / Hydrogen / Carbon）

依据 Google Cloud《GEMINI 4 AGENTS》（2026-12-01）整理，供多智能体编排与 Gemini 4 API 开发时按需查阅。

## 1. 模型与参数总览

| 角色 | Model ID | 定位 | 默认思考等级 | 可选等级 | API 价格（每 1M tokens，in / out） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01 Gemini 4 Neon** | `gemini-4-neon` | Planner + Verifier（规划与验收） | `HIGH` | `LOW → XHIGH` | $3 / $15（缓存 $0.15） |
| **02 Gemini 4 Hydrogen** | `gemini-4-hydrogen` | Parallel Worker（并行高速执行） | `HIGH` | `LOW → XHIGH` | $1.50 / $7.50 |
| **03 Gemini 4 Carbon** | `gemini-4-carbon` | Deep Long-Horizon Job（深度长任务） | `MEDIUM` | `LOW → HIGH`（无 `XHIGH`） | $4 / $20 |

**通用约束：**
- 共享上下文预算：`1,048,576` tokens（input + output）。
- `thinking_budget` 和 `MINIMAL` 返回 **HTTP 400**（或被忽略/拒绝）。
- 隐式缓存：前缀 ≥ `4,096` tokens。
- 端点区域：`global`、`us`、`eu`。
- 前台单段输出上限：Hydrogen `65,536` tokens；Carbon 流式 `65,536` / 非流式 `32,768` tokens。

## 2. 在 Antigravity 中的映射用法

- **模型选择**：在 Antigravity 中，Neon + Hydrogen 分工已内置为 **Orchestrator (Neon)**（Neon 规划，Hydrogen 执行，遇到阻力交回 Neon）。
- **步骤规划与状态**：使用 `update_steps` 维护 3–6 步编号计划与状态。
- **并行执行（Hydrogen 角色）**：使用 `invoke_subagent`（单个子任务）或 `run_workflow`（多子任务并行扇出），给每个 worker 明确单一范围、允许修改的文件和验收命令。
- **深度任务（Carbon 角色）**：将架构设计、复杂跨文件排障、安全审查独立委派并要求返回方案对比、假设条件与验收标准。

## 3. 官方推荐提示词模板

### Planner Prompt（Neon）
> You are the planner. Read the task and the attached files, then write a numbered plan of 3 to 6 steps. For each step name the owner (worker or deep job), the files it may touch and the check that proves it done. When workers report, verify each step and answer pass or revise with the exact fix.

### Worker Prompt（Hydrogen）
> You are worker B. Do step 2 of the plan and nothing else. You may edit `src/api/**` and `tests/api/**`. Return JSON with `step`, `files_changed`, `commands_run`, `result` (pass or fail) and `notes`. If a tool call fails twice, stop and report what failed.

### Deep-Job Prompt（Carbon）
> You are the deep worker. Use the repository files and the plan to design step 4, the storage migration. Map dependencies, compare two approaches and return stages with an acceptance check for each. List every assumption that would change the plan. Do not edit files.

## 4. API 代码参考片段

### Neon 规划并传递给 Hydrogen（Interactions API）
```python
plan = client.interactions.create(
    model="gemini-4-neon",
    input=task,
    store=True,
)
step = client.interactions.create(
    model="gemini-4-hydrogen",
    input="Do step 1 of the plan.",
    previous_interaction_id=plan.id,
)
```

### 状态记录工具 `update`
```json
{
  "name": "update",
  "parameters": {
    "type": "OBJECT",
    "properties": {
      "previous_step": { "type": "STRING" },
      "plan": { "type": "STRING" },
      "next_step": { "type": "STRING" }
    },
    "required": ["previous_step", "plan", "next_step"]
  }
}
```

### Hydrogen 配置（无 `temperature`、无 `thinking_budget`）
```python
config = types.GenerateContentConfig(
    thinking_config=types.ThinkingConfig(thinking_level="MEDIUM"),
    response_mime_type="application/json",
    response_schema=StepReport,
)
# no temperature, no thinking_budget: both are ignored or rejected
```

### Carbon 后台长输出（`v1beta1`）
```python
job = client.interactions.create(
    model="gemini-4-carbon",
    input=deep_step,
    store=True,
    background=True,
)
# v1beta1 · server-managed long decode, up to 1,048,576 tokens
```

## 5. HTTP 400 避坑检查清单
- [ ] 未传入 `thinking_budget` 或 `MINIMAL`
- [ ] 未给 Hydrogen 传入 `temperature`
- [ ] 后续轮次回放了 `thought_signature`
- [ ] 并行调用所有 `functionCall` 在同一 model turn、所有响应在同一 user turn，且 `id` / `name` / `order` 一致
- [ ] PDF / Office / 图片 / 音视频等工具输出放在 `FunctionResponse` 内（视频动态分析设 `media_processing="agentic"`）
- [ ] Carbon 续写期间未修改 `model`、`system_instruction`、function declarations、`thinking_level` 或内置工具
