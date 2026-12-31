# A user account was modified to password never expires
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-account-was-modified-to-password-never-expires

## Description

A user account was modified to password never expires.

## Attacker's goals

An attacker may attempt to gain access to the account.

## Investigative actions

Confirm that the account is not a temporary account that could be exploited by an attacker.* Verify this action with the user who performed the change.* Ensure the organization has a strong password aging policy.

## Variations (fields that differ from the rule above)

### A sensitive account was modified to password never expires
Sev: Low

**Description:**
A sensitive user account was modified to password never expires. This account is a sensitive account as part of a sensitive built-in Active Directory group.
