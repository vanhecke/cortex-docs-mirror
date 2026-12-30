# SSO Brute Force

ID: analytics/sso-brute-force
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110), Brute Force: Password Guessing (T1110.001), Compromise Accounts (T1586)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

An abnormally high amount of SSO authentication attempts were seen within a short period of time. This may have resulted from a brute-force attack.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Check the legitimacy of this activity and determine whether it is malicious or not. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variation 1: SSO Brute Force on a Honey User Account

Name: SSO Brute Force on a Honey User Account
Severity: Medium

## Variation 2: Successful SSO Brute Force Threat Detected

Name: Successful SSO Brute Force Threat Detected
Severity: Medium

## Variation 3: SSO Brute Force with at least one IP tagged as a suspicious IP

Name: SSO Brute Force with at least one IP tagged as a suspicious IP
Severity: Low

## Variation 4: SSO Brute Force Activity Observed

Name: SSO Brute Force Activity Observed
Severity: Low
