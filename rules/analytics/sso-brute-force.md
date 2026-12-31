# SSO Brute Force
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force (T1110); Brute Force: Password Guessing (T1110.001); Compromise Accounts (T1586)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sso-brute-force

## Description

An abnormally high amount of SSO authentication attempts were seen within a short period of time. This may have resulted from a brute-force attack.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Check the legitimacy of this activity and determine whether it is malicious or not. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variations (fields that differ from the rule above)

### SSO Brute Force on a Honey User Account
Sev: Medium

### Successful SSO Brute Force Threat Detected
Sev: Medium

### SSO Brute Force with at least one IP tagged as a suspicious IP
Sev: Low

### SSO Brute Force Activity Observed
Sev: Low
