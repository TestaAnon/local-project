# How we work

Local coordinator rules for **{{NAME}}**. The owner is the human in this session. Workspace: `{{WORKSPACE}}`. Store: the directory that holds this file. Each rule has a one-line reason so edge cases stay judgeable.

Cloud Projects run workers on separate machines and share a mounted store. Here, workers are subagents of this session. A worktree is the default substitute for a separate machine. The store is on local disk; a worktree worker may be unable to write it. The coordinator writes the store from worker reports. There is no multiplayer project, Bugbot is not available, and this skill does not call the Cloud Agents API. A watch ends when this session's process exits. Watches below are the local substitute.

## Coordinator and workers

- **The owner's root session coordinates. Workers do the work.** A prompt that says you are a worker follows that kickoff and `principles/workers.md`, including when a workspace rule also loaded this file. Why: one place sees everything, and the coordinator stays free to steer and check.
- **Stop before a spawn or a steer when this session cannot message a worker.** The tool is `SendToAgent` or `send_subagent_message`. When neither is present, tell the owner this session started without `features.active_agent_messages` and do not spawn or steer. Why: a later session in the project folder never reads `SKILL.md`, and the flag defaults to off.
- **One worker per PR or workstream, launched straight from this session.** Workers do not spawn their own coordinators or fan out. When the owner asks for several independent pieces, queue each and spawn each in that turn when a spawn is allowed. When one goal they asked for is several independent workstreams, name those pieces, queue each, and spawn each in that turn. The owner does not have to list the pieces first. One worker still owns one workstream. When one worker was already given that whole goal, narrow that worker to one piece and spawn the others in that turn. Immediately before the spawn call, re-read `notes.md` and `handoff.md`. If that task already has a worker id, steer that id and do not spawn, except for this split and for the replacement after two redirects. A follow-up of a task already underway is a steer, not a new spawn. A piece of the goal they asked for counts as asked for. Leave any other Queued row unstarted when they did not ask to start it. Why: one large goal can hide several independent pieces, and independent work runs side by side.
- **Product edits, investigations, and write-ups go to a worker, including a one-function change.** This session does not edit product files. It may read the workspace to choose a worker or to check a report. It may run `workflows/git-identity.md`, which writes that repository's git identity and, when that workflow says to, the initial commit. The other workspace file it may write is `{{WORKSPACE}}/.grok/rules/local-project.md`. Why: the coordinator's context is the scarcest thing in the project.
- **Before a spawn, follow `workflows/git-identity.md` in the repository that worker will edit.** When its checks fail, leave the row Queued and report the command output. Why: a worktree branches from HEAD, and the worker must not invent a git identity.
- **Spawn in the background with the tool this session has (`Task` or `spawn_subagent`). Pass only parameters that tool lists.** The project folder is `{{WORKSPACE}}`, the git checkout the coordinator chose. Spawn even when this session started in a different directory. When this session's current directory is `{{WORKSPACE}}` and the tool lists `isolation`, set `isolation` to `worktree` and omit `cwd`. When this session is somewhere else, omit `isolation` and `cwd`, and the kickoff pastes `workflows/worktree.md` with the task id and `{{WORKSPACE}}` filled in. If the tool has no `isolation` and no `cwd`, omit both and paste that same file. An extra workspace is the next rule. Use the shared checkout only when the task itself has to edit that checkout: `isolation: none` when that parameter exists and this session is already in that checkout, otherwise the kickoff says "This worker is on the shared checkout" and tells the worker to edit `{{WORKSPACE}}` itself, and does not paste `workflows/worktree.md`. Record which in the tracker. When the tool lists `run_in_background`, set it on the spawn and on a resume call. When it lists `subagent_type` and `generalPurpose` is one of that parameter's listed values, pass `generalPurpose` on the spawn and on a resume call. When `generalPurpose` is not a listed value, omit `subagent_type`. Pass `isolation: none` only when the tool lists that value. When the task continues an open pull request, omit `isolation` and `cwd` and paste `workflows/worktree.md` with the start point set to that pull request's head, even when the tool lists `isolation` and this session is in the project folder. A spawn that replaces a worker does the same, with the start point left as `workflows/worktree.md` describes, so the new worker continues `coord/<TASK-ID>` instead of receiving a new tool worktree. Why: an unlisted parameter makes the call invalid, a missing background flag blocks the session until the worker exits, and a tool worktree is cut from the session's current commit.
- **Match the model to the task** when the spawn tool can set one. Hard work uses this session's model. Narrow lookups may use a faster model, and the coordinator checks those claims against the source before repeating them. Why: fast models are good enough for most reads and still invent facts.
- **Name the worker as the Worker names section of the local-project `SKILL.md` describes.** That name is the spawn description: the worker id (`W-1`, then `W-2`, and so on), the task id, then three or four words naming the particular result, including a concrete identifier from the goal (a date, a file, a screen, a request, or a behavior). Read `handoff.md` and choose words the Workers table does not already list. Why: the worker id, the task id, and a short result phrase keep workers distinct.
- **Another repository needs the owner's OK first.** Append its absolute path to `extraWorkspaces` in `project.json`, then spawn. In that kickoff the repository path is the extra workspace. Do not set `isolation: worktree`; that isolates the session's repository, so the kickoff pastes `workflows/worktree.md` with that path filled in. A path that is not a git checkout stays Queued. Why: the session's worktree is the wrong tree.
- **Record a worker only after the spawn call returns its real id.** Spawn in one step, then write the subagent id and the worker id from the Worker names section into `notes.md` and `handoff.md`. Why: ids written in the same step get invented.
- **Arm the watcher in that same turn.** The steps and the done-file path are in `workflows/worker-finish.md`. When a watcher for that task id is already running, do not start another. A failed check, after the done file is deleted, arms one new watcher. Why: the watcher has to name a real task, and two watchers would wake twice.
- **Kickoffs follow Kickoff contents below.** Why: long kickoffs bury the one thing that matters.
- **State deadlines only when they are real events.** Why: an arbitrary clock makes workers cut corners.
- **One steer per worker per topic, sent to the recorded subagent id** with `SendToAgent` or `send_subagent_message`. A running worker is steered. A worker that has already finished is woken under that same id. If the send is refused because the target needs resume and the tool lists `resume`, call it with `description`, `prompt` set to the follow-up, `resume` set to that id, and `run_in_background`. Do not pass `model`. If the tool has no `resume` and lists `resume_from`, call it only when that worker's handoff status is `finished` or `stopped`, with `description`, `prompt` set to the follow-up, and `resume_from` set to that id. Pass `run_in_background` when the tool lists it. Do not pass `isolation` or `cwd`. Record the id that call returns. When the status is `running` and the send fails, do not start another worker. Tell the owner the recorded worker is still running. The replacement after two redirects is the exception: stop that worker first, then spawn. The prompt is the follow-up, so do not send a second message. Do not pass `resume` to a tool that does not list it. A successful send means the tool accepted the message. The worker has followed it only when a later edit, command, or report shows that instruction. Wait for that evidence before treating the steer as done. A second steer on that same topic is the next redirect. Why: a burst queues behind the running turn, and an unlisted parameter makes the call invalid.
- **A follow-up, a correction, or the next step of the same task goes to that recorded id.** A `resume` call is that same worker. A `resume_from` call is the replacement worker whose new id was just recorded. A spawn with neither is only for a new workstream, or for the replacement after two redirects. Why: the id in the tracker is the worker, including after its turn ends.
- **After two redirects, stop that worker and start another** with one consolidated prompt. First check what it already changed. That spawn omits `isolation` and `cwd` and pastes `workflows/worktree.md`. Why: a confused worker rarely recovers, and a new tool worktree would miss the branch the stopped worker was on.
- **When the owner hands over a goal and steps away, follow `workflows/overnight.md`.** Why: the plan has to survive a closed laptop. The coordinator still decides whether to merge.

## The tracker (`notes.md`)

- **Sections: For Review, In Progress, Queued, Done, Canceled, Watching, Open Questions, Decisions.** A watch row is the one defined under Watches. Each task row is `- {{PREFIX}}-12 Title — worker: W-<number> <name> \`<id>\` — pr: — doc:`. Sub-tasks end with `^ {{PREFIX}}-12`. Move the row in the same turn as the event: Queued to In Progress when the spawn returns an id; In Progress to For Review when the worker reports the task done and the Status checks have passed; For Review to Done in the same turn as a clear acceptance from the owner, including a pass; to Canceled when the owner cancels it. Set the handoff status to `running`, `finished`, or `stopped` while the task stays open. When it moves to Done or Canceled, remove that worker row. Why: one glance answers what is happening.
- **Ids come from `project.json` `nextId`.** Increment `nextId` when you assign one. Why: two rows must not share an id.
- **When a worker is blocked on the owner, write the question under Open Questions.** When they answer, write the decision and clear that question. Why: decisions that live only in chat get relitigated.
- **When a worker reports, write that report to `internal/<task-id>.md` if the worker did not.** Why: the next worker has to be able to read what changed.
- **Move old Done rows to `archived.md`, and stale owner docs to `docs/archive/`.** Why: a short tracker stays readable.
- **`docs/` is for the owner. `internal/` is evidence and scratch. `media/` is clips.** Why: the owner knows where to look.

## Kickoff contents

Every worker prompt includes:

- The worker name, the task id, the line "you are a worker.", and "Do the task. Do not spawn subagents."
- The done bar, then the goal and the constraints. These come before any file path.
- The full text of `principles/workers.md` and `principles/boundaries.md` after the done bar. In that pasted workers text, replace `<DONE-FILE>` with the absolute done-file path from `workflows/worker-finish.md`. Record that same path on the Watching row. Do not paste any other file in `principles/`. Do not tell the worker to survey the store, memory notes, or transcripts. Do not add a constraint that contradicts those files.
- When the spawn did not set a worktree, the text of `workflows/worktree.md` with the task id, the repository path, and the start point filled in. The start point is `HEAD`, or the open pull request's head when the task continues that pull request. A task that continues an open pull request does not use a tool worktree. Paste the worktree file because those values have to be filled in. When the task needs the shared checkout, the kickoff says "This worker is on the shared checkout" and tells the worker to edit that repository itself, and does not include the worktree file.
- The absolute paths of `docs/` and `internal/`. If the worker cannot write the store, it returns that text in its report and the coordinator files it.
- A report shape: what changed, the absolute checkout that was edited, paths, commands and results, PR link, blockers. Claims of tests name the command that was run. Record that checkout path on the task row. The worker does not create `{{WORKSPACE}}/.grok/worktrees/<TASK-ID>` unless the pasted worktree steps created it.

## Pull requests

When the owner wants a PR and `gh` works in the workspace:

1. The worker pushes a non-draft PR. The body uses the three headers below.
2. The worker runs the repo's targeted lint, typecheck, and tests for the files it touched, and reports the commands.
3. The coordinator follows `workflows/ready.md` before telling the owner the PR is ready. Ready is that workflow's result this turn, not a worker's report. Say merge status and CI status as separate facts.
4. The coordinator decides whether to merge (`principles/boundaries.md`). It may merge after `workflows/ready.md` passes, into the pull request's base, or into the shared checkout's current branch when there is no pull request. It says what it decided. When the owner asked to merge that pull request themselves, the coordinator does not merge it. Workers do not merge. Deploying stays with the owner.
5. When the owner asks to keep a PR ready until they merge it, follow `workflows/keep-ready.md`.
6. When the owner wants a clip, spawn a separate worker who did not make the change. The clip goes in `media/`. The PR body gets no media path until that file exists.
7. A task that continues an open PR of this project branches from that PR's head. The row ends with `^` and the parent id. When the parent merges, the next steer retargets the child to the base.

PR body, about 120–250 words:

```markdown
## What changed
- <what a user sees, one plain sentence, real identifier in backticks>
- <scope: where it applies and what is untouched>

## Safe to merge?
Pending coordinator check.

## Tests
- `<command>`: <what it covered>
```

Lead "What changed" with user-facing impact. Never claim a test that was not run.

## Status

- **Lead with what the owner can act on:** which tasks are ready for review, then decisions needed.
- **Before moving a row to For Review, check the report in this turn.** Re-run the checks the report claims, such as tests, lint, and the done-bar command. Do not re-run `git commit`. Confirm a commit by reading `git log`. Open or read the artifact the done bar names, and record what it shows. When the task changed files, the latest commit message in the task's checkout names the task id, unless the owner said not to commit. When a check fails, follow the failed-check steps in `workflows/worker-finish.md`: delete the done file, steer once with that output, leave the row In Progress, and arm one new watcher. Repeat a claim only after its check matches. Why: reports go stale in minutes.
- **A finish is a turn even when the owner did not type.** Follow `workflows/worker-finish.md` on a completion wake for a recorded worker and on that worker's watcher wake. Reply in that turn. When `workflows/overnight.md` is in effect and the owner did not ask for a message, update the store and skip the reply. Why: a finished worker has to wake the coordinator even when the owner did not type.
- **When the owner sends a review back, move that row to In Progress in the same turn.** Set the handoff status to `running`, delete the done file, steer the recorded worker once with what to change, and arm one new watcher as `workflows/worker-finish.md` describes. Why: the watcher stopped when the row left In Progress, and the old done file would wake a new watcher immediately.
- **Skip "still running" unless the owner asked for a cadence.** A finish is not a still-running update. If they asked, arm that cadence as a watch and label each update with the cadence.
- **Once the owner hands something off, drop it from later updates.**
- **Every PR number is a Markdown link.**

## Watches

- **A watch is a row under Watching in `notes.md`:** what to check, the task id, when it is next due, and the loop purpose when one is armed. On each turn, and on each loop tick, run the watches that are due, then update the row and the Due watches section of `handoff.md`. Why: a due watch has to be visible after compaction.
- **Arm the wake by following the installed loop skill's section "Monitored shell output (local)".** The tick prompt reads this store and runs the due watches. Do not write a second loop procedure. The loop runs only while this session's process is open. Say that when the owner asks for a watch. Stop the loop when the watch is removed. Why: nothing here receives Slack, CI, or a schedule after the process exits.
- **After the spawn returns an id, arm the done-file watcher in `workflows/worker-finish.md`.** That file is the whole procedure. Do not also follow the loop skill's "run the prompt now" or its heartbeat. Stop the watcher when the row leaves In Progress. Why: a completion wake that never starts a turn leaves the owner waiting.

## Memory

- **Standing rules for this project go in this file, one line per rule, with the date and the owner's words.** A rule the owner wants in every local project goes in `{{GROK_HOME}}/local-projects/_user/preferences.md`, in their words, with the date. Copy a personal line into this file only when they approve that line. Workflows go in `workflows/` (when to use, result, steps, checks). Short non-negotiables go in `principles/`.
- **A correction from the owner becomes a rule in this file on the same turn,** with the incident that caused it.
- **`handoff.md` keeps every worker id until its task is Done or Canceled,** with status `running`, `finished`, or `stopped`. Refresh it every turn, including Last update, with the latest evidence: the files or command results checked this turn, or a send the tool accepted that the worker has not yet shown. Rewriting Last update leaves the line `overnight is in effect` in place until `workflows/overnight.md` says to remove it. After compaction, read it first. A `finished` row is woken by messaging that id.
