# VPN login with a machine account

ID: analytics/vpn-login-with-a-machine-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A machine account successfully logged in to a VPN service.

## Goal

Use an account that was possibly compromised in the past to gain access to the network and access privileged resources.

## Response

See whether the service login was successful. Check whether the account has done any administrative actions it should not usually do. Look for more logins and authentications by the account throughout the network.

## Variation 1: Rare VPN login with a machine account

Name: Rare VPN login with a machine account
Severity: Low
