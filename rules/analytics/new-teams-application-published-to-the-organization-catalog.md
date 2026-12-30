# New Teams application published to the organization catalog

ID: analytics/new-teams-application-published-to-the-organization-catalog
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

A new Teams application was published to the organization catalog.

## Goal

Attackers may leverage Teams applications to maintain persistent access to compromised Teams accounts.

## Response

Confirm that the application was created by a certified and trusted entity. Evaluate the permissions requested by the application to determine if they are excessive or unusual. Determine if it is within the user's role to publish this type of application. Correlate the alert with the sign-in event to get additional information on the identity performing the action. Follow further actions done by the account.

## Variation 1: A Microsoft Teams application was published to the organization catalog by an unusual user

Name: A Microsoft Teams application was published to the organization catalog by an unusual user
Severity: Low

## Variation 2: New Teams application published to the organization catalog with suspicious characteristics

Name: New Teams application published to the organization catalog with suspicious characteristics
Severity: Low
