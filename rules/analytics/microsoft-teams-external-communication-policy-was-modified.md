# Microsoft Teams external communication policy was modified
Sev: Informational
Tactic: Exfiltration (TA0010); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Exfiltration Over Alternative Protocol (T1048)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-teams-external-communication-policy-was-modified

## Description

Microsoft Teams external communication policy was modified.

## Attacker's goals

Attackers may modify the external communication policy to enable data exfiltration or to hide their activities.

## Investigative actions

Determine if it is within the user's role to modify the policy. Verify whether the modification of the policy is both legitimate and necessary. Follow further communication with the external tenant or allowed tenants. Correlate the event with its sign-in event to get additional information on the identity performing the action using the session ID.

## Variations (fields that differ from the rule above)

### Microsoft Teams external communication policy was modified by an unusual user
Sev: Low

### Microsoft Teams external communication policy was modified with suspicious characteristics
Sev: Low
