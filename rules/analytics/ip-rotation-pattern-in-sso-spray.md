# IP Rotation Pattern in SSO Spray

ID: analytics/ip-rotation-pattern-in-sso-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001), Compromise Accounts (T1586)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A high volume of SSO authentication attempts was observed in a short time window. This behavior may indicate a password spray attack targeting multiple accounts.

## Goal

An attacker may be attempting to compromise user accounts through unauthorized access attempts.

## Response

Determine if the activity was performed by a legitimate user. Check for any successful logins that occurred following a series of failed attempts. Investigate the AS organization and evaluate the ASN's reputation for malicious activity. Review historical login behavior from the same IP addresses or ASN. Validate whether MFA was triggered or bypassed during the authentication attempts.

## Variation 1: Potential Targeted SSO Password Spray Activity Detected

Name: Potential Targeted SSO Password Spray Activity Detected
Severity: Medium

## Variation 2: IP Rotation Pattern in SSO Spray with at least one IP tagged as a suspicious IP

Name: IP Rotation Pattern in SSO Spray with at least one IP tagged as a suspicious IP
Severity: Low

## Variation 3: Suspicious SSO Login Attempts from Multiple IPs

Name: Suspicious SSO Login Attempts from Multiple IPs
Severity: Low
