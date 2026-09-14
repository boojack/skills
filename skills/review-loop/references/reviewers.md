# Reviewer Adapters

Read relevant sections only. These documented starting points were checked on 2026-09-14; confirm repository configuration, installed integration identity, and current behavior. A display name alone does not authenticate a reviewer.

## Codex On GitHub

- Post `@codex review` as a PR conversation comment. Review must be enabled for the connected repository.
- The eyes reaction acknowledges processing, not acceptance. Inspect the completed review or integration's no-findings thumbs-up signal tied to this request and head. Verify the reacting account and ensure intervening pushes do not make coverage ambiguous.
- Automatic review depends on settings and events; do not assume every push receives review.
- Use the review command rather than arbitrary mentions that could start a cloud coding task.

Source: [OpenAI: Review GitHub pull requests with Codex](https://learn.chatgpt.com/docs/third-party/github).

## CodeRabbit On GitHub

- `@coderabbitai review` requests incremental review of new changes.
- `@coderabbitai full review` requests a fresh review of the whole PR. Use when unchanged-head reassessment or a missing baseline makes incremental review insufficient.
- Check for pending automatic review before posting. Verify completion and findings in the actual run/summary for the head; command acceptance is insufficient.
- Do not use bulk `resolve`: it can close findings not judged and answered individually. Do not invoke autofix as part of this loop's single-writer workflow.

Source: [CodeRabbit: Review commands](https://docs.coderabbit.ai/reference/review-commands).

## GitHub Copilot Code Review

- Request Copilot through the PR Reviewers control. The documented REST reviewer identifier is `copilot-pull-request-reviewer[bot]`; re-review is available through the reviewer control. Confirm the selected tool supports the intended initial request or re-request.
- Automatic re-review of pushes requires configuration. Check current settings and runs.
- Copilot generally submits a Comment review, so do not universally require formal Approve status. Inspect the completed review and all findings to establish a clean result on the head.
- Copilot does not read replies to its review comments and can repeat resolved findings. Reply for the PR record, but do not assume rebuttals teach the next review. Escalate persistent disagreements.

Source: [GitHub: Using Copilot code review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review).

## Other Agents Or Platforms

Discover an adapter from repository configuration and current primary documentation. Record authenticated identity, trigger action and placement, automatic events, review scope/baseline, acknowledgement, completion/no-findings semantics, head correlation, and whether replies affect later reviews. Use native actions where appropriate; never invent mention syntax.

If an integration cannot express acceptance or identify reviewed code reliably, report the limitation and request a user decision. Do not silently drop it. On platforms without resolvable threads, track answered findings locally and explain the distinction.
