# First VPN access from ASN for user
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-vpn-access-from-asn-for-user

## Description

A user logged in to a VPN with a new ASN.

## Attacker's goals

[shared B0249]

## Investigative actions

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### Unusual VPN access from ASN
Sev: Low

**Description:**
An unusual VPN login was made by a user.
