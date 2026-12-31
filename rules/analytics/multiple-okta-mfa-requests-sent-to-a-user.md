# Multiple Okta MFA requests sent to a user
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Multi-Factor Authentication Request Generation (T1621)
ReqData: Okta
DetMods: Identity Analytics
ActP: 14 Days
TestP: 30 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-okta-mfa-requests-sent-to-a-user

## Description

Multiple SSO MFA attempts were sent to the user. This may indicate an MFA fatigue attack.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Verify the reasoning behind the MFA request rejections. Follow further actions performed by the user.

## Variations (fields that differ from the rule above)

### Multiple Okta MFA requests sent to a user with unusual characteristics
Sev: Low
