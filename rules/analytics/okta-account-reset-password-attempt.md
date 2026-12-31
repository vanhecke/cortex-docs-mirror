# Okta account reset password attempt
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-account-reset-password-attempt

## Description

A user used a weak factor to reset their Okta password.

## Attacker's goals

The attacker might deceive the victim into resetting their password, a common tactic in account takeover schemes.

## Investigative actions

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Reach out to the user to confirm the legitimacy of the recent password reset activity. Examine the IP address and assess its reputation. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variations (fields that differ from the rule above)

### Suspicious Okta account reset password attempt
Sev: Low
