# VPN login by a service account
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/vpn-login-by-a-service-account

## Description

A service account attempted to log in to a VPN service.

## Attacker's goals

Use an account that was possibly compromised in the past to gain access to the network and access privileged resources.

## Investigative actions

See whether the service authentication was successful. Check whether the account has done any administrative actions it should not usually do. Look for more logins and authentications by the account throughout the network.

## Variations (fields that differ from the rule above)

### Rare VPN login by an administrative service account
Sev: Medium

**Description:**
An administrative service account attempted to log in to a VPN service.
