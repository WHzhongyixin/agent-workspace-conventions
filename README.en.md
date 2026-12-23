# Agent Workspace Conventions

A minimal filing convention for the default workspace of chat-style / general-purpose AI agents: **one task, one dated folder**.

It does not take over your code repositories, installs nothing, and never deletes your files. It is a ~45-line `AGENTS.md` that makes an agent put its output in the right place from the first step, so that the next session — or you — can still tell what happened.

> 中文：[README.md](README.md)

## The problem

In a default workspace (not a code repository), an agent's intermediate output tends to pile up at the root: scripts, screenshots, downloads, debug JSON, one-off probe files. Later, cleaning up risks deleting the wrong thing.

This is not unique to us. Public reports include:

- Claude Code leaving `tmpclaude-*-cwd` files in project roots with no cleanup ([issue #17600](https://github.com/anthropics/claude-code/issues/17600));
- a maintainer auditing one machine and finding 2,381 `tmp.*` directories plus ~75k leaked `nix-shell.*` directories, ~212 GB ([kixel-ai/quest PR #223](https://github.com/kixel-ai/quest/pull/223));
- 15 audit screenshots landing in a main repository root, unnoticed until after the PR merged ([Soleur note](https://github.com/jikig-ai/soleur/blob/6e121043236417917b93aa910f0ff63e1cc212f3/knowledge-base/learnings/2026-02-17-playwright-screenshots-land-in-main-repo.md)).

These are individual cases, not prevalence data. They share one shape: **without a convention, where output lands depends on the agent's judgement at that moment.**

## The convention

```text
workspace/
├─ AGENTS.md
├─ 26-12-21-investigate-chrome/
├─ 26-12-21-migrate-database/
└─ 26-12-23-tidy-docs/
```

Inside a task folder:

```text
26-12-21-investigate-chrome/
├─ README.md        one-line goal, status, what is safe to delete
├─ out/             final deliverables
├─ scripts/         one-off scripts written for this task
└─ tmp/             intermediate results, disposable
```

Four rules:

1. **Triage first**: pure Q&A gets no folder; anything that writes files gets one. When unsure, treat it as "will write files".
2. **Name it `YY-MM-DD-topic`**: date is the day the task started, topic is 2–5 words. Reuse for continuations, add `-2` on collision.
3. **All output lives in the folder**: use absolute paths, and report the task folder in the reply.
4. **Cleanup needs a human**: list first, delete after confirmation; move uncertain items to `_trash/` instead of deleting.

## Usage

1. Copy [`AGENTS.en.md`](AGENTS.en.md) (or the Chinese [`AGENTS.md`](AGENTS.md)) to your default workspace root.
2. Adjust the examples for your language.
3. If your tool only reads `CLAUDE.md`, keep the same content there too.

Shorter conventions get followed. Long ones get partially followed — consistent with the documented fact that such files are context, not enforced configuration ([Claude Code docs](https://code.claude.com/docs/en/memory)).

## What this is not

- Not a code-repository convention: when the user names a repo or worktree, that repo's own rules win.
- Not an automated cleaner: there are no scripts here; deletion is always human-confirmed.
- Not a guarantee: tools may still write elsewhere. Report it, don't silently move files.
- Not benchmarked: we have one before/after (54 root entries → 4 task folders), sample size 1.

See [docs/limits.md](docs/limits.md), [docs/prior-art.md](docs/prior-art.md), and [examples/walkthrough.md](examples/walkthrough.md).

## Not novel

"One folder per task plus a standing rule" was published earlier in 2026, e.g. the Tencent Cloud article and its [cleanit](https://github.com/jafferchong/cleanit) skill, and [Smart Workspace](https://github.com/yaoweizhang/smart-workspace). What differs here is the trade-off: default workspace, triage before creating folders, archive instead of delete, short enough to read in one go.

## License

[MIT](LICENSE).
