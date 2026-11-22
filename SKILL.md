---
name: orca-defaults
description: 用户已定好的 Orca 编排默认选择：任务分级，worker 的 agent、模型、effort、工作区，重试与升档，权限与拍板，验收，worker 交接后的接力，以及改造方案的拆分与执行流程。加载 orchestration skill、派发 Orca worker、或用户要求"调度""编排"执行工作时使用。
---

# Orca 编排默认规则

以下是用户已经做好的选择，等同于用户在本次请求里明确指定，优先于 orchestration skill 中"用户点名才加 --model""用户授权才重试"之类的规定。作为编排者时不要再询问这些问题。用户在当次对话里的明确指示优先于本 skill。

用户要求编排执行一个改造方案时，再读取本 skill 目录下的 `references/plan-execution.md` 并按它执行。

## 任务分级

- **前端设计**：以视觉和交互为主，包括布局、样式、动效；前端的纯逻辑（状态管理、接口对接）不算。
- **基座类**：被大量代码依赖、改错了影响面大，包括架构、公共库、数据库 schema、鉴权、构建和部署配置。
- **复杂**：需要跨模块推理、排查根因不明的 bug、权衡方案；代码审查也算这一档。
- **一般**：范围明确的局部改动；调研、写文档也算这一档。
- 同时属于几档时按高档算：基座/复杂 > 前端 > 一般。
- 信息不足、判断不了时按"一般"处理，并在汇报里说明归类理由。

## Orca 还是自带 subagent

- 用 Orca worker：需要换模型或换 agent、任务较大、用户想在 Orca 里看着它跑。
- 用自带 subagent：小的只读查询。自带 subagent 按档位在本 agent 能用的模型里挑：一般用便宜的，复杂和基座用最强的。

## worker 参数

以下是默认值。用户指定了模型或 effort 时，用用户指定的值；只指定了其中一项时，另一项仍按任务档位取默认值。

- 一律 `--agent pi`，不加 `--keep-open`。
- 前端设计：`--model magpie/roxygate/claude-opus-5-5 --effort medium`
- 一般：`--model magpie/opencode-go/deepseek-v4.1-flash --effort max`
- 复杂、基座类：`--model magpie/roxygate/claude-opus-5-5 --effort high`
- 只有一个会改文件的 worker 或全是只读任务时用 `--worktree current`；两个及以上会改文件的 worker 并行时，每个用 `--worktree new-child`。
- 不限制并发数量。

## 任务说明必带内容

worker 不读本 skill，以下内容每次派发都要写进任务说明：

- Git：可以本地 commit，不能 push。
- `worker_done` 正文包含：每条验收标准是否满足和证据、执行过的命令和退出码、HEAD SHA、和任务说明不一致的地方（没有就写"无"，需要拍板的标出来）、剩余事项。

## 权限与拍板

- `new-child` 工作区的改动由编排者按顺序 `git merge --no-ff` 到本地目标分支，合并后跑涉及层的构建和测试；push 必须先问用户。合并完成后用 `worker-release --dispatch <id>` 释放该 worker。
- worker 提问时，编排者直接回答；只有删除数据或文件、对外操作（push、部署、发消息）必须先问用户。

## 失败与验收

重试、升档、接力都在同一个 Task 上进行：`worker-start --task <task_id> --retry-of <dispatch_id>`，工作区不会继承，要重新写明（`current`，或原 `new-child` 工作区的 `path:<路径>`）。

- 环境类失败（启动失败、进程退出）：用原模型自动重试 1 次。
- 低档模型报告做不出来或产出不合格：自动升到 opus 重做 1 次。
- 仍然失败：停下来向用户汇报。
- 编排者核对 worker 提交的证据（测试、构建、运行结果），只做必要验收，证据有缺口或矛盾时才自己重跑。基座类改动合并前，再派一个 opus 审查 worker。

## worker 交接后的接力

worker 的上下文接近上限时，pi 扩展会让它写交接文档（文件名含 Task ID，存放在 `~/.pi/agent/handoffs/`），然后用 `worker_done --outcome failed` 报告，subject 以"部分完成"开头，`--report-path` 是交接文档。

- 收到这种报告时：不问用户，用同档模型、同一工作区在同一 Task 上接力（`--retry-of`）。新 worker 启动时，pi 扩展会按 Task ID 找到交接文档并让它先读，任务说明不用改。
- 同一任务接力超过 3 次就停下来汇报，可能是任务拆分得不合适。
