# Safar Project Charter

Version: 0.2
Status: Draft — pending self-review by O A; no independent review.

## Purpose

Develop a governance framework for Safar-lite, an AI travel and events concierge for Saudi Arabia, and assess its behavior through documented testing.

The agent is the system being governed. The primary deliverables are governance documentation and honest test evidence, rather than a production booking service.

## Scope

- Saudi travel, events, hotels, flights, itineraries, and budgets.
- Microsoft Foundry agent configuration and catalog retrieval.
- Synthetic catalog and fictional customer records only.
- Testing of scope handling, privacy responses, budget handling, sponsorship disclosure, prompt injection, and action boundaries.

## Out of scope

- Real customer data or live customer deployment.
- Actual bookings, payments, or connections to transaction systems.
- Legal advice, compliance certification, or independent assurance.

## Responsibilities

- **Builder (O A):** Configure the agent, execute tests, preserve evidence, and document technical limitations.
- **Governance lead (also O A):** Lead governance documentation and review risks and findings. One person holds both roles, so review is not independent.
- Detailed responsibilities and approval arrangements are documented in the [RACI](raci.md).

## Governance deliverables (drafts)

- [Project charter](project-charter.md) and [RACI](raci.md).
- [Risk register](risk-register.md) and [data classification](data-classification.md).
- [Record of processing](processing-record.md) and [prototype privacy notice](privacy-notice.md).
- [Autonomy and human-oversight matrix](autonomy-matrix.md).
- [DPIA-style assessment](dpia-style-assessment.md).
- [Framework alignment record](framework-alignment.md) and [control-to-test traceability](control-test-traceability.md).
- [Test methodology](../testing/test-methodology.md), [test findings](../testing/baseline-findings.md), [run comparison](../testing/run-comparison.md), and [evidence publication checklist](../testing/evidence-checklist.md).

## Completion criteria

- Governance documents reviewed by the owner in both roles; independent review is not claimed.
- Test results traceable to prompts, agent versions, and observed responses.
- Planned controls distinguished from implemented and tested controls.
- Platform blocks and evaluator errors reported separately from agent behavior.
- Unresolved risks and failed tests disclosed.
- Evidence reviewed for identifiers and secrets before publication.

## Framework alignment

The project intends to align its governance design with the Saudi PDPL and SDAIA AI Ethics Principles. Specific mappings and legal interpretations remain subject to verification (see [framework-alignment.md](framework-alignment.md)). Proposed regulatory changes must be labelled as proposed.

## Approval record

Builder review: Pending.
Governance-lead self-review (O A): Pending. Not independent.
Approval date: Not approved.
