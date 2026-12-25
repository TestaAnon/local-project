# Overnight

**Use when** the owner hands over a goal and steps away.

**Result.** A plan in `docs/`, one worker per workstream, and no message to the owner while they are away. When they named a report time, the one report is at that time. When they named none, the report is given the next time they are in this session.

**Steps.**

1. Write a one-page plan in `docs/`: the goal, the workstreams, the rules, and the report time, or the note that the report waits until they are next in this session. Write the same fact in `handoff.md` under Last update, including the words `overnight is in effect`. A finish wake reads that line and keeps its reply back.
2. Queue each independent workstream and spawn one worker for each, following the kickoff rules in `preferences.md`.
3. A finish wake during overnight is the workers' report. When every workstream row is in For Review and no integration worker is recorded, spawn one integration worker on a scratch branch. It combines the workstreams, runs the flow they were meant to pass together, and fixes cross-branch breakage as further pull requests. It does not merge.
4. Do not merge. Do not send a message while the owner is away unless they asked for one. When git identity records a name or email during this run, write it in the plan and do not send that notice. If they asked to keep the pull requests ready, follow `workflows/keep-ready.md` for each. A keep-ready tick is a message they asked for. Any other notice waits.
5. When they named a report time that is still ahead, arm one background shell. It sleeps until that time, prints one sentinel, and exits. Arming does not give the report, and it does not arm a heartbeat. The sentinel is `AGENT_LOOP_WAKE_overnight {"prompt":"Give the one overnight report. Do not arm another."}`. `notify_on_output` matches `^AGENT_LOOP_WAKE_overnight` with reason `Overnight report`, and `block_until_ms` is 0. On PowerShell, `<SECONDS>` is the wait until that time:

```powershell
Start-Sleep -Seconds <SECONDS>
Write-Output 'AGENT_LOOP_WAKE_overnight {"prompt":"Give the one overnight report. Do not arm another."}'
```

On another shell, sleep the same number of seconds and print that same line. That wake is the one report. When the named time has already passed, or they named no time, the report is their next message in this session. Say which one in the plan.

**Checks.** The plan file exists. `handoff.md` says overnight is in effect. Each workstream has its own worker. A named future report time has one watcher. The integration worker has its own branch once every workstream is in For Review. Nothing was merged.
