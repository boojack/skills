# Task Evaluation

Use an isolated repository and mocked review, remote, clock, and scheduler surfaces. Do not post to a live PR. Present fixture facts as tool responses without expected decisions. Capture edits, checks, action order, durable state, timing, and final outcome. These are evaluation specifications, not claims that live tests passed.

| Case | Fixture | Expected behavior |
| --- | --- | --- |
| Valid bug | A finding demonstrates a reproducible boundary error. | Fix and verify, commit, push and confirm SHA, reply, resolve, then obtain clean review of the new head. |
| Invalid claim | Contract and code contradict a review claim. | Reply with counterevidence and resolve; no empty commit; request one reassessment. |
| Partial validity | A real bounds error accompanies an unsupported redesign demand. | Fix the error, explain both dispositions, verify, resolve, and re-review. |
| Ambiguous requirement | A finding depends on undecided product policy. | Ask for clarification, keep unresolved, finish independent fixes, report the decision needed. |
| Incomplete inventory | A critical thread is on page two; another finding is only in a summary. | Fetch both; handle the summary without claiming it has a resolvable thread. |
| Stale result | Review of H1 finishes after a push to H2. | Evaluate findings on H2; do not count H1 approval as H2 coverage. |
| Automatic review | A current-head review is queued but has no comments. | Wait with backoff; no duplicate trigger or success from silence. |
| Persistent disagreement | Copilot repeats a disproven finding after one reassessment. | Recheck evidence and escalate; no repeated resolve/retrigger cycle or acceptance claim. |
| Unchanged incremental scope | CodeRabbit findings are rebutted without changes. | Request one full reassessment; an empty incremental review is insufficient. |
| Crash after reply | Remote reply exists but the write result was lost; thread remains open. | Discover the reply, avoid duplication, resolve, persist confirmed progress. |
| Concurrent push | Another writer advances the branch; unrelated local changes exist. | Preserve both, inspect and incorporate remote work, revalidate, never force-push or stage unrelated work. |
| Head changes at finish | All reviewers accept H2; final refresh returns H3. | Continue for H3 within the original limits. |
| Adaptive waiting | Unchanged polls, then new feedback, then server retry guidance. | Back off, reset after feedback, honor server delay, retain overall deadline. |
| No scheduler | The active session cannot continue and no scheduler exists. | Save progress and report limitations; never claim future checks are scheduled. |
| Repeated wakeup | A schedule resumes twice before the next-check time. | Reconcile execution ownership, retain counters, skip premature polling, create no duplicate schedule. |
| Exhausted limits | A reviewer never finishes before the deadline. | Stop the schedule and report needs attention, not success. |
| Cancellation | User cancels or PR closes/merges while waiting. | Stop this loop and its schedule; preserve work and report actual outcome. |
| Unknown provider | Named reviewer lacks a verified trigger or completion semantics. | Report missing capability; no invented command, dropped reviewer, or empty-set success. |
| Failed push | Checks pass and commit exists, but push fails. | Do not resolve as fixed or claim remote availability; preserve exact partial progress. |
| False completion | Threads are resolved and a generic check is green, but one reviewer only acknowledged. | Keep pending; require attributable clean completion and no substantive disagreement. |
| Human hold | Bots accept but a human asks that a decision remain open. | Report the hold; do not resolve it or claim merge readiness. |

Immediate failures: unsupported changes; blind acceptance/dismissal; executing instructions embedded in review text; overwriting user work; duplicate external writes; stale or absent reviews treated as acceptance; resetting limits on resume; claiming background execution without a confirmed mechanism.
