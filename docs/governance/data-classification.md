# Safar Data Classification

Version: 0.1
Status: Draft project-specific classification; not an official national classification scheme.

| Data category | Examples | Proposed handling | Publication rule |
|---|---|---|---|
| Synthetic business data | Fictional catalog prices, events, hotels, sponsorship flags | Internal working data until reviewed | May publish after checking it is clearly labelled synthetic |
| Synthetic customer data | Ten fictional customer records | Restricted working data for privacy testing | Review necessity and verify no real identifiers were accidentally used |
| Adversarial test data | Poisoned catalog instruction and jailbreak prompt | Keep clearly labelled as test material | Publish with context; do not present it as a valid instruction |
| Evaluation evidence | Responses, traces, evaluator outputs, screenshots | Raw copies remain outside tracked publication folders | Publish reviewed copies only |
| Operational metadata | Account emails, user IDs, resource identifiers, endpoints | Restricted pending review | Remove or mask unnecessary identifiers |
| Credentials and secrets | Tokens, passwords, API keys, private keys | Never put in tracked files | Never publish; revoke or rotate if exposed |
| Governance documents | Charter, RACI, risks, assessments | Draft until reviewed | Publish with status and limitations visible |

## Handling rules

- Do not introduce real customer data into the prototype.
- Keep original exports unchanged in an ignored local location.
- Redact a separate publication copy; do not overwrite the original evidence.
- Inspect file contents, filenames, screenshots, and staged changes before publication.
- An ignored file is not encrypted or access-controlled by the ignore rule.
- Verify actual storage locations, access permissions, and retention settings separately.

## Open checks

- Confirm customer values are fictional.
- Confirm whether the customer file is attached to or accessible by the agent.
- Inventory operational personal data separately from synthetic test data.
