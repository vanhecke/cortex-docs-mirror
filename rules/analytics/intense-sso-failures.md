# Intense SSO failures

ID: analytics/intense-sso-failures
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078), Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

An abnormally high amount of SSO authentication attempts were seen within a short period of time. This could be the outcome of a brute-force login attempt.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Check the legitimacy of this activity and determine whether it is malicious or not. Check whether a successful login was made after unsuccessful attempts.

## Variation 1: Intense SSO failures via a suspicious IP

Name: Intense SSO failures via a suspicious IP
Severity: Low

## Variation 2: Intense SSO failures with suspicious characteristics

Name: Intense SSO failures with suspicious characteristics
Severity: Low
