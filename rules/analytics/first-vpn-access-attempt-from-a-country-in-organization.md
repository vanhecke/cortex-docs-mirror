# First VPN access attempt from a country in organization
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-vpn-access-attempt-from-a-country-in-organization

## Description

A user attempted to connect from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.

## Attacker's goals

[shared B0245]

## Investigative actions

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the country is an approved country to connect from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### First successful VPN access from a country in organization
Sev: Low

**Description:**
A user successfully connected from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.
