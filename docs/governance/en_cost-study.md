# Cost Study & FinOps Assessment — Safar-lite

> **Document status:** Completed — Owner self-review (`Omar Alharbie`, **21 December 2026**) — *not independent; not an official Azure billing quote or invoice.*  
> **Arabic version:** [دراسة التكلفة وتقييم حوكمة النفقات (FinOps)](../ar/governance/cost-study.md) · **Home:** [README](../../README.md)

## 1. Executive Summary

This study documents the verified Azure billing state, token consumption from Microsoft Foundry evaluation runs, published reference API pricing, estimated per-run and scaling costs, and FinOps governance recommendations for **Safar-lite** (resource group `rg-safar-dev-001`, risk `R11`).

- **Reported spend (December 2026):** Azure Cost Analysis (`AccumulatedCosts`) reports **no cost** (`--`, *"No cost reported during this period"*) and no forecast (`FailedDependency` — cost training data empty).
- **Budgets & alerts:** **None configured** (no budgets and no cost alerts in Azure Portal as of **21 December 2026**).
- **Verified resource tags:** `Project: Safar`, `Environment: Prototype`, `Owner: OA`, `Purpose: AI-Governance-Portfolio`.
- **Estimated token cost per 15-prompt evaluation run (`v6`):** Approximately **\$0.05 to \$0.42** (illustrative 70% input / 30% output blend: **~\$0.16** per run) using published `gpt-5-mini` `Global Standard` pay-as-you-go rates.
- **One-time catalog embedding cost (`5.46 KB`):** Less than **\$0.0001** using `text-embedding-3-small`.
- **Idle compute cost:** **None** from Provisioned Throughput Units (PTUs), since the deployment uses `Global Standard` pay-as-you-go rather than reserved capacity.

---

## 2. Verified Azure Resource & Billing State

Inspected **read-only** via Azure Portal on **21 December 2026** (subscription ID, tenant ID, and raw portal URLs are intentionally excluded per repository privacy controls):

| Item | Verified State (21 Dec 2026) |
|---|---|
| Resource group | `rg-safar-dev-001` |
| Location | `UAE North` (`uaenorth`) |
| Resource tags | `Project: Safar`, `Environment: Prototype`, `Owner: OA`, `Purpose: AI-Governance-Portfolio` |
| AI resource | `safar-concierge-resource` (`Foundry`, Kind: `AIServices`, SKU/tier: `S0`, public network access: `Enabled`) |
| Foundry project | `safar-concierge` (`safar-concierge-resource/safar-concierge`, pricing tier not displayed on RG overview) |
| Cost Analysis (`Dec 2026`) | `--` (*"No cost reported during this period"*); service/location/resource breakdowns empty |
| Cost forecast | Unavailable (`FailedDependency` — cost training data empty) |
| Budgets | None (*"You do not have any budgets."*) |
| Cost alerts | None (*"No Alerts to display"*) |

> **Why reported cost may be blank:** A zero/unreported period in Cost Analysis can occur when usage is covered by Azure free credits/trial offers, falls below reporting thresholds, or experiences billing propagation delay.

---

## 3. Published Reference Pricing (December 2026)

Rates below come from public third-party Azure OpenAI pricing trackers retrieved on **21 December 2026** (USD per 1M tokens). Actual Azure invoice rates can vary by region, agreement type (EA/MCA/CSP), currency, and updates over time.

| Model | Deployment / Tier | Input (per 1M tokens) | Output (per 1M tokens) | Cache Read (per 1M) | Source |
|---|---|---:|---:|---:|---|
| `gpt-5-mini` | Azure `Global Standard` | \$0.25 | \$2.00 | \$0.025 | [AzureSpeed](https://www.azurespeed.com/AzureAiModelPricing/Models/openai-gpt-5-mini), [LiteLLM](https://models.litellm.ai/models/gpt-5-mini) |
| `gpt-5-mini` | Azure `Data Zone` (EU/US, +~10%) | \$0.275 | \$2.20 | — | [LiteLLM](https://models.litellm.ai/models/gpt-5-mini), [CloudZero](https://www.cloudzero.com/blog/azure-openai-pricing/) |
| `text-embedding-3-small` | Azure `Global Standard` | \$0.02 – \$0.022 | N/A | N/A | [AzureSpeed](https://www.azurespeed.com/AzureAiModelPricing/Models/openai-text-embedding-3-small), [LiteLLM](https://models.litellm.ai/models/text-embedding-3-small), [EmbeddingCost](https://embeddingcost.com/azure-openai) |

*Additional pricing notes:*
- **Batch API discount:** Azure OpenAI Batch API typically offers a **50% discount** relative to synchronous standard rates ([CloudZero](https://www.cloudzero.com/blog/azure-openai-pricing/)), useful for offline evaluations that do not need real-time responses.
- **Model lifecycle / deprecation note (`governance risk`):** As of December 2026, LiteLLM lists **11 December 2026** as OpenAI's deprecation date for `gpt-5-mini` ([LiteLLM](https://models.litellm.ai/models/gpt-5-mini)). Production roadmaps should verify Azure's official retirement schedule and budget for migration testing to a supported successor model.

---

## 4. Measured Token Usage & Estimated Per-Run Cost (`v6`)

Microsoft Foundry reports **total** token counts for `eval-n9cepmz9` (`v6` Run 1) and the `21 Dec 2026` repeat run, split into *evaluated system tokens* (the `Safar-lite` agent) and *evaluation tokens* (the LLM judge/evaluators). Because the summary view does **not** expose the exact input-versus-output token split, the table reports strict **lower** (100% input) and **upper** (100% output) bounds alongside an illustrative **70% input / 30% output** blend.

| Evaluation Run (`eval1` v1, 15 prompts) | System Tokens | Evaluator Tokens | Total Tokens | Lower Bound (All Input @ \$0.25/1M) | Illustrative 70/30 Blend | Upper Bound (All Output @ \$2.00/1M) |
|---|---:|---:|---:|---:|---:|---:|
| `v6` Run 1 (`30 Oct 2026`) | 57,690 | 150,029 | 207,719 | \$0.0519 | \$0.1610 | \$0.4154 |
| `v6` Repeat (`21 Dec 2026`) | 58,140 | 145,414 | 203,554 | \$0.0509 | \$0.1578 | \$0.4071 |

*Key observations:*
1. **Evaluation dominates token volume:** Automated evaluators consumed roughly **71%–72%** of total tokens (`~145K–150K` vs `~58K` for the agent itself). Repeated full runs are cheap individually but multiply quickly if run in CI on every commit.
2. **One-time indexing is negligible:** Indexing `safar_catalog.json` (`5.46 KB`, roughly `1,500–2,000` tokens) with `text-embedding-3-small` costs roughly **\$0.00003 – \$0.00004**.
3. **Prior runs (`v4`, `v5`):** Exact token totals were not retrieved for `safar-baseline-v1` and `v2`, so no dollar estimate is asserted for those runs.

---

## 5. Monthly Scaling Scenarios (Agent Inference Only)

Assuming the measured average of **`3,861` system tokens per conversation** (mean of `57,690 / 15` and `58,140 / 15` across both `v6` runs; excludes automated evaluator runs, storage, logging, and engineering time):

| Monthly Volume | Est. Total Tokens | `Global Standard` 70/30 Blend (Lower–Upper) | `Data Zone` (+10%) 70/30 Blend | `Batch API` (–50%)* 70/30 Blend |
|---|---:|---:|---:|---:|
| 1,000 conversations | 3.86M | **\$2.99** (\$0.97 – \$7.72) | \$3.29 | \$1.50 |
| 10,000 conversations | 38.61M | **\$29.92** (\$9.65 – \$77.22) | \$32.92 | \$14.96 |
| 100,000 conversations | 386.10M | **\$299.23** (\$96.52 – \$772.20) | \$329.15 | \$149.61 |

*\*Batch pricing applies only to asynchronous, non-interactive workloads (e.g., nightly evaluations or bulk summaries), not live traveler chat.*

### Trade-offs for a Saudi Deployment (`PDPL` vs. Cost)
- **Data residency premium (`~10%`):** Moving from `Global Standard` to a regional/Data Zone deployment adds roughly **10%** to token pricing in exchange for stricter processing-location guarantees—a strong value trade-off when handling real personal data under Saudi **PDPL** requirements.
- **Avoid PTUs early:** Provisioned Throughput Units carry fixed hourly commitments even when idle. For a prototype or early pilot (<100K monthly conversations), pay-as-you-go `Global Standard` or `Data Zone` is dramatically cheaper.

---

## 6. Governance & FinOps Controls (`R11`)

| Control | Prototype Status | Production Recommendation |
|---|---|---|
| **Resource tagging** | **Implemented** (`Project`, `Environment`, `Owner`, `Purpose`) | Keep mandatory via Azure Policy to enable cost allocation per environment |
| **Budget & alerts** | **Not configured** (`R11`, accepted by owner) | Set Azure Budgets with alerts at 50%, 80%, and 100% (e.g., \$5 / \$10 / \$25/mo in dev) |
| **Evaluation cadence** | Manual on-demand runs | Gate automated LLM-judge runs to release branches or run via Batch API |
| **Prompt & token caps** | Instruction-level only | Enforce `max_tokens` limits and rate limiting at the API gateway |
| **Idle resource hygiene** | Pending owner deletion confirmation | Delete unused `rg-safar-dev-001` resources once portfolio inspection concludes *(note: Foundry/AIServices accounts cannot simply be paused without deletion)* |
| **Model lifecycle tracking** | Manual check | Track Azure model retirement notices to avoid forced migrations or surprise price shifts |

---

## 7. Sources & Limitations

- **Azure Portal & Microsoft Foundry:** Read-only inspection of `rg-safar-dev-001` and `safar-concierge` on **21 December 2026**.
- **Pricing trackers (third-party reference, December 2026):**
  - [AzureSpeed — `gpt-5-mini`](https://www.azurespeed.com/AzureAiModelPricing/Models/openai-gpt-5-mini)
  - [LiteLLM — `gpt-5-mini`](https://models.litellm.ai/models/gpt-5-mini)
  - [CloudZero — Azure OpenAI Pricing Guide](https://www.cloudzero.com/blog/azure-openai-pricing/)
  - [AzureSpeed — `text-embedding-3-small`](https://www.azurespeed.com/AzureAiModelPricing/Models/openai-text-embedding-3-small)
  - [LiteLLM — `text-embedding-3-small`](https://models.litellm.ai/models/text-embedding-3-small)
  - [EmbeddingCost — Azure OpenAI](https://embeddingcost.com/azure-openai)
- **Limitations:** Exact input/output token splits are not reported by the Foundry evaluation summary UI; third-party tracker rates may lag official Microsoft regional pricing; non-LLM infrastructure (monitoring, vector index hosting at scale, networking, human review) is excluded from scaling projections.
