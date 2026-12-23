# 同类方案与出处

写这份约定前做了一轮公开检索。结论先说：**“每任务一个目录 + 常驻规则”不是新想法**，我们只是把它裁到默认工作区能用的最小形状。下面按“借了什么”列。

## 几乎同构的先例

- [《技巧分享 | 通过 task 目录约定，治好 AI Agent 的健忘症》](https://cloud.tencent.com/developer/article/2683740)（2026-06）与配套技能 [cleanit](https://github.com/jafferchong/cleanit)：每任务独立目录、日期编码在目录名里、产出全进任务目录、用常驻指令约束、完成归档不删。**借了**“任务目录 + 常驻规则 + 不删”。**没借**它的 `TASK-YYYYMMDD-XXX-描述` 与 `active/completed` 生命周期，因为默认工作区里多数任务不需要两级状态。
- [Smart Workspace](https://github.com/yaoweizhang/smart-workspace)：按关键词匹配已有文件夹，命中复用、否则新建，从不删除。**借了**“复用优先”。

## 产品与规范里的同类做法

- Claude Code 会话暂存目录（[官方文档](https://code.claude.com/docs/en/claude-directory#session-scratchpad-directory)）：每个会话一个 scratch 区，替代 `/tmp`。**借了**“按会话隔离”的思路，改用工作区内的可见目录。
- Codex Desktop 无项目会话目录（[openai/codex #35899](https://github.com/openai/codex/issues/35899)）：`Documents/Codex/YYYY-MM-DD/<会话名>/`，内含 `work/` 与 `outputs/`。**借了**“日期 + 主题 + 过程/产出分放”。
- [Spec Kit](https://github.com/github/spec-kit) 与 [OpenSpec](https://github.com/Fission-AI/OpenSpec)：每个工作单元一个带日期或序号前缀的目录。**借了**命名可排序这一点；**没借**它们面向规格文档的重流程。
- [agents.md](https://agents.md/)：`AGENTS.md` 作为跨工具的开放格式，是本约定的载体。

## 更重的替代方案

如果约定不够用，这些走的是强制或自动化路线，值得了解：

- [dsh-workspace-mgr](https://github.com/a0035s/dsh-workspace-mgr)：在工具层拦截受保护路径，把 session scratch 交给 agent。
- [dsh-workspace-hygiene](https://github.com/taoshi1999/dsh-workspace-hygiene)：给文件打价值标签，建议保留/删除路径。
- [SlopKeeper](https://github.com/brandtg/slopkeeper)：整理磁盘已有的乱局，人工审批 + 日志 + 可撤销，且从不删除。
- [workspace-tidy](https://github.com/shuze7360-afk/workspace-tidy)：定期巡检、`--dry-run` 默认、72 小时内文件只建议。
- [mdsweep](https://www.npmjs.com/package/mdsweep)：清理 agent 留下的 `PLAN.md`、`SUMMARY.md` 等会话残留。

这些工具处理的是“已经乱了怎么办”。本仓库处理的是“第一次就别乱”。两者可以叠用：约定负责日常，工具负责历史遗留。

## 证据并非结论

上面引用的 issue、PR、事故记录都只是**个案**。没有找到关于该问题的流行率调查，也不应把个案当比例。引用它们只为说明问题形态，不构成统计主张。
