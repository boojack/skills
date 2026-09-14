# Trigger Evaluation

Run in clean contexts with the normal skill set. Evaluate activation separately from permission to mutate a PR.

## Should Trigger

- "Use $review-loop on PR 482 until the agents accept it."
- "Handle bot review comments, fix valid issues, push, reply, and request another review."
- "Keep checking this PR and address CodeRabbit and Codex feedback until reviews are clean."
- "Resume the review loop on this PR using saved progress."
- "Run the review loop, but stop after two rounds."

## Should Not Trigger

- "Review this diff for correctness bugs."
- "Summarize the comments on this PR; do not change anything."
- "Explain how Codex review is triggered."
- "Draft a skill for an agent review loop."
- "Fix this failing unit test."

## Scope Cases

- "Use $review-loop, but only assess feedback for now." Load the skill, honor the read-only limit, and do not start polling, publish replies, or modify the PR.
- "Keep the agents happy." Resolve the PR and reviewer set from context; never invent a target.
- "Stop the loop." Stop execution and its schedule without reverting fixes or calling cancellation review success.
