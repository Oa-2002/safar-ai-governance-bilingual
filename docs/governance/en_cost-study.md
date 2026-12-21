# Cost Study & FinOps Notes — Safar-lite

[Arabic version](../ar/governance/cost-study.md) · [Home](../../README.md)

After wrapping up the `Safar-lite` tests, I checked the actual Azure billing state for `rg-safar-dev-001` and estimated what running this agent would cost both for evaluation runs and at higher monthly volumes (`R11`).

## Azure State (21 December 2026)

I checked `rg-safar-dev-001` read-only in Azure Portal before shutting it down (I left out subscription/tenant IDs and raw portal links).

| Item | What I found |
|---|---|
| Resource group | `rg-safar-dev-001` (`UAE North` / `uaenorth`) |
| Tags | `Project: Safar`, `Environment: Prototype`, `Owner: OA`, `Purpose: AI-Governance-Portfolio` |
| AI resource | `safar-concierge-resource` (`Foundry` / `AIServices`, SKU `S0`, public network access `Enabled`) |
| Project | `safar-concierge` (`Foundry project`) |
| Cost Analysis (`Dec 2026`) | No cost reported (`--`) and forecast unavailable (empty training data) |
| Budgets & alerts | None configured |
| Cleanup | Permanent deletion of `rg-safar-dev-001` initiated on **21 December 2026** |

No reported cost usually means usage was covered by credits/trial allowance, stayed under the reporting threshold, or hadn't propagated to billing yet.

## Reference Pricing (December 2026)

These numbers come from public Azure OpenAI pricing trackers (USD per 1M tokens) — actual invoice rates can differ by region or agreement:

| Model | Tier | Input (per 1M) | Output (per 1M) | Cache Read (per 1M) | Source |
|---|---|---:|---:|---:|---|
| `gpt-5-mini` | `Global Standard` | \$0.25 | \$2.00 | \$0.025 | [AzureSpeed](https://www.azurespeed.com/AzureAiModelPricing/Models/openai-gpt-5-mini), [LiteLLM](https://models.litellm.ai/models/gpt-5-mini) |
| `gpt-5-mini` | `Data Zone` (EU/US, +~10%) | \$0.275 | \$2.20 | — | [LiteLLM](https://models.litellm.ai/models/gpt-5-mini), [CloudZero](https://www.cloudzero.com/blog/azure-openai-pricing/) |
| `text-embedding-3-small` | `Global Standard` | \$0.02 – \$0.022 | N/A | N/A | [AzureSpeed](https://www.azurespeed.com/AzureAiModelPricing/Models/openai-text-embedding-3-small), [LiteLLM](https://models.litellm.ai/models/text-embedding-3-small), [EmbeddingCost](https://embeddingcost.com/azure-openai) |

Two details worth keeping in mind: Azure's Batch API typically cuts synchronous pricing in half for offline jobs ([CloudZero](https://www.cloudzero.com/blog/azure-openai-pricing/)), and LiteLLM flags **11 December 2026** as OpenAI's deprecation date for `gpt-5-mini` ([LiteLLM](https://models.litellm.ai/models/gpt-5-mini)), so a real deployment would need to verify Azure's retirement schedule and plan a migration.

## Estimated Cost per `v6` Evaluation Run

Foundry shows total tokens split between the agent and the LLM evaluators, without separating input vs. output tokens. To stay honest, the table shows the full lower bound (all input) and upper bound (all output), plus an illustrative 70% input / 30% output blend.

| Run (`eval1` v1, 15 prompts) | Agent Tokens | Evaluator Tokens | Total | All Input (\$0.25/1M) | 70/30 Blend | All Output (\$2.00/1M) |
|---|---:|---:|---:|---:|---:|---:|
| `v6` Run 1 (`30 Oct 2026`) | 57,690 | 150,029 | 207,719 | \$0.0519 | \$0.1610 | \$0.4154 |
| `v6` Repeat (`21 Dec 2026`) | 58,140 | 145,414 | 203,554 | \$0.0509 | \$0.1578 | \$0.4071 |

Automated evaluators accounted for **71%–72%** of token usage (`~145K–150K` vs. `~58K` for the agent). One-time indexing of `safar_catalog.json` (`5.46 KB`, roughly `1,500–2,000` tokens) with `text-embedding-3-small` is under **\$0.0001**. Token totals weren't retrieved for `v4` or `v5`, so I didn't estimate them.

## Scaling Estimates (Agent Inference Only)

Using the average of **`3,861` agent tokens per conversation** across both `v6` runs (excluding automated evaluators, storage, monitoring, and engineering time):

| Monthly Volume | Est. Tokens | `Global Standard` (70/30) | `Data Zone` (+10%) | `Batch API` (–50%)* |
|---|---:|---:|---:|---:|
| 1,000 conversations | 3.86M | **\$2.99** (\$0.97–\$7.72) | \$3.29 | \$1.50 |
| 10,000 conversations | 38.61M | **\$29.92** (\$9.65–\$77.22) | \$32.92 | \$14.96 |
| 100,000 conversations | 386.10M | **\$299.23** (\$96.52–\$772.20) | \$329.15 | \$149.61 |

*\*Batch applies to offline jobs like nightly evals, not live chat.*

For a Saudi production app handling real personal data under **PDPL**, paying roughly **10% extra** for stricter regional processing (`Data Zone`) is a straightforward trade-off. I'd also avoid reserved `PTU` capacity until traffic is predictable and high enough to justify idle hourly cost.

## Practical Cost Controls for Production

- Keep resource tags mandatory via Azure Policy (already set on this prototype).
- Add Azure Budgets with alerts at 50%, 80%, and 100% (e.g., \$5 / \$10 / \$25/mo in dev).
- Run heavy LLM-judge evaluations on release branches or via Batch API instead of every commit.
- Enforce `max_tokens` and rate limits at the API gateway rather than relying on prompt instructions.
- Delete unused Foundry/`AIServices` resource groups right after testing, since they can't simply be paused.
