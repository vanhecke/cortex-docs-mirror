# A user connected to a VPN from a new country

ID: analytics/a-user-connected-to-a-vpn-from-a-new-country
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user connected to a VPN from an unusual country that the user has not connected from before. This may indicate the account was compromised.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the country is an approved country to connect from. Follow further actions done by the user.

## Variation 1: A user connected to a VPN from a suspicious country

Name: A user connected to a VPN from a suspicious country
Severity: Low
Description: A user connected to a VPN service from an unusual country. This may indicate the account was compromised.
