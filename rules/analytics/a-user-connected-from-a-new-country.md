# A user connected from a new country
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/a-user-connected-from-a-new-country

## Description

A user connected from an unusual country that the user has not connected from before. This may indicate the account was compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variations (fields that differ from the rule above)

### A user connected from a new country via a suspicious IP
Sev: Low

### A user connected from a new country - suspicious characteristics detected
Sev: Low

**Description:**
The user connected from a country they have not accessed from previously, which may indicate potential account compromise due to unusual or suspicious characteristics.
