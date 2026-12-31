# Microsoft Teams application setup policy was modified
Sev: Informational
Tactic: Persistence (TA0003); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Cloud Application Integration (T1671)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-teams-application-setup-policy-was-modified

## Description

Microsoft Teams the application setup policy, which is responsible for application management, was modified.

## Attacker's goals

Attackers may modify the application setup policy to maintain persistent access to compromised Teams accounts and conversations.

## Investigative actions

Determine if it is within the user's role to modify the policy. Verify whether the modification of the policy is both legitimate and necessary. If the policy change causes an application installed for the whole organization, confirm that the application was created by a certified and trusted entity. Correlate the event with its sign-in event to get additional information on the identity performing the action using the session ID or the unique token identifier.

## Variations (fields that differ from the rule above)

### A user changed the Microsoft Teams application setup policy for the first time
Sev: Low

### Microsoft Teams application setup policy was modified with suspicious characteristics
Sev: Low
