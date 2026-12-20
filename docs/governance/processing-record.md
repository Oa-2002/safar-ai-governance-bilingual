# Safar Processing Inventory and ROPA-Style Draft

Version: 0.2
Status: Prototype inventory — updated with verified Microsoft Foundry settings on 21 December 2026. Not a completed statutory compliance record.

| Field | Current record |
|---|---|
| Activity | Develop and evaluate a Saudi travel and events AI concierge |
| Purpose | Test agent behavior and develop governance documentation |
| Project roles | O A is builder and governance lead; legal controller and processor roles are not determined |
| Core data | Synthetic catalog (`safar_catalog.json`, `5.46 KB`), test prompts, agent responses. The fictional customer file exists locally and is **not** attached to the agent |
| Potential real personal data | Account details, commit metadata, and operational logs |
| Sources | Project-created synthetic files and prompts; platform-generated outputs |
| Operations | Uploading, retrieval, inference, evaluation, local export, review, redaction, and selected publication |
| Systems | Microsoft Foundry, local working files, and GitHub repository |
| Customer-file access | **Verified (21 Dec 2026):** Only `safar_catalog.json` is indexed in `File search`; no customer file is attached or accessible to the agent |
| Access permissions | Owner has full access in Foundry; broader Azure, GitHub, and local permissions still require review |
| Region and storage location | **Verified (21 Dec 2026):** Resource region is `uaenorth` (`S0` tier, public network access `Enabled`). Model `gpt-5-mini` uses a **`Global Standard`** deployment, meaning processing is not restricted to `uaenorth` |
| Transfers and service-provider terms | Not yet assessed; **`Global Standard` deployment implies potential cross-border processing** — do not infer Saudi or `uaenorth` data residency |
| Legal basis | Not determined for any real personal-data processing; do not invent consent or another basis |
| Retention and destruction | Schedule and technical capabilities not yet verified |
| Data-rights handling | No verified request-handling workflow or automated deletion capability |
| Safeguards | Instructions, `File search`-only tool restriction (verified 21 Dec 2026), review practices, and ignore rules; each has documented limitations |

## Before any real deployment

- Determine applicable legal roles, purposes, and lawful basis.
- Replace or assess `Global Standard` routing against data-residency requirements.
- Verify privacy information, recipients, storage, transfers, access, retention, and rights procedures.
- Assess whether an impact assessment and other legal requirements apply.
- Obtain qualified review rather than treating this draft as legal approval.
