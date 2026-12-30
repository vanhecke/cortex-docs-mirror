# First VPN access from ASN in organization

ID: analytics/first-vpn-access-from-asn-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A VPN connection was attempted from a new ASN.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

See whether the connection was successful. Confirm that the activity is benign (e.g. the provider or location is allowed or a new user). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.
