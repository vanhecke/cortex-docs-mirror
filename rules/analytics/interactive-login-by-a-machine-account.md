# Interactive login by a machine account

ID: analytics/interactive-login-by-a-machine-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A machine account performed an interactive or remote interactive login.

## Goal

Use an account that has access to resources to move laterally in the network and access privileged resources.

## Response

See whether the login was successful. Check whether the account has done any administrative actions it should not usually do. Look for more logins and authentications by the account throughout the network.

## Variation 1: Successful interactive login by a machine account

Name: Successful interactive login by a machine account
Severity: Low
Description: A machine account performed a successful interactive or remote interactive login.
