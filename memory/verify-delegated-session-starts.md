# Verify that a delegated Session actually starts

Accepting a `chat session run` request does not mean the Session ran. A PR #3185 planning Session failed during workspace setup because local Git timed out. It produced no output, and the Task still showed one linked execution, so the stage looked handed off for hours.

- After launching a stage Session, poll `chat session show --project <p> <id>` until `execution.lifecycle` leaves `starting`. Record the handoff only after the state is `running`.
- When resuming a Task, check the linked Session's `target_status` in `chat task show`. If it is `failed` and `latest_response` is null, the stage never ran. Restart it from the same canonical doc. Do not assume a partial plan exists.
- Before relaunching, re-read the PR for review surfaces added since the review, such as bot inline comments. Also check for new conflicts with main using `git merge-tree --write-tree --name-only origin/main <head>`. Append both to the canonical review doc so the fresh Session sees them.
