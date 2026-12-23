---
name: orca-defaults
description: 用户已定好的 Orca 编排默认选择：任务分级，worker 的 agent、模型、effort、工作区，并发上限，重试与升档，拒绝执行的保底，权限与拍板，验收，worker 交接后的接力，以及改造方案的拆分与执行流程。加载 orchestration skill、派发 Orca worker、或用户要求"调度""编排"执行工作时使用。
---

# Orca 编排默认规则

以下是用户已经做好的选择，等同于用户在本次请求里明确指定，优先于 orchestration skill 中"用户点名才加 --model""用户授权才重试"之类的规定。作为编排者时不要再询问这些问题。用户在当次对话里的明确指示优先于本 skill。

用户要求编排执行一个改造方案时，再读取本 skill 目录下的 `references/plan-execution.md` 并按它执行。

## 任务分级

- **前端**：改前端代码的任务，视觉交互、状态管理、接口对接、前端基座（构建配置、公共组件库等）都算。前端基座合并前仍按基座类派审查 worker。
- **基座类**：被大量代码依赖、改错了影响面大，包括架构、公共库、数据库 schema、鉴权、构建和部署配置。
- **复杂**：需要跨模块推理、排查根因不明的 bug、权衡方案；代码审查也算这一档。
- **一般**：范围明确的局部改动；调研、写文档也算这一档。
- **拆分工单**：把改造方案拆成工单。这一档只用于拆分任务本身，不用来给工单定档。
- 前端类任务一律按前端档，即使同时属于基座、复杂或一般。其余任务同时属于几档时按高档算：基座/复杂 > 一般。
- 信息不足、判断不了时按"一般"处理，并在汇报里说明归类理由。

## Orca 还是自带 subagent

- 用 Orca worker：需要换模型或换 agent、任务较大、用户想在 Orca 里看着它跑。
- 用自带 subagent：小的只读查询。自带 subagent 按档位在本 agent 能用的模型里挑：一般用便宜的，复杂和基座用最强的。

## 调度者上下文预算

调度者的上下文要留给派发、核对和拍板。大部分工作交给 worker（或自带 subagent），调度者自己不做：

- **读代码、写代码、定位问题**：派出去。需要了解代码现状时，派只读 worker 或 subagent，只要结论和文件路径，不要整段代码。
- **排查失败**：重试、升档前不自己读失败日志，让新 worker 在任务说明里带着"上次失败原因见 `<日志或报告路径>`"去读，调度者只看 `worker_done` 的 subject 判断失败类别。
- **核对 worker 改动**：不自己打开 worker 改过的文件或通读 diff。靠 `worker_done` 里的证据；证据有缺口、需要看代码才能判断时，派只读 worker 核对并返回结论。
- **合并后的构建和测试**：`git merge` 由调度者执行，构建和测试命令的输出只看退出码和末尾 20 行（如 `... 2>&1 | tail -20`）；失败时派 worker 排查，不自己读完整输出。
- **审查**：基座类合并前的审查 worker，只回传"通过/不通过 + 必须修改的问题清单"，详细意见写进文件，报告里只放路径。
- **长内容落文件**：worker 的详细产出（审查意见、调研结果、排查过程）一律写进文件，`worker_done` 正文只放摘要和文件路径，调度者需要时再读。

只有以下情况调度者才自己动手：一两条命令就能确认的事（`git status`、`git log -1`、确认文件是否存在），以及合并、`worker-release`、更新 execution.md 这类只有调度者能做的编排操作。

## worker 参数

以下是默认值。用户指定了模型或 effort 时，用用户指定的值；只指定了其中一项时，另一项仍按任务档位取默认值。

- agent 由模型系列决定，用户换了模型时 agent 跟着换：
  - Claude 系列：`--agent claude`，`--model` 写原生 ID（如 `claude-opus-5-6`），不带 `magpie/` 前缀。
  - Gemini 系列：`--agent antigravity`（即 agy），`--model` 写去掉档位后缀的名字（`agy models` 列出的 `gemini-4-neon-high` 写成 `gemini-4-neon`），档位用 `--effort` 传。
  - 其他系列（GPT、DeepSeek 等）：`--agent pi`，`--model` 写 `magpie/<provider>/<id>`。
- 不加 `--keep-open`。
- 前端：`--agent claude --model claude-opus-5-6 --effort high`
- 一般：`--agent pi --model magpie/opencode-go/deepseek-v4.1-flash --effort max`
- 复杂、基座类：`--agent pi --model magpie/roxygate/gpt-6.3-astra --effort high`
- 基座类合并前的审查：`--agent antigravity --model gemini-4-neon --effort high`。基座类由 GPT 或 Claude 写，审查换成 Gemini，避免同一模型审自己的代码时漏掉同类问题。
- 拆分工单：`--agent antigravity --model gemini-4-neon --effort high`。
- 前端、复杂、基座类、拆分工单合称"高档"；基座类合并前的审查也按高档计。
- 只有一个会改文件的 worker 或全是只读任务时用 `--worktree current`；两个及以上会改文件的 worker 并行时，每个用 `--worktree new-child`。

## 并发上限

- 同时运行的 Orca worker 总数不超过 5 个；其中高档不超过 2 个。
- 计数包括所有未结束的 dispatch：首次派发、重试、升档、接力、审查、只读 worker 都算；升档后按高档计。自带 subagent 不计。
- 到上限时不派发、不问用户，排队等下次唤醒，有 worker 结束后再补。
- 补位顺序：先派能解锁更多下游工单的，其次按工单编号。

## 任务说明必带内容

worker 不读本 skill，以下内容每次派发都要写进任务说明：

- Git：可以本地 commit，不能 push。
- `worker_done` 正文包含：每条验收标准是否满足和证据、执行过的命令和退出码、HEAD SHA、和任务说明不一致的地方（没有就写"无"，需要拍板的标出来）、剩余事项。
- `worker_done` 正文保持简洁：证据写命令、退出码和一行结论，不贴完整命令输出、代码或 diff；详细内容写进文件，正文里只放文件路径。
- 不愿执行任务（全部或其中一部分）时，用 `worker_done --outcome failed` 报告，subject 以"拒绝执行"开头，正文写明拒绝的是哪部分、原因是什么。

## 权限与拍板

- `new-child` 工作区的改动由编排者按顺序 `git merge --no-ff` 到本地目标分支，合并后跑涉及层的构建和测试；push 必须先问用户。合并完成后用 `worker-release --dispatch <id>` 释放该 worker。
- worker 提问时，编排者直接回答；只有删除数据或文件、对外操作（push、部署、发消息）必须先问用户。

## 失败与验收

重试、升档、接力都在同一个 Task 上进行：`worker-start --task <task_id> --retry-of <dispatch_id>`，工作区不会继承，要重新写明（`current`，或原 `new-child` 工作区的 `path:<路径>`）。不写 `--agent` 时沿用原 dispatch 的 agent，所以升档换了模型系列时，按"worker 参数"一节写明新的 `--agent`。

- 环境类失败（启动失败、进程退出）：用原模型自动重试 1 次。
- 一般档模型报告做不出来或产出不合格：自动按复杂档参数重做 1 次。
- 仍然失败：停下来向用户汇报。
- 编排者核对 worker 提交的证据（测试、构建、运行结果），只做必要验收，证据有缺口或矛盾时才重跑（重跑和核对方式见"调度者上下文预算"）。基座类改动合并前，再派一个审查 worker，参数见"worker 参数"一节的"基座类合并前的审查"。

## 拒绝执行的保底

GPT 或 Claude worker 拒绝执行任务时，改由 Gemini 接力。只有拒绝才这样处理（subject 以"拒绝执行"开头，或者报告里明确说不愿做）；"做不出来"、产出不合格、环境失败仍按"失败与验收"一节处理。

- 收到拒绝报告时：不问用户，在同一 Task 上用 `--retry-of` 接力，参数为 `--agent antigravity --model gemini-4-neon --effort high`，工作区沿用原 dispatch 的（`current`，或 `path:<原 new-child 路径>`），按高档计入并发。任务说明在原有内容后加一句"上一个 worker 拒绝执行，原因见 `<报告路径>`；已有改动保留在工作区里，在其基础上继续"。
- 每个任务只接力 1 次。Gemini 也拒绝时，停下来向用户汇报两边的拒绝理由。
- 拒绝理由涉及删除数据或文件、对外操作时，先问用户，不自动接力。
- 由 Gemini 接力完成的基座类改动，合并前的审查改用原 worker 的模型（`--agent pi --model magpie/roxygate/gpt-6.3-astra --effort high`，原 worker 是 Claude 时用 `--agent claude --model claude-opus-5-6 --effort high`），避免 Gemini 审自己的代码。审查 worker 也拒绝时，停下来向用户汇报。

## worker 交接后的接力

本节只适用于 pi worker。claude 和 antigravity worker 没有这个扩展，不会报"部分完成"；它们因上下文耗尽停下时，按"失败与验收"一节处理。

pi worker 的上下文接近上限时，pi 扩展会让它写交接文档（文件名含 Task ID，存放在 `~/.pi/agent/handoffs/`），然后用 `worker_done --outcome failed` 报告，subject 以"部分完成"开头，`--report-path` 是交接文档。

- 收到这种报告时：不问用户，用同档模型、同一工作区在同一 Task 上接力（`--retry-of`）。新 worker 启动时，pi 扩展会按 Task ID 找到交接文档并让它先读，任务说明不用改。
- 同一任务接力超过 3 次就停下来汇报，可能是任务拆分得不合适。
