# New Teams application published to the organization catalog
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/new-teams-application-published-to-the-organization-catalog

## Description

A new Teams application was published to the organization catalog.

## Attacker's goals

Attackers may leverage Teams applications to maintain persistent access to compromised Teams accounts.

## Investigative actions

Confirm that the application was created by a certified and trusted entity. Evaluate the permissions requested by the application to determine if they are excessive or unusual. Determine if it is within the user's role to publish this type of application. Correlate the alert with the sign-in event to get additional information on the identity performing the action. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A Microsoft Teams application was published to the organization catalog by an unusual user
Sev: Low

### New Teams application published to the organization catalog with suspicious characteristics
Sev: Low
