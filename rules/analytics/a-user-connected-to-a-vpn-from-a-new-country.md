# A user connected to a VPN from a new country
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/a-user-connected-to-a-vpn-from-a-new-country

## Description

A user connected to a VPN from an unusual country that the user has not connected from before. This may indicate the account was compromised.

## Attacker's goals

[shared B0249]

## Investigative actions

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the country is an approved country to connect from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### A user connected to a VPN from a suspicious country
Sev: Low

**Description:**
A user connected to a VPN service from an unusual country. This may indicate the account was compromised.
