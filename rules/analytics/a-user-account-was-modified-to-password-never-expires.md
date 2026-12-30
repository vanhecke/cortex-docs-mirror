# A user account was modified to password never expires

ID: analytics/a-user-account-was-modified-to-password-never-expires
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user account was modified to password never expires.

## Goal

An attacker may attempt to gain access to the account.

## Response

Confirm that the account is not a temporary account that could be exploited by an attacker.* Verify this action with the user who performed the change.* Ensure the organization has a strong password aging policy.

## Variation 1: A sensitive account was modified to password never expires

Name: A sensitive account was modified to password never expires
Severity: Low
Description: A sensitive user account was modified to password never expires. This account is a sensitive account as part of a sensitive built-in Active Directory group.
