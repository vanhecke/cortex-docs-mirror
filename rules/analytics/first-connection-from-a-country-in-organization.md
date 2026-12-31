# First connection from a country in organization
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-connection-from-a-country-in-organization

## Description

A user connected to an SSO service from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variations (fields that differ from the rule above)

### First successful SSO connection from a country in organization via a suspicious IP
Sev: Medium

### First connection from a country in organization via a suspicious IP
Sev: Low

### First successful SSO connection from a country in organization

**Description:**
A user successfully connected from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.
