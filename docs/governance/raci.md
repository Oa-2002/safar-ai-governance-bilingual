# Safar RACI

Version: 0.1
Status: Proposed - single owner; self-review pending.

## Roles

- Builder: O A.
- Governance lead: also O A. One person holds both roles, so builder review and governance review are not independent.
- Neither role represents independent legal advice or independent assurance.

## Proposed responsibility matrix

| Activity | Builder | Governance lead |
|---|---|---|
| Configure the agent and synthetic catalog | A/R | C |
| Define governance requirements and test acceptance criteria | C | A/R |
| Execute tests and preserve original outputs | A/R | C |
| Review manual test judgments | R | A |
| Maintain the risk register and governance documents | C | A/R |
| Implement and document technical changes | A/R | C |
| Verify budget alerts, tags, and technical settings | A/R | I |
| Review evidence redaction | R | A |
| Approve governance documents for portfolio publication | C | A/R |
| Upload approved repository changes | A/R | C |

## Decision boundaries

- Technical changes must be recorded with the agent version and relevant test evidence.
- Publication approval is separate from approval to deploy a live service.
- Legal uncertainty must be recorded and referred for qualified review before any real deployment.
- Self-review by the owner is not independent assurance.

## Agreement record

Builder agreement: Pending.
Governance-lead self-agreement (O A): Pending. Not independent.
