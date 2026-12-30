# SSO authentication attempt by a honey user

ID: analytics/sso-authentication-attempt-by-a-honey-user
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics
Tags: Honey User Analytics

An SSO authentication attempt was made by a honey user, a decoy account created specifically to detect unauthorized access. This may indicate potential attacker activity.

## Goal

An attacker is attempting to gain unauthorized access by exploiting valid or stolen credentials.

## Response

Confirm that the alert was triggered by a honey user account. Check for other login attempts on different accounts from the same source IP. Analyze any subsequent actions performed by the user after the login attempt. Follow further actions performed by the user.

## Variation 1: Abnormal SSO authentication by a honey user

Name: Abnormal SSO authentication by a honey user
Severity: Medium
