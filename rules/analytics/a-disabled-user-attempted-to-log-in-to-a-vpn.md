# A disabled user attempted to log in to a VPN

ID: analytics/a-disabled-user-attempted-to-log-in-to-a-vpn
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A disabled user attempted to log in suspiciously to a VPN.

## Goal

Use an account that was possibly compromised in the past to gain access to the network.

## Response

See whether the service authentication was successful. Confirm that the activity is benign (e.g. a contractor user). Check whether you have issues with your Cloud Identity Engine failing to sync data from the identity provider.

## Variation 1: Possible VPN login attempt by disabled user

Name: Possible VPN login attempt by disabled user
Severity: Informational
