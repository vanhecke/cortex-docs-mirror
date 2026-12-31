# First VPN access from ASN in organization
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-vpn-access-from-asn-in-organization

## Description

A VPN connection was attempted from a new ASN.

## Attacker's goals

[shared B0249]

## Investigative actions

See whether the connection was successful. Confirm that the activity is benign (e.g. the provider or location is allowed or a new user). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.
