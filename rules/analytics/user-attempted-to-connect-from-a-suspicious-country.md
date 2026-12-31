# User attempted to connect from a suspicious country
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/user-attempted-to-connect-from-a-suspicious-country

## Description

A user connected from an unusual country. This may indicate the account was compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variations (fields that differ from the rule above)

### User attempted to connect from a suspicious country via a suspicious IP
Sev: Low

### User successfully connected from a suspicious country
Sev: Low

**Description:**
A user successfully connected from an unusual country. This may indicate the account was compromised.
