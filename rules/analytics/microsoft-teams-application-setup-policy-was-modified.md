# Microsoft Teams application setup policy was modified

ID: analytics/microsoft-teams-application-setup-policy-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Cloud Application Integration (T1671)
Tactics: Persistence (TA0003), Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

Microsoft Teams the application setup policy, which is responsible for application management, was modified.

## Goal

Attackers may modify the application setup policy to maintain persistent access to compromised Teams accounts and conversations.

## Response

Determine if it is within the user's role to modify the policy. Verify whether the modification of the policy is both legitimate and necessary. If the policy change causes an application installed for the whole organization, confirm that the application was created by a certified and trusted entity. Correlate the event with its sign-in event to get additional information on the identity performing the action using the session ID or the unique token identifier.

## Variation 1: A user changed the Microsoft Teams application setup policy for the first time

Name: A user changed the Microsoft Teams application setup policy for the first time
Severity: Low

## Variation 2: Microsoft Teams application setup policy was modified with suspicious characteristics

Name: Microsoft Teams application setup policy was modified with suspicious characteristics
Severity: Low
