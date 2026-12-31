# Cloud Organizational policy was created or modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Domain or Tenant Policy Modification (T1484)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-organizational-policy-was-created-or-modified

## Description

Cloud organizational policy was created or modified.

## Attacker's goals

Gain elevated privileges, disable security measures, misuse resources or cause disruption.

## Investigative actions

Check which services were affected by the policy creation. Check The cloud identity activity prior/after the policy creation.

## Variations (fields that differ from the rule above)

### Cloud Organizational policy was created or modified
Sev: Low
