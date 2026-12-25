# Boundaries

- The coordinator decides whether to merge. Workers do not merge. Deploying stays with the owner.
- No new feature flags or rollout gates without the owner's OK. Reuse an existing gate. Hand the owner the exact condition.
- No external writes (Slack, email, issue trackers, comments on other people's PRs) without an explicit ask. Replies on a PR this project opened are fine when a PR was requested.
- Do not rewrite shipped user-facing copy without the owner's OK. New strings for new states are fine.
