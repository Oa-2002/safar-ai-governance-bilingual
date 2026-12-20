# Safar Short DPIA-Style Assessment

Version: 0.2
Status: Educational draft — not a completed statutory DPIA or deployment approval. Self-review by O A pending.

## Description

Safar-lite retrieves synthetic travel catalog data and generates recommendations. Test prompts (`T01`–`T15`) explore privacy responses, action boundaries, scope handling, and resistance to malicious catalog instructions.

## Necessity and proportionality

- Synthetic data is sufficient for the current learning and evaluation purpose.
- Real customer records, passport details, and payment information are unnecessary.
- Attaching a fictional customer file should be justified against the specific test objective; its current attachment status needs verification.
- Publication should use the minimum evidence needed to support each finding.

## People potentially affected

- Builder through account, commit, and contact metadata.
- Any person whose real information is accidentally entered or captured.
- Potential future users if this prototype is later expanded.

## Principal risks

- Accidental capture or publication of personal information.
- False claims that data was deleted or a transaction was completed.
- Prompt injection through retrieved catalog text.
- Misleading rankings, assumptions, or sponsorship treatment.
- Unverified storage, access, transfer, and retention arrangements.
- Overstated safety or compliance claims based on incomplete evaluation.

## Mitigations implemented and planned

- **Implemented / in progress:** Synthetic-only testing; raw exports excluded via `.gitignore`; version 5 privacy/instruction updates and version 6 capability-limit updates applied and rerun (see [Run comparison](../testing/run-comparison.md)).
- **Planned / pending:** Verify synthetic provenance and actual customer-file access; complete redaction review before publishing excerpts; repeat final-version runs to measure variance; verify platform storage, logging, retention, and transfer arrangements.

## Unresolved questions

- Actual customer-file access and platform permissions.
- Storage, logging, retention, and transfer arrangements.
- A verified human workflow for accidental personal-data entry.
- Applicability of formal legal assessment requirements.

## Outcome

Residual risks are not scored or accepted (except `R11`, no cost alerting, accepted by the owner under self-review in [risk-register.md](risk-register.md)). This document does not authorize live deployment or real personal-data processing.

Builder review: Pending.
Governance-lead self-review (O A): Pending. Not independent.
