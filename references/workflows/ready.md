# Call a PR ready

**Use when** a pull request from this project is about to be called ready, or a keep-ready watch ticks.

**Result.** The owner hears two facts from commands run this turn: merge status, and CI status. The coordinator does not merge.

**Steps.**

1. In the repository that holds the pull request, run `git fetch` for the base and for the pull-request head.
2. Run `git merge-tree` against that fetched base and that fetched head. If it errors because the head was not fetched, fetch that head and run it again. That error is a missed fetch, not a conflict.
3. On a conflict, steer that pull request's worker once: merge the fetched base, regenerate generated files instead of hand-merging them, rerun the checks the merge touched, and push. Then run this workflow again. A second conflict in the same turn is reported to the owner with the conflicting paths.
4. Run `gh pr view` and `gh pr checks` for this head.
5. For each failing check, compare the job name with the base's latest run. A failure that exists only on the pull request belongs to it. A failure that also fails on the base belongs to the base. Name the jobs.
6. Confirm every review thread has a reply.
7. Tell the owner the merge status and the CI status as separate facts. Ready means `merge-tree` is clean, every thread has a reply, and CI is passing or red only on jobs that are also red on the base.

**Checks.** `git fetch` and `git merge-tree` ran this turn. Each CI fact names a job. Nothing was merged.
