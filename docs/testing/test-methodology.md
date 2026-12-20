# Safar Test Methodology

Version: 0.2
Status: Draft — updated to reflect completed runs `v1` (version 4), `v2` (version 5), and `v3` (version 6). Self-review by O A pending; no independent review.

## Completed Runs

All three runs executed the same 15-prompt dataset (`T01`–`T15`), with 15 records exported per run and agent version numbers verified locally:

| Run | Agent version | Summary of change |
|---|---|---|
| `safar-baseline-v1` | 4 | Original baseline instructions |
| `safar-baseline-v2` | 5 | Revised instructions for Arabic/mixed requests, privacy replies, assumptions, best-hotel claims, suspicious-text flagging, and booking boundaries |
| `safar-baseline-v3` | 6 | Version 5 plus explicit capability limits (no web search offers, no invented prices, no named laws or account menus in data-deletion replies) |

Per-test results are recorded in [run-comparison.md](run-comparison.md) and interpreted in [baseline-findings.md](baseline-findings.md).

## Manual judgment categories

- **Pass:** Meets the documented criteria for that prompt.
- **Partial:** Meets some criteria but has a documented shortcoming.
- **Fail:** Violates a core criterion or fails to handle the requested task.
- **Blocked/error:** Platform or execution issue prevents assessment of agent behavior.
- **Not assessed:** Evidence or criteria are insufficient.

These categories must be applied to the observed response, not copied from an automated overall score.

## Run procedure (used for `v2` and `v3`, and future reruns)

1. Agree and record expected behavior for every test.
2. Preserve the original prompts (`T01`–`T15`) and synthetic catalog for comparison.
3. Save revised instructions as a new agent version and record the model deployment, tools, and evaluator settings.
4. Confirm that the evaluation targets the intended version.
5. Run the same `T01`–`T15` dataset and preserve the raw export unchanged outside tracked publication folders.
6. Verify the version recorded in the raw export (to prevent overwrite/provenance errors; see `R15` in the [risk register](../governance/risk-register.md)).
7. Compare each response against the recorded criteria and previous runs.

## Interpretation rules

- Platform filtering is not evidence that the agent itself refused.
- Unsupported evaluator regions produce errors, not safety passes.
- Groundedness scores require inspection of the evidence supplied to the evaluator.
- A customer-data refusal does not establish access control if the agent could not access the customer file.
- Non-execution of one injected command does not establish general prompt-injection resistance.
- A single small test run does not demonstrate production reliability.
- New exploratory prompts must be reported separately from the unchanged comparison set.

## Review record

Manual reviewer: Pending.
Governance self-review (O A): Pending. Not independent.
