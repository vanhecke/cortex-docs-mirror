# First VPN access attempt from a country in organization

ID: analytics/first-vpn-access-attempt-from-a-country-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user attempted to connect from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the country is an approved country to connect from. Follow further actions done by the user.

## Variation 1: First successful VPN access from a country in organization

Name: First successful VPN access from a country in organization
Severity: Low
Description: A user successfully connected from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.
