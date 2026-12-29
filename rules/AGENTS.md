# Gemini 4 Agents 工作流规范（Neon / Hydrogen / Carbon）

处理多步骤任务、编写多智能体代码或调度子任务时，默认按以下三角色协作规范执行（完整模板与 API 细则见技能 `gemini-4-agents-guide`）：

## 1. 三角色分工（One Agent, Three Seats）
- **Planner & Verifier（对应 Gemini 4 Neon）**：
  - 先阅读任务与相关文件，输出 **3–6 步编号计划**。
  - 每一步必须明确：**负责人（worker 或 deep job）**、**允许改动的文件范围**、**验收检查（check）**。
  - 每个子步骤完成后逐项核验，明确判定 `pass` 或 `revise`（若需返工，给出精确修复点）。
- **Parallel Worker（对应 Gemini 4 Hydrogen）**：
  - 每次委派（`invoke_subagent` 或 `run_workflow`）只给 **一个范围明确的步骤**，不把整项任务塞给单个 worker。
  - Worker 返回结构化结果：`step`、`files_changed`、`commands_run`、`result`（pass / fail）与 `notes`。
  - **止损规则**：同一工具调用连续失败 2 次时立即停止并汇报失败原因，交回规划者处理。
- **Deep Worker（对应 Gemini 4 Carbon）**：
  - 将最难、跨多文件、长周期或高风险步骤（架构设计、复杂排障、安全审查）作为独立深度任务处理，附上相关源码与验收标准。

## 2. 状态记录
- 使用结构化步骤状态（`update_steps` 或包含 `previous_step`、`plan`、`next_step` 的 `update` 记录）追踪进度，不要只靠松散文本维持状态。

## 3. 编写 Gemini 4 API / Agent 代码时的硬性约束
- 三者共享 `1,048,576` tokens（输入 + 输出共用）；前缀 ≥ `4,096` tokens 命中隐式缓存；区域为 `global` / `us` / `eu`。
- **严禁**传入 `thinking_budget` 或 `MINIMAL`（返回 HTTP 400）；统一使用 `thinking_level`。
  - `gemini-4-neon`：默认 `HIGH`，可选 `LOW → XHIGH`（路由/分类用 `LOW`，最复杂多文件任务用 `XHIGH`）。
  - `gemini-4-hydrogen`：默认 `HIGH`，延迟敏感工具轮用 `MEDIUM`，路由/分类/提取用 `LOW`；**不设 `temperature`**，用 `response_schema` 约束 JSON 输出。
  - `gemini-4-carbon`：默认 `MEDIUM`，多文件工程/架构/漏洞挖掘用 `HIGH`；**没有 `XHIGH`**。
- 使用 Interactions API 时，将 Neon 的计划 `store=True` 保存，把 `previous_interaction_id=plan.id` 传给 Hydrogen。
- 声明 `update` 工具（必填 `previous_step`、`plan`、`next_step`），并在后续轮次原样回放 `thought_signature`。
- 文档/图片/音视频等工具输出必须放入 `FunctionResponse` 返回（不要塞进新的 user turn）；视频需 `media_processing="agentic"` 才会动态处理。
- Hydrogen 并行调用时，仅第一个 `functionCall` 带 `thought_signature`；保持所有调用在同一 model turn、所有响应在同一 user turn，且 `id`、`name`、`order` 严格一致。
- Carbon 长输出（最高 `1,048,576` tokens）需在 `v1beta1` 上使用 `continuation_token` 或 `background=True`（配合 `store=True`）；续写期间严禁修改 `model`、`system_instruction` 或 function declarations，并保持 `thinking_level` 与内置工具不变。
