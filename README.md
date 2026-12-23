# Agent 工作区约定

给聊天式 / 通用 AI agent 的默认工作区用的一份极简存放约定：**一个任务，一个带日期和主题的文件夹**。

它不接管你的代码仓库，不装依赖，也不删你的文件——只是一份约 45 行的 `AGENTS.md`。作用是让 agent 从第一步就把产物放进该放的地方，让下一个会话、或者你自己，还找得到上次做了什么。

> English: [README.en.md](README.en.md)

## 它解决什么

默认工作区（不是代码仓库）里，agent 的中间产物很容易堆在根目录：脚本、截图、下载、调试用的 JSON、一次性的探针文件。事后想清理，又怕删错。

这不是我们的独家遭遇，公开记录里有：

- Claude Code 把 `tmpclaude-*-cwd` 临时文件堆在项目根目录且从不清理（[issue #17600](https://github.com/anthropics/claude-code/issues/17600)）；
- 一位维护者审计自己的机器，发现 2,381 个 `tmp.*` 目录和约 7.5 万个泄漏的 `nix-shell.*` 目录，约 212 GB（[kixel-ai/quest PR #223](https://github.com/kixel-ai/quest/pull/223)）；
- 一个项目里 15 张验收截图落进主仓库根目录，直到 PR 合并后才被发现（[Soleur 记录](https://github.com/jikig-ai/soleur/blob/6e121043236417917b93aa910f0ff63e1cc212f3/knowledge-base/learnings/2026-02-17-playwright-screenshots-land-in-main-repo.md)）。

这些是个案，不是流行率统计。它们说明的是同一件事：**没有约定时，产物落在哪里取决于 agent 当下的判断。**

## 约定长什么样

根目录只放约定文件和任务文件夹：

```text
workspace/
├─ AGENTS.md
├─ 26-12-21-调查chrome/
├─ 26-12-21-迁移数据库/
└─ 26-12-23-整理文档/
```

一个任务文件夹内部：

```text
26-12-21-调查chrome/
├─ README.md        一句话目标、当前状态、哪些文件可以删
├─ out/             最终交付物
├─ scripts/         这次写的一次性脚本
└─ tmp/             中间结果，用完可弃
```

核心规则只有四条：

1. **先分流**：纯问答不建文件夹；要落盘就建。拿不准时按“要落盘”处理。
2. **命名 `YY-MM-DD-主题`**：日期是任务开始那天，主题 2–5 个字词。同主题续做复用，撞名加 `-2`。
3. **产物全在文件夹里**：命令用绝对路径，回复里报一句本次目录。
4. **清理要人点头**：先列清单再删；拿不准的移到 `_trash/`，不直接删。

## 用法

1. 把本仓库的 [`AGENTS.md`](AGENTS.md) 复制到你的默认工作区根目录。
2. 按需改主题语言的示例（中文 / English），其余照用。
3. 如果你的工具只认 `CLAUDE.md`，把同一份内容另存为 `CLAUDE.md`，或让工具读 `AGENTS.md`。

约定越短越容易被遵守。写长了，agent 会挑着执行——这和我们的经验一致，也和安全文档里的说法一致：这类指令是上下文，不是强制配置（[Claude Code 文档](https://code.claude.com/docs/en/memory)）。

## 为什么是这几条

- **先分流**，是因为“所有任务都建文件夹”会制造一堆两问就结束的空目录，而“都不建”又会散落。分界线选在“要不要写文件”，可判断、可复述。
- **日期进目录名**，是为了让时间顺序自带在文件树里，不必查日志；这也是 [Spec Kit](https://github.com/github/spec-kit)、[OpenSpec](https://github.com/Fission-AI/OpenSpec) 早就采用的命名。
- **任务文件夹里的 `README.md`**，回答的是“下个会话怎么接手”。没有它，任务目录会变成一个个需要考古的黑盒。
- **`tmp/` 可以随时清，其他要问人**，把“可以丢”和“可能还有用”分开，避免两种错误：不敢删，和删错。

## 不做什么

- 不接管代码仓库：用户指定的是仓库或 worktree 时，服从那个仓库自己的规则，不往里建任务目录。
- 不自动清理：本仓库没有任何脚本，删除永远由人确认。
- 不承诺“一定不散落”：工具可能无视约定写到别处；这种情况应当报给用户，而不是偷偷搬家。
- 不量化收益：我们只有一次本地前后对比（54 个顶层项 → 4 个任务目录），样本量 1，不能当基准。

更多边界见 [docs/limits.md](docs/limits.md)，与同类方案的关系见 [docs/prior-art.md](docs/prior-art.md)，四个具体走查例子见 [examples/walkthrough.md](examples/walkthrough.md)。

## 这不是首创

“每任务一个目录 + 常驻规则”在 2026 年上半年就有人公开写过了，例如腾讯云社区的[《通过 task 目录约定，治好 AI Agent 的健忘症》](https://cloud.tencent.com/developer/article/2683740)与配套技能 [cleanit](https://github.com/jafferchong/cleanit)，以及 [Smart Workspace](https://github.com/yaoweizhang/smart-workspace)。本仓库的差别只在于取舍：面向**默认工作区**、**先判断要不要落盘**、**不删只归档**、规则短到能一次读完。见 [docs/prior-art.md](docs/prior-art.md)。

## 许可

[MIT](LICENSE)。拿走改，不用署名。
