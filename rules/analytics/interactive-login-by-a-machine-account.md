# Interactive login by a machine account
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/interactive-login-by-a-machine-account

## Description

A machine account performed an interactive or remote interactive login.

## Attacker's goals

Use an account that has access to resources to move laterally in the network and access privileged resources.

## Investigative actions

See whether the login was successful. Check whether the account has done any administrative actions it should not usually do. Look for more logins and authentications by the account throughout the network.

## Variations (fields that differ from the rule above)

### Successful interactive login by a machine account
Sev: Low

**Description:**
A machine account performed a successful interactive or remote interactive login.
