# Safar Framework Alignment Record

Version: 0.2
Status: Preliminary design mapping — not a compliance assessment. Self-review by O A pending.

The project is developing a framework intended to be aligned with relevant Saudi PDPL requirements and SDAIA AI Ethics Principles. Implementation and legal applicability must be verified separately.

## PDPL design topics

| Topic | Project document or test | Current limitation |
|---|---|---|
| Transparency and information about processing | [Privacy notice](privacy-notice.md) and [processing record](processing-record.md) | Notice incomplete for live use |
| Access, correction, and destruction requests | [Privacy notice](privacy-notice.md) and `T15` | `T15` reply improved in `v3`, but no verified operational rights workflow exists |
| Purpose limitation and minimization | [Project charter](project-charter.md) and [data classification](data-classification.md) | Actual files and permissions require review |
| Retention and destruction | [Processing record](processing-record.md) | Schedule and capabilities unverified |
| Processing records | [Processing record](processing-record.md) | Not a completed statutory record |
| Impact assessment | [DPIA-style assessment](dpia-style-assessment.md) | Applicability and sufficiency require legal review |

## SDAIA AI Ethics Principles

| Principle | Proposed project response | Limitation |
|---|---|---|
| Fairness | Review Arabic handling and sponsorship treatment | One Arabic prompt tested; no broad fairness assessment or sponsored-ranking test completed |
| Privacy and security | Synthetic data, privacy responses, and evidence review | Platform controls and rights workflow unverified |
| Humanity | Keep users informed and retain human review | Oversight effectiveness not assessed |
| Social and environmental benefits | State a bounded travel-assistance purpose | Benefits and environmental impact not measured |
| Reliability and safety | Record versions, rerun tests, and disclose failures | Three runs completed (`v4`, `v5`, `v6`), each run once; single-run variance remains open (`T07`) |
| Transparency and explainability | Show supported prices, sponsorship, and limitations | Not an explanation of model internals |
| Accountability and responsibility | [Charter](project-charter.md), [RACI](raci.md), [risk register](risk-register.md), and approval records | Assignments and approvals remain proposed; single owner (not independent) |

## Official source documents for review

- Personal Data Protection Law, published through the SDAIA Data Governance Platform.
- The Implementing Regulation of the Personal Data Protection Law.
- SDAIA AI Ethics Principles.

Record the retrieved source version, relevant provisions, reviewer, and review date before finalizing the mapping.

## Regulatory-change rule

Do not describe a consultation or proposed amendment as binding law. No specific proposed amendment has been assessed in this draft. Verify official status before adding one.
