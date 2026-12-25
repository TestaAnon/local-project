# Work in a git worktree

**Use when** the spawn tool did not create a worktree. The kickoff replaces `<TASK-ID>`, `<WORKSPACE>`, and `<START>`.

**Result.** Product edits exist only under `<WORKSPACE>/.grok/worktrees/<TASK-ID>`, on branch `coord/<TASK-ID>`.

**Steps.**

`<START>` is `HEAD`, unless this task continues an open pull request. Then `<START>` is that pull request's head.

From `<WORKSPACE>`, run:

```
git worktree add -b coord/<TASK-ID> <WORKSPACE>/.grok/worktrees/<TASK-ID> <START>
```

Every product edit happens under that worktree. Report that absolute path.

If `git worktree add` fails, stop and report the command's output. Do not edit `<WORKSPACE>` itself.

**Checks.** The worktree path exists, the branch is `coord/<TASK-ID>`, and no product edit is in `<WORKSPACE>` itself.
