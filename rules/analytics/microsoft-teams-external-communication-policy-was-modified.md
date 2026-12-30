# Microsoft Teams external communication policy was modified

ID: analytics/microsoft-teams-external-communication-policy-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010), Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

Microsoft Teams external communication policy was modified.

## Goal

Attackers may modify the external communication policy to enable data exfiltration or to hide their activities.

## Response

Determine if it is within the user's role to modify the policy. Verify whether the modification of the policy is both legitimate and necessary. Follow further communication with the external tenant or allowed tenants. Correlate the event with its sign-in event to get additional information on the identity performing the action using the session ID.

## Variation 1: Microsoft Teams external communication policy was modified by an unusual user

Name: Microsoft Teams external communication policy was modified by an unusual user
Severity: Low

## Variation 2: Microsoft Teams external communication policy was modified with suspicious characteristics

Name: Microsoft Teams external communication policy was modified with suspicious characteristics
Severity: Low
