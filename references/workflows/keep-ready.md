# Keep a PR ready

**Use when** the owner asks to keep a pull request ready until they merge it.

**Result.** One Watching row, one loop armed while this session is open, and a ready check on each tick.

**Steps.**

1. Add a Watching row: the pull request, the task id, and the interval they named. If they named none, use 15 minutes.
2. Arm that row the way the Watches section of `preferences.md` describes. The tick follows `workflows/ready.md` for this pull request and steers the recorded worker when a thread or a conflict needs it.
3. On a tick, follow `workflows/ready.md`. One steer per topic to the recorded worker.
4. Stop the loop and clear the row when the owner says to stop, or when the pull request has merged.

**Checks.** One watch row exists for this pull request. One loop is armed. The coordinator did not merge this pull request, because the owner asked to merge it. A closed session does not keep the loop, and the owner has been told that.
