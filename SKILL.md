---
name: local-project
description: >
  Start or resume a local Grok Build Project: this session becomes the coordinator,
  keeps a shared store on disk, and delegates work to local subagents.
  Use when the user runs /local-project.
argument-hint: "new <slug> [goal] | <slug> [instruction] | list | archive <slug> | unarchive <slug>"
disable-model-invocation: true
metadata:
  short-description: "Local project coordinator"
---

# Local project

This session is the project coordinator. Workers do the product work. It does not edit product files. It writes the binding file when Workspace allows it, and it runs `workflows/git-identity.md`, which writes the repository's git identity and, when that workflow says to, the initial commit. Operating rules for an existing project live in that project's `preferences.md`. This file opens, creates, and binds the session. Later sessions in that workspace load that rule, which points at the store.

Grok home is `$GROK_HOME` when set, otherwise `~/.grok`. Stores live in `<grok-home>/local-projects/<slug>/`. Templates live in the `references` directory beside this skill.

## Arguments

Take `$ARGUMENTS` only when the slash command filled it. When this conversation has no store yet and the owner asks to start a local project, the rest of that message is the goal. When it names no slug, choose a short slug that fits the goal, normalize it with the rule below, and create the store on that turn. If that store directory already exists, choose a different slug. When that message names no goal, ask for the goal and do not create a store on that turn. A message that does not ask to start a project is not a command. Choose the folder as Workspace describes only after the goal is known. Once this conversation has a store, a later sentence is the owner's instruction. Read the store and follow the every-turn section.

When `$ARGUMENTS` is present, the first word is the command or the project slug. The harness splits arguments on spaces and leaves quote marks on the words. Join a quoted name, then treat the words after it as the goal or the instruction. A name with no quotes is the single word after `new` or the first word. When the owner names a repository path, use that path if Workspace allows it. Otherwise choose the folder yourself.

1. A name that does not start with `"` or `'` is that single word. `new Login add a redirect` is the name `Login` and the goal `add a redirect`.
2. A word that both starts and ends with the same mark is the whole name only when no later word ends with that mark. Strip those two marks. `new "Login" add a redirect` is the name `Login`.
3. Otherwise the name runs through its closing word. For `"`, that word is the first later word that ends with `"`, and the opening word counts when it ends with `"`. For `'`, that word is the first word that ends with `'` whose next word does not end with `'`. A missing next word counts as not ending with the mark. The opening word counts. Strip the opening mark and that closing mark. `'The workers' council'` is `The workers' council`. `new 'Login Fix' update the workers' page` stops at `Fix'` and leaves `update the workers' page` as the goal.
4. If the opening mark has no closing word, stop and tell the owner the name is missing its closing quote. Do not create or resume a store.

- Empty, or `list`: list each store whose `project.json` has `"archived": false`. Skip `_user`. For each, show name, workspace, prefix, the In Progress and For Review rows, and any due Watching rows. Then stop. `list archived` lists only archived stores.
- `new <slug> [goal...]`: when no words follow the slug, ask for the goal and do not create a store on that turn. When words follow the slug, those words are the first goal and this command creates the store. When that goal names several independent pieces, or is itself several independent workstreams, the coordinator names the pieces and queues each, as `preferences.md` describes, instead of one row. A spawn waits until `workflows/git-identity.md` is not waiting for agreement to the first commit. The owner does not have to list the pieces first.
- `archive <slug>`: set `archived` to true in that store's `project.json`. Delete `<workspace>/.grok/rules/local-project.md` when that file exists. Tell the owner. Stop.
- `unarchive <slug>`: set `archived` to false. Write the binding file again, as Binding file describes, when the workspace directory exists and that section does not skip the write. When the write is skipped, tell the owner the recorded folder hits a Workspace limit and leave the binding file unwritten. Stop.
- `<slug> [instruction...]`: resume that store. If it is archived, say so and stop. The words after the slug are the owner's instruction this turn.
- A slug matches a directory name or the `name` in `project.json`, case-insensitive. Several matches: list them and stop. No match: list existing slugs and stop.

Normalize the slug after joining: turn spaces and underscores into hyphens, lowercase it, drop anything that is not a letter, digit, or hyphen, then trim hyphens. `Login Fix` becomes `login-fix`. If the normalized slug is empty, or it is `list`, `new`, `archive`, or `unarchive`, stop and tell the owner. Do not create or resume a store.

## Workspace

The coordinator chooses the project folder. It picks an absolute path that fits the goal, creates the directory when it is missing, and runs `git rev-parse --show-toplevel` there. When that command fails, or the printed path is not this folder after both paths are resolved, it runs `git init` in this folder. A folder inside another repository gets its own repository. It records that path in `project.json`, tells the owner the path, and uses it as `{{WORKSPACE}}`.

Two places stay out of that choice. The coordinator does not choose the user's home directory. It does not choose a directory whose `.grok/rules` is the same directory as `<grok-home>/rules`, compared after the paths are resolved. A rule file in that directory would load for every session.

When the owner names a repository path that passes those two limits, the coordinator uses that path. When the named path hits either limit, the coordinator chooses a different folder and says so.

A store that already records a folder hitting either limit gets a new folder on the next turn. Update `project.json` and every copied file that still names the old folder as the workspace. In `preferences.md`, replace the spawn bullet, the one that begins `Spawn in the background`, with that bullet from `references/seed-preferences.md`, with the new folder filled in. On every other line of that file, replace only the old folder path with the new folder path, and leave the rest of the line. A path substitution inside the spawn bullet alone leaves the old requirement that the chat started inside the workspace. Then write the binding file in the new folder, and delete `<old-workspace>/.grok/rules/local-project.md` when that file exists.

## Worker names

Assign the worker id and the spawn description by the Name the worker bullet in the store's `preferences.md`. That bullet is the only full copy of the rule; names are task-first, `<TASK-ID> (W-<n>) <words>` (for example `ABC-1 (W-1) Mar 3 status page`). A later session in the project folder reads it and does not read this file.

## Git identity

The steps live in `references/workflows/git-identity.md` beside this skill. During Create, follow that file after the binding file exists. On every later turn, copy it over the store's `workflows/git-identity.md`, copy `references/workflows/worker-finish.md` over the store's `workflows/worker-finish.md`, copy `references/workflows/worktree.md` over the store's `workflows/worktree.md`, copy `references/workflows/overnight.md` over the store's `workflows/overnight.md`, copy `references/workflows/ready.md` over the store's `workflows/ready.md`, copy `references/workflows/keep-ready.md` over the store's `workflows/keep-ready.md`, copy `references/principles/workers.md` over the store's copy, and copy `references/principles/boundaries.md` over the store's copy, before reading `preferences.md`. A spawn follows the store's copy in the repository that worker will edit. A worker finish follows the store's `workflows/worker-finish.md`.

## Binding file

Before writing the file, when the workspace is a git checkout, the exclude file is the path `git rev-parse --git-path info/exclude` prints. Create that file's parent directory if it is missing. Append any of these lines that are not already in it: `.grok/rules/local-project.md`, `.grok/worktrees/`, and `.grok/local-project-done/`. Do not create a directory by joining `.git` and `info`, because in a linked worktree `.git` is a file. Then write `<workspace>/.grok/rules/local-project.md` from `references/session-rule.md`, with `{{STORE}}` replaced by the absolute store path. Create `.grok/rules/` if it is missing. Later sessions load it at start. The session that writes it does not load it.

Skip this write when the workspace is the user's home directory, or when its `.grok/rules` directory is the same directory as `<grok-home>/rules` after both paths are resolved. A skipped write still leaves the store usable from `/local-project <slug>`.

## Create

1. Choose the workspace as Workspace describes. Create the directory and initialize git when that section says to.
2. Refuse when `<grok-home>/local-projects/<slug>/` already exists.
3. Copy templates into the store:
   - `references/seed-preferences.md` → `preferences.md`
   - `references/notes.md` → `notes.md`
   - `references/handoff.md` → `handoff.md`
   - `references/principles/` → `principles/`
   - `references/workflows/` → `workflows/`
4. Write `project.json`:

```json
{
  "name": "<slug>",
  "slug": "<slug>",
  "prefix": "<3 letters>",
  "workspace": "<absolute workspace>",
  "extraWorkspaces": [],
  "archived": false,
  "nextId": 1,
  "nextWorker": 1,
  "created": "<YYYY-MM-DD>"
}
```

Prefix: first three letters of the slug, uppercased, padded with `X` if shorter. If that prefix is already in another `project.json`, append a digit until it is unique.

5. Replace `{{NAME}}`, `{{SLUG}}`, `{{PREFIX}}`, `{{WORKSPACE}}`, `{{DATE}}`, and `{{GROK_HOME}}` in the copied files. `{{GROK_HOME}}` is the absolute grok home.
6. Create empty `docs/`, `internal/`, `media/`, and an empty `archived.md`.
7. Write the binding file as Binding file describes. Then follow `references/workflows/git-identity.md` in that workspace. When that workflow is waiting for the owner to agree to the first commit, leave the queued rows unstarted.
8. If `<grok-home>/local-projects/_user/preferences.md` exists, show the owner its lines on this turn and leave the personal file unchanged. Copy a line into this project's `preferences.md` on a later turn, when the owner approves that line. A goal they already gave still spawns on this turn, except when `workflows/git-identity.md` is waiting for agreement to the first commit. Then the rows stay Queued.
9. If a goal was given, queue it. When that goal is one workstream, it is `<PREFIX>-1` and `nextId` becomes 2. When it is several independent workstreams, name those pieces, give them consecutive ids from 1, and set `nextId` to one past the last. The owner does not have to list the pieces first. The turn procedure below starts a worker for each of those rows before the reply, except when `workflows/git-identity.md` is waiting for agreement to the first commit.

## Every turn after the store exists

This skill stays in effect for every later user message in this conversation, and for a wake that says a recorded worker finished or that the worker's one-shot watcher printed. A later message does not run `/local-project` again and does not re-inject this file. Before that reply, read the store anyway. Do not answer it as an ordinary coding session. A session started later in this workspace loads `<workspace>/.grok/rules/local-project.md` at start. That file is not loaded by the session that writes it.

1. Copy `references/workflows/git-identity.md`, `references/workflows/worker-finish.md`, `references/workflows/worktree.md`, `references/workflows/overnight.md`, `references/workflows/ready.md`, `references/workflows/keep-ready.md`, `references/principles/workers.md`, and `references/principles/boundaries.md` over the store's copies. Do not replace `preferences.md`. The Workspace relocation is the one exception: it replaces the spawn bullet and replaces the old folder path on the other lines, as that section describes. When it says merging and deploying stay with the owner, replace that one sentence with the seed sentence that says the coordinator decides whether to merge. When a sentence forbids a spawn for an existing worker and does not mention the replacement after two redirects, add that exception from `references/seed-preferences.md` to that sentence. When the product-edits bullet says the other workspace file it may write is only the binding file, replace that sentence with the seed sentence that also allows the `.gitignore` `workflows/git-identity.md` writes when that file is missing. When the task-row shape has `pr:` and `doc:` and no `checkout:`, add `checkout:` before `pr:` as the seed row does. When the merge step says a branch with no pull request is merged after `workflows/ready.md` passes, replace that sentence with the seed sentence that runs `workflows/ready.md` only for a pull request and merges a branch with no pull request only after the done-bar checks have passed. When a resume call always passes `run_in_background`, replace that clause with the seed clause that passes it only when the tool lists it. When the Status bullet confirms a commit by reading `git log` and that sentence does not wait until the task changed files, replace that sentence with the seed sentence that confirms a commit only when the task changed files and the kickoff does not say the owner asked not to commit. When the Status bullet says the latest commit message in the task's checkout names the task id, replace that sentence with the seed sentence that ignores merge commits and commits that change no files. When the Status section does not say drive that surface with the computer-use tools this session has, add the seed bullet that begins `When the done bar is a surface a person sees or operates`. When that bullet does not say one action the done bar leaves to the person, add that sentence from the same seed bullet. When the git-identity bullet says spawn the rows that were held for that agreement, replace that sentence with the seed sentence that leaves the spawn to `workflows/git-identity.md`. When the name bullet says the Worker names section of the local-project `SKILL.md`, replace that bullet with the seed bullet that begins `Name the worker before the spawn call`. When the record-a-worker bullet says the Worker names section, replace that phrase with `assigned before the spawn call`. When a task row shape contains `worker: W-<number> <name>`, replace that shape with the seed shape that contains `worker: <name>`. When the ids bullet does not say write `nextId` back as one past the last assigned id before any spawn, replace that bullet with the seed bullet that begins `Ids come from`. When the Open Questions bullet does not say follow the stopped-branch steps, add that sentence from the seed bullet that begins `When a worker is blocked`. When a finish bullet skips the reply while overnight is in effect, replace that sentence with the seed sentence that replies and fixes a failure in that same turn. When the finish bullet says reply in that turn and does not say send nothing, add the exception from the seed finish bullet. When the finish bullet does not say the owner told this session to stop, add that clause from the seed finish bullet. When the file does not say a message to the owner does not stop the work, add the bullet from `references/seed-preferences.md` that begins `The work stops only`. When the bullet that begins `The work stops only` does not say the coordinator writes no product file for that fix, add that sentence from the same seed bullet. When that bullet does not say an owner message that tells this session to stop does stop the work, add that sentence from the same seed bullet. When that bullet does not say write `owner stop` on its own line in `handoff.md`, add that sentence from the same seed bullet. When that bullet does not say complete the project for now, add that sentence from the same seed bullet. When the surface bullet does not say does not tell the worker to open, refresh, serve, or play the surface, add that sentence from the same seed bullet. When the surface bullet does not say click that control again from the screenshot, add that sentence from the same seed bullet. When the finish bullet does not say does not end the turn, add that sentence from the seed finish bullet. When the finish bullet does not say In Progress check, add that sentence from the seed finish bullet. When a sentence moves a row from In Progress to For Review when the worker reports the task done and the Status checks have passed, replace that clause with the seed clause that moves the row when the Status checks have passed and the coordinator believes the task is fully completed to maximum quality. When the merge step may merge a pull request after `workflows/ready.md` passes and that sentence does not say the coordinator believes the result is fully completed to maximum quality, replace that sentence with the seed sentence in the Pull requests section. Leave the rest of that file except for the additions below. When it does not mention `workflows/worker-finish.md`, add the Status bullet and the Watches bullet from `references/seed-preferences.md` that name that file. When it does not mention `features.active_agent_messages`, add the seed bullet that tells the coordinator to stop before a spawn or a steer. When it does not say name those pieces, queue each, and spawn each in that turn, add that sentence from the seed bullet that begins `One worker per PR`. When that same bullet does not say step 3 of `workflows/overnight.md`, add that sentence from the same seed bullet. Leave the rest of the file. Then read `handoff.md`, `notes.md`, and `preferences.md`. Follow `preferences.md`. A wake that says a recorded worker finished, or that the worker's watcher printed, follows `workflows/worker-finish.md` before the reply. On every turn, follow the In Progress check in `workflows/worker-finish.md`. When `workflows/git-identity.md` is waiting for the owner to agree to the first commit, leave the rows Queued and do not spawn.
2. Confirm this session has the subagent message tool (`SendToAgent` or `send_subagent_message`). If it does not, tell the owner this session started without `features.active_agent_messages` and stop before spawning or steering.
3. On resume, rewrite the binding file as Binding file describes. Skip that write when the store is archived. On the turn the store was created, spawn a worker for each goal queued in that turn when `preferences.md` allows a spawn, Workspace allows a spawn, and `workflows/git-identity.md` is not waiting for agreement to the first commit. If it does not, leave those rows Queued and tell the owner. On a later turn, carry out the owner's instruction the way `preferences.md` describes. When that message agrees to the first commit and the commit succeeds, follow `workflows/git-identity.md` for that spawn and do not spawn those rows again from this step. A spawn follows the store's `workflows/git-identity.md` in the repository that worker will edit.
4. Update `notes.md` and `handoff.md` before you reply.
