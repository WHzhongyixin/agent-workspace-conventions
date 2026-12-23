# 边界与不承诺

这份约定写得很轻，轻的代价是它覆盖不到所有情况。下面几条是我们实际踩过或看到别人踩过的。

## 约定不等于强制

`AGENTS.md` / `CLAUDE.md` 是上下文，不是配置。模型可能忽略，工具也可能自己往别处写。Claude Code 的文档本身就这么说明（[memory](https://code.claude.com/docs/en/memory)），而有人正是因为“写了规则仍然乱建脚本”才转向 hook 强制（[claude-organizer](https://github.com/ramakay/claude-organizer)）。

所以本仓库的规则里有一条补救条款：**发现散落就报给用户，不自己搬**。搬家会破坏脚本里的相对路径，也会让用户失去对文件的判断。

## 保留到用户确认，意味着会累积

“清理要人点头”避免误删，但磁盘会增长。已知即使由产品自动回收的每会话暂存目录也能涨到很大（Claude Code [issue #104612](https://github.com/anthropics/claude-code/issues/104612) 报告单个会话 9.9 GB），更不用说人工确认的模式。

建议：任务文件夹的 `README.md` 里写清可删项；偶尔让 agent 列一次清单，由人决定。

## 不要在代码仓库里套用

如果工作区就是 git 检出，或者任务发生在 worktree 里，往里加目录和临时文件会影响 `git status`、测试夹具和 lint 的路径判断（[openclaw #230037](https://github.com/openclaw/openclaw/issues/230037)）。而且 worktree 并不保护主仓库：工具的进程 cwd 可能仍在主检出里（[Soleur 事故](https://github.com/jikig-ai/soleur/blob/6e121043236417917b93aa910f0ff63e1cc212f3/knowledge-base/learnings/2026-02-17-playwright-screenshots-land-in-main-repo.md)）。

`.gitignore` 不是清理手段：它只改变可见性，文件还在。

## 没有效果数据

我们没有对照实验。唯一的前后对比是本地把 54 个顶层项整理成 4 个任务目录，样本量 1，不足以证明它更省时间或更省 token。把它当作降低“归属查找成本”的约定，而不是有收益曲线的产品。

## 版本与迁移

约定越短越稳。“先分流、日期主题命名、产物在目录内、清理问人”这四条不依赖具体工具；子目录的细分名称（`out/`、`tmp/`、`scripts/`）可以按团队习惯改，不必一致。
