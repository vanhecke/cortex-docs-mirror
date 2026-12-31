# IP Rotation Pattern in SSO Spray
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force: Password Spraying (T1110.003); Brute Force: Password Guessing (T1110.001); Compromise Accounts (T1586)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ip-rotation-pattern-in-sso-spray

## Description

A high volume of SSO authentication attempts was observed in a short time window. This behavior may indicate a password spray attack targeting multiple accounts.

## Attacker's goals

An attacker may be attempting to compromise user accounts through unauthorized access attempts.

## Investigative actions

Determine if the activity was performed by a legitimate user. Check for any successful logins that occurred following a series of failed attempts. Investigate the AS organization and evaluate the ASN's reputation for malicious activity. Review historical login behavior from the same IP addresses or ASN. Validate whether MFA was triggered or bypassed during the authentication attempts.

## Variations (fields that differ from the rule above)

### Potential Targeted SSO Password Spray Activity Detected
Sev: Medium

### IP Rotation Pattern in SSO Spray with at least one IP tagged as a suspicious IP
Sev: Low

### Suspicious SSO Login Attempts from Multiple IPs
Sev: Low
