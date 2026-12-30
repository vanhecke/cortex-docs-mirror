# Login attempt by a honey user

ID: analytics/login-attempt-by-a-honey-user
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Modules: Identity Analytics
Tags: Honey User Analytics

A login attempt was made by a honey user, a decoy account created to detect unauthorized access. This may indicate potential attacker activity attempting to use valid or stolen credentials.

## Goal

An attacker is attempting to gain unauthorized access by exploiting valid or stolen credentials.

## Response

Confirm that the alert was triggered by a honey user account. Check for other login attempts on different accounts from the same source IP. Analyze any subsequent actions performed by the user after the login attempt. Follow further actions performed by the user.

## Variation 1: Successful login by a honey user

Name: Successful login by a honey user
Severity: Medium
