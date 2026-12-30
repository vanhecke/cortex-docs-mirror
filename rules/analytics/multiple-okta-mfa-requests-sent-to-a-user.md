# Multiple Okta MFA requests sent to a user

ID: analytics/multiple-okta-mfa-requests-sent-to-a-user
Severity: Informational
Type: analytics
MITRE: Compromise Accounts (T1586), Multi-Factor Authentication Request Generation (T1621)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: Okta
Modules: Identity Analytics

Multiple SSO MFA attempts were sent to the user. This may indicate an MFA fatigue attack.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Verify the reasoning behind the MFA request rejections. Follow further actions performed by the user.

## Variation 1: Multiple Okta MFA requests sent to a user with unusual characteristics

Name: Multiple Okta MFA requests sent to a user with unusual characteristics
Severity: Low
