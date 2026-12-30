# Cloud Organizational policy was created or modified

ID: analytics/cloud-organizational-policy-was-created-or-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Domain or Tenant Policy Modification (T1484)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud

Cloud organizational policy was created or modified.

## Goal

Gain elevated privileges, disable security measures, misuse resources or cause disruption.

## Response

Check which services were affected by the policy creation. Check The cloud identity activity prior/after the policy creation.

## Variation 1: Cloud Organizational policy was created or modified

Severity: Low
