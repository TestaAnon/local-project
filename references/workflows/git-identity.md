# Git identity

**Use when** the project repository is created, and before every spawn, in the repository that worker will edit.

**Result.** That repository has a local `user.name` and `user.email`, and `git rev-parse HEAD` succeeds, so a worktree can branch from it. When files were already in the folder, HEAD stays missing until the owner agrees to the first commit, and the task stays Queued.

**Steps.**

Run these in that repository. `git config` has no `--global` flag. If `git rev-parse --is-inside-work-tree` fails, stop and leave the task Queued. The project folder is initialized only by the Workspace section. An extra repository the owner named stays Queued until it is a git checkout.

1. A value is already set only when `git config --local --get` prints it. A global value does not count. If `user.name` is missing, the coordinator chooses a name for this project and sets it. If `user.email` is missing, the coordinator chooses an address ending in `@localhost` and sets it. When the owner has supplied a name or an email, use that value for the missing field. Leave a local value that is already set. When `handoff.md` says overnight is in effect, write the name and email into the plan in `docs/` and do not tell the owner. Otherwise tell the owner the name and email now recorded.
2. Before the empty check, append any of these lines that are missing from `.git/info/exclude`: `.grok/rules/local-project.md`, `.grok/worktrees/`, and `.grok/local-project-done/`. Create `.git/info` if it is missing. These are the skill's own files, so they are not existing project files. If `git rev-parse HEAD` fails and `git status --porcelain` then prints nothing, create the first commit with `git commit --allow-empty -m "Initial commit"`.
3. If `git rev-parse HEAD` fails and files are already there, do not commit them yet. When `.gitignore` is missing, write one with these lines and nothing else: `.env`, `.env.*`, `*.pem`, `*.key`, `credentials.json`, and `.grok/local-project-done/`. Leave a `.gitignore` that is already there. Then list the paths `git add -A -n` would add. A path that is `.env`, matches `.env.*`, ends in `.pem` or `.key`, or is named `credentials.json` stays out of the commit. Tell the owner that path and leave the task Queued. For every other listed path, show the list and wait until the owner agrees, in this conversation, to commit those existing files. Leave the task Queued and do not spawn until they agree. When they agree, commit the agreed paths as they stand, with `git add` of those paths and `git commit -m "Initial commit"`. Do not change their contents.
4. If `git rev-parse HEAD` succeeds, do not commit. Leave any uncommitted files for the worker that owns them.
5. If a command fails, stop. Leave the task Queued. Report that command's output. Do not spawn, and do not move the task onto the shared checkout.

**Checks.** `git config --local --get user.name` and `git config --local --get user.email` each print a value, and `git rev-parse HEAD` prints a commit. While step 3 is waiting for the owner to agree, the name and email are set and HEAD is still missing. That wait is not a failed command.
