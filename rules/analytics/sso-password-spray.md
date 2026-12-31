# SSO Password Spray
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force: Password Spraying (T1110.003); Brute Force: Password Guessing (T1110.001); Compromise Accounts (T1586)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sso-password-spray

## Description

An abnormally high amount of SSO authentication attempts were seen within a short period of time. This may have resulted from a login password spray attack.

## Attacker's goals

An attacker may be attempting to gain unauthorized access to user accounts.

## Investigative actions

See whether this was a legitimate action. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variations (fields that differ from the rule above)

### SSO Password Spray Involving a Honey User
Sev: Medium

### SSO Password Spray Threat Detected
Sev: Medium

### SSO Password Spray with at least one IP tagged as a suspicious IP
Sev: Low

### SSO Password Spray Activity Observed
Sev: Low
