# A disabled user attempted to log in to a VPN
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-disabled-user-attempted-to-log-in-to-a-vpn

## Description

A disabled user attempted to log in suspiciously to a VPN.

## Attacker's goals

Use an account that was possibly compromised in the past to gain access to the network.

## Investigative actions

See whether the service authentication was successful. Confirm that the activity is benign (e.g. a contractor user). Check whether you have issues with your Cloud Identity Engine failing to sync data from the identity provider.

## Variations (fields that differ from the rule above)

### Possible VPN login attempt by disabled user
Sev: Informational
