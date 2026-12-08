# Sibling PR merges reopen a finished delivery

A PR whose fixes are pushed and whose CI is green is not done if sibling PRs touching the same files merge first. When resuming a failed or interrupted implementation Session, check `mergeable` before applying the completion label. Check it again right before labeling, because main can move during a 30-minute CI wait. In the #3176 case, #3166 and then #3172 merged while the stewardship was in progress. Each merge produced its own conflict.

Resolve the conflict by spec, not by hunk:

- Keep the PR's adopted direction, for example removing main push CI. Drop sibling code that exists only to serve the removed path, such as push-only branches, and their push-only test assertions.
- Keep sibling features that stand on their own, such as parent evidence inheritance, rerun of interrupted jobs, or a newer shard count. A sibling decision that is already merged, such as excluding mock E2E, becomes part of the spec even when the design said it was out of scope.
- When both sides add the same concept in different ways, merge them into one place. In #3176, both sides handled historical partition sets, and they were unified as `attempt_partitions(historical, legacy_web)`.
- Read the auto-merged regions too. The auto-merge silently dropped an `env` entry (`GH_TOKEN`) that the sibling's new step needed. Run the full contract suite on the merged tree, not just the conflicted files.

When a CI job times out on a change it does not touch, compare the job's duration on other recent PRs before treating the timeout as a regression. Then rerun only the failed job (`gh run rerun <id> --failed`). Record that the job runs near its limit as a residual risk.
