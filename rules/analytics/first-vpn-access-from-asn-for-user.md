# First VPN access from ASN for user

ID: analytics/first-vpn-access-from-asn-for-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user logged in to a VPN with a new ASN.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: Unusual VPN access from ASN

Name: Unusual VPN access from ASN
Severity: Low
Description: An unusual VPN login was made by a user.
