# SSO Password Spray

ID: analytics/sso-password-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001), Compromise Accounts (T1586)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

An abnormally high amount of SSO authentication attempts were seen within a short period of time. This may have resulted from a login password spray attack.

## Goal

An attacker may be attempting to gain unauthorized access to user accounts.

## Response

See whether this was a legitimate action. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variation 1: SSO Password Spray Involving a Honey User

Name: SSO Password Spray Involving a Honey User
Severity: Medium

## Variation 2: SSO Password Spray Threat Detected

Name: SSO Password Spray Threat Detected
Severity: Medium

## Variation 3: SSO Password Spray with at least one IP tagged as a suspicious IP

Name: SSO Password Spray with at least one IP tagged as a suspicious IP
Severity: Low

## Variation 4: SSO Password Spray Activity Observed

Name: SSO Password Spray Activity Observed
Severity: Low
