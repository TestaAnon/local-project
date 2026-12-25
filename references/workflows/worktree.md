# Work in a git worktree

**Use when** the spawn tool did not create a worktree. The kickoff replaces `<TASK-ID>`, `<WORKSPACE>`, and `<START>`.

**Result.** Product edits exist only under `<WORKSPACE>/.grok/worktrees/<TASK-ID>`, on branch `coord/<TASK-ID>`.

**Steps.**

`<START>` is `HEAD`, unless this task continues an open pull request. Then `<START>` is that pull request's head.

`<TREE>` is `<WORKSPACE>/.grok/worktrees/<TASK-ID>`. `<BRANCH>` is `coord/<TASK-ID>`.

From `<WORKSPACE>`:

1. When `<TREE>` already exists and `git -C <TREE> rev-parse --abbrev-ref HEAD` prints `<BRANCH>`, use `<TREE>`. Do not run `git worktree add`.
2. When `<TREE>` does not exist and `git show-ref --verify --quiet refs/heads/<BRANCH>` succeeds, run `git worktree add <TREE> <BRANCH>`.
3. When neither `<TREE>` nor `<BRANCH>` exists, run `git worktree add -b <BRANCH> <TREE> <START>`.
4. When `<TREE>` exists and its branch is not `<BRANCH>`, stop. Report `git -C <TREE> rev-parse --abbrev-ref HEAD` and `git worktree list`. Do not edit `<WORKSPACE>` itself.

Every product edit happens under that worktree. Report that absolute path.

If `git worktree add` fails, stop and report the command's output. Do not edit `<WORKSPACE>` itself. Do not create a second worktree for the same task.

**Checks.** The worktree path exists, the branch is `coord/<TASK-ID>`, and no product edit is in `<WORKSPACE>` itself.
