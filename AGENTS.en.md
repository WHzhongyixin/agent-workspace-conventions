# Workspace conventions

The root holds this file and task folders only. **One task, one folder**; output goes inside the folder, never loose at the root.

## Triage: does this task need a folder?

| Case | Do |
| --- | --- |
| Pure Q&A, reading files or checking state, result only in the reply | No folder; answer directly |
| Writing files, downloading, unzipping, installing deps, running scripts that produce output, or research that must be kept | Create the task folder first, work inside it |
| The user named a path, repository or file | Use what the user named; don't add a folder |
| The user only asks to edit this file | Edit this file |

When unsure, treat it as "will write files".

## Naming: `YY-MM-DD-topic`

- Date is the day the task started (2026-12-21 → `26-12-21`); topic is 2–5 words naming the object or goal, e.g. `26-12-21-investigate-chrome`.
- Continuations reuse the existing folder; on collision add `-2` or pick a more specific topic. Don't rename a folder once created.

## Inside the task folder

- Everything produced lives here: scripts, downloads, screenshots, intermediate results, notes, final reports. When it grows, split into `out/` (deliverables), `tmp/` (disposable), `scripts/`.
- Use the task folder's absolute path or workdir; don't leave it to the current directory. State the task folder in your reply.
- Keep a `README.md`: one-line goal, current status, what is safe to delete. That is how the next session picks up.

## Cleanup

- `tmp/` belongs to this task and may be cleared freely.
- Other task folders are cleaned only on request: list path, size and recommendation first, then delete after confirmation; move uncertain items to `_trash/` rather than deleting.

## Boundaries

- When the user names a code repository or worktree, follow that repo's own `AGENTS.md`/`CLAUDE.md` and `.gitignore`; don't create task folders inside it or put scratch into the checkout.
- This is context, not enforcement. Tools may still write elsewhere; report stray files at the root to the user instead of relocating them yourself.
