# GCP IAM deny policy creation
Sev: Low
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-iam-deny-policy-creation

## Description

An identity created a GCP IAM deny policy.

## Attacker's goals

Interrupt availability of cloud resources by inhibiting access to accounts utilized by legitimate users.

## Investigative actions

Examine the details of the created deny policy. Review the recent activity of the identity.

## Variations (fields that differ from the rule above)

### Unusual GCP IAM deny policy creation
Sev: Medium
