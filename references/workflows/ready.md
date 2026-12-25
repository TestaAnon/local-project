# Call a PR ready

**Use when** a pull request from this project is about to be called ready, or a keep-ready watch ticks. A finished branch with no pull request does not use this workflow. The coordinator merges that branch only after the done-bar checks in `preferences.md` have passed.

**Result.** The owner hears two facts from commands run this turn: merge status, and CI status. A failure is fixed by the coordinator in that turn, and the owner is told. When those checks pass and the coordinator believes the result is fully completed to maximum quality, the coordinator decides whether to merge. Workers do not merge. When the owner asked to merge this pull request themselves, the coordinator does not merge it.

**Steps.**

1. In the repository that holds the pull request, run `git fetch` for the base and for the pull-request head.
2. Run `git merge-tree` against that fetched base and that fetched head. If it errors because the head was not fetched, fetch that head and run it again. That error is a missed fetch, not a conflict.
3. On a conflict, steer that pull request's worker once: merge the fetched base, regenerate generated files instead of hand-merging them, rerun the checks the merge touched, and push. Then run this workflow again. A second conflict on that same pull request is the next redirect. After two redirects, replace that worker with one consolidated prompt, tell the owner the conflicting paths, and continue the fix. Do not leave the conflict for the owner to start.
4. Run `gh pr view` and `gh pr checks` for this head.
5. For each failing check, compare the job name with the base's latest run. A failure that exists only on the pull request belongs to it. Steer that pull request's worker once with that failure in this turn, and tell the owner. A failure that also fails on the base belongs to the base. Name the jobs.
6. Confirm every review thread has a reply. A thread with no reply is steered to that pull request's worker in this turn, and the owner is told.
7. Tell the owner the merge status and the CI status as separate facts. Ready means `merge-tree` is clean, every thread has a reply, and CI is passing or red only on jobs that are also red on the base.
8. When the result is ready and the coordinator believes it is fully completed to maximum quality, and the owner did not ask to merge this pull request themselves, the coordinator decides whether to merge. A merge lands the head on the pull request's base. The coordinator says what it decided, including the branch it merged or the reason it left the branch unmerged. When the result is not one the coordinator believes is fully completed, it steers the recorded worker with what is still short and does not merge.

**Checks.** `git fetch` and `git merge-tree` ran this turn. Each CI fact names a job. A merge happened only after the result was ready, the coordinator believed it was fully completed to maximum quality, and the coordinator decided to merge. A failure was steered in that turn. Workers did not merge.
