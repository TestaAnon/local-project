# Worker finish

**Use when** a recorded worker finishes, or this session is woken by that worker's done-file watcher.

**Result.** The tracker matches the check just run. The owner has one reply for that done line. The work stops only when the coordinator believes the task is fully completed to maximum quality. A failure is fixed in that turn by the steer in the preferences bullet that begins `The work stops only`. That turn writes no product file in the task checkout.

The done file is one absolute path, chosen before the spawn and written into the kickoff and the Watching row.

`<workspace>/.grok/local-project-done/<TASK-ID>`

That path is the same for a shared checkout and for a worktree, including a worktree the spawn tool created. The directory may not exist yet. The worker creates it. The worker writes that file even when the product edits are in a worktree and this path is in the shared checkout. The worker does not create `<workspace>/.grok/worktrees/<TASK-ID>` unless the kickoff's worktree steps created it. The report names the absolute checkout the worker edited, and the coordinator records that path in the task row's `checkout:` field. The line is a commit hash, `none` when there was no commit, or `stopped: ` followed by the reason. There is no commit when the task changed no files, and when the kickoff says the owner asked not to commit.

**Steps.** A product fix on any step below is that steer. This turn creates or edits no product file in the task checkout.

1. Handle each done line once. A completion wake and that task's watcher wake are the same done line. The Watching row records the line already handled. When this wake's line matches that record, stop. Send nothing. When this wake has no done line of its own and the task row is already in For Review or Done, stop. Send nothing. Sending nothing means no message at all, including a message that the result is already in review. When the line is new, write it on the Watching row as the handled line before any reply and before the later steps. A wake that is only the watcher's exit, after its sentinel was already handled, sends nothing. Deleting the done file clears that recorded line. The next write is a new line even when its text is `none` again.
2. When the done file is missing, or its first line is empty, the worker did not finish the task. Use the reason in the worker's result when that result has one. When it has none, the reason is `no done line`. File that result under `internal/<task-id>.md` when the wake has a result and that file is missing. Leave the row In Progress. Reply with that reason. Delete the done file, clear the handled line, steer the recorded worker to fix that failure in this turn, and arm one watcher. After two redirects, replace that worker instead of steering. Set the handoff status to `running` once that send is accepted. When the send needs resume, use the resume call in `preferences.md` and continue the fix. Do not wait for the owner. Do not continue these steps.
3. Read the report. The done line is the first line of the done file. The report is the worker's message, or `internal/<task-id>.md` when that file exists. When the wake has no worker message and that evidence file is missing, read the worker's final message from its result and file it before the checks.
4. A line that starts with `stopped` is not a review. Reply with that reason and leave the row In Progress. When that reason says the branch is checked out at the shared workspace and `git status --porcelain` in the workspace prints a path, write those paths under Open Questions, do not switch the shared checkout, and stop this step without a steer. When that same reason is present and porcelain prints nothing, create `hold/<TASK-ID>` from the current HEAD and switch the shared checkout to it. Then, for this reason and for every other stopped reason, delete the done file, clear the handled line, steer the recorded worker to fix that failure in this turn, and arm one watcher. After two redirects, replace that worker instead of steering. Set the handoff status to `running` once that send is accepted. When the send needs resume, use the resume call in `preferences.md` and continue the fix. Do not wait for the owner. A later turn on which porcelain prints nothing, after those paths were written under Open Questions, returns to the clean switch in this step.
5. Otherwise run the Status checks in `preferences.md` before moving the row to For Review. When a check fails, delete the done file, clear the handled line, steer once with that output, and tell the worker to write the same path again after the fix. After two redirects, replace that worker instead of steering. Leave the row In Progress and arm one new watcher. Set the handoff status to `running` once that send is accepted. When the send needs resume, use the resume call in `preferences.md` and continue the fix. Reply with the failed check and with the fix that was started. That reply does not stop the work.
6. When the checks pass and the coordinator believes the task is fully completed to maximum quality, set the handoff status to `finished` and move the row to For Review. Update `notes.md` and `handoff.md` before the reply. Reply and lead with what the owner can act on. When the checks pass and the coordinator does not believe that, steer the recorded worker with what is still short, leave the row In Progress, and arm one new watcher. After two redirects, replace that worker instead of steering. Set the handoff status to `running` once that send is accepted. When the send needs resume, use the resume call in `preferences.md` and continue the fix. Do not wait for the owner to name that gap. After a row moves to For Review, follow step 3 of `workflows/overnight.md`.
7. Stop this task's watcher when the row leaves In Progress. Kill its pid, then await that shell so the exit does not start a turn. Do not arm the loop skill's heartbeat. A failed check, and an owner sending the review back, each delete that done file and clear the handled line before the steer, then arm one new watcher. A done file written after that delete stays, and the watcher prints it immediately.

**Watcher.** Arm it in the spawn turn, after the spawn returns an id, and again after a failed check has deleted the done file. Before arming, read the done file when it is present. Delete it and clear the handled line only when that line matches the handled line already recorded for that task. A different line stays, and so does a line present when no handled line is recorded. The watcher prints that line immediately. When a watcher for that task id is already running, do not start another.

This is only the event watcher. Arming does not run this workflow. Do not run a finish prompt at arm time. Do not arm the loop skill's fallback heartbeat, and do not re-arm one when this watcher wakes.

The shell stays quiet, checks about every 30 seconds, prints one sentinel when the file exists, and exits. When the file is already there, it prints immediately. The sentinel is `AGENT_LOOP_WAKE_worker-<TASK-ID>`, then the done line. On a wake, read that line and follow the steps above once.

Start it in the background with `block_until_ms` 0. `notify_on_output` uses pattern `^AGENT_LOOP_WAKE_worker-<TASK-ID>` and reason `Worker <TASK-ID> finished`. The command title is `Watch <TASK-ID> done file`. Record the task id, the absolute done-file path, the handled line, and the shell pid on the Watching row.

On PowerShell, with `<DONE-FILE>` and `<TASK-ID>` replaced:

```powershell
$path = '<DONE-FILE>'
while (-not (Test-Path -LiteralPath $path)) { Start-Sleep -Seconds 30 }
$line = (Get-Content -LiteralPath $path -TotalCount 1)
Write-Output "AGENT_LOOP_WAKE_worker-<TASK-ID> $line"
```

On another shell, use the same path, the same 30-second wait, one print, and an exit.

**Checks.** A task the coordinator believes is fully completed moved to For Review, or a failure left the row In Progress with one steer and a new watcher. The owner got one reply for that done line. A failed check and a quality gap wrote no product file in the task checkout. A later wake for that same line sent nothing. No watcher is still running after the row left In Progress.
