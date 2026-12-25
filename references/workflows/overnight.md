# Overnight

**Use when** the owner hands over a goal and steps away.

**Result.** A plan in `docs/`, and one worker per workstream. The coordinator keeps the work going while the owner is away and may message the owner, including about a failure and the fix it started. The work stops only when the coordinator believes each task is fully completed to maximum quality. When they named a report time, the one report is at that time. When they named none, the report is given the next time they are in this session.

**Steps.**

1. Write a one-page plan in `docs/`: the goal, the workstreams, the rules, and the report time, or the note that the report waits until they are next in this session. Write `overnight is in effect` on its own line in `handoff.md`, not inside Last update. Refreshing Last update leaves that line in place. A finish wake reads that line, replies, and does not remove it. A failure in that wake is fixed in that turn, as `workflows/worker-finish.md` describes.
2. Queue each independent workstream and spawn one worker for each, following the kickoff rules in `preferences.md`.
3. A finish wake during overnight is the workers' report. When every workstream row is in For Review and no integration worker is recorded, spawn one integration worker on a scratch branch. It combines the workstreams, runs the flow they were meant to pass together, and fixes cross-branch breakage as further pull requests. The integration worker does not merge. The coordinator decides whether to merge after that work is ready.
4. Messages to the owner are allowed while they are away. A message does not stop the work. The work stops only when the coordinator believes the task is fully completed to maximum quality. The coordinator fixes a failure itself in that turn, by steering the recorded worker or by the replacement after two redirects, and does not wait for the owner to start that fix. The coordinator may merge a branch whose checks have passed and which it believes is fully completed to maximum quality. Workers do not merge. Deploying stays with the owner. When git identity records a name or email during this run, write it in the plan and tell the owner. If they asked to keep the pull requests ready, follow `workflows/keep-ready.md` for each.
5. When they named a report time that is still ahead, arm one background shell. It sleeps until that time, prints one sentinel, and exits. Arming does not give the report, and it does not arm a heartbeat. The sentinel is `AGENT_LOOP_WAKE_overnight {"prompt":"Give the one overnight report. Do not arm another."}`. `notify_on_output` matches `^AGENT_LOOP_WAKE_overnight` with reason `Overnight report`, and `block_until_ms` is 0. On PowerShell, `<SECONDS>` is the wait until that time:

```powershell
Start-Sleep -Seconds <SECONDS>
Write-Output 'AGENT_LOOP_WAKE_overnight {"prompt":"Give the one overnight report. Do not arm another."}'
```

On another shell, sleep the same number of seconds and print that same line. Record that shell's pid in the plan in `docs/` and on its own line in `handoff.md`. That wake is the one report. When the named time has already passed, or they named no time, the report is their next message in this session. Say which one in the plan.
6. Remove the line `overnight is in effect` when the one report is given. That is the timed wake, or the owner's next message when they named no time or the named time has already passed. An owner message before a still-future report time means they have returned: give the report, remove the line, and stop the sleeper by killing the recorded pid, then await that shell so its exit does not start a turn. Clear the recorded pid. A finish wake is not the owner returning.

**Checks.** The plan file exists. While the owner is away, `handoff.md` has `overnight is in effect` on its own line. After the report, that line is gone. Each workstream has its own worker. A named future report time has one watcher until the report or the owner's return, and the plan records that shell's pid. The integration worker has its own branch once every workstream is in For Review. The integration worker did not merge. A merge is the coordinator's decision after the checks passed and it believes that work is fully completed to maximum quality.
