# 改造方案执行流程

用户要求编排执行一个改造方案时按本文件走。档位、agent 和模型、失败处理见 SKILL.md。

## 流程

1. 评估规模：派一个一般档只读 subagent（没有自带 subagent 时用 flash Orca worker）读方案和相关代码，回答：一个 worker 能否在 272K 内完成并验证、涉及哪些模块、整体档位。方案明显很大或本身已分阶段时跳过，直接拆。
2. 不用拆：整个方案作为一个 Task 派发，不建执行记录。
3. 要拆：按复杂档参数派一个 worker（`--worktree current`）拆分，任务说明见下文，附上评估结论。
4. 编排者核对粒度、依赖、档位，有问题用 `send` 让它改；然后把工单清单（编号、标题、档位、依赖）发给用户，同时开始派发，不等确认。
5. 执行：`run-create` 后每张工单建一个 Task（`task-create --deps`），按工单档位取 agent 和模型；每次被唤醒，先数正在跑的 worker，再从 `task-list --ready` 里按 SKILL.md 的并发上限补满空位。Orca 在上游 `worker_done` 后就把下游标为 ready，但代码依赖要等上游工单合并进目标分支才算满足：先合并，再启动依赖它的 Task。具体命令见 `orca skills get orchestration --reference references/coordinator-loop.md`。
6. 编排者维护 `<仓库>/.scratch/<slug>/execution.md`，结构参照 `~/.agents/skills/herdr-implementer/docs/implementation/execution-record.md`：执行入口（目标、方案版本、目标分支和起始 SHA、各档 agent 和模型）、工单索引与依赖、重要决定（D1、D2… 编号，派发时引用）、逐票决定与集成（工单/尝试、worker 结果、决定和理由、集成 SHA、下一步）、收尾。worker 不改工单、方案和执行记录；工单 Status 由编排者在合并后更新。
7. 收尾：全部合并后在目标分支跑一次构建和相关测试，结论写进 execution.md 后汇报。

## 拆分 worker 的任务说明

- 读取 `~/.agents/skills/to-tickets/SKILL.md` 并按它执行，以下几点覆盖原文：
  - 工单写到本地 `<仓库>/.scratch/<slug>/issues/<NN>-<slug>.md`，不需要 setup-matt-pocock-skills。
  - 粒度上限是一个 worker 在 272K 内能做完并验证，尽量合并；同模块、同层的小改动放进同一票，不要求每票都贯穿所有层。
  - 验收只写必要项：核心行为能验证，加上构建和相关已有测试通过；原方案没要求的测试、截图、线上验证不写。
  - 每张工单加一行 `**档位:**`，取值和定义如下：（派发时把 SKILL.md"任务分级"一节原文贴在这里）
  - 第 4 步不问用户：粒度和依赖按以上规则自己定；需求本身不清楚、会影响拆法时，用 `ask` 问编排者。
- 可以本地 commit，不能 push。
- 用 `worker_done` 报告工单清单：编号、标题、档位、依赖、工单目录路径。

## 实施 worker 的任务说明

- 工单文件绝对路径（主检出下的路径，`new-child` 工作区里可能看不到未跟踪的 `.scratch`）、方案路径、基线 SHA、适用的 D 编号决定。
- 不许修改 `.scratch/**`。
- SKILL.md"任务说明必带内容"一节的 Git 规则和 `worker_done` 报告格式。

## 编排者自己交接

交接文档写明 execution.md 路径；新会话先读它，再重新加载 orca-defaults skill 后继续。
