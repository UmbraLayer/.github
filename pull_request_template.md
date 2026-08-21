- [ ] Perform a final, evidence-based audit of this PR before merge and deployment.

Use `merge-safety-review` to inspect the complete diff against the target branch, then run `post-update-checklist` as the final gate. Verify repository instructions, correctness, edge cases, failure behavior, security, performance and hot-path impact, races, bounded memory and queues, external API limits, shared contracts, tests, documentation, and required vault updates.

Run all relevant checks against the final commit and report the exact commands and results. Do not assume the PR is safe or overlook findings to reach a positive verdict.

Return two explicit verdicts:

1. Merge: `SAFE TO MERGE` or `BLOCKED`
2. Deployment: `READY TO DEPLOY` or `NOT READY`

List every remaining issue with severity and `file:line` evidence. Only declare the PR safe when no blockers or unresolved issues remain and all required checks pass. Include any rollout, rollback, monitoring, or human-approval conditions.

Do not merge or deploy anything; this request authorizes review only.
