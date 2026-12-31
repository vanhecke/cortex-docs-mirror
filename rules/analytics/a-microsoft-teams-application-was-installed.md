# A Microsoft Teams application was installed
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Cloud Application Integration (T1671)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-microsoft-teams-application-was-installed

## Description

A Microsoft Teams application was installed.

## Attacker's goals

Attackers may leverage Teams applications to maintain persistent access to compromised Teams accounts.

## Investigative actions

Confirm that the application was created by a certified and trusted entity. Evaluate the permissions requested by the application to determine if they are excessive or unusual. Determine if it is within the user's role to install this type of application. Correlate the alert with the sign-in event to get additional information on the identity performing the action. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A Microsoft Teams application was installed with special parameters
Sev: Low

### A Microsoft Teams application was installed with suspicious characteristics
Sev: Low
