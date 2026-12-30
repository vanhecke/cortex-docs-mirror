# Okta account reset password attempt

ID: analytics/okta-account-reset-password-attempt
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user used a weak factor to reset their Okta password.

## Goal

The attacker might deceive the victim into resetting their password, a common tactic in account takeover schemes.

## Response

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Reach out to the user to confirm the legitimacy of the recent password reset activity. Examine the IP address and assess its reputation. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variation 1: Suspicious Okta account reset password attempt

Name: Suspicious Okta account reset password attempt
Severity: Low
