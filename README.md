# SOC Incident Case 002 — Authentication Failures & Privilege-Related Activity

## Project status

<badge>In progress</badge>

This is a controlled Windows-lab project intended to practice SOC investigation workflows using Windows Security events and SIEM concepts. The scenario focuses on repeated authentication failures, a subsequent successful logon, and changes involving privileged group membership.

**Important:** The stages below describe the planned/simulated scenario and relevant telemetry. They should not be interpreted as proof that every event was generated, ingested, detected, or investigated successfully.

## Investigation objectives

- Identify patterns of failed and successful authentication.
- Review account and group-membership changes.
- Correlate relevant Windows Security events into a timeline.
- Develop and validate detection logic.
- Document triage decisions, evidence, impact, and recommended response.

## Relevant Windows event references

| Event ID | Meaning | Investigation context |
|---|---|---|
| 4625 | Failed logon | Review source, target account, logon type, and frequency |
| 4624 | Successful logon | Correlate with preceding failures and expected user activity |
| 4732 | Member added to a security-enabled local group | Confirm group, account, actor, and authorization |
| 4672 | Special privileges assigned to a new logon | Correlate with account and logon session; not malicious by itself |
| 4733 | Member removed from a security-enabled local group | Establish whether the change was authorized |
| 4726 | User account deleted | Confirm actor, target account, and change approval |

Event availability and interpretation depend on audit policy and the actual collected records.

## Current validation checklist

- [ ] Generate the scenario in an isolated lab.
- [ ] Confirm required audit policies are enabled.
- [ ] Verify the relevant events exist in Windows Event Viewer.
- [ ] Confirm telemetry reaches the SIEM.
- [ ] Build and test detections against observed data.
- [ ] Complete alert triage and an evidence-backed incident timeline.
- [ ] Document false-positive considerations and response recommendations.

## Lab safety

All testing is intended for systems the author owns or is explicitly authorized to assess. Do not use this scenario against third-party systems.

## Evidence and reporting

Add sanitized screenshots, event record references, detection results, and investigation notes only after collecting and verifying them. Do not present planned activity as completed testing.
