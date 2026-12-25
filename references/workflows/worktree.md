# Work in a git worktree

**Use when** the spawn tool did not create a worktree. The kickoff replaces `<TASK-ID>`, `<WORKSPACE>`, and `<START>`.

**Result.** Product edits exist only in the checkout this file chooses, on branch `coord/<TASK-ID>`. That checkout is the one already holding the branch, or else `<WORKSPACE>/.grok/worktrees/<TASK-ID>`.

**Steps.**

`<START>` is `HEAD`, unless this task continues an open pull request. Then `<START>` is that pull request's head.

`<TREE>` is `<WORKSPACE>/.grok/worktrees/<TASK-ID>`. `<BRANCH>` is `coord/<TASK-ID>`.

From `<WORKSPACE>`:

1. When `git worktree list` shows `<BRANCH>` checked out at `<WORKSPACE>`, stop. Write the done file with `stopped: branch <BRANCH> is checked out at the shared workspace`. Do not edit `<WORKSPACE>`, and do not run `git worktree add`. When `git worktree list` shows `<BRANCH>` checked out at any other path, use that checkout's path. Do not run `git worktree add`.
2. When `<TREE>` already exists and `git -C <TREE> rev-parse --abbrev-ref HEAD` prints `<BRANCH>`, use `<TREE>`. Do not run `git worktree add`.
3. When `<TREE>` does not exist and `git show-ref --verify --quiet refs/heads/<BRANCH>` succeeds, run `git worktree add <TREE> <BRANCH>`.
4. When neither `<TREE>` nor `<BRANCH>` exists, run `git worktree add -b <BRANCH> <TREE> <START>`.
5. When `<TREE>` exists and its branch is not `<BRANCH>`, stop. Report `git -C <TREE> rev-parse --abbrev-ref HEAD` and `git worktree list`. Do not edit `<WORKSPACE>` itself.

Every product edit happens under that worktree. Report that absolute path.

If `git worktree add` fails, stop and report the command's output. Do not edit `<WORKSPACE>` itself. Do not create a second worktree for the same task.

**Checks.** The worktree path exists, the branch is `coord/<TASK-ID>`, and no product edit is in `<WORKSPACE>` itself.
