# A Microsoft Teams application was installed

ID: analytics/a-microsoft-teams-application-was-installed
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Application Integration (T1671)
Tactics: Persistence (TA0003)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

A Microsoft Teams application was installed.

## Goal

Attackers may leverage Teams applications to maintain persistent access to compromised Teams accounts.

## Response

Confirm that the application was created by a certified and trusted entity. Evaluate the permissions requested by the application to determine if they are excessive or unusual. Determine if it is within the user's role to install this type of application. Correlate the alert with the sign-in event to get additional information on the identity performing the action. Follow further actions done by the account.

## Variation 1: A Microsoft Teams application was installed with special parameters

Name: A Microsoft Teams application was installed with special parameters
Severity: Low

## Variation 2: A Microsoft Teams application was installed with suspicious characteristics

Name: A Microsoft Teams application was installed with suspicious characteristics
Severity: Low
