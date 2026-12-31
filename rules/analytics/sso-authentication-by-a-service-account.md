# SSO authentication by a service account
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/sso-authentication-by-a-service-account

## Description

A service account successfully authenticated via SSO.

## Attacker's goals

Use an account that has access to resources to move laterally in the network and access privileged resources.

## Investigative actions

Check whether the account has done any administrative actions it should not usually do. Look for more logins and authentications by the account throughout the network.

## Variations (fields that differ from the rule above)

### Rare non-interactive SSO authentication by a service account
Sev: Informational

### SSO authentication by a service account via a suspicious IP

### First time SSO authentication by a service account
Sev: Medium

**Description:**
A service account successfully authenticated via SSO for the first time over the past 30 days.
